# Victors-victrix-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VICTORS VICTRIX — Surajit Paul</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: radial-gradient(circle at 50% 40%, #064e3b 0%, #021a11 55%, #010b07 100%);
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      color: #ecfdf5;
    }
    canvas#scene {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
    }
    #reveal {
      position: fixed;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      pointer-events: none;
      opacity: 0;
      transform: scale(0.92);
      transition: opacity 0.8s ease, transform 0.8s ease;
      z-index: 5;
    }
    #reveal.show {
      opacity: 1;
      transform: scale(1);
    }
    .card {
      text-align: center;
      padding: 28px 34px;
      border-radius: 22px;
      background: rgba(2, 32, 20, 0.72);
      border: 1px solid rgba(52, 211, 153, 0.55);
      backdrop-filter: blur(10px);
      box-shadow: 0 0 45px rgba(16, 185, 129, 0.35), inset 0 0 24px rgba(52, 211, 153, 0.12);
      max-width: 92vw;
    }
    .title {
      font-size: clamp(1.8rem, 6vw, 3.6rem);
      font-weight: 800;
      letter-spacing: 0.14em;
      color: #a7f3d0;
      text-shadow: 0 0 18px rgba(52, 211, 153, 0.85), 0 0 42px rgba(16, 185, 129, 0.5);
      margin-bottom: 12px;
    }
    .subtitle {
      font-size: clamp(0.95rem, 3.2vw, 1.35rem);
      font-weight: 500;
      letter-spacing: 0.04em;
      color: #d1fae5;
      line-height: 1.45;
    }
    #replay {
      position: fixed;
      right: 16px;
      bottom: 16px;
      z-index: 10;
      padding: 10px 16px;
      border-radius: 999px;
      border: 1px solid rgba(52, 211, 153, 0.65);
      background: rgba(3, 38, 24, 0.85);
      color: #a7f3d0;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 0 18px rgba(16, 185, 129, 0.3);
    }
    #replay:active { transform: scale(0.96); }
  </style>
