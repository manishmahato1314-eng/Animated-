<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Birthday Celebration! 🎂✨</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            /* Rich gradient background */
            background: linear-gradient(135deg, #1A1A2E 0%, #16213E 50%, #0F3460 100%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            color: #fff;
        }

        /* Initial unwrap box */
        .gift-container {
            position: absolute;
            width: 100%;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            z-index: 100;
            background: rgba(0, 0, 0, 0.7);
            transition: opacity 0.8s ease-out;
        }

        .gift-box {
            width: 150px;
            height: 150px;
            background: #E94560;
            border-radius: 10px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.4);
            position: relative;
            animation: giftVibrate 1s infinite alternate;
        }

        .gift-box::before, .gift-box::after {
            content: '';
            position: absolute;
            background: #FFD369;
        }

        /* Ribbon horizontal */
        .gift-box::before {
            width: 100%;
            height: 20px;
            top: 50%;
            transform: translateY(-50%);
        }

        /* Ribbon vertical */
        .gift-box::after {
            height: 100%;
            width: 20px;
            left: 50%;
            transform: translateX(-50%);
        }

        @keyframes giftVibrate {
            0% { transform: rotate(-3deg); }
            100% { transform: rotate(3deg); }
        }

        /* Main celebration card (initially hidden) */
        .card-container {
            background: rgba(255, 255, 255, 0.05);
            padding: 2.5rem;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            text-align: center;
            max-width: 480px;
            width: 90%;
            z-index: 10;
            backdrop-filter: blur(5px);
            opacity: 0;
            transform: translateY(50px);
            transition: all 1s ease-out 0.5s; /* delayed until gift box fades */
        }

        .show-card .card-container {
            opacity: 1;
            transform: translateY(0);
        }

        /* Stylized Title Animation */
        h1 {
            color: #fff;
            font-size: 2.3rem;
            margin-bottom: 1rem;
            font-family: 'Arial Black', Gadget, sans-serif;
            position: relative;
            animation: rainbowGlow 4s linear infinite;
        }

        @keyframes rainbowGlow {
            0%, 100% { text-shadow: 0 0 10px #FFD369, 0 0 20px #FFD369; }
            33% { text-shadow: 0 0 10px #E94560, 0 0 20px #E94560; }
            66% { text-shadow: 0 0 10px #0F3460, 0 0 20px #0F3460; }
        }

        p {
            color: #a3a3a3;
            font-size: 1.05rem;
            line-height: 1.6;
            margin-bottom: 1.5rem;
        }

        /* Complex Layered Cake Graphic (Static Components) */
        .graphic-container {
            position: relative;
            width: 150px;
            height: 200px;
            margin: 0 auto 1.5rem auto;
            transform-style: preserve-3d;
        }

        .cake-layer {
            position: absolute;
            background: #E94560;
            border-radius: 10px;
            box-shadow: inset 0 -10px 0 rgba(0,0,0,0.1);
        }

        .cake-layer-1 { width: 140px; height: 60px; bottom: 0; left: 5px; }
        .cake-layer-2 { width: 110px; height: 50px; bottom: 60px; left: 20px; }
        .cake-layer-3 { width: 80px; height: 40px; bottom: 110px; left: 35px; background: #FFD369; box-shadow: inset 0 -10px 0 rgba(0,0,0,0.2); }

        .candle {
            position: absolute;
            bottom: 150px;
            left: 67px;
            width: 14px;
            height: 35px;
            background: repeating-linear-gradient(45deg, #fff, #fff 5px, #FFD369 5px, #FFD369 10px);
            border-radius: 3px 3px 0 0;
            box-shadow: 0 0 5px rgba(255, 211, 105, 0.5);
        }

        .flame {
            position: absolute;
            bottom: 185px;
            left: 69px;
            width: 10px;
            height: 18px;
            background: #FFD369;
            border-radius: 50% 50% 20% 20%;
            box-shadow: 0 0 15px #FFD369;
            animation: flicker 0.6s infinite alternate;
        }

        @keyframes flicker {
            0% { transform: scale(1) translateY(0); opacity: 0.9; }
            100% { transform: scale(1.1) rotate(3deg) translateY(-2px); opacity: 1; }
        }

        /* Floating Balloon Graphics */
        .balloon {
            position: absolute;
            width: 40px;
            height: 50px;
            border-radius: 50%;
            animation: floatBalloon 4s ease-in-out infinite;
            box-shadow: inset 0 -5px 0 rgba(0,0,0,0.1);
        }

        .balloon-1 { background: #FFD369; top: 30px; left: -30px; animation-delay: 0.5s; }
        .balloon-2 { background: #E94560; top: 10px; right: -30px; animation-delay: 1s; }
        .balloon-3 { background: #0F3460; top: 50px; left: 10px; animation-delay: 1.5s; }

        @keyframes floatBalloon {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(5deg); }
        }

        /* Surprise Message Styling */
        .hidden-message {
            display: block; /* always display, let card transition handle reveal */
            margin-top: 1rem;
            color: #FFD369;
            font-weight: bold;
            font-size: 1.4rem;
            text-shadow: 0 0 10px #FFD369;
        }

        /* Background Particle Canvas */
        #particles-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

    </style>
</head>
<body>

    <div class="gift-container" id="giftUnwrap" onclick="openGift()">
        <div class="gift-box"></div>
    </div>

    <canvas id="particles-canvas"></canvas>

    <div class="card-container">
        <div class="graphic-container">
            <div class="balloon balloon-1"></div>
            <div class="balloon balloon-2"></div>
            <div class="balloon balloon-3"></div>
            
            <div class="cake-layer cake-layer-1"></div>
            <div class="cake-layer cake-layer-2"></div>
            <div class="cake-layer cake-layer-3"></div>
            
            <div class="candle"></div>
            <div class="flame" id="flame"></div>
        </div>
        
        <h1 id="greeting">Happy Birthday! 🎉✨</h1>
        <p id="message">The wait is over! Wishing you a glorious, unforgettable day filled with love, laughter, and endless joy. You deserve it!</p>
        
        <div class="hidden-message" id="surprise-text">🥳 Celebrate June 13, 2026! 🥳</div>
    </div>

    <script>
        function openGift() {
            // Hide the gift overlay
            const giftUnwrap = document.getElementById('giftUnwrap');
            giftUnwrap.style.opacity = '0';
            setTimeout(() => {
                giftUnwrap.style.display = 'none';
            }, 800); // match transition time

            // Trigger the main card reveal
            document.body.classList.add('show-card');
            
            // Start the particles
            initParticles();
            animateParticles();
        }

        // --- Background Particle Engine ---
        const canvas = document.getElementById('particles-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 3 + 1;
                this.color = `rgba(255, 211, 105, ${Math.random() * 0.5 + 0.1})`; // Soft glow
                this.speedX = Math.random() * 1.5 - 0.75;
                this.speedY = Math.random() * -1.5 - 0.5; // slow float upwards
            }

            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                if (this.y < -10) {
                    this.y = canvas.height + 10;
                    this.x = Math.random() * canvas.width;
                }
            }

            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fillStyle = this.color;
                ctx.fill();
            }
        }

        function initParticles() {
            for (let i = 0; i < 60; i++) {
                particles.push(new Particle());
            }
        }

        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => {
                p.update();
                p.draw();
            });
            requestAnimationFrame(animateParticles);
        }
    </script>
</body>
</html>
