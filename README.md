<!DOCTYPE html>
<html lang="mn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Enhanced RGB Neon Heart</title>
  <style>
    :root{
      --bg1: #050206;
      --bg2: #0a0a10;
    }
    html,body{
      height:100%;
      margin:0;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: radial-gradient(circle at 30% 10%, #111018 0%, var(--bg1) 25%, var(--bg2) 100%);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }

    #stage{
      position:fixed;
      inset:0;
      display:flex;
      align-items:center;
      justify-content:center;
    }

    canvas{
      display:block;
      width:100%;
      height:100%;
    }

    /* top title like image */
    .title {
      position: absolute;
      top: 32px;
      left: 50%;
      transform: translateX(-50%);
      color: #ddd;
      font-size: 28px;
      font-style: italic;
      letter-spacing: 0.6px;
      pointer-events: none;
      text-shadow: 0 6px 20px rgba(0,0,0,0.8);
    }

    /* small red pill (simulating screenshot CTA) */
    .pill {
      position:absolute;
      bottom:36px;
      left:50%;
      transform:translateX(-50%);
      background: linear-gradient(180deg,#ff5b5b, #d92b2b);
      color:white;
      padding:10px 18px;
      border-radius:20px;
      font-weight:600;
      box-shadow: 0 6px 30px rgba(217,43,43,0.35);
      pointer-events:none;
      font-size:15px;
    }
  </style>
</head>
<body>
  <div id="stage">
    <canvas id="c"></canvas>
    <div class="title">Neon Heart Animation</div>
  </div>

  <script>
  // Enhanced Neon Heart
  // Single-file canvas: stroke-outline + blooming particles + RGB cycling
  (function(){
    const canvas = document.getElementById('c');
    const ctx = canvas.getContext('2d', { alpha: true });

    let W = 0, H = 0, cx = 0, cy = 0;
    function resize(){
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      W = canvas.width = Math.floor(window.innerWidth * dpr);
      H = canvas.height = Math.floor(window.innerHeight * dpr);
      canvas.style.width = window.innerWidth + 'px';
      canvas.style.height = window.innerHeight + 'px';
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0); // make drawing coordinates CSS pixels
      cx = window.innerWidth / 2;
      cy = window.innerHeight / 2;
    }
    window.addEventListener('resize', resize, { passive:true });
    resize();

    // heart parametric function (classic)
    function heartXY(t, scale=1){
      // t in [0, 2PI)
      const x = 16 * Math.pow(Math.sin(t), 3);
      const y = 13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t);
      return { x: x * scale, y: -y * scale };
    }

    // Precompute a path along the heart (for strokes & particle placement)
    const PATH_POINTS = 1200;
    const baseScale = Math.min(window.innerWidth, window.innerHeight) / 48; // adjusts size by viewport
    const heartPath = new Array(PATH_POINTS);
    for(let i=0;i<PATH_POINTS;i++){
      const t = (i / PATH_POINTS) * Math.PI * 2;
      const p = heartXY(t, baseScale);
      heartPath[i] = p;
    }

    // Particles
    const PARTICLE_COUNT = 750;
    const particles = [];
    for(let i=0;i<PARTICLE_COUNT;i++){
      const idx = Math.floor(Math.random() * PATH_POINTS);
      const pos = heartPath[idx];
      // small radial offset so particles are around stroke
      const r = (Math.random() - 0.5) * 12;
      const ang = Math.random() * Math.PI * 2;
      particles.push({
        baseX: pos.x,
        baseY: pos.y,
        x: pos.x + Math.cos(ang)*r,
        y: pos.y + Math.sin(ang)*r,
        offset: Math.random()*1000,
        speed: 0.002 + Math.random()*0.006,
        hueOff: Math.random()*60 - 30,
        size: 0.7 + Math.random()*2.2,
        alpha: 0.2 + Math.random()*0.9
      });
    }

    // Stroke animation state
    let strokeProgress = 0;         // 0..1
    let strokeVelocity = 0.0014;    // how fast stroke is "drawn"
    // subtle camera/pulse
    let globalPulse = 0;

    // Helper - draws many glow layers for stronger bloom look
    function drawGlowCircle(x,y,rad,color, intensity=1){
      // draw multiple circles of increasing radius and decreasing alpha
      for(let i=0;i<4;i++){
        const r = rad + i*6;
        const a = Math.max(0, 0.35 * (1 - i/4) * intensity);
        ctx.beginPath();
        ctx.fillStyle = `rgba(${color.r},${color.g},${color.b},${a})`;
        ctx.arc(x,y,r,0,Math.PI*2);
        ctx.fill();
      }
    }

    // convert HSL-ish to RGB fast approx
    function hslToRgb(h,s,l){
      // h 0..360, s 0..1, l 0..1
      h = h / 360;
      let r,g,b;
      if(s === 0){
        r=g=b = l;
      } else {
        const hue2rgb = (p, q, t) => {
          if(t < 0) t += 1;
          if(t > 1) t -= 1;
          if(t < 1/6) return p + (q - p) * 6 * t;
          if(t < 1/2) return q;
          if(t < 2/3) return p + (q - p) * (2/3 - t) * 6;
          return p;
        };
        const q = l < 0.5 ? l * (1 + s) : l + s - l*s;
        const p = 2 * l - q;
        r = hue2rgb(p,q,h + 1/3);
        g = hue2rgb(p,q,h);
        b = hue2rgb(p,q,h - 1/3);
      }
      return { r: Math.round(r*255), g: Math.round(g*255), b: Math.round(b*255) };
    }

    // animation loop
    let last = performance.now();
    function loop(now){
      const dt = Math.min(40, now - last);
      last = now;
      globalPulse += dt * 0.002;
      // slowly draw stroke
      strokeProgress += strokeVelocity * (dt/16);
      if(strokeProgress > 1){
        strokeProgress = 1;
        strokeVelocity *= 0.998; // tiny slow down once complete
      }

      // Clear with slight black fade for trails
      ctx.clearRect(0,0,canvas.width,canvas.height);

      // draw faint vignette
      const vg = ctx.createRadialGradient(cx, cy, Math.min(W,H)*0.08, cx, cy, Math.max(W,H)*0.8);
      vg.addColorStop(0, 'rgba(0,0,0,0)');
      vg.addColorStop(0.6, 'rgba(0,0,0,0.15)');
      vg.addColorStop(1, 'rgba(0,0,0,0.6)');
      ctx.fillStyle = vg;
      ctx.fillRect(0,0,canvas.width,canvas.height);

      // shift center a tiny bit for "camera" motion based on pulse
      const camShake = Math.sin(globalPulse * 0.9) * 3;
      ctx.save();
      ctx.translate(camShake, Math.cos(globalPulse*0.7)*2);

      // draw many particles (foreground glow)
      // Use 'lighter' composite to accumulate bright highlights
      ctx.globalCompositeOperation = 'lighter';

      for(let i=0;i<particles.length;i++){
        const p = particles[i];
        // animate around base
        const t = (now*0.001)*p.speed + p.offset;
        const wobble = Math.sin(t*6 + p.offset) * 8 * Math.sin((p.offset%50)/10 + globalPulse*0.6);
        const px = cx + p.baseX + Math.cos(t*3.3 + p.offset)*2 + wobble*0.3;
        const py = cy + p.baseY + Math.sin(t*3 + p.offset)*1.2;

        // hue cycles smoothly across full spectrum
        const baseHue = ((now*0.02) + (i / particles.length) * 360) % 360;
        const hue = (baseHue + p.hueOff + Math.sin(t*0.5)*15) % 360;
        const rgb = hslToRgb(hue, 1.0, 0.55);

        // draw core bright point
        drawGlowCircle(px, py, 1.4 * p.size, rgb, Math.max(0.4, p.alpha));

        // tiny bright dot
        ctx.beginPath();
        ctx.fillStyle = `rgba(${rgb.r},${rgb.g},${rgb.b},${0.9})`;
        ctx.arc(px, py, 0.9 * p.size, 0, Math.PI*2);
        ctx.fill();
      }

      // draw main stroke (animated drawing)
      // we draw the stroke in a series of overlapping lighter lines for glow
      const strokeLen = Math.floor(PATH_POINTS * strokeProgress);
      ctx.lineCap = 'round';
      ctx.lineJoin = 'round';

      // multiple passes with different widths & opacities to fake bloom
      const passes = [
        { width: 28, alpha: 0.04, spread: 10 },
        { width: 16, alpha: 0.07, spread: 6 },
        { width: 8,  alpha: 0.18, spread: 3 },
        { width: 3,  alpha: 0.95, spread: 0 }
      ];

      for(let pass of passes){
        ctx.beginPath();
        for(let i=0;i<strokeLen;i++){
          const p = heartPath[i];
          const x = cx + p.x;
          const y = cy + p.y;
          if(i===0) ctx.moveTo(x,y);
          else ctx.lineTo(x,y);
        // gradient along stroke using dynamic hue
        }
        const g = ctx.createLinearGradient(cx - baseScale*20, cy - baseScale*20, cx + baseScale*20, cy + baseScale*20);
        const hueShift = (performance.now()*0.02) % 360;
        // blend three stops to make RGB shimmer
        const c1 = hslToRgb((hueShift+0)%360, 1, 0.6);
        const c2 = hslToRgb((hueShift+120)%360, 1, 0.6);
        const c3 = hslToRgb((hueShift+240)%360, 1, 0.6);
        g.addColorStop(0, `rgba(${c1.r},${c1.g},${c1.b},${pass.alpha})`);
        g.addColorStop(0.5, `rgba(${c2.r},${c2.g},${c2.b},${pass.alpha})`);
        g.addColorStop(1, `rgba(${c3.r},${c3.g},${c3.b},${pass.alpha})`);
        ctx.strokeStyle = g;
        ctx.lineWidth = pass.width;
        ctx.stroke();
      }

      // small bright tip that "travels" along stroke when drawing
      if(strokeProgress < 1){
        const tipIdx = Math.max(0, strokeLen - 2);
        const tip = heartPath[tipIdx % PATH_POINTS];
        const tipX = cx + tip.x;
        const tipY = cy + tip.y;
        const hh = (performance.now()*0.06) % 360;
        const tipColor = hslToRgb(hh, 1, 0.6);
        // bright core
        ctx.globalCompositeOperation = 'lighter';
        drawGlowCircle(tipX, tipY, 2.8, tipColor, 1.3);
        ctx.beginPath();
        ctx.fillStyle = `rgba(${tipColor.r},${tipColor.g},${tipColor.b},1)`;
        ctx.arc(tipX, tipY, 2.2, 0, Math.PI*2);
        ctx.fill();
      } else {
        // when fully drawn, add subtle inner highlight points that travel
        const t2 = performance.now()*0.001;
        const movingIdx = Math.floor(((Math.sin(t2*0.6)+1)/2) * PATH_POINTS);
        const m = heartPath[movingIdx];
        const mx = cx + m.x;
        const my = cy + m.y;
        const c = hslToRgb((performance.now()*0.03)%360,1,0.6);
        drawGlowCircle(mx,my,3.6,c,1.1);
        ctx.beginPath();
        ctx.fillStyle = `rgba(${c.r},${c.g},${c.b},1)`;
        ctx.arc(mx,my,2.6,0,Math.PI*2);
        ctx.fill();
      }

      ctx.restore(); // restore camera translate

      // subtle dark overlay / vignette again on top for contrast
      ctx.globalCompositeOperation = 'source-over';
      ctx.fillStyle = 'rgba(0,0,0,0.02)';
      ctx.fillRect(0,0,canvas.width,canvas.height);

      requestAnimationFrame(loop);
    }

    requestAnimationFrame(loop);

    // adjust heartPath scale on resize
    window.addEventListener('resize', () => {
      const newScale = Math.min(window.innerWidth, window.innerHeight) / 48;
      for(let i=0;i<PATH_POINTS;i++){
        const t = (i / PATH_POINTS) * Math.PI*2;
        const p = heartXY(t, newScale);
        heartPath[i] = p;
      }
      // gently reposition particles' base positions
      for(let i=0;i<particles.length;i++){
        const idx = Math.floor(Math.random() * PATH_POINTS);
        const pos = heartPath[idx];
        particles[i].baseX = pos.x;
        particles[i].baseY = pos.y;
      }
    }, { passive:true });

  })();
  </script>
</body>
</html>
