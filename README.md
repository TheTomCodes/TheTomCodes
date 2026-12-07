<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0b0d12" />
  <meta name="description" content="Mahammadali Aglodiya, full-stack developer and AI/ML enthusiast building web applications, computer vision pipelines and document intelligence tools." />
  <title>Mahammadali Aglodiya | Full-Stack Developer and AI/ML Enthusiast</title>
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='22' fill='%23ffb547'/%3E%3Ctext x='50' y='64' font-size='42' text-anchor='middle' font-family='monospace' font-weight='700' fill='%230b0d12'%3ETC%3C/text%3E%3C/svg%3E" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400..800&amp;family=JetBrains+Mono:wght@400;500;700&amp;display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Flag JS support early so scroll-triggered styles only hide content when the script can reveal it -->
  <script>document.documentElement.classList.add('js');</script>

  <style>
    /* ============ Design tokens ============ */
    :root {
      --ink: #0b0d12;
      --panel: #12151e;
      --panel-2: #191d2a;
      --line: #262c3c;
      --text: #ecebe6;
      --muted: #9097a8;
      --amber: #ffb547;
      --rose: #ff6b8a;
      --teal: #4fd1c5;
      --sky: #6cb8ff;
      --violet: #a98bff;
      --lime: #b5e36a;
      --radius-lg: 24px;
      --radius-md: 16px;
      --font-display: "Bricolage Grotesque", system-ui, sans-serif;
      --font-mono: "JetBrains Mono", ui-monospace, Menlo, monospace;
      --ease: cubic-bezier(.2, .7, .2, 1);
    }

    /* ============ Base ============ */
    *, *::before, *::after { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 96px; background: var(--ink); }
    body {
      margin: 0;
      font-family: var(--font-display);
      font-size: 1rem;
      line-height: 1.6;
      color: var(--text);
      background: var(--ink);
      isolation: isolate;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }
    /* Slow drifting colour haze behind everything */
    body::before {
      content: "";
      position: fixed;
      inset: -20%;
      z-index: -1;
      pointer-events: none;
      background:
        radial-gradient(40% 40% at 18% 18%, rgba(255, 181, 71, .09), transparent 70%),
        radial-gradient(38% 38% at 82% 28%, rgba(79, 209, 197, .07), transparent 70%),
        radial-gradient(45% 45% at 62% 92%, rgba(169, 139, 255, .08), transparent 70%);
      animation: drift 26s ease-in-out infinite alternate;
    }
    @keyframes drift { to { transform: translate3d(3%, -2%, 0) scale(1.06); } }

    img { display: block; max-width: 100%; }
    a { color: inherit; }
    p { margin: 0; color: var(--muted); }
    h1, h2, h3, h4 {
      margin: 0;
      font-family: var(--font-display);
      line-height: 1.1;
      letter-spacing: -.02em;
      color: var(--text);
    }
    h2 { font-size: clamp(2.1rem, 4.2vw, 3.25rem); font-weight: 700; }
    :focus-visible { outline: 2px solid var(--amber); outline-offset: 3px; border-radius: 6px; }
    .container { width: min(1180px, 92vw); margin-inline: auto; }
    section { padding: clamp(72px, 10vw, 124px) 0; }
    .mono { font-family: var(--font-mono); }

    /* ============ Scroll progress ============ */
    .progress {
      position: fixed;
      top: 0; left: 0; right: 0;
      height: 3px;
      z-index: 100;
      transform-origin: 0 50%;
      transform: scaleX(0);
      background: linear-gradient(90deg, var(--amber), var(--rose), var(--violet), var(--teal));
    }

    /* ============ Floating navigation ============ */
    .nav {
      position: fixed;
      top: 16px;
      left: 50%;
      transform: translateX(-50%);
      width: min(1080px, 92vw);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 8px 10px 8px 16px;
      border-radius: 999px;
      background: rgba(18, 21, 30, .72);
      -webkit-backdrop-filter: blur(14px);
      backdrop-filter: blur(14px);
      border: 1px solid var(--line);
      z-index: 50;
      transition: background .3s, box-shadow .3s, border-radius .3s;
    }
    .nav.scrolled { background: rgba(18, 21, 30, .94); box-shadow: 0 14px 40px -12px rgba(0, 0, 0, .6); }
    .brand { display: flex; align-items: center; gap: 10px; text-decoration: none; font-weight: 700; }
    .brand-mark {
      width: 30px; height: 30px;
      border-radius: 9px;
      display: grid; place-items: center;
      background: linear-gradient(135deg, var(--amber), var(--rose));
      color: var(--ink);
      font: 700 .72rem/1 var(--font-mono);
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
    .nav-links a:hover, .nav-links a.active { color: var(--text); background: var(--panel-2); }
    .nav-links a.active { box-shadow: inset 0 0 0 1px var(--line); }
    .menu-btn {
      display: none;
      width: 40px; height: 40px;
      border-radius: 50%;
      place-items: center;
      border: 1px solid var(--line);
      background: var(--panel-2);
      color: var(--text);
      cursor: pointer;
      font-size: .95rem;
    }

    /* ============ Buttons ============ */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 15px 24px;
      border-radius: 999px;
      border: 1px solid transparent;
      font: 600 1rem/1 var(--font-display);
      text-decoration: none;
      background: none;
      color: var(--text);
      cursor: pointer;
      transition: transform .3s var(--ease), box-shadow .3s, border-color .3s, color .3s;
    }
    .btn:hover { transform: translateY(-2px); }
    .btn-primary { background: var(--amber); color: #1a1205; }
    .btn-primary:hover { box-shadow: 0 14px 34px -12px rgba(255, 181, 71, .7); }
    .btn-ghost { border-color: var(--line); }
    .btn-ghost:hover { border-color: var(--teal); color: var(--teal); }
    .actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 34px; }

    /* ============ Shared entrance + hero ============ */
    .rise { opacity: 0; transform: translateY(20px); animation: rise 1s var(--ease) forwards; animation-delay: var(--d, 0s); }
    @keyframes rise { to { opacity: 1; transform: none; } }

    .hero { min-height: 100vh; display: flex; align-items: center; padding: 150px 0 90px; }
    .hero-grid { display: grid; grid-template-columns: 1.1fr .9fr; gap: clamp(40px, 5vw, 76px); align-items: center; }
    .hi { font-family: var(--font-mono); font-size: .95rem; color: var(--muted); margin-bottom: 12px; }
    .name { font-size: clamp(2.8rem, 6.2vw, 5rem); font-weight: 700; letter-spacing: -.035em; line-height: 1; }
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
      margin: 24px 0 18px;
      font-family: var(--font-mono);
      font-size: clamp(1rem, 2vw, 1.2rem);
      color: var(--amber);
    }
    .caret { width: 2px; height: 1.15em; margin-left: 4px; background: var(--amber); animation: blink 1s step-end infinite; }
    @keyframes blink { 50% { opacity: 0; } }
    .lede { max-width: 54ch; font-size: 1.12rem; }

    /* Detection viewport (the memorable element) */
    .viewport {
      margin: 0;
      padding: 14px;
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: var(--radius-lg);
      box-shadow: 0 44px 80px -36px rgba(0, 0, 0, .75);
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
    .live i { width: 7px; height: 7px; border-radius: 50%; background: var(--lime); animation: pulse 1.8s ease-out infinite; }
    @keyframes pulse {
      0% { box-shadow: 0 0 0 0 rgba(181, 227, 106, .55); }
      70%, 100% { box-shadow: 0 0 0 9px rgba(181, 227, 106, 0); }
    }
    .scene {
      position: relative;
      aspect-ratio: 4 / 3.3;
      overflow: hidden;
      border-radius: var(--radius-md);
      background-color: #0d1017;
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
        radial-gradient(60% 50% at 28% 35%, rgba(79, 209, 197, .16), transparent 70%),
        radial-gradient(50% 45% at 78% 78%, rgba(255, 107, 138, .12), transparent 70%);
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
      border-radius: 6px;
      background: color-mix(in srgb, var(--c) 10%, transparent);
      box-shadow: 0 0 26px -6px var(--c);
      animation: detect 8s ease-in-out infinite both;
      animation-delay: var(--d);
    }
    .box span {
      position: absolute;
      left: -2px; top: -27px;
      padding: 5px 8px;
      border-radius: 5px;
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
    .vp-foot { padding: 14px 6px 4px; font: 500 .8rem var(--font-mono); color: var(--muted); }

    /* ============ Stats ============ */
    .stats-section { padding: 0 0 clamp(72px, 10vw, 124px); }
    .stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      border-top: 1px solid var(--line);
      border-bottom: 1px solid var(--line);
    }
    .stat { padding: 38px 28px; border-left: 1px solid var(--line); }
    .stat:first-child { border-left: 0; padding-left: 0; }
    .num {
      display: block;
      font-size: clamp(3rem, 6vw, 4.6rem);
      font-weight: 700;
      line-height: 1;
      letter-spacing: -.045em;
      color: var(--c);
    }
    .stat p { margin-top: 12px; max-width: 26ch; }

    /* ============ Section heads ============ */
    .sec-head { max-width: 660px; margin-bottom: 56px; }
    .sec-head p { margin-top: 14px; font-size: 1.1rem; }

    /* ============ About ============ */
    .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: clamp(40px, 6vw, 88px); align-items: center; }
    .about-grid h2 { margin-bottom: 24px; }
    .lead { font-size: 1.15rem; color: var(--text); }
    .about-grid p + p { margin-top: 16px; }
    .approach { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 32px; }
    .step {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 10px 14px;
      border-radius: 12px;
      background: var(--panel);
      border: 1px solid var(--line);
      color: var(--text);
      font-size: .95rem;
      transition: border-color .3s, transform .3s var(--ease);
    }
    .step i { color: var(--c); }
    .step:hover { border-color: var(--c); transform: translateY(-2px); }

    .console {
      background: #0a0c12;
      border: 1px solid var(--line);
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: 0 40px 80px -36px rgba(0, 0, 0, .8);
    }
    .console-bar {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 13px 16px;
      background: var(--panel);
      border-bottom: 1px solid var(--line);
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

    /* ============ Stack ============ */
    .stack-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 0 56px; }
    .stack-group { padding: 28px 0 36px; border-top: 1px solid var(--line); }
    .stack-group h3 {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 20px;
      font-size: 1.2rem;
      color: var(--hue);
    }
    .chips { display: flex; flex-wrap: wrap; gap: 10px; margin: 0; padding: 0; list-style: none; }
    .chip {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 9px 14px;
      border-radius: 12px;
      background: var(--panel);
      border: 1px solid var(--line);
      font-size: .95rem;
      transition: transform .3s var(--ease), border-color .3s, background .3s;
    }
    .chip i { width: 1.2em; text-align: center; font-size: 1.05rem; color: var(--hue); }
    .chip:hover { transform: translateY(-3px); border-color: var(--hue); background: var(--panel-2); }

    /* ============ Work ============ */
    .bento { display: grid; grid-template-columns: repeat(6, 1fr); gap: 20px; }
    .feature { grid-column: span 4; }
    .side { grid-column: span 2; }
    .wide { grid-column: span 3; }
    .manage { grid-column: span 3; }
    .project {
      position: relative;
      overflow: hidden;
      padding: clamp(24px, 3vw, 36px);
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: var(--radius-lg);
      transition: border-color .4s, transform .5s var(--ease);
    }
    .project:hover {
      border-color: color-mix(in srgb, var(--accent) 55%, transparent);
      transform: translateY(-4px);
    }
    /* Pointer-following glow */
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
      width: 52px; height: 52px;
      display: grid; place-items: center;
      border-radius: 14px;
      font-size: 1.3rem;
      color: var(--accent);
      background: color-mix(in srgb, var(--accent) 14%, transparent);
      border: 1px solid color-mix(in srgb, var(--accent) 35%, transparent);
    }
    .p-head h3 { font-size: 1.5rem; }
    .p-sub { margin-top: 4px; font: 500 .85rem var(--font-mono); color: var(--accent); }
    .p-list { list-style: none; margin: 20px 0 0; padding: 0; display: grid; gap: 10px; }
    .p-list li { position: relative; padding-left: 22px; color: var(--muted); }
    .p-list li::before {
      content: "";
      position: absolute;
      left: 0; top: .62em;
      width: 8px; height: 8px;
      border-radius: 2px;
      background: var(--accent);
    }
    .tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 22px; }
    .tag { padding: 5px 10px; border-radius: 999px; border: 1px solid var(--line); font: 500 .75rem var(--font-mono); color: var(--muted); }

    /* NeuroScan pipeline: a real sequence, so it reads left to right */
    .pipe {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin-top: 26px;
      padding: 18px;
      border-radius: var(--radius-md);
      background: #0c0f16;
      border: 1px dashed var(--line);
    }
    .node {
      padding: 8px 12px;
      border-radius: 9px;
      background: var(--panel-2);
      border: 1px solid var(--line);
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
      border-top: 1px solid var(--line);
    }
    .row:first-child { border-top: 0; padding-top: 4px; }
    .row > i { margin-top: 3px; width: 1.3em; text-align: center; font-size: 1.15rem; color: var(--c); }
    .row h4 { font-size: 1.05rem; margin-bottom: 4px; }
    .row p { font-size: .92rem; margin-bottom: 8px; }
    .row .mono { font-size: .74rem; color: var(--c); }

    /* ============ Experience ============ */
    .timeline { position: relative; max-width: 860px; padding-left: 40px; }
    .timeline::before {
      content: "";
      position: absolute;
      left: 8px; top: 10px; bottom: 10px;
      width: 2px;
      border-radius: 2px;
      background: var(--line);
    }
    .timeline-fill {
      position: absolute;
      left: 8px; top: 10px; bottom: 10px;
      width: 2px;
      border-radius: 2px;
      background: linear-gradient(var(--amber), var(--rose), var(--violet));
      transform-origin: top;
      transform: scaleY(var(--p, 0));
    }
    .job { position: relative; }
    .dot {
      position: absolute;
      left: -40px; top: 8px;
      width: 18px; height: 18px;
      border-radius: 50%;
      background: var(--ink);
      border: 2px solid var(--amber);
      box-shadow: 0 0 0 6px var(--ink), 0 0 24px rgba(255, 181, 71, .5);
    }
    .job h3 { font-size: 1.45rem; margin-bottom: 8px; }
    .meta { display: flex; flex-wrap: wrap; gap: 6px 16px; font-size: .9rem; color: var(--muted); }
    .meta span { color: var(--teal); }

    .edu { margin-top: 88px; }
    .edu h3 { font-size: 1.5rem; margin-bottom: 26px; }
    .edu-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; }
    .edu-item { padding-top: 22px; border-top: 2px solid var(--c); }
    .edu-item h4 { font-size: 1.15rem; margin-bottom: 8px; }
    .edu-item p { font-size: .95rem; }
    .edu-item span { display: block; margin-top: 12px; font: 500 .85rem var(--font-mono); color: var(--c); }

    /* ============ GitHub ============ */
    .gh-grid { display: grid; grid-template-columns: .8fr 1.2fr; gap: 28px; align-items: start; }
    .gh-stats { display: grid; gap: 14px; }
    .gh-stat {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 22px 24px;
      border-radius: var(--radius-md);
      background: var(--panel);
      border: 1px solid var(--line);
      text-decoration: none;
      transition: border-color .3s, transform .3s var(--ease);
    }
    .gh-stat:hover { border-color: var(--c); transform: translateY(-2px); }
    .gh-stat strong { display: block; font-size: 2.3rem; line-height: 1; letter-spacing: -.03em; color: var(--c); }
    .gh-stat p { margin-top: 6px; font-size: .95rem; }
    .gh-stat > i { font-size: 1.5rem; color: var(--c); opacity: .7; }
    .gh-cards { display: grid; gap: 18px; }
    .gh-cards img { width: 100%; height: auto; border-radius: var(--radius-md); border: 1px solid var(--line); }

    /* ============ Contact ============ */
    .contact { max-width: 780px; }
    .contact h2 { font-size: clamp(2.6rem, 6vw, 4.4rem); margin-bottom: 22px; }
    .contact > p { font-size: 1.15rem; max-width: 52ch; }
    .contact .address { margin-top: 28px; font-size: .95rem; color: var(--teal); }

    /* ============ Footer ============ */
    .footer { padding: 34px 0; border-top: 1px solid var(--line); font-size: .92rem; }
    .footer .container { display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center; }
    .footer a { color: var(--muted); text-decoration: none; }
    .footer a:hover { color: var(--amber); }

    /* ============ Responsive ============ */
    @media (max-width: 960px) {
      .nav-links { display: none; }
      .menu-btn { display: grid; }
      .nav.open { border-radius: 24px; flex-wrap: wrap; }
      .nav.open .nav-links { display: flex; flex-direction: column; order: 3; width: 100%; padding-top: 8px; }
      .nav.open .nav-links a { padding: 12px 14px; }
      .hero { padding-top: 130px; }
      .hero-grid, .about-grid, .gh-grid { grid-template-columns: 1fr; }
      .stack-grid { grid-template-columns: 1fr 1fr; }
      .bento { grid-template-columns: 1fr; }
      .feature, .side, .wide, .manage { grid-column: auto; }
    }
    @media (max-width: 640px) {
      .stack-grid, .edu-grid { grid-template-columns: 1fr; }
      .stats { grid-template-columns: 1fr; }
      .stat { border-left: 0; padding-left: 0; border-top: 1px solid var(--line); }
      .stat:first-child { border-top: 0; }
      .pipe { gap: 8px; }
    }

    /* ============ Reduced motion ============ */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { transition-duration: .01ms !important; scroll-behavior: auto !important; }
      body::before, .ch, .rise, .box, .scan-line, .caret, .live i, .flow, .js .console.in .ln { animation: none !important; }
      .ch, .rise, .box, .js .ln, .js .console:not(.in) .ln { opacity: 1 !important; transform: none !important; }
      .scan-line { display: none; }
    }
  </style>
