<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ألبوم الفرحة العائلي</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;600;900&family=Lily+Script+One&display=swap" rel="stylesheet">

    <style>
        /* =========================================
           1. CSS RESET & LUXURY VARIABLES
           =========================================
        */
        :root {
            --soft-cream: #FFFDF5;
            --joy-pink: #FF6B9D;
            --sunny-gold: #FFD93D;
            --sky-blue: #6BCBFF;
            --leaf-green: #6BCB77;
            --text-main: #2D3436;
            --glass: rgba(255, 255, 255, 0.9);
            --shadow: 0 20px 40px rgba(0,0,0,0.06);
            --transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        * {
            margin: 0; padding: 0; box-sizing: border-box;
            outline: none; -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background-color: var(--soft-cream);
            color: var(--text-main);
            overflow-x: hidden;
        }

        /* =========================================
           2. ANIMATED BACKGROUND ELEMENTS
           =========================================
        */
        .bg-blobs {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            z-index: -1; overflow: hidden;
        }

        .blob {
            position: absolute; border-radius: 50%; filter: blur(60px); opacity: 0.4;
            animation: move 20s infinite alternate;
        }

        @keyframes move {
            from { transform: translate(0, 0) scale(1); }
            to { transform: translate(100px, 100px) scale(1.2); }
        }

        /* =========================================
           3. MODERN NAVIGATION
           =========================================
        */
        nav {
            position: fixed; top: 0; width: 100%; padding: 25px 50px;
            display: flex; justify-content: space-between; align-items: center;
            background: var(--glass); backdrop-filter: blur(10px);
            z-index: 1000; box-shadow: 0 2px 20px rgba(0,0,0,0.02);
        }

        .logo { font-weight: 900; font-size: 1.5rem; color: var(--joy-pink); }

        /* =========================================
           4. HERO SECTION
           =========================================
        */
        .hero {
            height: 100vh; display: flex; flex-direction: column;
            justify-content: center; align-items: center; text-align: center;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 8vw, 5rem);
            margin-bottom: 20px; color: var(--text-main);
            line-height: 1.2;
        }

        .hero span { color: var(--joy-pink); }

        /* =========================================
           5. VIDEO GRID (THE 3 VIDEOS) - NEW DESIGN
           =========================================
        */
        .video-gallery {
            padding: 100px 5%;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 40px;
        }

        .card {
            background: #fff;
            border-radius: 30px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            position: relative;
            opacity: 0; transform: translateY(50px);
        }

        .card.active { opacity: 1; transform: translateY(0); }

        .card:hover { transform: scale(1.03) translateY(-10px); box-shadow: 0 30px 60px rgba(0,0,0,0.1); }

        .video-wrapper {
            width: 100%; height: 220px; background: #000;
            position: relative; overflow: hidden;
        }

        video { width: 100%; height: 100%; object-fit: cover; cursor: pointer; }

        .card-body { padding: 30px; text-align: right; }
        .card-body h3 { font-size: 1.6rem; color: var(--text-main); margin-bottom: 10px; }
        .card-body p { color: #777; font-size: 1rem; }

        /* Confetti Effect */
        #confetti-canvas {
            position: fixed; top: 0; left: 0; pointer-events: none; z-index: 9999;
        }

        /* =========================================
           6. CUSTOM AUDIO PLAYER UI
           =========================================
        */
        .music-widget {
            position: fixed; bottom: 40px; left: 40px;
            background: #fff; padding: 15px 25px;
            border-radius: 100px; display: flex; align-items: center; gap: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1); z-index: 1000; cursor: pointer;
        }

        .play-pulse {
            width: 12px; height: 12px; background: var(--joy-pink);
            border-radius: 50%; animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(255, 107, 157, 0.7); }
            70% { transform: scale(1.2); box-shadow: 0 0 0 10px rgba(255, 107, 157, 0); }
            100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(255, 107, 157, 0); }
        }

    </style>