</head>
<body>
  <canvas id="scene"></canvas>

  <div id="reveal">
    <div class="card">
      <div class="title">VICTORS VICTRIX</div>
      <div class="subtitle">Surajit Paul, Drug Development Scientist in Cambridge University</div>
    </div>
  </div>

  <button id="replay" type="button">Replay Animation</button>

  <script>
    const canvas = document.getElementById('scene');
    const ctx = canvas.getContext('2d');
    const revealEl = document.getElementById('reveal');
    const replayBtn = document.getElementById('replay');

    let w = 0, h = 0, dpr = 1;
    function resize() {
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      w = window.innerWidth;
      h = window.innerHeight;
      canvas.width = w * dpr;
      canvas.height = h * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }
    resize();
    window.addEventListener('resize', resize);

    // Background organic chemistry & nucleic acid scaffolds (no physics atom icon)
    const bgItems = Array.from({ length: 14 }, (_, i) => ({
      x: Math.random() * 1.0,
      y: Math.random() * 1.0,
      vx: (Math.random() - 0.5) * 0.00018,
      vy: (Math.random() - 0.5) * 0.00018,
      angle: Math.random() * Math.PI * 2,
      va: (Math.random() - 0.5) * 0.004,
      scale: 0.55 + Math.random() * 0.85,
      kind: i % 4 // 0: benzene, 1: fused purine, 2: mini DNA, 3: RNA chain
    }));

    function drawBenzene(r) {
      ctx.beginPath();
      for (let i = 0; i < 6; i++) {
        const a = (i * Math.PI) / 3;
        const px = Math.cos(a) * r;
        const py = Math.sin(a) * r;
        if (i === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
      }
      ctx.closePath();
      ctx.stroke();
      ctx.beginPath();
      ctx.arc(0, 0, r * 0.58, 0, Math.PI * 2);
      ctx.stroke();
    }

    function drawPurine(r) {
      drawBenzene(r * 0.85);
      ctx.beginPath();
      ctx.moveTo(r * 0.85, -r * 0.42);
      ctx.lineTo(r * 1.55, -r * 0.25);
      ctx.lineTo(r * 1.75, r * 0.25);
      ctx.lineTo(r * 0.85, r * 0.42);
      ctx.stroke();
    }

    function drawMiniDNA(len, amp) {
      ctx.beginPath();
      for (let x = -len; x <= len; x += 4) {
        const y = Math.sin(x * 0.14) * amp;
        if (x === -len) ctx.moveTo(x, y); else ctx.lineTo(x, y);
      }
      ctx.stroke();
      ctx.beginPath();
      for (let x = -len; x <= len; x += 4) {
        const y = -Math.sin(x * 0.14) * amp;
        if (x === -len) ctx.moveTo(x, y); else ctx.lineTo(x, y);
      }
      ctx.stroke();
    }

    function drawRNA(len, amp) {
      ctx.beginPath();
      for (let x = -len; x <= len; x += 4) {
        const y = Math.sin(x * 0.16) * amp;
        if (x === -len) ctx.moveTo(x, y); else ctx.lineTo(x, y);
      }
      ctx.stroke();
      for (let x = -len + 8; x <= len - 8; x += 14) {
        ctx.beginPath();
        ctx.moveTo(x, Math.sin(x * 0.16) * amp);
        ctx.lineTo(x, Math.sin(x * 0.16) * amp + 10);
        ctx.stroke();
      }
    }

    function drawBackground() {
      ctx.save();
      ctx.strokeStyle = 'rgba(110, 231, 183, 0.16)';
      ctx.lineWidth = 1.3;
      for (const item of bgItems) {
        item.x = (item.x + item.vx + 1) % 1;
        item.y = (item.y + item.vy + 1) % 1;
        item.angle += item.va;

        ctx.save();
        ctx.translate(item.x * w, item.y * h);
        ctx.rotate(item.angle);
        ctx.scale(item.scale, item.scale);
        if (item.kind === 0) drawBenzene(28);
        else if (item.kind === 1) drawPurine(26);
        else if (item.kind === 2) drawMiniDNA(42, 11);
        else drawRNA(40, 10);
        ctx.restore();
      }
      ctx.restore();
    }

    const palette = ['#34d399', '#22d3ee', '#a3e635', '#facc15', '#fb7185', '#c084fc'];
    let particles = [];
    let startTime = performance.now();
    let exploded = false;
    let shockwaveR = 0;

    function spawnExplosion(cx, cy) {
      particles = [];
      for (let i = 0; i < 110; i++) {
        const ang = Math.random() * Math.PI * 2;
        const spd = 1.8 + Math.random() * 8.5;
        particles.push({
          x: cx,
          y: cy,
          vx: Math.cos(ang) * spd,
          vy: Math.sin(ang) * spd - 1.5,
          size: 2.5 + Math.random() * 5.5,
          color: i % 3 === 0 ? '#34d399' : palette[i % palette.length],
          life: 1,
          decay: 0.012 + Math.random() * 0.018
        });
      }
      shockwaveR = 12;
    }

    function resetAnim() {
      startTime = performance.now();
      exploded = false;
      particles = [];
      shockwaveR = 0;
      revealEl.classList.remove('show');
    }
    replayBtn.addEventListener('click', resetAnim);

    function drawDNA(cx, cy, t, dropOffset) {
      const turns = 3.2;
      const height = Math.min(h * 0.48, 320);
      const radius = Math.min(w * 0.16, 85);
      const steps = 38;
      const ptsA = [], ptsB = [];

      for (let i = 0; i <= steps; i++) {
        const p = i / steps;
        const y = cy - height / 2 + p * height + dropOffset;
        const ang = p * Math.PI * 2 * turns + t * 4.5;
        const xA = cx + Math.cos(ang) * radius;
        const zA = Math.sin(ang);
        const xB = cx + Math.cos(ang + Math.PI) * radius;
        const zB = Math.sin(ang + Math.PI);
        ptsA.push({ x: xA, y, z: zA, c: palette[i % palette.length] });
        ptsB.push({ x: xB, y, z: zB, c: palette[(i + 2) % palette.length] });

        if (i % 2 === 0) {
          ctx.strokeStyle = 'rgba(167, 243, 208, 0.45)';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(xA, y);
          ctx.lineTo(xB, y);
          ctx.stroke();
        }
      }

      for (const strand of [ptsA, ptsB]) {
        for (let i = 0; i < strand.length - 1; i++) {
          ctx.strokeStyle = strand[i].c;
          ctx.lineWidth = 4.5;
          ctx.beginPath();
          ctx.moveTo(strand[i].x, strand[i].y);
          ctx.lineTo(strand[i + 1].x, strand[i + 1].y);
          ctx.stroke();
        }
        for (const pt of strand) {
          const r = 4.5 + (pt.z + 1) * 2.4;
          ctx.fillStyle = pt.c;
          ctx.beginPath();
          ctx.arc(pt.x, pt.y, r, 0, Math.PI * 2);
          ctx.fill();
        }
      }
    }

    function drawBeaker(cx, cy, t, alpha) {
      const bw = Math.min(w * 0.34, 170);
      const bh = Math.min(h * 0.28, 185);
      const left = cx - bw / 2;
      const top = cy - bh / 2;

      ctx.save();
      ctx.globalAlpha = alpha;

      // Green liquid fill
      const liquidTop = top + bh * 0.36 + Math.sin(t * 7) * 4;
      const grad = ctx.createLinearGradient(0, liquidTop, 0, top + bh);
      grad.addColorStop(0, 'rgba(52, 211, 153, 0.85)');
      grad.addColorStop(1, 'rgba(5, 150, 105, 0.95)');

      ctx.beginPath();
      ctx.moveTo(left + 4, liquidTop);
      ctx.lineTo(left + bw - 4, liquidTop);
      ctx.lineTo(left + bw - 4, top + bh - 12);
      ctx.quadraticCurveTo(left + bw - 4, top + bh, left + bw - 16, top + bh);
      ctx.lineTo(left + 16, top + bh);
      ctx.quadraticCurveTo(left + 4, top + bh, left + 4, top + bh - 12);
      ctx.closePath();
      ctx.fillStyle = grad;
      ctx.fill();

      // Glass outline
      ctx.strokeStyle = '#a7f3d0';
      ctx.lineWidth = 3;
      ctx.beginPath();
      ctx.moveTo(left - 8, top);
      ctx.lineTo(left + bw + 8, top);
      ctx.moveTo(left, top);
      ctx.lineTo(left, top + bh - 14);
      ctx.quadraticCurveTo(left, top + bh + 2, left + 16, top + bh + 2);
      ctx.lineTo(left + bw - 16, top + bh + 2);
      ctx.quadraticCurveTo(left + bw, top + bh + 2, left + bw, top + bh - 14);
      ctx.lineTo(left + bw, top);
      ctx.stroke();

      ctx.restore();
    }

    function frame(now) {
      const elapsed = (now - startTime) / 1000;
      ctx.clearRect(0, 0, w, h);
      drawBackground();

      const cx = w / 2;
      const cy = h / 2;

      if (elapsed < 2.8) {
        drawDNA(cx, cy, elapsed, 0);
      } else if (elapsed < 4.2) {
        const p = (elapsed - 2.8) / 1.4;
        drawBeaker(cx, cy + 45, elapsed, Math.min(1, p * 2.2));
        drawDNA(cx, cy - 90, elapsed, p * 155);
        if (p > 0.85 && !exploded) {
          exploded = true;
          spawnExplosion(cx, cy + 45);
        }
      } else {
        if (!exploded) {
          exploded = true;
          spawnExplosion(cx, cy + 45);
        }
        if (elapsed < 5.1) {
          drawBeaker(cx, cy + 45, elapsed, Math.max(0, 1 - (elapsed - 4.2) / 0.9));
        }
        revealEl.classList.add('show');
      }

      if (shockwaveR > 0) {
        ctx.save();
        ctx.strokeStyle = `rgba(110, 231, 183, ${Math.max(0, 1 - shockwaveR / 260)})`;
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.arc(cx, cy + 45, shockwaveR, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
        shockwaveR += 9;
      }

      for (const pt of particles) {
        pt.x += pt.vx;
        pt.y += pt.vy;
        pt.vy += 0.16;
        pt.life -= pt.decay;
        if (pt.life > 0) {
          ctx.save();
          ctx.globalAlpha = pt.life;
          ctx.fillStyle = pt.color;
          ctx.beginPath();
          ctx.arc(pt.x, pt.y, pt.size, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }
      }

      requestAnimationFrame(frame);
    }
    requestAnimationFrame(frame);
  </script>
</body>
</html>
