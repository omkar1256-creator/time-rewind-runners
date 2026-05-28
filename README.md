# time-rewind-runners
"An addictive 2D endless runner game where players can manipulate time and rewind their last 3 seconds to escape obstacles."
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

// Game State variables
let gravity = 0.6;
let isRewinding = false;
let score = 0;
let gameOver = false;

// 1. Player Object
const player = {
    x: 100,
    y: 300,
    width: 30,
    height: 40,
    vy: 0,
    jumpForce: -12,
    isGrounded: false,
    color: "#00ffcc"
};

// 2. Obstacle (Dushman) Object
const obstacle = {
    x: canvas.width,
    y: 310,
    width: 30,
    height: 30,
    speed: 5,
    color: "#ff0055"
};

// 3. Time Rewind History Array (Yeh pichli positions save karega)
let timeHistory = [];
const maxHistoryLength = 180; // 60fps ke hisaab se 3 seconds ka data

// Controls listener
const keys = {};
window.addEventListener("keydown", (e) => { keys[e.code] = true; });
window.addEventListener("keyup", (e) => { keys[e.code] = false; });

// Reset Game Function
function resetGame() {
    player.y = 300;
    player.vy = 0;
    obstacle.x = canvas.width;
    score = 0;
    timeHistory = [];
    gameOver = false;
    isRewinding = false;
    animate();
}

// Main Game Loop
function animate() {
    if (gameOver) {
        ctx.fillStyle = "rgba(0,0,0,0.75)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "#fff";
        ctx.font = "30px Arial";
        ctx.fillText("GAME OVER", canvas.width/2 - 90, canvas.height/2);
        ctx.font = "20px Arial";
        ctx.fillText("Press Space to Restart", canvas.width/2 - 100, canvas.height/2 + 40);
        return;
    }

    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // --- DRAW GROUND ---
    ctx.strokeStyle = "#333";
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(0, 340);
    ctx.lineTo(canvas.width, 340);
    ctx.stroke();

    // --- TIME REWIND LOGIC ---
    if (keys["KeyR"] && timeHistory.length > 0) {
        isRewinding = true;
        player.color = "#ffcc00"; // Rewind hote waqt color yellow ho jayega
        
        // History se pichli position nikalna (Rewind karna)
        let previousState = timeHistory.pop();
        player.x = previousState.playerX;
        player.y = previousState.playerY;
        player.vy = previousState.playerVy;
        obstacle.x = previousState.obstacleX;
        score = previousState.score;
        
    } else {
        isRewinding = false;
        player.color = "#00ffcc"; // Normal color cyan

        // --- NORMAL GAMEPLAY MOVEMENT ---
        
        // Player Jump
        if (keys["Space"] && player.isGrounded) {
            player.vy = player.jumpForce;
            player.isGrounded = false;
        }

        // Apply Gravity
        player.vy += gravity;
        player.y += player.vy;

        // Ground Collision
        if (player.y >= 340 - player.height) {
            player.y = 340 - player.height;
            player.vy = 0;
            player.isGrounded = true;
        }

        // Move Obstacle
        obstacle.x -= obstacle.speed;
        if (obstacle.x + obstacle.width < 0) {
            obstacle.x = canvas.width + Math.random() * 300; // Naya obstacle spawn karna
            score++;
            obstacle.speed += 0.2; // Game dheere-dheere tez hoga
        }

        // --- HISTORY SAVE KARNA (Har frame par) ---
        timeHistory.push({
            playerX: player.x,
            playerY: player.y,
            playerVy: player.vy,
            obstacleX: obstacle.x,
            score: score
        });

        // Agar history 3 second se zyada ho jaye toh purana data delete karna
        if (timeHistory.length > maxHistoryLength) {
            timeHistory.shift();
        }
    }

    // --- COLLISION DETECTION (Takrana) ---
    if (!isRewinding &&
        player.x < obstacle.x + obstacle.width &&
        player.x + player.width > obstacle.x &&
        player.y < obstacle.y + obstacle.height &&
        player.y + player.height > obstacle.y
    ) {
        gameOver = true;
    }

    // --- DRAW CHARACTERS ---
    // Draw Player
    ctx.fillStyle = player.color;
    ctx.fillRect(player.x, player.y, player.width, player.height);

    // Draw Obstacle
    ctx.fillStyle = obstacle.color;
    ctx.fillRect(obstacle.x, obstacle.y, obstacle.width, obstacle.height);

    // Draw Score & Rewind Bar
    ctx.fillStyle = "#fff";
    ctx.font = "20px Arial";
    ctx.fillText(`Score: ${score}`, 20, 40);
    
    // Rewind Energy Indicator
    ctx.fillStyle = isRewinding ? "#ffcc00" : "#00ffcc";
    ctx.fillText(`Rewind Time Available: ${Math.round((timeHistory.length/60)*10)/10}s`, 500, 40);

    requestAnimationFrame(animate);
}

// Game Restart Listener
window.addEventListener("keydown", (e) => {
    if (e.code === "Space" && gameOver) {
        resetGame();
    }
});

// Game Shuru Karein
animate();
