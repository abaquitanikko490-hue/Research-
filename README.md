<!DOCTYPE html>
<html lang="tl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tulip ng mga Tulips</title>
    <style>
        :root {
            --bg-inner: #1e293b;
            --bg-outer: #090e1a;
            --text: #f1f5f9;
            --glass: rgba(15, 23, 42, 0.72);
            --border: rgba(255, 255, 255, 0.14);
            --accent: #f43f5e;
        }

        body.day {
            --bg-inner: #fff7ed;
            --bg-outer: #e0f2fe;
            --text: #1e293b;
            --glass: rgba(255, 255, 255, 0.78);
            --border: rgba(15, 23, 42, 0.12);
        }

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            height: 100vh;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            background: radial-gradient(circle at center, var(--bg-inner) 0%, var(--bg-outer) 100%);
            color: var(--text);
            font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            transition: background 0.5s ease, color 0.3s ease;
            user-select: none;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
            cursor: pointer;
        }

        .top-bar {
            position: fixed;
            top: 16px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 8px;
            padding: 8px 10px;
            background: var(--glass);
            border: 1px solid var(--border);
            backdrop-filter: blur(12px);
            border-radius: 999px;
            z-index: 20;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }

        button {
            appearance: none;
            border: 1px solid var(--border);
            background: transparent;
            color: var(--text);
            padding: 7px 14px;
            border-radius: 999px;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.15s ease, background 0.2s ease;
            white-space: nowrap;
        }

        button:hover {
            background: rgba(255, 255, 255, 0.12);
        }

        body.day button:hover {
            background: rgba(15, 23, 42, 0.08);
        }

        button:active {
            transform: scale(0.95);
        }

        button.primary {
            background: var(--accent);
            border-color: var(--accent);
            color: #fff;
        }

        button.primary:hover {
            background: #e11d48;
        }

        .hint {
            position: fixed;
            bottom: 18px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 13px;
            opacity: 0.75;
            pointer-events: none;
            text-align: center;
            z-index: 10;
        }

        /* Floating YouTube Music Player */
        .music-widget {
            position: fixed;
            right: 18px;
            bottom: 18px;
            width: 300px;
            background: var(--glass);
            border: 1px solid var(--border);
            backdrop-filter: blur(14px);
            border-radius: 16px;
            padding: 12px;
            z-index: 30;
            box-shadow: 0 14px 35px rgba(0, 0, 0, 0.28);
            transition: transform 0.25s ease, opacity 0.25s ease;
        }

        .music-widget.collapsed .music-body {
            display: none;
        }

        .music-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
        }

        .music-title {
            font-size: 13px;
            font-weight: 700;
            line-height: 1.25;
        }

        .music-sub {
            font-size: 11px;
            opacity: 0.7;
            font-weight: 400;
        }

        .music-body {
            margin-top: 10px;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .input-row {
            display: flex;
            gap: 6px;
        }

        .input-row input {
            flex: 1;
            min-width: 0;
            border: 1px solid var(--border);
            background: rgba(0, 0, 0, 0.16);
            color: var(--text);
            border-radius: 8px;
            padding: 6px 9px;
            font-size: 12px;
            outline: none;
        }

        body.day .input-row input {
            background: rgba(255, 255, 255, 0.7);
        }

        .yt-frame {
            width: 100%;
            height: 155px;
            border: none;
            border-radius: 10px;
            background: #000;
            display: none;
        }

        .yt-frame.active {
            display: block;
        }

        .music-note {
            font-size: 11px;
            opacity: 0.75;
            line-height: 1.35;
        }
    </style>
</head>
<body>

    <div class="top-bar">
        <button id="replayBtn" class="primary">↻ Ulitin</button>
        <button id="soundBtn">🔊 Tunog: On</button>
        <button id="themeBtn">☀️ Day Mode</button>
    </div>

    <canvas id="canvas"></canvas>
    <div class="hint">I-click ang screen para panoorin ulit at simulan ang kanta.</div>

    <!-- YouTube Music Player -->
    <div id="musicWidget" class="music-widget">
        <div class="music-header">
            <div class="music-title">
                🎵 Mahal na Mahal
                <div class="music-sub">Sam Concepcion (YouTube)</div>
            </div>
            <button id="toggleMusicBtn" type="button">Itago</button>
        </div>

        <div class="music-body">
            <div class="input-row">
                <input id="ytInput" type="text" placeholder="I-paste ang YouTube link o Video ID">
                <button id="loadYtBtn" class="primary" type="button">Play</button>
            </div>
            <iframe
                id="ytFrame"
                class="yt-frame"
                allow="autoplay; encrypted-media; picture-in-picture"
                allowfullscreen>
            </iframe>
            <div id="musicStatus" class="music-note">
                Ilagay ang YouTube link o 11-character Video ID sa itaas, o i-set ang <code>DEFAULT_YOUTUBE_ID</code> sa code.
            </div>
        </div>
    </div>

    <script>
        // ============================================================
        // ILAGAY DITO ANG 11-CHARACTER YOUTUBE VIDEO ID
        // Halimbawa: kung ang link ay https://www.youtube.com/watch?v=ABC123def45
        // ang ilalagay mo ay: const DEFAULT_YOUTUBE_ID = "ABC123def45";
        // ============================================================
        const DEFAULT_YOUTUBE_ID = "";
        const STORAGE_KEY = "tulip_mahal_na_mahal_yt_id";

        const canvas = document.getElementById("canvas");
        const ctx = canvas.getContext("2d");

        const replayBtn = document.getElementById("replayBtn");
        const soundBtn = document.getElementById("soundBtn");
        const themeBtn = document.getElementById("themeBtn");

        const musicWidget = document.getElementById("musicWidget");
        const toggleMusicBtn = document.getElementById("toggleMusicBtn");
        const ytInput = document.getElementById("ytInput");
        const loadYtBtn = document.getElementById("loadYtBtn");
        const ytFrame = document.getElementById("ytFrame");
        const musicStatus = document.getElementById("musicStatus");

        let width = window.innerWidth;
        let height = window.innerHeight;
        let soundEnabled = true;
        let isDay = false;
        let audioCtx = null;
        let unlocked = false;

        let miniTulips = [];
        let sparkles = [];
        let bokeh = [];
        let startTime = performance.now();
        let activeVideoId = "";

        // ---- Web Audio Pop Sound ----
        function ensureAudio() {
            if (!audioCtx) {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                if (AudioCtx) audioCtx = new AudioCtx();
            }
            if (audioCtx && audioCtx.state === "suspended") {
                audioCtx.resume().catch(() => {});
            }
        }

        function playPop(pitch = 1) {
            if (!soundEnabled || !audioCtx || audioCtx.state !== "running") return;
            const now = audioCtx.currentTime;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = "triangle";
            osc.frequency.setValueAtTime(320 * pitch, now);
            osc.frequency.exponentialRampToValueAtTime(680 * pitch, now + 0.045);

            gain.gain.setValueAtTime(0.035, now);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.08);

            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.085);
        }

        // ---- YouTube Helper ----
        function extractYouTubeId(input) {
            const trimmed = (input || "").trim();
            if (!trimmed) return "";
            if (/^[a-zA-Z0-9_-]{11}$/.test(trimmed)) return trimmed;
            try {
                const url = new URL(trimmed);
                if (url.hostname.includes("youtu.be")) {
                    const id = url.pathname.replace("/", "").slice(0, 11);
                    return /^[a-zA-Z0-9_-]{11}$/.test(id) ? id : "";
                }
                const v = url.searchParams.get("v");
                if (v && /^[a-zA-Z0-9_-]{11}$/.test(v)) return v;
                const parts = url.pathname.split("/").filter(Boolean);
                const last = parts[parts.length - 1];
                if (last && /^[a-zA-Z0-9_-]{11}$/.test(last)) return last;
            } catch (e) {
                return "";
            }
            return "";
        }

        function loadYouTube(videoId, autoplay = true) {
            if (!videoId) return;
            activeVideoId = videoId;
            ytInput.value = videoId;
            localStorage.setItem(STORAGE_KEY, videoId);
            const ap = autoplay ? 1 : 0;
            ytFrame.src = `https://www.youtube.com/embed/${videoId}?autoplay=${ap}&loop=1&playlist=${videoId}&enablejsapi=1&rel=0`;
            ytFrame.classList.add("active");
            musicStatus.textContent = "Nagpe-play / naka-ready na ang kanta (naka-save sa browser).";
        }

        function initMusic() {
            const saved = localStorage.getItem(STORAGE_KEY) || "";
            const initialId = extractYouTubeId(DEFAULT_YOUTUBE_ID) || extractYouTubeId(saved);
            if (initialId) {
                loadYouTube(initialId, true);
            }
        }

        function unlockAudioOnFirstTap() {
            if (unlocked) return;
            unlocked = true;
            ensureAudio();
            if (activeVideoId) {
                ytFrame.contentWindow?.postMessage(
                    JSON.stringify({ event: "command", func: "playVideo", args: [] }),
                    "*"
                );
            }
        }

        // ---- Bokeh Background ----
        function createBokeh() {
            bokeh = [];
            for (let i = 0; i < 24; i++) {
                bokeh.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    r: 10 + Math.random() * 28,
                    vx: (Math.random() - 0.5) * 0.25,
                    vy: -0.15 - Math.random() * 0.25,
                    alpha: 0.04 + Math.random() * 0.09
                });
            }
        }

        // ---- Giant Tulip Silhouette using Mini Tulips ----
        function buildMosaic() {
            miniTulips = [];
            sparkles = [];
            const off = document.createElement("canvas");
            const size = 56;
            off.width = size;
            off.height = size;
            const octx = off.getContext("2d");

            // Draw Giant Stem
            octx.strokeStyle = "#16a34a";
            octx.lineWidth = 4.2;
            octx.lineCap = "round";
            octx.beginPath();
            octx.moveTo(size * 0.5, size * 0.94);
            octx.quadraticCurveTo(size * 0.48, size * 0.68, size * 0.5, size * 0.44);
            octx.stroke();

            // Left Leaf
            octx.fillStyle = "#22c55e";
            octx.beginPath();
            octx.moveTo(size * 0.48, size * 0.88);
            octx.bezierCurveTo(size * 0.22, size * 0.84, size * 0.16, size * 0.60, size * 0.28, size * 0.48);
            octx.bezierCurveTo(size * 0.34, size * 0.62, size * 0.40, size * 0.74, size * 0.49, size * 0.86);
            octx.fill();

            // Right Leaf
            octx.fillStyle = "#15803d";
            octx.beginPath();
            octx.moveTo(size * 0.52, size * 0.86);
            octx.bezierCurveTo(size * 0.78, size * 0.82, size * 0.84, size * 0.58, size * 0.72, size * 0.46);
            octx.bezierCurveTo(size * 0.66, size * 0.60, size * 0.60, size * 0.72, size * 0.51, size * 0.84);
            octx.fill();

            // Center Petal (back)
            const centerGrad = octx.createLinearGradient(0, size * 0.08, 0, size * 0.48);
            centerGrad.addColorStop(0, "#fda4af");
            centerGrad.addColorStop(0.5, "#f43f5e");
            centerGrad.addColorStop(1, "#be123c");
            octx.fillStyle = centerGrad;
            octx.beginPath();
            octx.moveTo(size * 0.5, size * 0.48);
            octx.bezierCurveTo(size * 0.28, size * 0.42, size * 0.30, size * 0.16, size * 0.5, size * 0.07);
            octx.bezierCurveTo(size * 0.70, size * 0.16, size * 0.72, size * 0.42, size * 0.5, size * 0.48);
            octx.fill();

            // Left Petal
            octx.fillStyle = "#e11d48";
            octx.beginPath();
            octx.moveTo(size * 0.5, size * 0.49);
            octx.bezierCurveTo(size * 0.24, size * 0.46, size * 0.21, size * 0.24, size * 0.36, size * 0.14);
            octx.bezierCurveTo(size * 0.44, size * 0.24, size * 0.47, size * 0.36, size * 0.5, size * 0.49);
            octx.fill();

            // Right Petal
            octx.fillStyle = "#fb7185";
            octx.beginPath();
            octx.moveTo(size * 0.5, size * 0.49);
            octx.bezierCurveTo(size * 0.76, size * 0.46, size * 0.79, size * 0.24, size * 0.64, size * 0.14);
            octx.bezierCurveTo(size * 0.56, size * 0.24, size * 0.53, size * 0.36, size * 0.5, size * 0.49);
            octx.fill();

            const imgData = octx.getImageData(0, 0, size, size).data;
            const scale = Math.min(width, height) * 0.74;
            const step = 2; // spacing
            const offsetX = width / 2 - scale / 2;
            const offsetY = height / 2 - scale / 2 + 8;

            const cells = [];
            for (let y = 0; y < size; y += step) {
                for (let x = 0; x < size; x += step) {
                    const idx = (y * size + x) * 4;
                    const a = imgData[idx + 3];
                    if (a > 120) {
                        const r = imgData[idx];
                        const g = imgData[idx + 1];
                        const b = imgData[idx + 2];
                        const tx = offsetX + (x / size) * scale + (step / size) * scale * 0.5;
                        const ty = offsetY + (y / size) * scale + (step / size) * scale * 0.5;
                        cells.push({
                            tx,
                            ty,
                            yNorm: y / size,
                            r,
                            g,
                            b,
                            color: `rgb(${r},${g},${b})`,
                            dark: `rgb(${Math.max(0, r - 45)},${Math.max(0, g - 45)},${Math.max(0, b - 45)})`,
                            light: `rgb(${Math.min(255, r + 45)},${Math.min(255, g + 45)},${Math.min(255, b + 45)})`,
                            isPetal: r > g + 25
                        });
                    }
                }
            }

            // Sort from bottom to top so it builds upward
            cells.sort((a, b) => b.yNorm - a.yNorm || (Math.random() - 0.5));

            const miniSize = Math.max(8, (step / size) * scale * 0.92);
            cells.forEach((c, i) => {
                const angle = Math.random() * Math.PI * 2;
                const dist = Math.max(width, height) * 0.45 + Math.random() * 140;
                miniTulips.push({
                    ...c,
                    sx: c.tx + Math.cos(angle) * dist,
                    sy: c.ty + Math.sin(angle) * dist,
                    delay: i * 14,
                    duration: 560,
                    size: miniSize,
                    snapped: false,
                    phase: Math.random() * Math.PI * 2
                });
            });

            startTime = performance.now();
        }

        function drawMiniTulip(x, y, s, tulip, scaleAnim, sway) {
            ctx.save();
            ctx.translate(x, y);
            ctx.rotate(sway);
            ctx.scale(scaleAnim, scaleAnim);

            // Mini stem
            ctx.strokeStyle = tulip.isPetal ? "#15803d" : tulip.dark;
            ctx.lineWidth = Math.max(1.2, s * 0.14);
            ctx.lineCap = "round";
            ctx.beginPath();
            ctx.moveTo(0, s * 0.1);
            ctx.lineTo(0, s * 0.52);
            ctx.stroke();

            // Mini leaves
            ctx.fillStyle = tulip.isPetal ? "#22c55e" : tulip.light;
            ctx.beginPath();
            ctx.ellipse(-s * 0.16, s * 0.36, s * 0.14, s * 0.06, -0.6, 0, Math.PI * 2);
            ctx.ellipse(s * 0.16, s * 0.36, s * 0.14, s * 0.06, 0.6, 0, Math.PI * 2);
            ctx.fill();

            // Mini tulip head (3 petals)
            const hw = s * 0.30;
            const hh = s * 0.48;

            ctx.fillStyle = tulip.color;
            ctx.beginPath();
            ctx.moveTo(0, s * 0.16);
            ctx.bezierCurveTo(-hw * 1.1, s * 0.08, -hw * 0.9, -hh * 0.7, -hw * 0.45, -hh * 0.85);
            ctx.lineTo(-hw * 0.15, -hh * 0.45);
            ctx.lineTo(0, -hh * 0.98);
            ctx.lineTo(hw * 0.15, -hh * 0.45);
            ctx.lineTo(hw * 0.45, -hh * 0.85);
            ctx.bezierCurveTo(hw * 0.9, -hh * 0.7, hw * 1.1, s * 0.08, 0, s * 0.16);
            ctx.fill();

            // Highlight dot
            ctx.fillStyle = tulip.light;
            ctx.beginPath();
            ctx.arc(-hw * 0.25, -hh * 0.22, Math.max(1, s * 0.07), 0, Math.PI * 2);
            ctx.fill();

            ctx.restore();
        }

        function easeOutBack(t) {
            const c1 = 1.70158;
            const c3 = c1 + 1;
            return 1 + c3 * Math.pow(t - 1, 3) + c1 * Math.pow(t - 1, 2);
        }

        function spawnSparkles(x, y, color) {
            for (let i = 0; i < 3; i++) {
                const a = Math.random() * Math.PI * 2;
                const sp = 0.6 + Math.random() * 1.8;
                sparkles.push({
                    x,
                    y,
                    vx: Math.cos(a) * sp,
                    vy: Math.sin(a) * sp - 0.6,
                    life: 1,
                    r: 1.5 + Math.random() * 2,
                    color
                });
            }
        }

        function resize() {
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            width = window.innerWidth;
            height = window.innerHeight;
            canvas.width = width * dpr;
            canvas.height = height * dpr;
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
            createBokeh();
            buildMosaic();
        }

        function animate(now) {
            ctx.clearRect(0, 0, width, height);

            // Draw bokeh
            bokeh.forEach((b) => {
                b.x += b.vx;
                b.y += b.vy;
                if (b.y + b.r < 0) b.y = height + b.r;
                if (b.x < -b.r) b.x = width + b.r;
                if (b.x > width + b.r) b.x = -b.r;
                ctx.fillStyle = isDay
                    ? `rgba(244, 63, 94, ${b.alpha * 0.6})`
                    : `rgba(253, 164, 175, ${b.alpha})`;
                ctx.beginPath();
                ctx.arc(b.x, b.y, b.r, 0, Math.PI * 2);
                ctx.fill();
            });

            const elapsed = now - startTime;
            miniTulips.forEach((t, idx) => {
                const local = elapsed - t.delay;
                if (local < 0) return;
                const p = Math.min(1, local / t.duration);
                const e = easeOutBack(p);

                const x = t.sx + (t.tx - t.sx) * e;
                const y = t.sy + (t.ty - t.sy) * e;
                const scaleAnim = 0.25 + 0.75 * Math.min(1, p * 1.15);
                const sway = p >= 1 ? Math.sin(now * 0.002 + t.phase) * 0.08 : (1 - p) * 0.5;

                drawMiniTulip(x, y, t.size, t, scaleAnim, sway);

                if (p >= 1 && !t.snapped) {
                    t.snapped = true;
                    spawnSparkles(t.tx, t.ty, t.light);
                    if (idx % 4 === 0) playPop(0.85 + (1 - t.yNorm) * 0.6);
                }
            });

            // Sparkles
            for (let i = sparkles.length - 1; i >= 0; i--) {
                const s = sparkles[i];
                s.x += s.vx;
                s.y += s.vy;
                s.life -= 0.03;
                if (s.life <= 0) {
                    sparkles.splice(i, 1);
                    continue;
                }
                ctx.globalAlpha = s.life;
                ctx.fillStyle = s.color;
                ctx.beginPath();
                ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
                ctx.fill();
                ctx.globalAlpha = 1;
            }

            requestAnimationFrame(animate);
        }

        // ---- Events ----
        canvas.addEventListener("click", () => {
            unlockAudioOnFirstTap();
            buildMosaic();
        });

        replayBtn.addEventListener("click", () => {
            unlockAudioOnFirstTap();
            buildMosaic();
        });

        soundBtn.addEventListener("click", () => {
            unlockAudioOnFirstTap();
            soundEnabled = !soundEnabled;
            soundBtn.textContent = soundEnabled ? "🔊 Tunog: On" : "🔇 Tunog: Off";
        });

        themeBtn.addEventListener("click", () => {
            isDay = !isDay;
            document.body.classList.toggle("day", isDay);
            themeBtn.textContent = isDay ? "🌙 Night Mode" : "☀️ Day Mode";
        });

        toggleMusicBtn.addEventListener("click", () => {
            musicWidget.classList.toggle("collapsed");
            toggleMusicBtn.textContent = musicWidget.classList.contains("collapsed") ? "Music" : "Itago";
        });

        loadYtBtn.addEventListener("click", () => {
            unlockAudioOnFirstTap();
            const id = extractYouTubeId(ytInput.value);
            if (!id) {
                musicStatus.textContent = "Hindi valid ang YouTube link o Video ID. Subukan ulit.";
                return;
            }
            loadYouTube(id, true);
        });

        window.addEventListener("pointerdown", unlockAudioOnFirstTap, { once: true });
        window.addEventListener("resize", resize);

        initMusic();
        resize();
        requestAnimationFrame(animate);
    </script>
</body>
</html>
              
