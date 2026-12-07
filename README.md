<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#07090f" />
  <meta name="description" content="Mahammadali Aglodiya, full-stack developer and AI/ML enthusiast building web applications, computer vision pipelines and document intelligence tools." />
  <title>Mahammadali Aglodiya | Full-Stack Developer and AI/ML</title>
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='24' fill='%23ffb547'/%3E%3Ctext x='50' y='64' font-size='40' text-anchor='middle' font-family='monospace' font-weight='700' fill='%2307090f'%3ETC%3C/text%3E%3C/svg%3E" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400..800&amp;family=JetBrains+Mono:wght@400;500;700&amp;display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <script>document.documentElement.classList.add('js');</script>

  <style>
    /* =========================================================
       DESIGN TOKENS
       ========================================================= */
    :root {
      --bg: #07090f;
      --bg-2: #0c1019;
      --surface: rgba(255, 255, 255, .035);
      --surface-2: rgba(255, 255, 255, .065);
      --border: rgba(255, 255, 255, .09);
      --text: #eef0f6;
      --muted: #9aa3b8;
      --amber: #ffb547;
      --rose: #ff6b8a;
      --violet: #a98bff;
      --teal: #4fd1c5;
      --sky: #6cb8ff;
      --lime: #b5e36a;
      --grad: linear-gradient(120deg, #ffb547 0%, #ff6b8a 40%, #a98bff 72%, #4fd1c5 100%);
      --r-xl: 32px;
      --r-lg: 24px;
      --r-md: 18px;
      --font-display: "Bricolage Grotesque", system-ui, sans-serif;
      --font-mono: "JetBrains Mono", ui-monospace, Menlo, monospace;
      --ease: cubic-bezier(.2, .7, .2, 1);
    }

    /* =========================================================
       BASE
       ========================================================= */
    *, *::before, *::after { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 100px; background: var(--bg); color-scheme: dark; }
    body {
      margin: 0;
      position: relative;
      isolation: isolate;
      overflow-x: hidden;
      font-family: var(--font-display);
      font-size: 16px;
      line-height: 1.6;
      color: var(--text);
      background: var(--bg);
      -webkit-font-smoothing: antialiased;
    }
    img { display: block; max-width: 100%; }
    a { color: inherit; }
    p { margin: 0; color: var(--muted); }
    h1, h2, h3, h4 { margin: 0; line-height: 1.08; letter-spacing: -.025em; color: var(--text); }
    h2 { font-size: clamp(2.2rem, 4.6vw, 3.6rem); font-weight: 700; }
    :focus-visible { outline: 2px solid var(--amber); outline-offset: 3px; border-radius: 8px; }
    .container { width: min(1120px, 92vw); margin-inline: auto; }
    section { position: relative; padding: clamp(80px, 11vw, 136px) 0; }
    .mono { font-family: var(--font-mono); }
    .grad-text { background: var(--grad); -webkit-background-clip: text; background-clip: text; color: transparent; }

    /* Background: drifting colour blobs + subtle grain + pointer glow */
    .bg-layer { position: fixed; inset: 0; z-index: -2; overflow: hidden; pointer-events: none; }
    .blob { position: absolute; border-radius: 50%; filter: blur(100px); opacity: .32; animation: drift 24s ease-in-out infinite alternate; }
    .b1 { width: 560px; height: 560px; background: var(--amber); top: -160px; left: -140px; }
    .b2 { width: 520px; height: 520px; background: var(--violet); top: 28%; right: -180px; animation-duration: 30s; }
    .b3 { width: 460px; height: 460px; background: var(--teal); bottom: -180px; left: 28%; animation-duration: 27s; }
    @keyframes drift { to { transform: translate3d(60px, -50px, 0) scale(1.12); } }
    body::after {
      content: "";
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
      opacity: .045;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    }
    .cursor-glow {
      position: fixed;
      top: 0; left: 0;
      width: 520px; height: 520px;
      margin: -260px 0 0 -260px;
      border-radius: 50%;
      pointer-events: none;
      z-index: -1;
      opacity: 0;
      transition: opacity .5s;
      background: radial-gradient(circle, rgba(255, 181, 71, .12), rgba(169, 139, 255, .06) 40%, transparent 68%);
    }
    .cursor-glow.on { opacity: 1; }

    /* Scroll progress */
    .progress {
      position: fixed;
      top: 0; left: 0; right: 0;
      height: 3px;
      z-index: 100;
      transform-origin: 0 50%;
      transform: scaleX(0);
      background: var(--grad);
    }

    /* =========================================================
       NAV
       ========================================================= */
    .nav {
      position: fixed;
      top: 14px;
      left: 50%;
      transform: translateX(-50%);
      width: min(1120px, 94vw);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 8px 8px 8px 16px;
      border-radius: 999px;
      background: rgba(7, 9, 15, .6);
      border: 1px solid var(--border);
      -webkit-backdrop-filter: blur(18px) saturate(1.4);
      backdrop-filter: blur(18px) saturate(1.4);
      z-index: 60;
      transition: box-shadow .3s, background .3s, border-radius .3s;
    }
    .nav.scrolled { background: rgba(7, 9, 15, .9); box-shadow: 0 20px 50px -20px rgba(0, 0, 0, .7); }
    .brand { display: flex; align-items: center; gap: 10px; text-decoration: none; font-weight: 700; }
    .brand-mark {
      width: 34px; height: 34px;
      border-radius: 11px;
      display: grid; place-items: center;
      background: var(--grad);
      color: #07090f;
      font: 700 .78rem/1 var(--font-mono);
    }
    .nav-links { display: flex; gap: 2px; }
    .nav-links a {
      padding: 8px 13px;
      border-radius: 999px;
      text-decoration: none;
      color: var(--muted);
      font-size: .93rem;
      transition: color .2s, background .2s;
    }
    .nav-links a:hover, .nav-links a.active { color: var(--text); background: var(--surface-2); }
    .nav-right { display: flex; align-items: center; gap: 8px; }
    .menu-btn {
      display: none;
      width: 40px; height: 40px;
      border-radius: 50%;
      place-items: center;
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      cursor: pointer;
    }

    /* =========================================================
       BUTTONS
       ========================================================= */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 15px 24px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      font: 600 1rem/1 var(--font-display);
      text-decoration: none;
      cursor: pointer;
      transition: translate .3s var(--ease), box-shadow .3s, border-color .3s, background .3s;
    }
    .btn:hover { translate: 0 -2px; border-color: color-mix(in srgb, var(--amber) 60%, transparent); }
    .btn-primary { background: var(--grad); border-color: transparent; color: #0b0d12; }
    .btn-primary:hover { box-shadow: 0 18px 40px -14px rgba(255, 107, 138, .6); border-color: transparent; }
    .btn-sm { padding: 10px 16px; font-size: .9rem; }
    .actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 34px; }
    .socials { display: flex; gap: 10px; margin-top: 26px; }
    .social {
      width: 46px; height: 46px;
      display: grid; place-items: center;
      border-radius: 50%;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      text-decoration: none;
      font-size: 1.05rem;
      transition: translate .3s var(--ease), color .3s, border-color .3s;
    }
    .social:hover { translate: 0 -3px; color: var(--amber); border-color: var(--amber); }

    /* =========================================================
       ENTRANCE ANIMATIONS
       ========================================================= */
    @keyframes rise { from { opacity: 0; transform: translateY(26px); } to { opacity: 1; transform: none; } }
    .rise { animation: rise 1s var(--ease) backwards; animation-delay: var(--d, 0s); }
    .js .reveal:not(.in) { opacity: 0; }
    .js .reveal.in { animation: rise .9s var(--ease) backwards; animation-delay: var(--d, 0s); }

    /* =========================================================
       HERO
       ========================================================= */
    .hero { min-height: 100vh; display: flex; align-items: center; padding: 150px 0 80px; }
    .hero-grid { display: grid; grid-template-columns: 1.05fr .95fr; gap: clamp(40px, 5vw, 80px); align-items: center; }
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 8px 14px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface);
      font: 500 .85rem var(--font-mono);
      color: var(--muted);
    }
    .ping {
      width: 8px; height: 8px;
      border-radius: 50%;
      background: var(--lime);
      animation: ping 1.8s infinite;
    }
    @keyframes ping {
      0% { box-shadow: 0 0 0 0 rgba(181, 227, 106, .6); }
      70%, 100% { box-shadow: 0 0 0 10px rgba(181, 227, 106, 0); }
    }
    .name {
      margin-top: 24px;
      font-size: clamp(2.8rem, 6vw, 5.4rem);
      font-weight: 700;
      letter-spacing: -.04em;
      line-height: .95;
    }
    .name .word { display: block; }
    .ch {
      display: inline-block;
      opacity: 0;
      transform: translateY(.45em) rotate(5deg);
      animation: charIn .9s var(--ease) forwards;
      animation-delay: calc(var(--i) * 38ms + 180ms);
    }
    @keyframes charIn { to { opacity: 1; transform: none; } }
    .role {
      display: flex;
      align-items: center;
      min-height: 2.2em;
      margin: 22px 0 18px;
      font: 500 clamp(1rem, 2vw, 1.25rem) var(--font-mono);
    }
    .role .grad-text { background-size: 200% auto; animation: shine 6s linear infinite; }
    @keyframes shine { to { background-position: 200% center; } }
    .caret { width: 2px; height: 1.15em; margin-left: 4px; background: var(--amber); animation: blink 1s step-end infinite; }
    @keyframes blink { 50% { opacity: 0; } }
    .lede { max-width: 54ch; font-size: 1.12rem; }

    .stage { position: relative; }
    .viewport {
      margin: 0;
      padding: 14px;
      border-radius: var(--r-xl);
      background: linear-gradient(160deg, rgba(255, 255, 255, .07), rgba(255, 255, 255, .015));
      border: 1px solid var(--border);
      -webkit-backdrop-filter: blur(20px);
      backdrop-filter: blur(20px);
      box-shadow: 0 60px 100px -40px rgba(0, 0, 0, .8);
    }
    .tilt {
      transform: perspective(1100px) rotateX(var(--rx, 0deg)) rotateY(var(--ry, 0deg));
      transition: transform .5s var(--ease);
    }
    .vp-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 4px 6px 14px;
      font: 500 .8rem var(--font-mono);
      color: var(--muted);
    }
    .live { display: inline-flex; align-items: center; gap: 8px; color: var(--lime); }
    .live i { width: 7px; height: 7px; border-radius: 50%; background: var(--lime); animation: ping 1.8s infinite; }
    .scene {
      position: relative;
      aspect-ratio: 4 / 3.3;
      overflow: hidden;
      border-radius: var(--r-md);
      background-color: #0a0d14;
      background-image:
        linear-gradient(rgba(108, 184, 255, .08) 1px, transparent 1px),
        linear-gradient(90deg, rgba(108, 184, 255, .08) 1px, transparent 1px);
      background-size: 32px 32px;
    }
    .scene::before {
      content: "";
      position: absolute;
      inset: 0;
      background:
        radial-gradient(60% 50% at 28% 35%, rgba(79, 209, 197, .18), transparent 70%),
        radial-gradient(50% 45% at 78% 78%, rgba(255, 107, 138, .14), transparent 70%),
        radial-gradient(40% 40% at 70% 20%, rgba(169, 139, 255, .14), transparent 70%);
    }
    .scan-line {
      position: absolute;
      left: 0; right: 0; top: 0;
      height: 2px;
      z-index: 2;
      background: linear-gradient(90deg, transparent, var(--amber), transparent);
      box-shadow: 0 0 18px 2px rgba(255, 181, 71, .45);
      animation: scan 5s linear infinite;
    }
    @keyframes scan {
      0% { top: 0; opacity: 0; }
      8%, 92% { opacity: 1; }
      100% { top: 100%; opacity: 0; }
    }
    .box {
      position: absolute;
      border: 2px solid var(--c);
      border-radius: 8px;
      background: color-mix(in srgb, var(--c) 10%, transparent);
      box-shadow: 0 0 26px -6px var(--c);
      animation: detect 8s ease-in-out infinite both;
      animation-delay: var(--d);
    }
    .box span {
      position: absolute;
      left: -2px; top: -27px;
      padding: 5px 8px;
      border-radius: 6px;
      background: var(--c);
      color: #0b0d12;
      font: 700 .72rem/1 var(--font-mono);
      white-space: nowrap;
    }
    @keyframes detect {
      0%, 6% { opacity: 0; transform: scale(1.06); }
      14%, 72% { opacity: 1; transform: scale(1); }
      86%, 100% { opacity: 0; transform: scale(1); }
    }
    .box-a { top: 16%; left: 12%; width: 36%; height: 34%; --d: .6s; }
    .box-b { top: 52%; left: 56%; width: 30%; height: 28%; --d: 1.8s; }
    .box-c { top: 58%; left: 10%; width: 28%; height: 22%; --d: 3s; }
    .box-d { top: 12%; left: 60%; width: 26%; height: 20%; --d: 4.2s; }
    .legend { display: flex; flex-wrap: wrap; gap: 8px; padding: 14px 6px 4px; }
    .legend span {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 10px;
      border-radius: 999px;
      background: var(--surface-2);
      font: 500 .75rem var(--font-mono);
      color: var(--muted);
    }
    .legend i { width: 8px; height: 8px; border-radius: 50%; background: var(--c); }

    .chip-float {
      position: absolute;
      z-index: 3;
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px 16px;
      border-radius: 18px;
      background: rgba(12, 16, 25, .85);
      border: 1px solid var(--border);
      -webkit-backdrop-filter: blur(14px);
      backdrop-filter: blur(14px);
      box-shadow: 0 24px 50px -20px rgba(0, 0, 0, .7);
      animation: bob 6s ease-in-out infinite;
    }
    .chip-float i {
      width: 38px; height: 38px;
      display: grid; place-items: center;
      border-radius: 12px;
      background: var(--grad);
      color: #0b0d12;
    }
    .chip-float b { display: block; font-size: .95rem; font-weight: 600; }
    .chip-float small { font: 500 .75rem var(--font-mono); color: var(--muted); }
    .f1 { top: -22px; left: -30px; }
    .f2 { bottom: -24px; right: -18px; animation-delay: -3s; }
    @keyframes bob { 50% { transform: translateY(-12px); } }

    /* =========================================================
       TICKER
       ========================================================= */
    .ticker {
      overflow: hidden;
      padding: 24px 0;
      border-block: 1px solid var(--border);
      background: var(--surface);
      -webkit-mask-image: linear-gradient(90deg, transparent, #000 12%, #000 88%, transparent);
      mask-image: linear-gradient(90deg, transparent, #000 12%, #000 88%, transparent);
    }
    .ticker-track { display: flex; width: max-content; animation: ticker 40s linear infinite; }
    .ticker-group { display: flex; gap: 0; flex-shrink: 0; }
    .ticker-item {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      padding-right: 56px;
      font: 600 1.15rem var(--font-display);
      color: var(--muted);
      white-space: nowrap;
    }
    .ticker-item i { color: var(--c); font-size: 1.1rem; }
    @keyframes ticker { to { transform: translateX(-50%); } }

    /* =========================================================
       STATS BENTO
       ========================================================= */
    .kpis { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }
    .kpi {
      position: relative;
      overflow: hidden;
      padding: 26px;
      border-radius: var(--r-lg);
      background: var(--surface);
      border: 1px solid var(--border);
    }
    .kpi::before {
      content: "";
      position: absolute;
      width: 170px; height: 170px;
      right: -60px; top: -60px;
      border-radius: 50%;
      background: var(--c);
      filter: blur(60px);
      opacity: .32;
      transition: opacity .4s;
    }
    .kpi:hover::before { opacity: .6; }
    .kpi > i { position: relative; font-size: 1.2rem; color: var(--c); }
    .kpi-num {
      position: relative;
      display: block;
      margin-top: 24px;
      font-size: clamp(2.6rem, 4.6vw, 3.6rem);
      font-weight: 700;
      line-height: 1;
      letter-spacing: -.04em;
      color: var(--text);
    }
    .kpi p { position: relative; margin-top: 8px; font-size: .95rem; }

    /* =========================================================
       SECTION HEAD
       ========================================================= */
    .sec-head { max-width: 680px; margin-bottom: 56px; }
    .sec-head p { margin-top: 14px; font-size: 1.12rem; }

    /* =========================================================
       ABOUT
       ========================================================= */
    .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: clamp(48px, 7vw, 96px); align-items: center; }
    .about-grid h2 { margin-bottom: 24px; }
    .lead { font-size: 1.2rem; color: var(--text); }
    .about-grid p + p { margin-top: 16px; }
    .layers { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-top: 34px; }
    .layer {
      padding: 18px;
      border-radius: var(--r-md);
      background: var(--surface);
      border: 1px solid var(--border);
      transition: translate .4s var(--ease), border-color .3s;
    }
    .layer:hover { translate: 0 -3px; border-color: var(--c); }
    .layer:last-child { grid-column: span 2; }
    .layer i {
      width: 40px; height: 40px;
      display: grid; place-items: center;
      margin-bottom: 12px;
      border-radius: 12px;
      color: var(--c);
      background: color-mix(in srgb, var(--c) 14%, transparent);
    }
    .layer h4 { font-size: 1.02rem; margin-bottom: 4px; }
    .layer p { font-size: .88rem; }

    .console {
      background: #080a10;
      border: 1px solid var(--border);
      border-radius: var(--r-lg);
      overflow: hidden;
      box-shadow: 0 50px 90px -40px rgba(0, 0, 0, .9);
    }
    .console-bar {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 13px 16px;
      background: var(--surface-2);
      border-bottom: 1px solid var(--border);
      font: 500 .8rem var(--font-mono);
      color: var(--muted);
    }
    .d { width: 11px; height: 11px; border-radius: 50%; }
    .d1 { background: var(--rose); }
    .d2 { background: var(--amber); }
    .d3 { background: var(--lime); }
    .console-bar b { margin-left: 12px; font-weight: 500; }
    .code { padding: 22px 24px 26px; font: 500 .92rem/1.9 var(--font-mono); color: var(--text); overflow-x: auto; }
    .ln { display: block; white-space: pre; }
    .tk-k { color: var(--sky); }
    .tk-s { color: var(--amber); }
    .js .console:not(.in) .ln { opacity: 0; }
    .js .console.in .ln { animation: lineIn .6s var(--ease) both; animation-delay: calc(var(--i) * 110ms); }
    @keyframes lineIn { from { opacity: 0; transform: translateX(-10px); } to { opacity: 1; transform: none; } }

    /* =========================================================
       TECH TILES (filterable)
       ========================================================= */
    .tabs { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 28px; }
    .tab {
      padding: 10px 16px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--muted);
      font: 500 .92rem var(--font-display);
      cursor: pointer;
      transition: color .3s, background .3s, border-color .3s;
    }
    .tab:hover { color: var(--text); }
    .tab[aria-selected="true"] { background: var(--text); color: var(--bg); border-color: transparent; }
    .tile-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; }
    .tile {
      display: flex;
      align-items: center;
      gap: 14px;
      padding: 18px;
      border-radius: var(--r-md);
      background: var(--surface);
      border: 1px solid var(--border);
      transition: translate .4s var(--ease), border-color .3s, background .3s;
    }
    .tile:hover { translate: 0 -3px; border-color: var(--c); background: var(--surface-2); }
    .tile[hidden] { display: none; }
    .tile.pop { animation: pop .5s var(--ease) backwards; }
    @keyframes pop { from { opacity: 0; transform: translateY(12px) scale(.97); } }
    .tile i {
      flex-shrink: 0;
      width: 46px; height: 46px;
      display: grid; place-items: center;
      border-radius: 14px;
      font-size: 1.2rem;
      color: var(--c);
      background: color-mix(in srgb, var(--c) 14%, transparent);
    }
    .tile b { display: block; font-size: 1rem; font-weight: 600; }
    .tile small { display: block; font: 500 .76rem var(--font-mono); color: var(--muted); }

    /* =========================================================
       WORK (bento)
       ========================================================= */
    .bento { display: grid; grid-template-columns: repeat(6, 1fr); gap: 18px; }
    .feature { grid-column: span 4; }
    .side { grid-column: span 2; }
    .wide { grid-column: span 3; }
    .manage { grid-column: span 3; }
    .project {
      position: relative;
      overflow: hidden;
      padding: clamp(24px, 3vw, 36px);
      border-radius: var(--r-lg);
      background: var(--surface);
      border: 1px solid var(--border);
      transition: translate .5s var(--ease), border-color .4s, background .4s;
    }
    .project:hover {
      translate: 0 -4px;
      border-color: color-mix(in srgb, var(--accent) 50%, transparent);
      background: var(--surface-2);
    }
    .spot::after {
      content: "";
      position: absolute;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      opacity: 0;
      transition: opacity .4s;
      background: radial-gradient(420px circle at var(--mx, 50%) var(--my, 0%), color-mix(in srgb, var(--accent) 16%, transparent), transparent 70%);
    }
    .spot:hover::after { opacity: 1; }
    .spot > * { position: relative; z-index: 1; }
    .p-head { display: flex; align-items: center; gap: 16px; margin-bottom: 18px; }
    .p-icon {
      flex-shrink: 0;
      width: 54px; height: 54px;
      display: grid; place-items: center;
      border-radius: 16px;
      font-size: 1.35rem;
      color: var(--accent);
      background: color-mix(in srgb, var(--accent) 14%, transparent);
      border: 1px solid color-mix(in srgb, var(--accent) 35%, transparent);
    }
    .p-head h3 { font-size: 1.55rem; }
    .p-sub { margin-top: 4px; font: 500 .85rem var(--font-mono); color: var(--accent); }
    .p-list { list-style: none; margin: 20px 0 0; padding: 0; display: grid; gap: 10px; }
    .p-list li { position: relative; padding-left: 22px; color: var(--muted); }
    .p-list li::before {
      content: "";
      position: absolute;
      left: 0; top: .62em;
      width: 8px; height: 8px;
      border-radius: 3px;
      background: var(--accent);
    }
    .tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 22px; }
    .tag { padding: 5px 11px; border-radius: 999px; border: 1px solid var(--border); font: 500 .75rem var(--font-mono); color: var(--muted); }
    .pipe {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin-top: 26px;
      padding: 18px;
      border-radius: var(--r-md);
      background: rgba(5, 7, 12, .7);
      border: 1px dashed var(--border);
    }
    .node {
      padding: 9px 13px;
      border-radius: 10px;
      background: var(--surface-2);
      border: 1px solid var(--border);
      font: 500 .82rem var(--font-mono);
      color: var(--text);
    }
    .flow {
      display: block;
      width: 34px; height: 2px;
      background: repeating-linear-gradient(90deg, var(--accent) 0 6px, transparent 6px 10px);
      background-size: 40px 2px;
      animation: flow 1s linear infinite;
    }
    @keyframes flow { to { background-position: 40px 0; } }
    .row-list { list-style: none; margin: 20px 0 0; padding: 0; }
    .row {
      display: grid;
      grid-template-columns: auto 1fr;
      gap: 16px;
      padding: 18px 0;
      border-top: 1px solid var(--border);
    }
    .row:first-child { border-top: 0; padding-top: 4px; }
    .row > i { margin-top: 3px; width: 1.3em; text-align: center; font-size: 1.15rem; color: var(--c); }
    .row h4 { font-size: 1.05rem; margin-bottom: 4px; }
    .row p { font-size: .92rem; margin-bottom: 8px; }
    .row .mono { font-size: .74rem; color: var(--c); }

    /* =========================================================
       EXPERIENCE
       ========================================================= */
    .timeline { position: relative; max-width: 860px; padding-left: 40px; }
    .timeline::before {
      content: "";
      position: absolute;
      left: 8px; top: 10px; bottom: 10px;
      width: 2px;
      border-radius: 2px;
      background: var(--border);
    }
    .timeline-fill {
      position: absolute;
      left: 8px; top: 10px; bottom: 10px;
      width: 2px;
      border-radius: 2px;
      background: var(--grad);
      transform-origin: top;
      transform: scaleY(var(--p, 0));
    }
    .job { position: relative; }
    .dot {
      position: absolute;
      left: -40px; top: 8px;
      width: 18px; height: 18px;
      border-radius: 50%;
      background: var(--bg);
      border: 2px solid var(--amber);
      box-shadow: 0 0 0 6px var(--bg), 0 0 24px rgba(255, 181, 71, .5);
    }
    .job h3 { font-size: 1.5rem; margin-bottom: 8px; }
    .meta { display: flex; flex-wrap: wrap; gap: 6px 16px; font-size: .9rem; color: var(--muted); }
    .meta .mono:first-child { color: var(--teal); }
    .meta .mono:last-child { color: var(--amber); }
    .p-list.job-list li::before { background: var(--amber); }

    .edu { margin-top: 90px; }
    .edu h3 { font-size: 1.6rem; margin-bottom: 28px; }
    .edu-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
    .edu-item {
      padding: 26px;
      border-radius: var(--r-lg);
      background: var(--surface);
      border: 1px solid var(--border);
      border-top: 3px solid var(--c);
    }
    .edu-item h4 { font-size: 1.15rem; margin-bottom: 8px; }
    .edu-item p { font-size: .95rem; }
    .edu-item span { display: inline-block; margin-top: 14px; padding: 5px 11px; border-radius: 999px; background: color-mix(in srgb, var(--c) 14%, transparent); font: 500 .8rem var(--font-mono); color: var(--c); }

    /* =========================================================
       GITHUB
       ========================================================= */
    .gh-grid { display: grid; grid-template-columns: .8fr 1.2fr; gap: 24px; align-items: start; }
    .gh-stats { display: grid; gap: 14px; }
    .gh-stat {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 24px 26px;
      border-radius: var(--r-lg);
      background: var(--surface);
      border: 1px solid var(--border);
      text-decoration: none;
      transition: translate .4s var(--ease), border-color .3s;
    }
    .gh-stat:hover { translate: 0 -3px; border-color: var(--c); }
    .gh-stat strong { display: block; font-size: 2.4rem; line-height: 1; letter-spacing: -.03em; color: var(--c); }
    .gh-stat p { margin-top: 8px; font-size: .95rem; }
    .gh-stat > i { font-size: 1.5rem; color: var(--c); opacity: .75; }
    .gh-cards { display: grid; gap: 18px; }
    .gh-cards img { width: 100%; height: auto; border-radius: var(--r-lg); border: 1px solid var(--border); }

    /* =========================================================
       CONTACT
       ========================================================= */
    .contact-card {
      position: relative;
      overflow: hidden;
      padding: clamp(36px, 6vw, 80px);
      border-radius: var(--r-xl);
      background: var(--bg-2);
    }
    .contact-card::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: inherit;
      padding: 1px;
      background: var(--grad);
      -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;
      opacity: .7;
      pointer-events: none;
    }
    .contact-card::after {
      content: "";
      position: absolute;
      width: 420px; height: 420px;
      right: -120px; bottom: -180px;
      border-radius: 50%;
      background: var(--violet);
      filter: blur(120px);
      opacity: .25;
      pointer-events: none;
    }
    .contact-card > * { position: relative; z-index: 1; }
    .contact-card h2 { font-size: clamp(2.6rem, 6vw, 4.6rem); max-width: 14ch; margin-bottom: 22px; }
    .contact-card > p { font-size: 1.15rem; max-width: 52ch; }
    .contact-card .mono { margin-top: 28px; font-size: .95rem; color: var(--teal); }

    /* =========================================================
       FOOTER, TOAST, BACK TO TOP
       ========================================================= */
    .footer { padding: 36px 0; border-top: 1px solid var(--border); font-size: .92rem; }
    .footer .container { display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center; }
    .footer a { color: var(--muted); text-decoration: none; }
    .footer a:hover { color: var(--amber); }

    .toast {
      position: fixed;
      left: 50%;
      bottom: 26px;
      z-index: 90;
      padding: 13px 20px;
      border-radius: 14px;
      background: var(--text);
      color: var(--bg);
      font: 500 .9rem var(--font-mono);
      transform: translate(-50%, 160%);
      transition: transform .5s var(--ease);
    }
    .toast.show { transform: translate(-50%, 0); }

    .to-top {
      position: fixed;
      right: 20px;
      bottom: 20px;
      z-index: 80;
      width: 48px; height: 48px;
      display: grid; place-items: center;
      border-radius: 50%;
      background: var(--grad);
      color: #0b0d12;
      text-decoration: none;
      opacity: 0;
      pointer-events: none;
      translate: 0 14px;
      transition: opacity .3s, translate .3s var(--ease);
    }
    .to-top.show { opacity: 1; pointer-events: auto; translate: 0 0; }

    /* =========================================================
       RESPONSIVE
       ========================================================= */
    @media (max-width: 1024px) {
      .kpis { grid-template-columns: repeat(2, 1fr); }
      .tile-grid { grid-template-columns: repeat(3, 1fr); }
    }
    @media (max-width: 900px) {
      .nav-links { display: none; }
      .menu-btn { display: grid; }
      .nav.open { border-radius: 24px; flex-wrap: wrap; }
      .nav.open .nav-links { display: flex; flex-direction: column; order: 3; width: 100%; padding: 8px 0 4px; }
      .nav.open .nav-links a { padding: 12px 14px; }
      .hero { padding-top: 130px; }
      .hero-grid, .about-grid, .gh-grid { grid-template-columns: 1fr; }
      .stage { margin-top: 30px; }
      .f1 { left: 10px; }
      .f2 { right: 10px; }
      .bento { grid-template-columns: 1fr; }
      .feature, .side, .wide, .manage { grid-column: auto; }
      .timeline { padding-left: 34px; }
    }
    @media (max-width: 640px) {
      .kpis, .edu-grid { grid-template-columns: 1fr; }
      .tile-grid { grid-template-columns: 1fr 1fr; }
      .layers { grid-template-columns: 1fr; }
      .layer:last-child { grid-column: auto; }
      .pipe { gap: 8px; }
      .btn-primary.btn-sm { display: none; }
    }

    /* =========================================================
       REDUCED MOTION
       ========================================================= */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: .01ms !important;
        scroll-behavior: auto !important;
      }
      .blob, .ticker-track, .chip-float, .scan-line, .box, .caret, .flow, .ping, .live i { animation: none !important; }
      .box { opacity: 1; }
      .scan-line { display: none; }
      .ch, .rise, .js .reveal:not(.in) { opacity: 1; transform: none; }
      .js .console:not(.in) .ln { opacity: 1; }
      .tilt { transform: none !important; }
      .cursor-glow { display: none; }
    }
  </style>