</head>
<body>

    <canvas id="confetti-canvas"></canvas>

    <div class="bg-blobs">
        <div class="blob" style="width: 400px; height: 400px; background: var(--sunny-gold); top: -100px; right: -100px;"></div>
        <div class="blob" style="width: 500px; height: 500px; background: var(--soft-pink); bottom: -150px; left: -150px; animation-delay: -5s;"></div>
    </div>

    <nav>
        <div class="logo">ذكريات العيلة ❤️</div>
        <div style="font-weight: 300;">فبراير 2026</div>
    </nav>

    <section class="hero">
        <h1>كل فيديو هو <span>ضحكة</span><br>بقينا فيها مع بعض</h1>
        <p style="margin-top: 20px; opacity: 0.6;">(اضغط على أي فيديو عشان الفرحة تكمل!)</p>
    </section>

    <div class="video-gallery" id="gallery">
        
        <div class="card reveal">
            <div class="video-wrapper">
                <video id="vid1" controls preload="metadata">
                    <source src="G:\hd 1\music\family1.mp4" type="video/mp4">
                    عذراً، المتصفح لا يدعم هذا الفيديو.
                </video>
            </div>
            <div class="card-body">
                 <h3>لحظات عائلية مميزة</h3>
                <p>ذكرياتنا الجميلة مع بعض هي أغلى حاجة.</p>
            </div>
        </div>

        <div class="card reveal">
            <div class="video-wrapper">
                <video id="vid2" controls preload="metadata">
                    <source src="G:\hd 1\music\family2.mp4" type="video/mp4">
                </video>
            </div>
            <div class="card-body">
                  <h3>لحظات عائلية مميزة</h3>
                <p>ذكرياتنا الجميلة مع بعض هي أغلى حاجة.</p>
            </div>
        </div>

        <div class="card reveal">
            <div class="video-wrapper">
                <video id="vid3" controls preload="metadata">
                    <source src="G:\hd 1\music\family3.mp4" type="video/mp4">
                </video>
            </div>
            <div class="card-body">
                <h3>لحظات عائلية مميزة</h3>
                <p>ذكرياتنا الجميلة مع بعض هي أغلى حاجة.</p>
            </div>
        </div>

    </div>

        <h2>عايز اقول لكم اني عندما غبت ليس انني لا اريد مقابلتكم بل بسبب عدم توافر الوقت بسبب الدروس وانا فضيت يوم الجمعه مخصوص علشان اشوف عائلتي الموقع ده انا عامله مخصوص لكم </h2>

    <script>
        // 1. Confetti Engine Logic
        const canvas = document.getElementById('confetti-canvas');
        const ctx = canvas.getContext('2d');
        let confetti = [];
        const confettiCount = 150;
        const gravity = 0.5;
        const terminalVelocity = 5;
        const drag = 0.075;
        const colors = [
            { front: '#FF6B9D', back: '#ff4d88' },
            { front: '#FFD93D', back: '#ffcc00' },
            { front: '#6BCBFF', back: '#4db8ff' },
            { front: '#6BCB77', back: '#4db35a' }
        ];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }

        function randomRange(min, max) {
            return Math.random() * (max - min) + min;
        }

        function initConfetti() {
            for (let i = 0; i < confettiCount; i++) {
                confetti.push({
                    color: colors[Math.floor(randomRange(0, colors.length))],
                    dimensions: { x: randomRange(10, 20), y: randomRange(10, 30) },
                    position: { x: randomRange(0, canvas.width), y: canvas.height - 1 },
                    rotation: randomRange(0, 2 * Math.PI),
                    scale: { x: 1, y: 1 },
                    velocity: { x: randomRange(-25, 25), y: randomRange(0, -50) }
                });
            }
        }

        function renderConfetti() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            confetti.forEach((particle, index) => {
                let width = particle.dimensions.x * particle.scale.x;
                let height = particle.dimensions.y * particle.scale.y;
                ctx.translate(particle.position.x, particle.position.y);
                ctx.rotate(particle.rotation);
                particle.velocity.x -= particle.velocity.x * drag;
                particle.velocity.y = Math.min(particle.velocity.y + gravity, terminalVelocity);
                particle.velocity.x += Math.random() > 0.5 ? Math.random() : -Math.random();
                particle.position.x += particle.velocity.x;
                particle.position.y += particle.velocity.y;
                if (particle.position.y >= canvas.height) confetti.splice(index, 1);
                if (particle.position.x > canvas.width) particle.position.x = 0;
                if (particle.position.x < 0) particle.position.x = canvas.width;
                particle.scale.y = Math.cos(particle.position.y * 0.1);
                ctx.fillStyle = particle.scale.y > 0 ? particle.color.front : particle.color.back;
                ctx.fillRect(-width / 2, -height / 2, width, height);
                ctx.setTransform(1, 0, 0, 1, 0, 0);
            });
            if (confetti.length > 0) requestAnimationFrame(renderConfetti);
        }

        function celebrate() {
            resizeCanvas();
            initConfetti();
            renderConfetti();
        }

        // 2. Scroll Reveal Logic
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, { threshold: 0.1 });

        document.querySelectorAll('.card').forEach(card => observer.observe(card));

        // 3. Audio Controller
        let playing = false;
        function toggleAudio() {
            const song = document.getElementById('bgSong');
            const txt = document.getElementById('musicText');
            if(!playing) {
                song.play().catch(e => console.log("Audio play blocked"));
                txt.innerText = "كتم الموسيقى";
                playing = true;
            } else {
                song.pause();
                txt.innerText = "شغل موسيقى الفرحة";
                playing = false;
            }
        }

        // 4. Video Interaction & Effects
        document.querySelectorAll('video').forEach(v => {
            v.onplay = () => {
                celebrate();
                v.parentElement.style.transform = "scale(1.05)";
                v.parentElement.style.zIndex = "10";
            };
            v.onpause = () => {
                v.parentElement.style.transform = "scale(1)";
                v.parentElement.style.zIndex = "1";
            };
        });

        window.addEventListener('resize', resizeCanvas);
        console.log("%cمرحباً بك في ألبوم العيلة المطور!", "color: #FF6B9D; font-size: 25px; font-weight: bold;");
    </script>
</body>
</html>
