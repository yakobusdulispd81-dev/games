<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Voice Command Runner: 10 Levels</title>
    <style>
        :root {
            --bg-color: #1a1a1a;
            --terminal-green: #00ff41;
            --danger-red: #ff4444;
            --highlight: #008f11;
            --voice-active: #00ffff;
        }
        body {
            font-family: 'Courier New', Courier, monospace;
            background-color: var(--bg-color);
            color: var(--terminal-green);
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 0;
            padding: 20px;
            height: 100vh;
            overflow: hidden;
        }
        h1 { margin: 0 0 10px 0; text-shadow: 0 0 5px var(--terminal-green); }
        
        #game-container {
            position: relative;
            border: 2px solid var(--terminal-green);
            box-shadow: 0 0 15px rgba(0, 255, 65, 0.2);
        }
        canvas { display: block; background: #000; }
        
        #ui-layer {
            width: 800px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
            font-weight: bold;
        }

        #voice-btn {
            background: #000;
            color: var(--terminal-green);
            border: 1px solid var(--terminal-green);
            padding: 5px 15px;
            cursor: pointer;
            font-family: inherit;
            font-weight: bold;
            transition: 0.3s;
        }
        #voice-btn.listening {
            background: var(--terminal-green);
            color: black;
            box-shadow: 0 0 10px var(--terminal-green);
            animation: pulse 1.5s infinite;
        }
        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(0, 255, 65, 0.7); }
            70% { box-shadow: 0 0 0 10px rgba(0, 255, 65, 0); }
            100% { box-shadow: 0 0 0 0 rgba(0, 255, 65, 0); }
        }

        #console-area {
            width: 800px;
            margin-top: 10px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        #command-input {
            width: 100%;
            padding: 15px;
            background: #000;
            border: 1px solid var(--terminal-green);
            color: var(--terminal-green);
            font-family: 'Courier New', monospace;
            font-size: 18px;
            box-sizing: border-box;
        }
        #command-input:focus { outline: none; box-shadow: 0 0 10px var(--highlight); }

        #info-panel {
            background: #222;
            padding: 10px;
            border-left: 4px solid var(--terminal-green);
            font-size: 14px;
        }
        
        .feedback {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 48px;
            font-weight: bold;
            display: none;
            text-shadow: 2px 2px #000;
            z-index: 10;
            text-align: center;
        }
        .valid-cmd { color: yellow; font-size: 12px; margin-top: 5px; }
        
        #mic-status {
            font-size: 12px;
            margin-left: 10px;
            color: #888;
        }
    </style>
</head>
<body>

    <div id="ui-layer">
        <div>
            <span id="level-display">Level: 1</span>
            <span id="timer-display" style="display:none; color: var(--danger-red); margin-left:10px;">Time: 60</span>
        </div>
        <div>
            <span id="mic-status">Mic Off</span>
            <button id="voice-btn" onclick="toggleVoice()">🎤 START VOICE</button>
        </div>
    </div>

    <div id="game-container">
        <canvas id="gameCanvas" width="800" height="400"></canvas>
        <div id="feedback-msg" class="feedback"></div>
    </div>

    <div id="console-area">
        <div id="info-panel">
            <div id="instruction-text">Say 'Walk' to move forward...</div>
            <div id="available-cmds" class="valid-cmd">Available: Walk, Stop, Jump</div>
        </div>
        <input type="text" id="command-input" placeholder="Type OR Speak commands..." autofocus autocomplete="off">
    </div>

<script>
/**
 * KONFIGURASI LEVEL (Sama seperti sebelumnya)
 */
const LEVELS = [
    { id: 1, name: "Basic Movement", msg: "Say 'Walk' to move, 'Jump' for the hole.", cmds: ["walk", "stop", "jump"], mapType: "basic_hole" },
    { id: 2, name: "Direction Introduction", msg: "Guide using: left, right, walk forward.", cmds: ["go left", "go right", "walk forward", "stop"], mapType: "platforms_turns" },
    { id: 3, name: "Multiple Obstacles", msg: "Time your jumps over 3 gaps.", cmds: ["walk", "jump", "stop"], mapType: "three_gaps" },
    { id: 4, name: "Vertical Movement", msg: "Use 'Climb up' for ladders.", cmds: ["climb up", "climb down", "jump", "walk", "stop"], mapType: "ladders" },
    { id: 5, name: "Speed Control", msg: "Control speed for moving platforms.", cmds: ["walk slowly", "run fast", "stop", "jump"], mapType: "moving_platforms" },
    { id: 6, name: "Precise Movement", msg: "Use precise steps on narrow paths.", cmds: ["walk one step", "walk two steps", "balance", "grab"], mapType: "narrow_bridge" },
    { id: 7, name: "Action Combinations", msg: "Slide or Dodge to avoid traps.", cmds: ["jump over", "slide under", "dodge left", "dodge right", "walk"], mapType: "traps" },
    { id: 8, name: "Puzzle Elements", msg: "Interact with switches and blocks.", cmds: ["push block", "pull lever", "stand on switch", "walk", "jump"], mapType: "puzzle_switch" },
    { id: 9, name: "Timing Challenge", msg: "Perfect timing required!", cmds: ["wait", "go quickly", "jump high", "duck", "walk", "stop"], mapType: "timing_lasers" },
    { id: 10, name: "Master Challenge", msg: "ULTIMATE CHALLENGE: No Mistakes Allowed.", cmds: ["all"], mapType: "master_mix", timeLimit: 60, permadeath: true }
];