</head>
<body>

  <!-- Background layers -->
  <div class="bg-layer" aria-hidden="true">
    <div class="blob b1"></div>
    <div class="blob b2"></div>
    <div class="blob b3"></div>
  </div>
  <div class="cursor-glow" id="cursor-glow" aria-hidden="true"></div>
  <div class="progress" aria-hidden="true"></div>

  <!-- ===================== NAV ===================== -->
  <header class="nav" id="top">
    <a class="brand" href="#home" aria-label="The Tom Codes, back to top">
      <span class="brand-mark" aria-hidden="true">TC</span>
      <span>The Tom Codes</span>
    </a>
    <nav class="nav-links" id="nav-links" aria-label="Main">
      <a href="#about">About</a>
      <a href="#stack">Stack</a>
      <a href="#work">Work</a>
      <a href="#experience">Experience</a>
      <a href="#github">GitHub</a>
    </nav>
    <div class="nav-right">
      <a class="btn btn-primary btn-sm" href="#contact">Contact</a>
      <button class="menu-btn" id="menu-btn" type="button" aria-label="Open menu" aria-expanded="false" aria-controls="nav-links">
        <i class="fa-solid fa-bars"></i>
      </button>
    </div>
  </header>

  <main>

    <!-- ===================== HERO ===================== -->
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div>
          <span class="badge rise" style="--d:.05s"><span class="ping" aria-hidden="true"></span>Open to opportunities</span>
          <h1 class="name" id="name">Mahammadali Aglodiya</h1>
          <p class="role rise" style="--d:.9s"><span class="grad-text" id="typed"></span><span class="caret" aria-hidden="true"></span></p>
          <p class="lede rise" style="--d:1.05s">Full-stack developer and AI/ML enthusiast. I turn ideas into practical, user-friendly applications across interfaces, APIs, databases and AI-powered workflows.</p>
          <div class="actions rise" style="--d:1.2s">
            <a class="btn btn-primary" href="mailto:mohammadaliaglodiya51@gmail.com"><i class="fa-solid fa-envelope"></i>Email me</a>
            <a class="btn" href="#work"><i class="fa-solid fa-arrow-down"></i>See my work</a>
          </div>
          <div class="socials rise" style="--d:1.35s">
            <a class="social" href="https://github.com/TheTomCodes" target="_blank" rel="noopener" aria-label="GitHub profile"><i class="fa-brands fa-github"></i></a>
            <a class="social" href="mailto:mohammadaliaglodiya51@gmail.com" aria-label="Email"><i class="fa-solid fa-envelope"></i></a>
          </div>
        </div>

        <div class="stage rise" style="--d:.45s">
          <div class="chip-float f1">
            <i class="fa-solid fa-eye"></i>
            <span><b>YOLOv8</b><small>4 objects detected</small></span>
          </div>
          <div class="chip-float f2">
            <i class="fa-solid fa-gem"></i>
            <span><b>Gemini</b><small>Key fields extracted</small></span>
          </div>

          <figure class="viewport tilt" id="hero-viewport">
            <div class="vp-top">
              <span>scan_01.tif</span>
              <span class="live"><i></i>live</span>
            </div>
            <div class="scene" aria-hidden="true">
              <div class="scan-line"></div>
              <div class="box box-a" style="--c:var(--amber)"><span>tumour 0.97</span></div>
              <div class="box box-b" style="--c:var(--teal)"><span>building 0.94</span></div>
              <div class="box box-c" style="--c:var(--rose)"><span>document 0.99</span></div>
              <div class="box box-d" style="--c:var(--sky)"><span>vehicle 0.88</span></div>
            </div>
            <figcaption class="legend">
              <span style="--c:var(--amber)"><i></i>Brain scans</span>
              <span style="--c:var(--teal)"><i></i>Satellite</span>
              <span style="--c:var(--rose)"><i></i>Documents</span>
              <span style="--c:var(--sky)"><i></i>Traffic</span>
            </figcaption>
          </figure>
        </div>
      </div>
    </section>

    <!-- ===================== TICKER ===================== -->
    <div class="ticker" aria-hidden="true">
      <div class="ticker-track">
        <div class="ticker-group">
          <span class="ticker-item" style="--c:var(--amber)"><i class="fa-brands fa-python"></i>Python</span>
          <span class="ticker-item" style="--c:var(--sky)"><i class="fa-brands fa-react"></i>React</span>
          <span class="ticker-item" style="--c:var(--teal)"><i class="fa-solid fa-bolt"></i>FastAPI</span>
          <span class="ticker-item" style="--c:var(--violet)"><i class="fa-brands fa-php"></i>PHP</span>
          <span class="ticker-item" style="--c:var(--rose)"><i class="fa-solid fa-table"></i>PostgreSQL</span>
          <span class="ticker-item" style="--c:var(--lime)"><i class="fa-solid fa-eye"></i>YOLOv8</span>
          <span class="ticker-item" style="--c:var(--amber)"><i class="fa-solid fa-flask"></i>Flask</span>
          <span class="ticker-item" style="--c:var(--sky)"><i class="fa-solid fa-camera"></i>OpenCV</span>
          <span class="ticker-item" style="--c:var(--teal)"><i class="fa-solid fa-gem"></i>Gemini API</span>
          <span class="ticker-item" style="--c:var(--violet)"><i class="fa-solid fa-map-location-dot"></i>Leaflet.js</span>
          <span class="ticker-item" style="--c:var(--rose)"><i class="fa-solid fa-key"></i>JWT</span>
          <span class="ticker-item" style="--c:var(--lime)"><i class="fa-solid fa-wind"></i>Tailwind</span>
        </div>
        <div class="ticker-group">
          <span class="ticker-item" style="--c:var(--amber)"><i class="fa-brands fa-python"></i>Python</span>
          <span class="ticker-item" style="--c:var(--sky)"><i class="fa-brands fa-react"></i>React</span>
          <span class="ticker-item" style="--c:var(--teal)"><i class="fa-solid fa-bolt"></i>FastAPI</span>
          <span class="ticker-item" style="--c:var(--violet)"><i class="fa-brands fa-php"></i>PHP</span>
          <span class="ticker-item" style="--c:var(--rose)"><i class="fa-solid fa-table"></i>PostgreSQL</span>
          <span class="ticker-item" style="--c:var(--lime)"><i class="fa-solid fa-eye"></i>YOLOv8</span>
          <span class="ticker-item" style="--c:var(--amber)"><i class="fa-solid fa-flask"></i>Flask</span>
          <span class="ticker-item" style="--c:var(--sky)"><i class="fa-solid fa-camera"></i>OpenCV</span>
          <span class="ticker-item" style="--c:var(--teal)"><i class="fa-solid fa-gem"></i>Gemini API</span>
          <span class="ticker-item" style="--c:var(--violet)"><i class="fa-solid fa-map-location-dot"></i>Leaflet.js</span>
          <span class="ticker-item" style="--c:var(--rose)"><i class="fa-solid fa-key"></i>JWT</span>
          <span class="ticker-item" style="--c:var(--lime)"><i class="fa-solid fa-wind"></i>Tailwind</span>
        </div>
      </div>
    </div>

    <!-- ===================== KPIs ===================== -->
    <section class="stats-section" aria-label="Highlights" style="padding-top:clamp(56px,8vw,96px)">
      <div class="container kpis">
        <div class="kpi reveal" style="--c:var(--amber); --d:0s">
          <i class="fa-solid fa-layer-group"></i>
          <span class="kpi-num count" data-to="7">0</span>
          <p>Projects built across AI, full-stack and management systems</p>
        </div>
        <div class="kpi reveal" style="--c:var(--teal); --d:.1s">
          <i class="fa-solid fa-brain"></i>
          <span class="kpi-num count" data-to="3">0</span>
          <p>AI systems: computer vision, OCR and LLM document understanding</p>
        </div>
        <div class="kpi reveal" style="--c:var(--rose); --d:.2s">
          <i class="fa-solid fa-briefcase"></i>
          <span class="kpi-num count" data-to="3">0</span>
          <p>Months as a Python Developer Intern at BISAG-N</p>
        </div>
        <div class="kpi reveal" style="--c:var(--violet); --d:.3s">
          <i class="fa-brands fa-github"></i>
          <span class="kpi-num" id="gh-followers-kpi">&mdash;</span>
          <p>GitHub followers, live from the GitHub API</p>
        </div>
      </div>
    </section>

    <!-- ===================== ABOUT ===================== -->
    <section id="about">
      <div class="container about-grid">
        <div>
          <h2 class="reveal">Ideas in, working products out.</h2>
          <p class="lead reveal" style="--d:.1s">My hands-on work includes a 3-month Python Developer internship at BISAG-N, Gandhinagar, where I built satellite-image object detection and backend APIs.</p>
          <p class="reveal" style="--d:.2s">I've also built YOLOv8 computer vision systems, OCR-based document processing and LLM-powered document understanding with the Google Gemini API.</p>

          <div class="layers">
            <div class="layer reveal" style="--c:var(--sky); --d:.1s">
              <i class="fa-solid fa-palette"></i>
              <h4>Frontend</h4>
              <p>Responsive interfaces in React, Tailwind and Bootstrap.</p>
            </div>
            <div class="layer reveal" style="--c:var(--teal); --d:.18s">
              <i class="fa-solid fa-server"></i>
              <h4>Backend APIs</h4>
              <p>REST services with FastAPI and Flask, secured with JWT.</p>
            </div>
            <div class="layer reveal" style="--c:var(--violet); --d:.26s">
              <i class="fa-solid fa-database"></i>
              <h4>Database</h4>
              <p>Relational data with MySQL, PostgreSQL and SQLAlchemy.</p>
            </div>
            <div class="layer reveal" style="--c:var(--rose); --d:.34s">
              <i class="fa-solid fa-brain"></i>
              <h4>AI and ML</h4>
              <p>YOLOv8 vision, OCR and Gemini document understanding.</p>
            </div>
            <div class="layer reveal" style="--c:var(--amber); --d:.42s">
              <i class="fa-solid fa-rocket"></i>
              <h4>Useful product</h4>
              <p>Complete apps that solve real workflows from start to finish.</p>
            </div>
          </div>
        </div>

        <div class="console reveal" id="console">
          <div class="console-bar" aria-hidden="true">
            <span class="d d1"></span><span class="d d2"></span><span class="d d3"></span>
            <b>profile.json</b>
          </div>
          <div class="code">
            <span class="ln" style="--i:0">{</span>
            <span class="ln" style="--i:1">  <span class="tk-k">"name"</span>: <span class="tk-s">"Mahammadali Aglodiya"</span>,</span>
            <span class="ln" style="--i:2">  <span class="tk-k">"role"</span>: <span class="tk-s">"Full-Stack Developer"</span>,</span>
            <span class="ln" style="--i:3">  <span class="tk-k">"interest"</span>: <span class="tk-s">"AI / ML Engineering"</span>,</span>
            <span class="ln" style="--i:4">  <span class="tk-k">"languages"</span>: <span class="tk-s">["Python", "PHP", "JavaScript"]</span>,</span>
            <span class="ln" style="--i:5">  <span class="tk-k">"frontend"</span>: <span class="tk-s">["React", "Tailwind CSS", "Bootstrap"]</span>,</span>
            <span class="ln" style="--i:6">  <span class="tk-k">"backend"</span>: <span class="tk-s">["FastAPI", "Flask", "SQLAlchemy"]</span>,</span>
            <span class="ln" style="--i:7">  <span class="tk-k">"data"</span>: <span class="tk-s">["MySQL", "PostgreSQL"]</span>,</span>
            <span class="ln" style="--i:8">  <span class="tk-k">"experience"</span>: <span class="tk-s">"BISAG-N, 3 months"</span>,</span>
            <span class="ln" style="--i:9">  <span class="tk-k">"status"</span>: <span class="tk-s">"open to opportunities"</span></span>
            <span class="ln" style="--i:10">}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================== STACK ===================== -->
    <section id="stack">
      <div class="container">
        <header class="sec-head reveal">
          <h2>Tools I reach for</h2>
          <p>From pixel-level interfaces to model inference, these are the tools behind my projects.</p>
        </header>

        <div class="tabs reveal" role="tablist" aria-label="Filter tools by category">
          <button class="tab" role="tab" aria-selected="true" data-filter="all">All</button>
          <button class="tab" role="tab" aria-selected="false" data-filter="languages">Languages</button>
          <button class="tab" role="tab" aria-selected="false" data-filter="frontend">Frontend</button>
          <button class="tab" role="tab" aria-selected="false" data-filter="backend">Backend</button>
          <button class="tab" role="tab" aria-selected="false" data-filter="data">Data</button>
          <button class="tab" role="tab" aria-selected="false" data-filter="ai">AI and vision</button>
          <button class="tab" role="tab" aria-selected="false" data-filter="tools">Tools</button>
        </div>

        <div class="tile-grid">
          <div class="tile" data-cat="languages" style="--c:var(--amber)"><i class="fa-brands fa-python"></i><span><b>Python</b><small>Backend and AI</small></span></div>
          <div class="tile" data-cat="languages" style="--c:var(--amber)"><i class="fa-brands fa-php"></i><span><b>PHP</b><small>Web applications</small></span></div>
          <div class="tile" data-cat="languages" style="--c:var(--amber)"><i class="fa-brands fa-js"></i><span><b>JavaScript</b><small>Interactivity</small></span></div>
          <div class="tile" data-cat="languages" style="--c:var(--amber)"><i class="fa-brands fa-html5"></i><span><b>HTML5</b><small>Structure</small></span></div>
          <div class="tile" data-cat="languages" style="--c:var(--amber)"><i class="fa-brands fa-css3-alt"></i><span><b>CSS3</b><small>Styling</small></span></div>

          <div class="tile" data-cat="frontend" style="--c:var(--sky)"><i class="fa-brands fa-react"></i><span><b>React</b><small>UI dashboards</small></span></div>
          <div class="tile" data-cat="frontend" style="--c:var(--sky)"><i class="fa-solid fa-wind"></i><span><b>Tailwind CSS</b><small>Utility styling</small></span></div>
          <div class="tile" data-cat="frontend" style="--c:var(--sky)"><i class="fa-brands fa-bootstrap"></i><span><b>Bootstrap</b><small>Responsive layouts</small></span></div>
          <div class="tile" data-cat="frontend" style="--c:var(--sky)"><i class="fa-solid fa-map-location-dot"></i><span><b>Leaflet.js</b><small>Maps and GIS</small></span></div>

          <div class="tile" data-cat="backend" style="--c:var(--teal)"><i class="fa-solid fa-bolt"></i><span><b>FastAPI</b><small>Async APIs</small></span></div>
          <div class="tile" data-cat="backend" style="--c:var(--teal)"><i class="fa-solid fa-flask"></i><span><b>Flask</b><small>Lightweight services</small></span></div>
          <div class="tile" data-cat="backend" style="--c:var(--teal)"><i class="fa-solid fa-layer-group"></i><span><b>SQLAlchemy</b><small>ORM</small></span></div>
          <div class="tile" data-cat="backend" style="--c:var(--teal)"><i class="fa-solid fa-key"></i><span><b>JWT</b><small>Authentication</small></span></div>
          <div class="tile" data-cat="backend" style="--c:var(--teal)"><i class="fa-brands fa-wordpress"></i><span><b>WordPress</b><small>Content sites</small></span></div>

          <div class="tile" data-cat="data" style="--c:var(--violet)"><i class="fa-solid fa-database"></i><span><b>MySQL</b><small>Relational database</small></span></div>
          <div class="tile" data-cat="data" style="--c:var(--violet)"><i class="fa-solid fa-table"></i><span><b>PostgreSQL</b><small>Relational database</small></span></div>

          <div class="tile" data-cat="ai" style="--c:var(--rose)"><i class="fa-solid fa-eye"></i><span><b>YOLOv8</b><small>Object detection</small></span></div>
          <div class="tile" data-cat="ai" style="--c:var(--rose)"><i class="fa-solid fa-camera"></i><span><b>OpenCV</b><small>Image processing</small></span></div>
          <div class="tile" data-cat="ai" style="--c:var(--rose)"><i class="fa-solid fa-file-lines"></i><span><b>Tesseract OCR</b><small>Text recognition</small></span></div>
          <div class="tile" data-cat="ai" style="--c:var(--rose)"><i class="fa-solid fa-gem"></i><span><b>Google Gemini</b><small>LLM extraction</small></span></div>

          <div class="tile" data-cat="tools" style="--c:var(--lime)"><i class="fa-brands fa-git-alt"></i><span><b>Git</b><small>Version control</small></span></div>
          <div class="tile" data-cat="tools" style="--c:var(--lime)"><i class="fa-brands fa-github"></i><span><b>GitHub</b><small>Hosting and Pages</small></span></div>
          <div class="tile" data-cat="tools" style="--c:var(--lime)"><i class="fa-solid fa-code"></i><span><b>VS Code</b><small>Editor</small></span></div>
          <div class="tile" data-cat="tools" style="--c:var(--lime)"><i class="fa-solid fa-book"></i><span><b>Jupyter</b><small>Notebooks</small></span></div>
          <div class="tile" data-cat="tools" style="--c:var(--lime)"><i class="fa-solid fa-server"></i><span><b>XAMPP</b><small>Local servers</small></span></div>
        </div>
      </div>
    </section>

    <!-- ===================== WORK ===================== -->
    <section id="work">
      <div class="container">
        <header class="sec-head reveal">
          <h2>Selected work</h2>
          <p>AI, computer vision, document automation and full-stack systems.</p>
        </header>

        <div class="bento">
          <article class="project spot tilt feature reveal" style="--accent:var(--amber)">
            <div class="p-head">
              <span class="p-icon"><i class="fa-solid fa-brain"></i></span>
              <div>
                <h3>NeuroScan AI</h3>
                <p class="p-sub">Brain tumour detection platform</p>
              </div>
            </div>
            <p>A full-stack medical imaging project for brain tumour detection and classification, with scan analysis, patient records and analytics.</p>
            <ul class="p-list">
              <li>React dashboard for scan analysis, patient records and analytics.</li>
              <li>Flask and YOLOv8 inference with model routing, plus an OpenCV fallback for lesion segmentation.</li>
              <li>FastAPI with JWT authentication, bcrypt hashing and role-based access.</li>
              <li>SQLAlchemy and PostgreSQL records with ICD-10 codes, risk scoring and PDF report export.</li>
            </ul>
            <div class="pipe" aria-label="NeuroScan processing pipeline">
              <span class="node">Scan upload</span>
              <i class="flow"></i>
              <span class="node">YOLOv8</span>
              <i class="flow"></i>
              <span class="node">OpenCV</span>
              <i class="flow"></i>
              <span class="node">PDF report</span>
            </div>
            <div class="tags">
              <span class="tag">Python</span><span class="tag">React</span><span class="tag">FastAPI</span><span class="tag">YOLOv8</span><span class="tag">PostgreSQL</span>
            </div>
          </article>

          <article class="project spot side reveal" style="--accent:var(--teal); --d:.1s">
            <div class="p-head">
              <span class="p-icon"><i class="fa-solid fa-file-lines"></i></span>
              <div>
                <h3>Scanline</h3>
                <p class="p-sub">AI document processing</p>
              </div>
            </div>
            <p>Processes scanned IDs, invoices, certificates and reports with OCR and an LLM-based extraction flow.</p>
            <ul class="p-list">
              <li>OCR and the Gemini API for classification and key-field extraction.</li>
              <li>Low-confidence results flagged for human review.</li>
              <li>Full-text search, CSV export, audit log and admin dashboard.</li>
            </ul>
            <div class="tags">
              <span class="tag">FastAPI</span><span class="tag">PostgreSQL</span><span class="tag">React</span><span class="tag">Gemini API</span>
            </div>
          </article>

          <article class="project spot wide reveal" style="--accent:var(--sky)">
            <div class="p-head">
              <span class="p-icon"><i class="fa-solid fa-satellite"></i></span>
              <div>
                <h3>Satellite Image Detection</h3>
                <p class="p-sub">AI and GIS detection platform</p>
              </div>
            </div>
            <p>A full-stack GIS platform for processing high-resolution satellite imagery with custom-trained YOLOv8 models.</p>
            <ul class="p-list">
              <li>React dashboard with statistics and report rendering.</li>
              <li>FastAPI and Flask detection pipelines.</li>
              <li>Leaflet.js map layers and drawing tools.</li>
              <li>Coordinate capture that triggers real-time detection.</li>
            </ul>
            <div class="tags">
              <span class="tag">Python</span><span class="tag">React</span><span class="tag">YOLOv8</span><span class="tag">OpenCV</span><span class="tag">Leaflet.js</span>
            </div>
          </article>

          <article class="project spot manage reveal" style="--accent:var(--lime); --d:.1s">
            <div class="p-head">
              <span class="p-icon"><i class="fa-solid fa-sitemap"></i></span>
              <div>
                <h3>Management systems</h3>
                <p class="p-sub">Multi-role web apps in PHP</p>
              </div>
            </div>
            <ul class="row-list">
              <li class="row" style="--c:var(--amber)">
                <i class="fa-solid fa-building"></i>
                <div>
                  <h4>Society Management System</h4>
                  <p>Residential operations, maintenance tracking, resident profiles and ledger entries.</p>
                  <span class="mono">PHP, MySQL, JavaScript, Bootstrap</span>
                </div>
              </li>
              <li class="row" style="--c:var(--teal)">
                <i class="fa-solid fa-cart-shopping"></i>
                <div>
                  <h4>Grocery Store Management System</h4>
                  <p>Inventory and point of sale with stock-variance detection and real-time invoicing.</p>
                  <span class="mono">PHP, SQL, JavaScript, Bootstrap</span>
                </div>
              </li>
              <li class="row" style="--c:var(--rose)">
                <i class="fa-solid fa-chalkboard-user"></i>
                <div>
                  <h4>Classroom Management System</h4>
                  <p>Attendance, student records, assignment tracking and role-based access.</p>
                  <span class="mono">PHP, MySQL, JavaScript, Tailwind CSS</span>
                </div>
              </li>
              <li class="row" style="--c:var(--violet)">
                <i class="fa-solid fa-users-gear"></i>
                <div>
                  <h4>Employee Management System</h4>
                  <p>HR records, organizational structure, position logs and administrative tracking.</p>
                  <span class="mono">PHP, MySQL, JavaScript, Tailwind CSS</span>
                </div>
              </li>
            </ul>
          </article>
        </div>
      </div>
    </section>

    <!-- ===================== EXPERIENCE ===================== -->
    <section id="experience">
      <div class="container">
        <header class="sec-head reveal">
          <h2>Experience</h2>
        </header>

        <div class="timeline" id="timeline">
          <div class="timeline-fill" aria-hidden="true"></div>
          <article class="job">
            <span class="dot" aria-hidden="true"></span>
            <h3>Python Developer Intern</h3>
            <p class="meta">
              <span class="mono">BISAG-N</span>
              <span class="mono">Gandhinagar, Gujarat</span>
              <span class="mono">3 months</span>
            </p>
            <ul class="p-list job-list">
              <li>Developed a satellite image detection system using YOLOv8 for object detection on geospatial imagery.</li>
              <li>Built RESTful APIs with FastAPI and Flask.</li>
              <li>Worked with PostgreSQL and the SQLAlchemy ORM for relational data management.</li>
              <li>Implemented JWT-based authentication.</li>
            </ul>
            <div class="tags">
              <span class="tag">Python</span><span class="tag">FastAPI</span><span class="tag">Flask</span><span class="tag">YOLOv8</span><span class="tag">PostgreSQL</span>
            </div>
          </article>
        </div>

        <div class="edu">
          <h3 class="reveal">Education</h3>
          <div class="edu-grid">
            <article class="edu-item reveal" style="--c:var(--violet)">
              <h4>Master of Computer Applications (MCA)</h4>
              <p>L. J. Institute of Computer Applications, Ahmedabad</p>
              <span>2024 to 2026</span>
            </article>
            <article class="edu-item reveal" style="--c:var(--teal); --d:.1s">
              <h4>Bachelor of Computer Applications (BCA)</h4>
              <p>I.T. Sheliya Jafari B.C.A. College, Siddhpur</p>
              <span>2021 to 2024</span>
            </article>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================== GITHUB ===================== -->
    <section id="github">
      <div class="container">
        <header class="sec-head reveal">
          <h2>On GitHub</h2>
          <p>Live numbers from my public profile, plus activity stats.</p>
        </header>

        <div class="gh-grid">
          <div class="gh-stats">
            <div class="gh-stat reveal" style="--c:var(--amber)">
              <div>
                <strong id="gh-followers">&mdash;</strong>
                <p>Followers</p>
              </div>
              <i class="fa-solid fa-user-group"></i>
            </div>
            <div class="gh-stat reveal" style="--c:var(--sky); --d:.1s">
              <div>
                <strong id="gh-repos">&mdash;</strong>
                <p>Public repositories</p>
              </div>
              <i class="fa-solid fa-folder-open"></i>
            </div>
            <a class="gh-stat reveal" style="--c:var(--violet); --d:.2s" href="https://github.com/TheTomCodes" target="_blank" rel="noopener">
              <div>
                <strong><i class="fa-brands fa-github"></i></strong>
                <p>TheTomCodes on GitHub</p>
              </div>
              <i class="fa-solid fa-code-branch"></i>
            </a>
          </div>

          <div class="gh-cards">
            <img class="reveal" loading="lazy" src="https://github-readme-stats.vercel.app/api?username=TheTomCodes&amp;show_icons=true&amp;hide_border=true&amp;bg_color=0C1019&amp;title_color=FFB547&amp;icon_color=6CB8FF&amp;text_color=EEF0F6&amp;ring_color=FFB547" alt="GitHub statistics for TheTomCodes" />
            <img class="reveal" style="--d:.1s" loading="lazy" src="https://github-readme-stats.vercel.app/api/top-langs/?username=TheTomCodes&amp;layout=compact&amp;langs_count=8&amp;hide_border=true&amp;bg_color=0C1019&amp;title_color=FFB547&amp;text_color=EEF0F6" alt="Most used programming languages on TheTomCodes" />
          </div>
        </div>
      </div>
    </section>

    <!-- ===================== CONTACT ===================== -->
    <section id="contact">
      <div class="container">
        <div class="contact-card reveal">
          <h2>Let's build something useful.</h2>
          <p>Open to full-stack development, Python backend work and practical AI/ML applications.</p>
          <div class="actions">
            <a class="btn btn-primary" href="mailto:mohammadaliaglodiya51@gmail.com"><i class="fa-solid fa-envelope"></i>Email me</a>
            <button class="btn" id="copy-email" type="button"><i class="fa-regular fa-copy"></i>Copy email</button>
            <a class="btn" href="https://github.com/TheTomCodes" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i>GitHub profile</a>
          </div>
          <p class="mono">mohammadaliaglodiya51@gmail.com</p>
        </div>
      </div>
    </section>

  </main>

  <footer class="footer">
    <div class="container">
      <p>&copy; <span id="year"></span> Mahammadali Aglodiya. Code, create, learn, repeat.</p>
      <a href="#top">Back to top</a>
    </div>
  </footer>

  <a class="to-top" id="to-top" href="#home" aria-label="Back to top"><i class="fa-solid fa-arrow-up"></i></a>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <script>
    (() => {
      const root = document.documentElement;
      const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
      const finePointer = matchMedia('(pointer: fine)').matches && !reduce;

      /* 1) Split the name into letters for the entrance animation */
      const nameEl = document.getElementById('name');
      let letter = 0;
      nameEl.innerHTML = nameEl.textContent.split(' ').map(word =>
        `<span class="word">${[...word].map(ch => `<span class="ch" style="--i:${letter++}">${ch}</span>`).join('')}</span>`
      ).join('');

      /* 2) Typewriter for role lines */
      const roles = [
        'Full-stack web applications',
        'YOLOv8 vision pipelines',
        'LLM document understanding',
        'FastAPI and React products'
      ];
      const typed = document.getElementById('typed');
      if (reduce) {
        typed.textContent = roles[0];
      } else {
        let r = 0, c = 0, deleting = false;
        const type = () => {
          const word = roles[r];
          typed.textContent = word.slice(0, c);
          let delay = 75;
          if (!deleting && c < word.length) {
            c++;
          } else if (!deleting) {
            deleting = true;
            delay = 1600;
          } else if (c > 0) {
            c--;
            delay = 35;
          } else {
            deleting = false;
            r = (r + 1) % roles.length;
            delay = 350;
          }
          setTimeout(type, delay);
        };
        type();
      }

      /* 3) Scroll: progress bar, nav state, back-to-top, timeline fill */
      const progress = document.querySelector('.progress');
      const nav = document.querySelector('.nav');
      const toTop = document.getElementById('to-top');
      const timeline = document.getElementById('timeline');
      const onScroll = () => {
        const max = root.scrollHeight - root.clientHeight;
        progress.style.transform = `scaleX(${max > 0 ? window.scrollY / max : 0})`;
        nav.classList.toggle('scrolled', window.scrollY > 40);
        toTop.classList.toggle('show', window.scrollY > 700);
        if (timeline) {
          const rect = timeline.getBoundingClientRect();
          const p = (window.innerHeight * 0.6 - rect.top) / rect.height;
          timeline.style.setProperty('--p', Math.min(1, Math.max(0, p)).toFixed(3));
        }
      };
      window.addEventListener('scroll', onScroll, { passive: true });
      window.addEventListener('resize', onScroll);
      onScroll();

      /* 4) Highlight the nav link for the section in view */
      const links = [...document.querySelectorAll('.nav-links a')];
      const navObserver = new IntersectionObserver(entries => {
        entries.forEach(entry => {
          if (!entry.isIntersecting) return;
          links.forEach(a => a.classList.toggle('active', a.getAttribute('href') === `#${entry.target.id}`));
        });
      }, { rootMargin: '-45% 0px -50% 0px' });
      links.forEach(a => {
        const target = document.querySelector(a.getAttribute('href'));
        if (target) navObserver.observe(target);
      });

      /* 5) Mobile menu */
      const menuBtn = document.getElementById('menu-btn');
      const setMenu = open => {
        nav.classList.toggle('open', open);
        menuBtn.setAttribute('aria-expanded', String(open));
        menuBtn.setAttribute('aria-label', open ? 'Close menu' : 'Open menu');
        menuBtn.innerHTML = `<i class="fa-solid ${open ? 'fa-xmark' : 'fa-bars'}"></i>`;
      };
      menuBtn.addEventListener('click', () => setMenu(!nav.classList.contains('open')));
      document.querySelectorAll('.nav-links a').forEach(a => a.addEventListener('click', () => setMenu(false)));

      /* 6) Scroll reveals */
      const revealObserver = new IntersectionObserver((entries, obs) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            entry.target.classList.add('in');
            obs.unobserve(entry.target);
          }
        });
      }, { threshold: 0.15, rootMargin: '0px 0px -40px 0px' });
      document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));

      /* 7) Count up numbers once visible */
      const counters = document.querySelectorAll('.count');
      const countObserver = new IntersectionObserver((entries, obs) => {
        entries.forEach(entry => {
          if (!entry.isIntersecting) return;
          const el = entry.target;
          const to = Number(el.dataset.to);
          if (reduce) {
            el.textContent = to;
          } else {
            const start = performance.now();
            const step = now => {
              const t = Math.min((now - start) / 1200, 1);
              el.textContent = Math.round(to * (1 - Math.pow(1 - t, 3)));
              if (t < 1) requestAnimationFrame(step);
            };
            requestAnimationFrame(step);
          }
          obs.unobserve(el);
        });
      }, { threshold: 0.6 });
      counters.forEach(el => countObserver.observe(el));

      /* 8) Timeline and console effects are handled by CSS on .in, plus the timeline scroll fill above */

      /* 9) Cursor glow that eases toward the pointer */
      if (finePointer) {
        const glow = document.getElementById('cursor-glow');
        let x = window.innerWidth / 2, y = window.innerHeight / 2, cx = x, cy = y;
        window.addEventListener('pointermove', e => {
          x = e.clientX; y = e.clientY;
          glow.classList.add('on');
        }, { passive: true });
        const loop = () => {
          cx += (x - cx) * 0.12;
          cy += (y - cy) * 0.12;
          glow.style.transform = `translate3d(${cx}px, ${cy}px, 0)`;
          requestAnimationFrame(loop);
        };
        loop();
      }

      /* 10) 3D tilt on the hero viewport and featured project */
      if (finePointer) {
        document.querySelectorAll('.tilt').forEach(card => {
          card.addEventListener('pointermove', e => {
            const rect = card.getBoundingClientRect();
            const px = (e.clientX - rect.left) / rect.width - 0.5;
            const py = (e.clientY - rect.top) / rect.height - 0.5;
            card.style.setProperty('--rx', `${(-py * 8).toFixed(2)}deg`);
            card.style.setProperty('--ry', `${(px * 10).toFixed(2)}deg`);
          });
          card.addEventListener('pointerleave', () => {
            card.style.setProperty('--rx', '0deg');
            card.style.setProperty('--ry', '0deg');
          });
        });
      }

      /* 11) Pointer-following glow on project cards */
      document.querySelectorAll('.spot').forEach(el => {
        el.addEventListener('pointermove', e => {
          const rect = el.getBoundingClientRect();
          el.style.setProperty('--mx', `${e.clientX - rect.left}px`);
          el.style.setProperty('--my', `${e.clientY - rect.top}px`);
        });
      });

      /* 12) Tech filter tabs */
      const tabs = [...document.querySelectorAll('.tab')];
      const tiles = [...document.querySelectorAll('.tile')];
      tabs.forEach(tab => {
        tab.addEventListener('click', () => {
          tabs.forEach(t => t.setAttribute('aria-selected', String(t === tab)));
          const filter = tab.dataset.filter;
          let shown = 0;
          tiles.forEach(tile => {
            const visible = filter === 'all' || tile.dataset.cat === filter;
            tile.hidden = !visible;
            if (visible) {
              tile.classList.remove('pop');
              void tile.offsetWidth;
              tile.classList.add('pop');
              tile.style.animationDelay = `${shown * 40}ms`;
              shown++;
            }
          });
        });
      });

      /* 13) Copy email with toast feedback */
      const toast = document.getElementById('toast');
      let toastTimer;
      const showToast = message => {
        toast.textContent = message;
        toast.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => toast.classList.remove('show'), 2200);
      };
      document.getElementById('copy-email').addEventListener('click', async () => {
        try {
          await navigator.clipboard.writeText('mohammadaliaglodiya51@gmail.com');
          showToast('Email copied to clipboard');
        } catch {
          showToast('Copy failed. Select the address instead.');
        }
      });

      /* 14) Live GitHub numbers (placeholders stay if the API is unreachable) */
      fetch('https://api.github.com/users/TheTomCodes', { headers: { Accept: 'application/vnd.github+json' } })
        .then(res => (res.ok ? res.json() : Promise.reject(res.status)))
        .then(data => {
          document.getElementById('gh-followers').textContent = data.followers.toLocaleString();
          document.getElementById('gh-followers-kpi').textContent = data.followers.toLocaleString();
          document.getElementById('gh-repos').textContent = data.public_repos.toLocaleString();
        })
        .catch(() => { /* keep placeholders */ });

      /* 15) Footer year */
      document.getElementById('year').textContent = new Date().getFullYear();
    })();
  </script>
</body>
</html>