</head>
<body>

  <div class="progress" aria-hidden="true"></div>

  <header class="nav" id="top">
    <a class="brand" href="#top" aria-label="The Tom Codes, back to top">
      <span class="brand-mark" aria-hidden="true">TC</span>
      <span>The Tom Codes</span>
    </a>
    <nav class="nav-links" id="nav-links" aria-label="Main">
      <a href="#about">About</a>
      <a href="#stack">Stack</a>
      <a href="#work">Work</a>
      <a href="#experience">Experience</a>
      <a href="#github">GitHub</a>
      <a href="#contact">Contact</a>
    </nav>
    <button class="menu-btn" id="menu-btn" type="button" aria-label="Open menu" aria-expanded="false" aria-controls="nav-links">
      <i class="fa-solid fa-bars"></i>
    </button>
  </header>

  <main>

    <!-- ============ HERO ============ -->
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div class="hero-copy">
          <p class="hi rise" style="--d:.1s">Hi, I'm</p>
          <h1 class="name" id="name">Mahammadali Aglodiya</h1>
          <p class="role rise" style="--d:.9s"><span id="typed"></span><span class="caret" aria-hidden="true"></span></p>
          <p class="lede rise" style="--d:1.05s">I'm a full-stack developer and AI/ML enthusiast who turns ideas into practical, user-friendly applications across frontend interfaces, backend APIs, databases and AI-powered workflows.</p>
          <div class="actions rise" style="--d:1.2s">
            <a class="btn btn-primary" href="mailto:mohammadaliaglodiya51@gmail.com"><i class="fa-solid fa-envelope"></i>Email me</a>
            <a class="btn btn-ghost" href="https://github.com/TheTomCodes" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i>View GitHub</a>
          </div>
        </div>

        <figure class="viewport rise" style="--d:.5s">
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
          <figcaption class="vp-foot">YOLOv8 detection demo, 4 objects found</figcaption>
        </figure>
      </div>
    </section>

    <section class="stats-section" aria-label="Highlights">
      <div class="container stats">
        <div class="stat" style="--c:var(--amber)">
          <span class="num count" data-to="7">0</span>
          <p>Projects built across AI, full-stack and management systems</p>
        </div>
        <div class="stat" style="--c:var(--teal)">
          <span class="num count" data-to="3">0</span>
          <p>AI systems: computer vision, OCR and LLM document understanding</p>
        </div>
        <div class="stat" style="--c:var(--rose)">
          <span class="num count" data-to="3">0</span>
          <p>Months as a Python Developer Intern at BISAG-N</p>
        </div>
      </div>
    </section>

    <!-- ============ ABOUT ============ -->
    <section id="about">
      <div class="container about-grid">
        <div>
          <h2>Ideas in, working products out.</h2>
          <p class="lead">My hands-on work includes a 3-month Python Developer internship at BISAG-N, Gandhinagar, where I built satellite-image object detection and backend APIs.</p>
          <p>I've also built YOLOv8 computer vision systems, OCR-based document processing and LLM-powered document understanding with the Google Gemini API.</p>
          <div class="approach" aria-label="The layers I work across">
            <span class="step" style="--c:var(--sky)"><i class="fa-solid fa-palette"></i>Frontend</span>
            <span class="step" style="--c:var(--teal)"><i class="fa-solid fa-server"></i>Backend APIs</span>
            <span class="step" style="--c:var(--violet)"><i class="fa-solid fa-database"></i>Database</span>
            <span class="step" style="--c:var(--rose)"><i class="fa-solid fa-brain"></i>AI and ML</span>
            <span class="step" style="--c:var(--amber)"><i class="fa-solid fa-rocket"></i>Useful product</span>
          </div>
        </div>

        <div class="console" id="console">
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

    <!-- ============ STACK ============ -->
    <section id="stack">
      <div class="container">
        <header class="sec-head">
          <h2>Tools I reach for</h2>
          <p>From pixel-level interfaces to model inference, these are the tools behind my projects.</p>
        </header>

        <div class="stack-grid">
          <div class="stack-group" style="--hue:var(--amber)">
            <h3><i class="fa-solid fa-code"></i>Languages</h3>
            <ul class="chips">
              <li class="chip"><i class="fa-brands fa-python"></i>Python</li>
              <li class="chip"><i class="fa-brands fa-php"></i>PHP</li>
              <li class="chip"><i class="fa-brands fa-js"></i>JavaScript</li>
              <li class="chip"><i class="fa-brands fa-html5"></i>HTML5</li>
              <li class="chip"><i class="fa-brands fa-css3-alt"></i>CSS3</li>
            </ul>
          </div>

          <div class="stack-group" style="--hue:var(--sky)">
            <h3><i class="fa-solid fa-desktop"></i>Frontend</h3>
            <ul class="chips">
              <li class="chip"><i class="fa-brands fa-react"></i>React</li>
              <li class="chip"><i class="fa-solid fa-wind"></i>Tailwind CSS</li>
              <li class="chip"><i class="fa-brands fa-bootstrap"></i>Bootstrap</li>
              <li class="chip"><i class="fa-solid fa-map-location-dot"></i>Leaflet.js</li>
            </ul>
          </div>

          <div class="stack-group" style="--hue:var(--teal)">
            <h3><i class="fa-solid fa-server"></i>Backend</h3>
            <ul class="chips">
              <li class="chip"><i class="fa-solid fa-bolt"></i>FastAPI</li>
              <li class="chip"><i class="fa-solid fa-flask"></i>Flask</li>
              <li class="chip"><i class="fa-solid fa-layer-group"></i>SQLAlchemy</li>
              <li class="chip"><i class="fa-solid fa-key"></i>JWT</li>
              <li class="chip"><i class="fa-brands fa-wordpress"></i>WordPress</li>
            </ul>
          </div>

          <div class="stack-group" style="--hue:var(--violet)">
            <h3><i class="fa-solid fa-database"></i>Databases</h3>
            <ul class="chips">
              <li class="chip"><i class="fa-solid fa-database"></i>MySQL</li>
              <li class="chip"><i class="fa-solid fa-table"></i>PostgreSQL</li>
            </ul>
          </div>

          <div class="stack-group" style="--hue:var(--rose)">
            <h3><i class="fa-solid fa-brain"></i>AI and vision</h3>
            <ul class="chips">
              <li class="chip"><i class="fa-solid fa-eye"></i>YOLOv8</li>
              <li class="chip"><i class="fa-solid fa-camera"></i>OpenCV</li>
              <li class="chip"><i class="fa-solid fa-file-lines"></i>Tesseract OCR</li>
              <li class="chip"><i class="fa-solid fa-gem"></i>Google Gemini</li>
            </ul>
          </div>

          <div class="stack-group" style="--hue:var(--lime)">
            <h3><i class="fa-solid fa-screwdriver-wrench"></i>Tools</h3>
            <ul class="chips">
              <li class="chip"><i class="fa-brands fa-git-alt"></i>Git</li>
              <li class="chip"><i class="fa-brands fa-github"></i>GitHub</li>
              <li class="chip"><i class="fa-solid fa-code"></i>VS Code</li>
              <li class="chip"><i class="fa-solid fa-book"></i>Jupyter</li>
              <li class="chip"><i class="fa-solid fa-server"></i>XAMPP</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- ============ WORK ============ -->
    <section id="work">
      <div class="container">
        <header class="sec-head">
          <h2>Selected work</h2>
          <p>AI, computer vision, document automation and full-stack systems.</p>
        </header>

        <div class="bento">
          <!-- Featured -->
          <article class="project spot feature" style="--accent:var(--amber)">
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

          <!-- Scanline -->
          <article class="project spot side" style="--accent:var(--teal)">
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

          <!-- Satellite -->
          <article class="project spot wide" style="--accent:var(--sky)">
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

          <!-- Management systems -->
          <article class="project spot manage" style="--accent:var(--lime)">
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

    <!-- ============ EXPERIENCE ============ -->
    <section id="experience">
      <div class="container">
        <header class="sec-head">
          <h2>Experience</h2>
        </header>

        <div class="timeline" id="timeline">
          <div class="timeline-fill" aria-hidden="true"></div>
          <article class="job">
            <span class="dot" aria-hidden="true"></span>
            <h3>Python Developer Intern</h3>
            <p class="meta">
              <span class="mono">BISAG-N</span>
              <span class="mono" style="color:var(--muted)">Gandhinagar, Gujarat</span>
              <span class="mono" style="color:var(--amber)">3 months</span>
            </p>
            <ul class="p-list">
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
          <h3>Education</h3>
          <div class="edu-grid">
            <article class="edu-item" style="--c:var(--violet)">
              <h4>Master of Computer Applications (MCA)</h4>
              <p>L. J. Institute of Computer Applications, Ahmedabad</p>
              <span>2024 to 2026</span>
            </article>
            <article class="edu-item" style="--c:var(--teal)">
              <h4>Bachelor of Computer Applications (BCA)</h4>
              <p>I.T. Sheliya Jafari B.C.A. College, Siddhpur</p>
              <span>2021 to 2024</span>
            </article>
          </div>
        </div>
      </div>
    </section>

    <!-- ============ GITHUB ============ -->
    <section id="github">
      <div class="container">
        <header class="sec-head">
          <h2>On GitHub</h2>
          <p>Live numbers from my public profile, plus activity stats.</p>
        </header>

        <div class="gh-grid">
          <div class="gh-stats">
            <div class="gh-stat" style="--c:var(--amber)">
              <div>
                <strong id="gh-followers">&mdash;</strong>
                <p>Followers</p>
              </div>
              <i class="fa-solid fa-user-group"></i>
            </div>
            <div class="gh-stat" style="--c:var(--sky)">
              <div>
                <strong id="gh-repos">&mdash;</strong>
                <p>Public repositories</p>
              </div>
              <i class="fa-solid fa-folder-open"></i>
            </div>
            <a class="gh-stat" style="--c:var(--violet)" href="https://github.com/TheTomCodes" target="_blank" rel="noopener">
              <div>
                <strong><i class="fa-brands fa-github"></i></strong>
                <p>TheTomCodes on GitHub</p>
              </div>
              <i class="fa-solid fa-code-branch"></i>
            </a>
          </div>

          <div class="gh-cards">
            <img loading="lazy" src="https://github-readme-stats.vercel.app/api?username=TheTomCodes&amp;show_icons=true&amp;hide_border=true&amp;bg_color=12151E&amp;title_color=FFB547&amp;icon_color=6CB8FF&amp;text_color=ECEBE6&amp;ring_color=FFB547" alt="GitHub statistics for TheTomCodes" />
            <img loading="lazy" src="https://github-readme-stats.vercel.app/api/top-langs/?username=TheTomCodes&amp;layout=compact&amp;langs_count=8&amp;hide_border=true&amp;bg_color=12151E&amp;title_color=FFB547&amp;text_color=ECEBE6" alt="Most used programming languages on TheTomCodes" />
          </div>
        </div>
      </div>
    </section>

    <!-- ============ CONTACT ============ -->
    <section id="contact">
      <div class="container contact">
        <h2>Let's build something useful.</h2>
        <p>Open to full-stack development, Python backend work and practical AI/ML applications.</p>
        <div class="actions">
          <a class="btn btn-primary" href="mailto:mohammadaliaglodiya51@gmail.com"><i class="fa-solid fa-envelope"></i>Email me</a>
          <button class="btn btn-ghost" id="copy-email" type="button"><i class="fa-regular fa-copy"></i><span>Copy email</span></button>
          <a class="btn btn-ghost" href="https://github.com/TheTomCodes" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i>GitHub profile</a>
        </div>
        <p class="mono address">mohammadaliaglodiya51@gmail.com</p>
      </div>
    </section>

  </main>

  <footer class="footer">
    <div class="container">
      <p>&copy; <span id="year"></span> Mahammadali Aglodiya. Code, create, learn, repeat.</p>
      <a href="#top">Back to top</a>
    </div>
  </footer>

  <script>
    (() => {
      const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

      // 1) Split the name into letters for the entrance animation
      const nameEl = document.getElementById('name');
      let letterIndex = 0;
      nameEl.innerHTML = nameEl.textContent.split(' ').map(word =>
        `<span class="word">${[...word].map(ch => `<span class="ch" style="--i:${letterIndex++}">${ch}</span>`).join('')}</span>`
      ).join('');

      // 2) Typewriter for role lines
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

      // 3) Scroll: progress bar, header state, timeline fill
      const doc = document.documentElement;
      const progress = document.querySelector('.progress');
      const header = document.querySelector('.nav');
      const timeline = document.getElementById('timeline');
      const onScroll = () => {
        const max = doc.scrollHeight - doc.clientHeight;
        progress.style.transform = `scaleX(${max > 0 ? window.scrollY / max : 0})`;
        header.classList.toggle('scrolled', window.scrollY > 40);
        if (timeline) {
          const rect = timeline.getBoundingClientRect();
          const p = (window.innerHeight * 0.6 - rect.top) / rect.height;
          timeline.style.setProperty('--p', Math.min(1, Math.max(0, p)).toFixed(3));
        }
      };
      window.addEventListener('scroll', onScroll, { passive: true });
      window.addEventListener('resize', onScroll);
      onScroll();

      // 4) Highlight the nav link for the section in view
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

      // 5) Mobile menu
      const menuBtn = document.getElementById('menu-btn');
      const setMenu = open => {
        header.classList.toggle('open', open);
        menuBtn.setAttribute('aria-expanded', String(open));
        menuBtn.setAttribute('aria-label', open ? 'Close menu' : 'Open menu');
        menuBtn.innerHTML = `<i class="fa-solid ${open ? 'fa-xmark' : 'fa-bars'}"></i>`;
      };
      menuBtn.addEventListener('click', () => setMenu(!header.classList.contains('open')));
      links.forEach(a => a.addEventListener('click', () => setMenu(false)));

      // 6) Count up the stats once they are on screen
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

      // 7) Reveal the code lines once the console scrolls into view
      const consoleEl = document.getElementById('console');
      const consoleObserver = new IntersectionObserver(entries => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            consoleEl.classList.add('in');
            consoleObserver.disconnect();
          }
        });
      }, { threshold: 0.35 });
      consoleObserver.observe(consoleEl);

      // 8) Glow that follows the pointer on project cards
      document.querySelectorAll('.spot').forEach(el => {
        el.addEventListener('pointermove', e => {
          const rect = el.getBoundingClientRect();
          el.style.setProperty('--mx', `${e.clientX - rect.left}px`);
          el.style.setProperty('--my', `${e.clientY - rect.top}px`);
        });
      });

      // 9) Copy email button
      const copyBtn = document.getElementById('copy-email');
      const copyLabel = copyBtn.querySelector('span');
      copyBtn.addEventListener('click', async () => {
        try {
          await navigator.clipboard.writeText('mohammadaliaglodiya51@gmail.com');
          copyLabel.textContent = 'Copied';
        } catch {
          copyLabel.textContent = 'Copy failed';
        }
        setTimeout(() => { copyLabel.textContent = 'Copy email'; }, 1800);
      });

      // 10) Live follower and repo counts from the GitHub API (keeps dashes if unreachable)
      fetch('https://api.github.com/users/TheTomCodes', { headers: { Accept: 'application/vnd.github+json' } })
        .then(res => (res.ok ? res.json() : Promise.reject(res.status)))
        .then(data => {
          document.getElementById('gh-followers').textContent = data.followers.toLocaleString();
          document.getElementById('gh-repos').textContent = data.public_repos.toLocaleString();
        })
        .catch(() => { /* leave the placeholders in place */ });

      // 11) Footer year
      document.getElementById('year').textContent = new Date().getFullYear();
    })();
  </script>
</body>
</html>
