<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Matsadarooms</title>
    <style>
        :root {
            --bg: #0a0a0a;
        }
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            background: #000;
            overflow: hidden;
            touch-action: manipulation;
            -webkit-touch-callout: none;
            -webkit-user-select: none;
            user-select: none;
            font-family: 'Courier New', monospace;
            height: 100vh;
            width: 100vw;
            position: fixed;
        }
        #game-container {
            position: relative;
            width: 100%;
            height: 100%;
        }
        canvas {
            display: block;
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
        /* VHS Overlay */
        #vhs-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 10;
            background: repeating-linear-gradient(0deg,
                    rgba(0, 0, 0, 0.03) 0px,
                    rgba(255, 255, 255, 0.015) 1px,
                    rgba(0, 0, 0, 0.03) 2px,
                    rgba(0, 0, 0, 0) 3px);
            animation: scanlines 0.1s linear infinite;
        }
        #vhs-overlay::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(ellipse at center, rgba(0, 0, 0, 0) 55%, rgba(0, 0, 0, 0.55) 100%);
            animation: vignettePulse 4s ease-in-out infinite;
        }
        #film-grain {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 11;
            opacity: 0.25;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='1'/%3E%3C/svg%3E");
            background-size: 200px 200px;
            animation: grain 0.5s steps(3) infinite;
        }
        @keyframes scanlines {
            0% {
                transform: translateY(0);
            }
            100% {
                transform: translateY(3px);
            }
        }
        @keyframes grain {
            0%,
            100% {
                transform: translate(0, 0);
            }
            33% {
                transform: translate(-2px, 1px);
            }
            66% {
                transform: translate(1px, -2px);
            }
        }
        @keyframes vignettePulse {
            0%,
            100% {
                opacity: 0.7;
            }
            50% {
                opacity: 0.85;
            }
        }
        /* Chromatic aberration edges */
        #chroma-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9;
            box-shadow:
                inset 3px 0 0 rgba(255, 50, 50, 0.06),
                inset -3px 0 0 rgba(50, 150, 255, 0.06);
        }
        /* UI Layer */
        #ui-layer {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 20;
        }
        #title-display {
            position: absolute;
            top: 15px;
            left: 50%;
            transform: translateX(-50%);
            color: #c8c8c0;
            font-size: clamp(14px, 3vw, 22px);
            letter-spacing: 3px;
            text-shadow: 0 0 15px #a08060, 0 0 3px #000;
            font-weight: bold;
            text-align: center;
            pointer-events: none;
        }
        #floor-indicator {
            position: absolute;
            top: 55px;
            left: 50%;
            transform: translateX(-50%);
            color: #b0b0a0;
            font-size: clamp(11px, 2.2vw, 16px);
            letter-spacing: 2px;
            text-shadow: 0 0 8px #ff990055, 0 0 2px #000;
            pointer-events: none;
        }
        #objective-text {
            position: absolute;
            bottom: 130px;
            left: 50%;
            transform: translateX(-50%);
            color: #ddc090;
            font-size: clamp(10px, 2vw, 14px);
            letter-spacing: 1px;
            text-shadow: 0 0 10px #ffaa0066, 0 0 3px #000;
            pointer-events: none;
            text-align: center;
            animation: objectiveGlow 2s ease-in-out infinite;
        }
        @keyframes objectiveGlow {
            0%,
            100% {
                opacity: 0.7;
            }
            50% {
                opacity: 1;
            }
        }
        /* Crosshair */
        #crosshair {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 20px;
            height: 20px;
            pointer-events: none;
            opacity: 0.5;
        }
        #crosshair::before,
        #crosshair::after {
            content: '';
            position: absolute;
            background: #ffffff88;
        }
        #crosshair::before {
            width: 2px;
            height: 100%;
            left: 50%;
            transform: translateX(-50%);
        }
        #crosshair::after {
            height: 2px;
            width: 100%;
            top: 50%;
            transform: translateY(-50%);
        }
        /* Controls */
        #controls-container {
            position: absolute;
            bottom: 15px;
            left: 0;
            width: 100%;
            pointer-events: all;
            z-index: 30;
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            padding: 0 15px;
        }
        #dpad {
            display: grid;
            grid-template-areas:
                '. up .'
                'left center right'
                '. down .';
            grid-template-columns: 55px 55px 55px;
            grid-template-rows: 55px 55px 55px;
            gap: 3px;
        }
        .dpad-btn {
            width: 50px;
            height: 50px;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.08);
            border: 1.5px solid rgba(255, 255, 255, 0.2);
            color: #ccc;
            font-size: 20px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            -webkit-tap-highlight-color: transparent;
            touch-action: manipulation;
            transition: background 0.1s;
        }
        .dpad-btn:active {
            background: rgba(255, 255, 255, 0.25);
            border-color: rgba(255, 255, 255, 0.5);
        }
        #btn-up {
            grid-area: up;
        }
        #btn-down {
            grid-area: down;
        }
        #btn-left {
            grid-area: left;
        }
        #btn-right {
            grid-area: right;
        }
        #btn-center {
            grid-area: center;
            background: transparent;
            border: none;
            pointer-events: none;
        }
        #right-buttons {
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: center;
        }
        #btn-crouch {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: rgba(255, 180, 50, 0.15);
            border: 2px solid rgba(255, 180, 50, 0.4);
            color: #ffb832;
            font-size: 13px;
            font-weight: bold;
            cursor: pointer;
            letter-spacing: 1px;
            -webkit-tap-highlight-color: transparent;
            touch-action: manipulation;
            transition: all 0.1s;
            text-shadow: 0 0 6px #ff9900;
        }
        #btn-crouch:active,
        #btn-crouch.active {
            background: rgba(255, 180, 50, 0.35);
            border-color: rgba(255, 180, 50, 0.8);
            box-shadow: 0 0 20px rgba(255, 150, 0, 0.4);
        }
        #flashlight-indicator {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: rgba(255, 255, 200, 0.2);
            border: 2px solid rgba(255, 255, 200, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 18px;
            box-shadow: 0 0 15px rgba(255, 255, 150, 0.3);
            animation: flPulse 1.5s ease-in-out infinite;
        }
        @keyframes flPulse {
            0%,
            100% {
                box-shadow: 0 0 15px rgba(255, 255, 150, 0.3);
            }
            50% {
                box-shadow: 0 0 30px rgba(255, 255, 150, 0.6);
            }
        }
        #look-area {
            position: absolute;
            top: 0;
            right: 0;
            width: 45%;
            height: 65%;
            pointer-events: all;
            z-index: 25;
            cursor: grab;
        }
        #look-area:active {
            cursor: grabbing;
        }
        /* Game Over / Victory overlay */
        #message-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: all;
            z-index: 40;
            display: none;
            align-items: center;
            justify-content: center;
            flex-direction: column;
        }
        #message-overlay.show {
            display: flex;
        }
        #message-box {
            background: rgba(0, 0, 0, 0.85);
            border: 2px solid;
            padding: 30px 25px;
            text-align: center;
            border-radius: 5px;
            max-width: 90vw;
        }
        #message-title {
            font-size: clamp(20px, 5vw, 36px);
            letter-spacing: 4px;
            margin-bottom: 10px;
        }
        #message-subtitle {
            font-size: clamp(12px, 2.5vw, 16px);
            color: #aaa;
            margin-bottom: 20px;
        }
        #btn-restart {
            padding: 12px 30px;
            font-size: 16px;
            background: rgba(255, 255, 255, 0.1);
            border: 1.5px solid rgba(255, 255, 255, 0.5);
            color: #fff;
            cursor: pointer;
            letter-spacing: 2px;
            border-radius: 3px;
            transition: all 0.2s;
        }
        #btn-restart:hover {
            background: rgba(255, 255, 255, 0.25);
            border-color: #fff;
        }
        /* Glitch effect */
        .glitch-active {
            animation: glitch 0.3s ease-out;
        }
        @keyframes glitch {
            0% {
                transform: translate(4px, -2px);
                filter: hue-rotate(20deg) brightness(1.3);
            }
            25% {
                transform: translate(-6px, 3px);
                filter: hue-rotate(-30deg) brightness(0.7);
            }
            50% {
                transform: translate(2px, -5px);
                filter: hue-rotate(40deg) brightness(1.5);
            }
            75% {
                transform: translate(-3px, 1px);
                filter: hue-rotate(-15deg);
            }
            100% {
                transform: translate(0, 0);
                filter: none;
            }
        }
        @media (max-width: 600px) {
            #dpad {
                grid-template-columns: 42px 42px 42px;
                grid-template-rows: 42px 42px 42px;
                gap: 2px;
            }
            .dpad-btn {
                width: 38px;
                height: 38px;
                font-size: 16px;
                border-radius: 8px;
            }
            #btn-crouch {
                width: 48px;
                height: 48px;
                font-size: 11px;
            }
            #flashlight-indicator {
                width: 32px;
                height: 32px;
                font-size: 14px;
            }
            #look-area {
                width: 50%;
                height: 60%;
            }
        }
    </style>
