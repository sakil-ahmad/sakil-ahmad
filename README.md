<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SAKIL AHMAD // Quantum & Science Lab</title>
  <style>
    :root {
      --bg: #040711;
      --purple: #160d2a;
      --panel: rgba(13, 20, 38, 0.72);
      --border: rgba(56, 189, 248, 0.35);
      --cyan: #38bdf8;
      --blue: #2563eb;
      --gold: #facc15;
      --emerald: #34d399;
      --text: #e2e8f0;
      --muted: #94a3b8;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at 18% 20%, rgba(37, 99, 235, 0.2), transparent 42%),
                  radial-gradient(circle at 82% 75%, rgba(22, 13, 42, 0.92), transparent 50%),
                  var(--bg);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Fullscreen Quantum Particle Canvas */
    #quantumCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: -1;
    }

    .wrap {
      max-width: 1140px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Glass Header */
    header {
      position: sticky;
      top: 0;
      backdrop-filter: blur(14px);
      background: rgba(4, 7, 17, 0.65);
      border-bottom: 1px solid rgba(56, 189, 248, 0.16);
      z-index: 20;
    }

    .nav-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 70px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      letter-spacing: 2px;
      color: #fff;
      text-decoration: none;
    }

    .nucleus-dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: var(--gold);
      box-shadow: 0 0 14px var(--gold), 0 0 26px var(--cyan);
      animation: pulse 1.8s infinite;
    }

    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.4); }
    }

    nav {
      display: flex;
      gap: 24px;
    }

    nav a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.92rem;
      font-weight: 500;
      transition: color 0.25s;
    }

    nav a:hover {
      color: var(--cyan);
    }

    /* Hero Split Layout */
    .hero {
      margin-top: 40px;
      background: linear-gradient(145deg, rgba(13, 20, 38, 0.82), rgba(22, 13, 42, 0.74));
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 44px 36px;
      display: grid;
      grid-template-columns: 1.35fr 0.85fr;
      align-items: center;
      gap: 32px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.6), inset 0 0 32px rgba(56, 189, 248, 0.08);
      position: relative;
      overflow: hidden;
    }

    .formula-strip {
      font-family: monospace;
      font-size: 0.8rem;
      color: var(--gold);
      letter-spacing: 1.4px;
      background: rgba(250, 204, 21, 0.08);
      border: 1px solid rgba(250, 204, 21, 0.3);
      display: inline-block;
      padding: 6px 12px;
      border-radius: 999px;
      margin-bottom: 16px;
    }

    h1 {
      font-size: clamp(2.1rem, 4.6vw, 3.6rem);
      line-height: 1.12;
      font-weight: 800;
      margin-bottom: 14px;
    }

    h1 span {
      background: linear-gradient(90deg, var(--cyan), #818cf8, var(--gold));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .typing {
      font-family: monospace;
      color: var(--emerald);
      font-size: 1rem;
      min-height: 26px;
      margin-bottom: 16px;
    }

    .desc {
      color: var(--muted);
      line-height: 1.7;
      font-size: 0.98rem;
      margin-bottom: 26px;
      max-width: 580px;
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 24px;
    }

    .btn {
      padding: 12px 20px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.92rem;
      cursor: pointer;
      border: none;
      text-decoration: none;
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--blue), var(--cyan));
      color: #fff;
      box-shadow: 0 0 22px rgba(56, 189, 248, 0.35);
    }

    .btn-secondary {
      background: rgba(15, 23, 42, 0.7);
      color: var(--gold);
      border: 1px solid rgba(250, 204, 21, 0.38);
    }

    .telemetry {
      font-family: monospace;
      font-size: 0.85rem;
      background: rgba(2, 6, 23, 0.85);
      border-left: 3px solid var(--cyan);
      padding: 12px 16px;
      border-radius: 8px;
      color: #bae6fd;
    }

    /* 3D-Style Atomic Orbital Animation */
    .atom-stage {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    .atom {
      position: relative;
      width: 240px;
      height: 240px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .core {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #fff, var(--gold), #ea580c);
      box-shadow: 0 0 25px var(--gold), 0 0 50px rgba(56, 189, 248, 0.6);
      z-index: 3;
      animation: coreBeat 2.2s ease-in-out infinite;
    }

    @keyframes coreBeat {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.18); }
    }

    .orbit {
      position: absolute;
      width: 220px;
      height: 82px;
      border: 1.5px solid rgba(56, 189, 248, 0.55);
      border-radius: 50%;
      box-shadow: 0 0 14px rgba(56, 189, 248, 0.18);
    }

    .orbit-1 { transform: rotate(0deg); animation: spin1 5s linear infinite; }
    .orbit-2 { transform: rotate(60deg); animation: spin2 6.5s linear infinite; border-color: rgba(250, 204, 21, 0.45); }
    .orbit-3 { transform: rotate(120deg); animation: spin3 7.5s linear infinite; border-color: rgba(52, 211, 153, 0.45); }

    .electron {
      position: absolute;
      top: -5px;
      left: 50%;
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: var(--cyan);
      box-shadow: 0 0 12px var(--cyan), 0 0 20px #fff;
    }

    .orbit-2 .electron { background: var(--gold); box-shadow: 0 0 12px var(--gold); }
    .orbit-3 .electron { background: var(--emerald); box-shadow: 0 0 12px var(--emerald); }

    @keyframes spin1 {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    @keyframes spin2 {
      from { transform: rotate(60deg); }
      to { transform: rotate(420deg); }
    }
    @keyframes spin3 {
      from { transform: rotate(120deg); }
      to { transform: rotate(480deg); }
    }

    .atom-caption {
      margin-top: 12px;
      font-family: monospace;
      font-size: 0.78rem;
      color: var(--cyan);
      letter-spacing: 1px;
    }

    /* DNA / Wave Canvas Bar */
    .wave-panel {
      margin-top: 32px;
      background: var(--panel);
      border: 1px solid rgba(56, 189, 248, 0.25);
      border-radius: 16px;
      padding: 20px 24px;
    }

    .wave-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      font-family: monospace;
      font-size: 0.85rem;
      color: var(--gold);
    }

    #dnaCanvas {
      width: 100%;
      height: 110px;
      display: block;
    }

    /* Science & Dev Cards */
    .grid {
      margin-top: 32px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }

    .card {
      background: var(--panel);
      border: 1px solid rgba(56, 189, 248, 0.22);
      border-radius: 16px;
      padding: 24px;
      transition: transform 0.25s, border-color 0.25s;
    }

    .card:hover {
      transform: translateY(-5px);
      border-color: var(--cyan);
    }

    .card span {
      font-family: monospace;
      font-size: 0.78rem;
      color: var(--gold);
      display: block;
      margin-bottom: 8px;
    }

    .card h3 {
      font-size: 1.15rem;
      margin-bottom: 8px;
    }

    .card p {
      color: var(--muted);
      font-size: 0.92rem;
      line-height: 1.6;
    }

    footer {
      margin-top: 56px;
      padding: 24px 0 36px;
      border-top: 1px solid rgba(56, 189, 248, 0.16);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 12px;
      font-family: monospace;
      font-size: 0.84rem;
      color: var(--muted);
    }

    @media (max-width: 820px) {
      .hero {
        grid-template-columns: 1fr;
        text-align: center;
      }
      .btn-group { justify-content: center; }
      .desc { margin-left: auto; margin-right: auto; }
    }
  </style>
