# kk
hay lắm 
<!DOCTYPE html>
<html>
<head>
    <title>Trò chơi Một Tay</title>
    <style>
        body { text-align: center; font-family: sans-serif; overflow: hidden; margin: 0; background: #f0f0f0; }
        canvas { border: 2px solid #333; background: #fff; margin-top: 20px; cursor: pointer; }
        .info { margin-top: 10px; }
    </style>
</head>
<body>
    <h2>Chạm hoặc nhấn Space để Nhảy!</h2>
    <canvas id="gameCanvas" width="600" height="200"></canvas>
    <div class="info">Điểm: <span id="score">0</span></div>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        let score = 0;
        let player = { x: 50, y: 150, w: 30, h: 30, dy: 0, jump: -10, grav: 0.6, grounded: false };
        let obstacles = [];
        let frame = 0;

        function update() {
            player.dy += player.grav;
            player.y += player.dy;
            if (player.y > 150) { player.y = 150; player.dy = 0; player.grounded = true; }

            if (frame % 100 === 0) obstacles.push({ x: 600, w: 20, h: 30 + Math.random() * 20 });
            
            obstacles.forEach((obs, i) => {
                obs.x -= 5;
                if (player.x < obs.x + obs.w && player.x + player.w > obs.x && player.y < 150 + obs.h && player.y + player.h > 150) {
                    score = 0; obstacles = []; // Thua thì reset
                }
                if (obs.x + obs.w < 0) { obstacles.splice(i, 1); score++; }
            });
            frame++;
        }

        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = "red"; ctx.fillRect(player.x, player.y, player.w, player.h);
            ctx.fillStyle = "black"; obstacles.forEach(obs => ctx.fillRect(obs.x, 200 - obs.h, obs.w, obs.h));
            document.getElementById('score').innerText = score;
        }

        function loop() { update(); draw(); requestAnimationFrame(loop); }
        function jump() { if (player.grounded) { player.dy = player.jump; player.grounded = false; } }

        window.addEventListener('keydown', (e) => { if(e.code === 'Space') jump(); });
        canvas.addEventListener('mousedown', jump);
        loop();
    </script>
</body>
</html>