</head>
<body>
    <div id="game-container">
        <canvas id="game-canvas"></canvas>
        <div id="vhs-overlay"></div>
        <div id="film-grain"></div>
        <div id="chroma-overlay"></div>
        <div id="ui-layer">
            <div id="title-display">MATSADAROOMS</div>
            <div id="floor-indicator">LANTAI 1</div>
            <div id="crosshair"></div>
            <div id="objective-text">▲ Temukan Pintu Bercahaya di Lantai 3 ▲</div>
            <div id="controls-container">
                <div id="dpad">
                    <button class="dpad-btn" id="btn-up">▲</button>
                    <button class="dpad-btn" id="btn-left">◄</button>
                    <div id="btn-center"></div>
                    <button class="dpad-btn" id="btn-right">►</button>
                    <button class="dpad-btn" id="btn-down">▼</button>
                </div>
                <div id="right-buttons">
                    <div id="flashlight-indicator">🔦</div>
                    <button id="btn-crouch">JONGKOK</button>
                </div>
            </div>
            <div id="look-area"></div>
        </div>
        <div id="message-overlay">
            <div id="message-box">
                <div id="message-title"></div>
                <div id="message-subtitle"></div>
                <button id="btn-restart">MAIN LAGI</button>
            </div>
        </div>
    </div>

    <script type="importmap">
        {
            "imports": {
                "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"
            }
        }
    </script>

    <script type="module">
        import * as THREE from 'three';

        // ==================== DOM ELEMENTS ====================
        const canvas = document.getElementById('game-canvas');
        const container = document.getElementById('game-container');
        const floorIndicator = document.getElementById('floor-indicator');
        const messageOverlay = document.getElementById('message-overlay');
        const messageTitle = document.getElementById('message-title');
        const messageSubtitle = document.getElementById('message-subtitle');
        const btnRestart = document.getElementById('btn-restart');
        const btnCrouch = document.getElementById('btn-crouch');
        const lookArea = document.getElementById('look-area');
        const vhsOverlay = document.getElementById('vhs-overlay');
        const gameContainer = document.getElementById('game-container');

        // ==================== THREE.JS SETUP ====================
        const renderer = new THREE.WebGLRenderer({ canvas, antialias: false, alpha: false });
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        renderer.toneMappingExposure = 0.7;
        renderer.outputColorSpace = THREE.SRGBColorSpace;

        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x0a0a08);
        scene.fog = new THREE.FogExp2(0x0a0a08, 0.0008);

        const camera = new THREE.PerspectiveCamera(72, window.innerWidth / window.innerHeight, 0.3, 60);
        camera.position.set(2, 1.6, 2);
        camera.rotation.order = 'YXZ';

        // ==================== AUDIO SYSTEM ====================
        let audioCtx = null;
        let ambientOsc = null;
        let ambientGain = null;
        let heartbeatOsc = null;
        let heartbeatGain = null;

        function initAudio() {
            if (!audioCtx) {
                try {
                    audioCtx = new(window.AudioContext || window.webkitAudioContext)();
                    // Ambient drone
                    ambientGain = audioCtx.createGain();
                    ambientGain.gain.value = 0.06;
                    ambientGain.connect(audioCtx.destination);
                    ambientOsc = audioCtx.createOscillator();
                    ambientOsc.type = 'sine';
                    ambientOsc.frequency.value = 55;
                    ambientOsc.connect(ambientGain);
                    ambientOsc.start();
                    // Heartbeat
                    heartbeatGain = audioCtx.createGain();
                    heartbeatGain.gain.value = 0;
                    heartbeatGain.connect(audioCtx.destination);
                    heartbeatOsc = audioCtx.createOscillator();
                    heartbeatOsc.type = 'sine';
                    heartbeatOsc.frequency.value = 40;
                    heartbeatOsc.connect(heartbeatGain);
                    heartbeatOsc.start();
                } catch (e) {
                    console.log('Audio init failed:', e);
                }
            }
        }

        function setHeartbeat(intensity) {
            if (heartbeatGain) {
                heartbeatGain.gain.value = Math.min(intensity, 0.25);
                if (heartbeatOsc && intensity > 0.01) {
                    heartbeatOsc.frequency.value = 35 + intensity * 60;
                }
            }
        }

        // ==================== LIGHTING ====================
        const ambientLight = new THREE.AmbientLight(0x1a1a15, 0.4);
        scene.add(ambientLight);

        const dimFillLight = new THREE.AmbientLight(0x2a2a20, 0.25);
        scene.add(dimFillLight);

        // Overhead fluorescent lights (will be placed per floor)
        const fluorescentLights = [];
        const flickerGroups = [];

        function createFluorescentLight(x, y, z) {
            const group = new THREE.Group();
            const fixture = new THREE.Mesh(
                new THREE.BoxGeometry(1.2, 0.1, 0.2),
                new THREE.MeshStandardMaterial({ color: 0xcccccc, roughness: 0.5, metalness: 0.6 })
            );
            group.add(fixture);
            const bulb = new THREE.Mesh(
                new THREE.BoxGeometry(1.0, 0.05, 0.12),
                new THREE.MeshStandardMaterial({ color: 0xffffff, emissive: 0xffffcc, emissiveIntensity: 1.5,
                    roughness: 0.1 })
            );
            bulb.position.y = -0.06;
            group.add(bulb);
            const pointLight = new THREE.PointLight(0xfff8e8, 8, 10, 1.5);
            pointLight.position.y = -0.15;
            pointLight.castShadow = true;
            pointLight.shadow.mapSize.width = 256;
            pointLight.shadow.mapSize.height = 256;
            pointLight.shadow.camera.near = 0.1;
            pointLight.shadow.camera.far = 20;
            group.add(pointLight);
            group.position.set(x, y, z);
            group.userData = { pointLight, baseIntensity: 8, flickerOffset: Math.random() * Math.PI * 2 };
            scene.add(group);
            fluorescentLights.push(group);
            flickerGroups.push(group);
            return group;
        }

        // ==================== MATERIALS ====================
        const wallMatLower = new THREE.MeshStandardMaterial({ color: 0x3d5a4b, roughness: 0.7, metalness: 0.05 }); // Green
        const wallMatUpper = new THREE.MeshStandardMaterial({ color: 0xe8e0d5, roughness: 0
