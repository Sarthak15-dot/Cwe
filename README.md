<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>THE VOID | Audio-Visual Experience</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Montserrat:wght@300;400&display=swap');

        :root {
            --bg-color: #050505;
            --text-color: #e0e0e0;
            --accent: #ff4d4d;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: 'Montserrat', sans-serif;
            overflow-x: hidden;
            height: 300vh;
        }

        /* --- VISUAL LAYERS --- */
        #scene {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            z-index: -1;
        }

        .film-grain {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none;
            z-index: 10;
            opacity: 0.07;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
        }

        .letterbox {
            position: fixed;
            left: 0; width: 100%; height: 10vh;
            background: black;
            z-index: 20;
            transition: height 1s cubic-bezier(0.19, 1, 0.22, 1);
        }
        .letterbox.top { top: 0; }
        .letterbox.bottom { bottom: 0; }

        .vignette {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle, transparent 40%, black 120%);
            z-index: 5;
            pointer-events: none;
        }

        /* --- CONTENT --- */
        .content-layer {
            position: relative;
            z-index: 15;
            width: 100%;
            pointer-events: none; /* Allow clicks to pass through to body initially */
        }

        section {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 1.5s ease, transform 1.5s ease;
            pointer-events: auto;
        }

        section.visible {
            opacity: 1;
            transform: translateY(0);
        }

        h1 {
            font-family: 'Cinzel', serif;
            font-size: clamp(3rem, 8vw, 8rem);
            letter-spacing: 0.2em;
            text-transform: uppercase;
            font-weight: 700;
            margin-bottom: 1rem;
            text-shadow: 0 0 20px rgba(255, 255, 255, 0.2);
        }

        p {
            font-size: 1.2rem;
            max-width: 600px;
            line-height: 1.6;
            color: rgba(255, 255, 255, 0.7);
            letter-spacing: 0.05em;
        }

        .highlight { color: var(--accent); }

        .explore-btn {
            margin-top: 3rem;
            padding: 1rem 3rem;
            background: transparent;
            border: 1px solid rgba(255,255,255,0.3);
            color: white;
            font-family: 'Cinzel', serif;
            letter-spacing: 0.2em;
            cursor: pointer;
            transition: all 0.4s ease;
            text-transform: uppercase;
        }

        .explore-btn:hover {
            background: white;
            color: black;
            box-shadow: 0 0 30px rgba(255,255,255,0.4);
        }

        /* --- AUDIO START OVERLAY --- */
        #audio-overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 100;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            transition: opacity 0.5s ease;
        }
        
        .start-btn {
            padding: 1.5rem 4rem;
            border: 1px solid var(--accent);
            color: var(--accent);
            font-family: 'Cinzel', serif;
            font-size: 1.2rem;
            letter-spacing: 0.3em;
            text-transform: uppercase;
            background: transparent;
            transition: 0.3s;
            animation: pulse 2s infinite;
        }
        .start-btn:hover {
            background: var(--accent);
            color: black;
        }

        @keyframes pulse {
            0%, 100% { opacity: 0.5; }
            50% { opacity: 1; }
        }

    </style>
</head>
<body>

    <div id="audio-overlay" onclick="initAudio()">
        <button class="start-btn">Initialize Systems</button>
    </div>

    <div class="film-grain"></div>
    <div class="vignette"></div>
    <div class="letterbox top"></div>
    <div class="letterbox bottom"></div>

    <canvas id="scene"></canvas>

    <div class="content-layer">
        <section class="visible">
            <h1>The Void</h1>
            <p>Audio-Visual Link <span class="highlight">Established</span>.</p>
        </section>

        <section>
            <h1>Resonance</h1>
            <p>Scroll to accelerate the engine.</p>
        </section>

        <section>
            <h1>Arrival</h1>
            <p>Ready for lightspeed?</p>
            <button class="explore-btn" onclick="warpSpeed()">Engage Warp</button>
        </section>
    </div>

    <script>
        // --- 1. VISUAL ENGINE SETUP ---
        const canvas = document.getElementById('scene');
        const ctx = canvas.getContext('2d');