</head>
<body>
  <canvas id="quantumCanvas"></canvas>

  <header>
    <div class="wrap nav-inner">
      <a href="#" class="brand">
        <span class="nucleus-dot"></span>
        <span>SAKIL // QUANTUM</span>
      </a>
      <nav>
        <a href="#lab">Lab</a>
        <a href="#helix">Bio-Wave</a>
        <a href="#domains">Domains</a>
      </nav>
    </div>
  </header>

  <main class="wrap">
    <section class="hero" id="lab">
      <div>
        <span class="formula-strip">E = mc² // ψ(x,t) // SCIENCE × CODE</span>
        <h1>SAKIL AHMAD<br /><span>WHERE SCIENCE MEETS WEB</span></h1>
        <div class="typing" id="typing"></div>
        <p class="desc">
          Blending analytical scientific thinking with modern web architecture — creating interactive, high-precision digital experiences that stand apart from ordinary templates.
        </p>

        <div class="btn-group">
          <button class="btn btn-primary" id="boostBtn">Boost Quantum Energy</button>
          <button class="btn btn-secondary" id="pulseBtn">Emit Particle Pulse</button>
        </div>

        <div class="telemetry" id="telemetry">
          [TELEMETRY] Particle Field: STABLE | Move cursor to interact with nodes
        </div>
      </div>

      <!-- Animated Atom -->
      <div class="atom-stage">
        <div class="atom" id="atomBox">
          <div class="core"></div>
          <div class="orbit orbit-1"><span class="electron"></span></div>
          <div class="orbit orbit-2"><span class="electron"></span></div>
          <div class="orbit orbit-3"><span class="electron"></span></div>
        </div>
        <div class="atom-caption">ATOMIC MODEL // LIVE ORBITAL</div>
      </div>
    </section>

    <!-- DNA Double Helix Wave Animation -->
    <section class="wave-panel" id="helix">
      <div class="wave-head">
        <span>BIO-SYNTHESIS // DOUBLE HELIX FREQUENCY</span>
        <span id="freqLabel">FREQ: 1.0x</span>
      </div>
      <canvas id="dnaCanvas"></canvas>
    </section>

    <section class="grid" id="domains">
      <article class="card">
        <span>01 // PHYSICS &amp; MOTION</span>
        <h3>Interactive Particle Matrix</h3>
        <p>Real-time vector math connecting nearby particles and responding dynamically to cursor gravity.</p>
      </article>
      <article class="card">
        <span>02 // BIOTECH &amp; LOGIC</span>
        <h3>Harmonic DNA Waveforms</h3>
        <p>Trigonometric sine-cosine phase shifts simulating living molecular structures directly in HTML5 Canvas.</p>
      </article>
      <article class="card">
        <span>03 // WEB ENGINEERING</span>
        <h3>Precision Front-End</h3>
        <p>Clean, dependency-free architecture combining visual storytelling with fast performance.</p>
      </article>
    </section>
  </main>

  <footer class="wrap">
    <span>SAKIL AHMAD // SYLHET, BANGLADESH</span>
    <span id="liveClock">SYNCING...</span>
  </footer>

  <script>
    /* 1. Typing Effect */
    const lines = [
      "> Science Minded Web Designer & Front-End Developer",
      "> Physics • Biotechnology • Interactive Code",
      "> Engineered to Look & Feel Different"
    ];
    const typingEl = document.getElementById("typing");
    let li = 0, ci = 0, del = false;

    function runTyping() {
      const text = lines[li];
      if (!del) {
        typingEl.textContent = text.slice(0, ++ci) + "_";
        if (ci === text.length) {
          del = true;
          return setTimeout(runTyping, 1500);
        }
      } else {
        typingEl.textContent = text.slice(0, --ci) + "_";
        if (ci === 0) {
          del = false;
          li = (li + 1) % lines.length;
        }
      }
      setTimeout(runTyping, del ? 32 : 60);
    }
    runTyping();

    /* 2. Interactive Quantum Particle Network */
    const qCanvas = document.getElementById("quantumCanvas");
    const qCtx = qCanvas.getContext("2d");
    let width = (qCanvas.width = window.innerWidth);
    let height = (qCanvas.height = window.innerHeight);

    window.addEventListener("resize", () => {
      width = qCanvas.width = window.innerWidth;
      height = qCanvas.height = window.innerHeight;
    });

    const mouse = { x: null, y: null, radius: 140 };
    window.addEventListener("pointermove", (e) => {
      mouse.x = e.clientX;
      mouse.y = e.clientY;
    });
    window.addEventListener("pointerleave", () => {
      mouse.x = null;
      mouse.y = null;
    });

    let speedMultiplier = 1;
    const particles = [];
    const particleCount = Math.min(85, Math.floor((width * height) / 15000));

    class Particle {
      constructor(x, y) {
        this.x = x ?? Math.random() * width;
        this.y = y ?? Math.random() * height;
        this.vx = (Math.random() - 0.5) * 1.1;
        this.vy = (Math.random() - 0.5) * 1.1;
        this.size = Math.random() * 2.2 + 1.2;
        this.color = Math.random() > 0.25 ? "#38bdf8" : "#facc15";
      }
      update() {
        this.x += this.vx * speedMultiplier;
        this.y += this.vy * speedMultiplier;

        if (this.x < 0 || this.x > width) this.vx *= -1;
        if (this.y < 0 || this.y > height) this.vy *= -1;

        if (mouse.x !== null) {
          const dx = mouse.x - this.x;
          const dy = mouse.y - this.y;
          const dist = Math.hypot(dx, dy);
          if (dist < mouse.radius && dist > 0) {
            this.x -= (dx / dist) * 1.4;
            this.y -= (dy / dist) * 1.4;
          }
        }
      }
      draw() {
        qCtx.beginPath();
        qCtx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
        qCtx.fillStyle = this.color;
        qCtx.fill();
      }
    }

    for (let i = 0; i < particleCount; i++) particles.push(new Particle());

    function animateQuantum() {
      qCtx.clearRect(0, 0, width, height);

      for (let i = 0; i < particles.length; i++) {
        particles[i].update();
        particles[i].draw();

        for (let j = i + 1; j < particles.length; j++) {
          const dx = particles[i].x - particles[j].x;
          const dy = particles[i].y - particles[j].y;
          const dist = Math.hypot(dx, dy);
          if (dist < 120) {
            qCtx.beginPath();
            qCtx.strokeStyle = `rgba(56, 189, 248, ${1 - dist / 120})`;
            qCtx.lineWidth = 0.7;
            qCtx.moveTo(particles[i].x, particles[i].y);
            qCtx.lineTo(particles[j].x, particles[j].y);
            qCtx.stroke();
          }
        }
      }
      requestAnimationFrame(animateQuantum);
    }
    animateQuantum();

    /* 3. Double Helix DNA Waveform Animation */
    const dnaCanvas = document.getElementById("dnaCanvas");
    const dCtx = dnaCanvas.getContext("2d");
    let phase = 0;
    let waveSpeed = 0.04;

    function resizeDna() {
      dnaCanvas.width = dnaCanvas.offsetWidth;
      dnaCanvas.height = 110;
    }
    resizeDna();
    window.addEventListener("resize", resizeDna);

    function animateDNA() {
      const w = dnaCanvas.width;
      const h = dnaCanvas.height;
      dCtx.clearRect(0, 0, w, h);

      const points = 42;
      const step = w / points;

      for (let i = 0; i <= points; i++) {
        const x = i * step;
        const angle = i * 0.35 + phase;
        const y1 = h / 2 + Math.sin(angle) * 34;
        const y2 = h / 2 + Math.sin(angle + Math.PI) * 34;

        // Base pair rung
        dCtx.beginPath();
        dCtx.strokeStyle = "rgba(148, 163, 184, 0.25)";
        dCtx.lineWidth = 1.2;
        dCtx.moveTo(x, y1);
        dCtx.lineTo(x, y2);
        dCtx.stroke();

        // Strand A (Cyan)
        dCtx.beginPath();
        dCtx.arc(x, y1, 3.6, 0, Math.PI * 2);
        dCtx.fillStyle = "#38bdf8";
        dCtx.fill();

        // Strand B (Gold)
        dCtx.beginPath();
        dCtx.arc(x, y2, 3.6, 0, Math.PI * 2);
        dCtx.fillStyle = "#facc15";
        dCtx.fill();
      }

      phase += waveSpeed;
      requestAnimationFrame(animateDNA);
    }
    animateDNA();

    /* 4. Interactive Controls */
    const boostBtn = document.getElementById("boostBtn");
    const pulseBtn = document.getElementById("pulseBtn");
    const telemetry = document.getElementById("telemetry");
    const freqLabel = document.getElementById("freqLabel");
    let boosted = false;

    boostBtn.addEventListener("click", () => {
      boosted = !boosted;
      speedMultiplier = boosted ? 2.6 : 1;
      waveSpeed = boosted ? 0.1 : 0.04;
      freqLabel.textContent = boosted ? "FREQ: 2.5x [OVERDRIVE]" : "FREQ: 1.0x";
      telemetry.textContent = boosted
        ? "[TELEMETRY] Quantum Energy BOOSTED — High-frequency particle oscillation active!"
        : "[TELEMETRY] Particle Field: STABLE | Normal harmonic state";
      boostBtn.textContent = boosted ? "Stabilize Energy" : "Boost Quantum Energy";
    });

    pulseBtn.addEventListener("click", () => {
      for (let i = 0; i < 12; i++) {
        particles.push(new Particle(width / 2, height / 2));
        if (particles.length > 120) particles.shift();
      }
      telemetry.textContent = "[TELEMETRY] Quantum Pulse Emitted — +12 energized nodes injected!";
    });

    /* 5. Live Clock */
    const liveClock = document.getElementById("liveClock");
    setInterval(() => {
      liveClock.textContent = "LAB TIME: " + new Date().toLocaleTimeString();
    }, 1000);
  </script>
</body>
</html>