// --- GAME VARS ---
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const input = document.getElementById('command-input');
const feedbackEl = document.getElementById('feedback-msg');

let currentLevelIdx = 0;
let gameState = "PLAYING";
let timer = 0;
let timerInterval;

const player = { x: 50, y: 300, w: 30, h: 30, vx: 0, vy: 0, speed: 3, color: '#00ff41', grounded: false, climbing: false, state: 'idle' };
let platforms = [], hazards = [], interactables = [], goal = { x: 750, y: 300, w: 40, h: 40, active: true };

// --- VOICE RECOGNITION SETUP ---
const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
let recognition = null;
let isVoiceActive = false;

if (SpeechRecognition) {
    recognition = new SpeechRecognition();
    recognition.continuous = true; // Keep listening
    recognition.lang = 'en-US';
    recognition.interimResults = false;
    recognition.maxAlternatives = 1;

    recognition.onstart = function() {
        document.getElementById('mic-status').innerText = "Listening...";
        document.getElementById('mic-status').style.color = "#00ff41";
        document.getElementById('voice-btn').classList.add('listening');
        document.getElementById('voice-btn').innerText = "🛑 STOP VOICE";
    };

    recognition.onend = function() {
        // Auto restart if supposed to be active (keep connection alive)
        if (isVoiceActive) {
            recognition.start();
        } else {
            document.getElementById('mic-status').innerText = "Mic Off";
            document.getElementById('mic-status').style.color = "#888";
            document.getElementById('voice-btn').classList.remove('listening');
            document.getElementById('voice-btn').innerText = "🎤 START VOICE";
        }
    };

    recognition.onresult = function(event) {
        const last = event.results.length - 1;
        const command = event.results[last][0].transcript.trim().toLowerCase();
        
        // Visual feedback for what was heard
        console.log("Heard:", command);
        input.value = command; // Show in input box
        
        // Clean command (remove trailing punctuation usually added by voice engines)
        const cleanCmd = command.replace(/[.,\/#!$%\^&\*;:{}=\-_`~()]/g,"");
        
        processCommand(cleanCmd);
    };

    recognition.onerror = function(event) {
        console.error("Voice Error:", event.error);
        if(event.error === 'not-allowed') {
            alert("Microphone access denied. Check settings.");
            isVoiceActive = false;
        }
    };
} else {
    document.getElementById('voice-btn').style.display = 'none';
    document.getElementById('mic-status').innerText = "Browser not supported";
}

function toggleVoice() {
    if (!recognition) {
        alert("Browser ini tidak mendukung Voice Recognition. Gunakan Chrome Desktop.");
        return;
    }
    
    if (isVoiceActive) {
        isVoiceActive = false;
        recognition.stop();
    } else {
        isVoiceActive = true;
        try {
            recognition.start();
        } catch (e) {
            // Usually catches if it's already started
            console.log(e);
        }
    }
}

// --- INIT LEVEL ---
function loadLevel(idx) {
    if (idx >= LEVELS.length) {
        alert("YOU BEAT THE GAME! CONGRATULATIONS!");
        location.reload();
        return;
    }

    currentLevelIdx = idx;
    const level = LEVELS[idx];

    player.x = 50; player.y = 300; player.vx = 0; player.vy = 0; player.climbing = false;
    
    document.getElementById('level-display').innerText = `Level ${level.id}: ${level.name}`;
    document.getElementById('instruction-text').innerText = level.msg;
    document.getElementById('available-cmds').innerText = "Commands: " + (level.cmds[0] === 'all' ? "ALL" : level.cmds.join(", "));
    
    clearInterval(timerInterval);
    const timerDisplay = document.getElementById('timer-display');
    if (level.timeLimit) {
        timer = level.timeLimit;
        timerDisplay.style.display = 'inline';
        timerDisplay.innerText = `Time: ${timer}`;
        timerInterval = setInterval(() => {
            if (gameState !== "PLAYING") return;
            timer--;
            timerDisplay.innerText = `Time: ${timer}`;
            if (timer <= 0) gameOver("TIME UP!");
        }, 1000);
    } else {
        timerDisplay.style.display = 'none';
    }

    gameState = "PLAYING";
    feedbackEl.style.display = 'none';
    generateMap(level.mapType);
}

// --- MAP GENERATION ---
function generateMap(type) {
    platforms = []; hazards = []; interactables = [];
    if (type === "basic_hole") {
        platforms.push({x: 0, y: 350, w: 300, h: 50});
        platforms.push({x: 400, y: 350, w: 400, h: 50});
    } else if (type === "three_gaps") {
        platforms.push({x: 0, y: 350, w: 150, h: 50});
        platforms.push({x: 250, y: 350, w: 150, h: 50});
        platforms.push({x: 500, y: 350, w: 100, h: 50});
        platforms.push({x: 700, y: 350, w: 100, h: 50});
    } else if (type === "ladders") {
        platforms.push({x: 0, y: 350, w: 800, h: 50});
        platforms.push({x: 300, y: 200, w: 200, h: 20});
        interactables.push({type: 'ladder', x: 320, y: 200, w: 40, h: 150});
        goal.y = 160; goal.x = 400;
    } else if (type === "moving_platforms") {
        platforms.push({x: 0, y: 350, w: 200, h: 50});
        platforms.push({x: 600, y: 350, w: 200, h: 50});
        platforms.push({x: 250, y: 300, w: 100, h: 20, type: 'moving', range: [250, 500], dx: 2});
    } else if (type === "narrow_bridge") {
        platforms.push({x: 0, y: 350, w: 200, h: 50});
        platforms.push({x: 200, y: 350, w: 400, h: 50, type: 'narrow'});
        platforms.push({x: 600, y: 350, w: 200, h: 50});
    } else if (type === "traps") {
        platforms.push({x: 0, y: 350, w: 800, h: 50});
        hazards.push({type: 'laser', x: 400, y: 280, w: 20, h: 70});
    } else if (type === "puzzle_switch") {
        platforms.push({x: 0, y: 350, w: 800, h: 50});
        platforms.push({x: 500, y: 250, w: 50, h: 100});
        interactables.push({type: 'lever', x: 200, y: 320, w: 30, h: 30, triggered: false});
        goal.x = 700;
    } else if (type === "master_mix") {
        platforms.push({x: 0, y: 350, w: 100, h: 50});
        platforms.push({x: 200, y: 250, w: 100, h: 20});
        interactables.push({type: 'ladder', x: 350, y: 150, w: 40, h: 200});
        platforms.push({x: 450, y: 150, w: 350, h: 20});
        hazards.push({type: 'laser', x: 600, y: 80, w: 20, h: 70});
        goal.y = 110; goal.x = 750;
    } else {
        platforms.push({x: 0, y: 350, w: 800, h: 50});
    }
}

// --- INPUT HANDLING ---
input.addEventListener('keydown', (e) => {
    if (e.key === 'Enter') {
        processCommand(input.value.toLowerCase().trim());
        input.value = '';
    }
});

function processCommand(cmd) {
    if (gameState !== "PLAYING") return;
    const level = LEVELS[currentLevelIdx];
    
    // Fuzzy logic simple fix for common voice errors
    if(cmd === 'work') cmd = 'walk';
    if(cmd === 'stop it') cmd = 'stop';
    
    if (level.cmds[0] !== 'all' && !level.cmds.includes(cmd)) {
        // Don't punish invalid voice commands too hard, just ignore or feedback
        console.log("Ignored cmd:", cmd);
        return;
    }

    showFeedback(`CMD: ${cmd.toUpperCase()}`, "#00ff41");

    switch(cmd) {
        case "walk": case "walk forward": player.vx = player.speed; player.state = 'walking'; break;
        case "go left": player.vx = -player.speed; break;
        case "go right": player.vx = player.speed; break;
        case "stop": player.vx = 0; player.state = 'idle'; break;
        case "jump": if (player.grounded) { player.vy = -12; player.grounded = false; } break;
        case "jump high": if (player.grounded) { player.vy = -16; player.grounded = false; } break;
        case "climb up": checkInteraction('ladder_up'); break;
        case "climb down": checkInteraction('ladder_down'); break;
        case "walk slowly": player.vx = 1.5; break;
        case "run fast": case "go quickly": player.vx = 6; break;
        case "walk one step": player.vx = 2; setTimeout(() => player.vx = 0, 200); break;
        case "walk two steps": player.vx = 2; setTimeout(() => player.vx = 0, 500); break;
        case "slide under": case "duck": player.h = 15; player.y += 15; setTimeout(() => { player.y -= 15; player.h = 30; }, 1000); break;
        case "pull lever": case "push block": checkInteraction('switch'); break;
        case "balance": player.isBalancing = true; setTimeout(() => player.isBalancing = false, 2000); break;
    }
}

function checkInteraction(action) {
    for (let obj of interactables) {
        if (checkRectCollide(player, obj)) {
            if (obj.type === 'ladder') {
                player.climbing = true; player.vx = 0;
                if(action === 'ladder_up') player.vy = -2;
                if(action === 'ladder_down') player.vy = 2;
                setTimeout(() => { player.vy = 0; }, 500);
            }
            if (obj.type === 'lever' && action === 'switch') {
                obj.triggered = true; showFeedback("Lever Pulled!", "yellow");
                platforms = platforms.filter(p => p.y > 300);
            }
        }
    }
}

function showFeedback(text, color) {
    feedbackEl.innerText = text;
    feedbackEl.style.color = color;
    feedbackEl.style.display = 'block';
    setTimeout(() => { feedbackEl.style.display = 'none'; }, 1000);
}

// --- UPDATE & DRAW ---
function update() {
    if (gameState !== "PLAYING") return;
    platforms.forEach(p => { if (p.type === 'moving') { p.x += p.dx; if (p.x > p.range[1] || p.x < p.range[0]) p.dx *= -1; }});
    
    if (!player.climbing) player.vy += 0.8;
    else if(Math.abs(player.vy) < 0.1) player.vy = 0;

    player.x += player.vx; player.y += player.vy;
    player.grounded = false;

    for (let p of platforms) {
        if (player.x < p.x + p.w && player.x + player.w > p.x && player.y < p.y + p.h && player.y + player.h > p.y) {
            if (player.vy > 0 && player.y + player.h - player.vy <= p.y) {
                player.grounded = true; player.vy = 0; player.y = p.y - player.h;
                if(p.type === 'moving') player.x += p.dx;
            } else if (player.vy < 0 && player.y - player.vy >= p.y + p.h) { player.vy = 0; player.y = p.y + p.h; }
            else { player.vx = 0; }
        }
    }

    for (let h of hazards) {
        if (checkRectCollide(player, h)) {
            if (h.type === 'laser' && player.h < 30) {} else { die(); }
        }
    }

    if (player.y > canvas.height) die();
    if (player.x < 0) player.x = 0; if (player.x > canvas.width) player.x = canvas.width;
    if (checkRectCollide(player, goal)) winLevel();
}

function checkRectCollide(r1, r2) { return (r1.x < r2.x + r2.w && r1.x + r1.w > r2.x && r1.y < r2.y + r2.h && r1.y + r1.h > r2.y); }
function die() { showFeedback("Wasted!", "red"); gameState = "GAMEOVER"; setTimeout(() => { loadLevel(currentLevelIdx); }, 1500); }
function winLevel() { gameState = "WIN"; showFeedback("Success!", "#00ff41"); setTimeout(() => { loadLevel(currentLevelIdx + 1); }, 1500); }

function draw() {
    ctx.fillStyle = '#1a1a1a'; ctx.fillRect(0, 0, canvas.width, canvas.height);
    
    ctx.fillStyle = '#008f11';
    platforms.forEach(p => { ctx.fillRect(p.x, p.y, p.w, p.h); if(p.type === 'narrow') { ctx.strokeStyle = 'yellow'; ctx.strokeRect(p.x, p.y, p.w, p.h); }});
    
    interactables.forEach(i => {
        if (i.type === 'ladder') ctx.fillStyle = '#888'; if (i.type === 'lever') ctx.fillStyle = i.triggered ? 'green' : 'orange';
        ctx.fillRect(i.x, i.y, i.w, i.h);
    });

    ctx.fillStyle = 'red'; hazards.forEach(h => { ctx.fillRect(h.x, h.y, h.w, h.h); });

    ctx.fillStyle = 'white'; ctx.fillRect(goal.x, goal.y, goal.w, goal.h);
    
    ctx.fillStyle = player.color; if (player.h < 30) ctx.fillStyle = '#005500';
    ctx.fillRect(player.x, player.y, player.w, player.h);

    if(gameState === "GAMEOVER") {
        ctx.fillStyle = "rgba(0,0,0,0.7)"; ctx.fillRect(0,0,canvas.width, canvas.height);
        ctx.fillStyle = "red"; ctx.font = "40px Courier"; ctx.fillText("GAME OVER", 300, 200);
    }
}

function gameLoop() { update(); draw(); requestAnimationFrame(gameLoop); }

// Start
loadLevel(0);
gameLoop();
</script>
</body>
</html>
