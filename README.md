<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Mahammadali Aglodiya | Full-Stack Developer and AI/ML Enthusiast</title>
<meta name="description" content="Portfolio of Mahammadali Aglodiya: full-stack web applications, REST APIs and AI/ML systems.">
<meta name="theme-color" content="#080C16">
<meta name="color-scheme" content="dark">
<meta property="og:title" content="Mahammadali Aglodiya | Full-Stack Developer">
<meta property="og:description" content="Full-stack development, AI/ML, computer vision and document intelligence.">
<meta property="og:type" content="website">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;500;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--ink:#080C16;--panel:#0E1424;--text:#E8EAF2;--muted:#8B93A7;--signal:#5EEAD4;--ember:#FDBA74;--line:rgba(232,234,242,.1);--sans:"Bricolage Grotesque",system-ui,-apple-system,"Segoe UI",sans-serif;--mono:"JetBrains Mono",ui-monospace,Consolas,monospace;color-scheme:dark;scroll-behavior:smooth}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:env(safe-area-inset-top,0px)}
body{font-family:var(--sans);background:radial-gradient(ellipse at 78% 8%,rgba(94,234,212,.09),transparent 32rem),radial-gradient(ellipse at 8% 38%,rgba(124,58,237,.12),transparent 30rem),var(--ink);color:var(--text);line-height:1.6;-webkit-font-smoothing:antialiased;overflow-wrap:break-word;padding-bottom:env(safe-area-inset-bottom,0px)}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--ink);z-index:60}
a{color:inherit;text-decoration:none}
ul{list-style:none}
:focus-visible{outline:2px solid var(--signal);outline-offset:3px;border-radius:4px}
.ic{width:18px;height:18px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;flex:none}
.wrap{max-width:1120px;margin:0 auto;padding:0 24px;width:100%}
#prog{position:fixed;top:env(safe-area-inset-top,0px);left:0;right:0;height:2px;background:var(--signal);transform:scaleX(0);transform-origin:0 50%;z-index:70}

/* Navigation */
.nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:50;background:rgba(8,12,22,.82);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border-bottom:1px solid transparent;transition:border-color .3s}
.nav.scrolled{border-color:var(--line)}
.nav .wrap{display:flex;align-items:center;justify-content:space-between;height:64px}
.brand{font-weight:800;font-size:1.05rem;letter-spacing:-.01em}
.links{display:flex;gap:28px}
.links a{color:var(--muted);font-size:.95rem;transition:color .25s}
.links a:hover{color:var(--text)}
.burger{display:none;position:relative;width:44px;height:44px;background:none;border:0;cursor:pointer;color:var(--text)}
.burger span{position:absolute;left:12px;right:12px;height:2px;background:currentColor;transition:transform .3s,opacity .3s}
.burger span:nth-child(1){top:16px}.burger span:nth-child(2){top:21px}.burger span:nth-child(3){top:26px}
.open .burger span:nth-child(1){transform:translateY(5px) rotate(45deg)}
.open .burger span:nth-child(2){opacity:0}
.open .burger span:nth-child(3){transform:translateY(-5px) rotate(-45deg)}

/* Hero */
.hero{min-height:100vh;min-height:100svh;display:flex;align-items:center;padding:96px 0 72px}
.hero .wrap{display:grid;grid-template-columns:1.25fr .9fr;gap:56px;align-items:center}
h1{font-size:clamp(3rem,9vw,7.2rem);line-height:.92;font-weight:800;letter-spacing:-.045em}
.hi{animation:rise .9s cubic-bezier(.2,.7,.2,1) both;animation-delay:var(--d,0s)}
@keyframes rise{from{opacity:0;transform:translateY(22px)}}
.role{margin:26px 0 18px;font-size:clamp(1.15rem,2.4vw,1.5rem);font-weight:500;color:var(--signal);min-height:1.5em}
.role::after{content:"";display:inline-block;width:3px;height:1em;margin-left:6px;vertical-align:-2px;background:var(--signal);animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.intro{max-width:52ch;color:var(--muted);font-size:1.08rem}
.actions{display:flex;flex-wrap:wrap;gap:12px;margin-top:34px}
.btn{display:inline-flex;align-items:center;gap:10px;padding:14px 22px;border-radius:999px;font-weight:600;border:1px solid var(--line);transition:transform .25s,background .25s,color .25s,border-color .25s}
.btn:hover{transform:translateY(-2px)}
.btn-p{background:var(--signal);color:var(--ink);border-color:var(--signal)}
.btn-p:hover{background:transparent;color:var(--signal)}
.btn-o:hover{border-color:var(--signal);color:var(--signal)}
.u{background:linear-gradient(currentColor,currentColor) 0 100%/0 1px no-repeat;transition:background-size .4s ease,color .3s}
.u:hover{background-size:100% 1px;color:var(--signal)}
.socials{display:flex;margin-top:40px}
.socials a{display:inline-flex;align-items:center;gap:10px;color:var(--muted);font-size:.95rem;padding-bottom:3px}
.socials a:hover{color:var(--text)}

/* Developer console */
.console{background:var(--panel);border:1px solid var(--line);border-radius:10px;overflow:hidden;box-shadow:0 40px 80px -40px rgba(0,0,0,.8)}
.console-bar{display:flex;align-items:center;justify-content:space-between;padding:12px 16px;border-bottom:1px solid var(--line);font:500 .75rem var(--mono);color:var(--muted)}
.live{display:inline-flex;align-items:center;gap:8px;color:var(--signal)}
.live::before{content:"";width:7px;height:7px;border-radius:50%;background:var(--signal);animation:pulse 2s infinite}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(94,234,212,.55)}70%,100%{box-shadow:0 0 0 9px rgba(94,234,212,0)}}
pre{font:400 .84rem/1.85 var(--mono);color:#C5CBDA;padding:20px;overflow-x:auto;white-space:pre}
.p{color:var(--ember)}
.v{color:var(--signal)}

/* Ticker */
.ticker{overflow:hidden;border-block:1px solid var(--line);padding:22px 0}
.track{display:flex;width:max-content;animation:tick 34s linear infinite}
.track span{padding-right:56px;font-size:clamp(1.3rem,3vw,2rem);font-weight:700;color:var(--muted);white-space:nowrap;letter-spacing:-.02em}
@keyframes tick{to{transform:translateX(-50%)}}

/* Sections */
section{padding:120px 0;scroll-margin-top:64px}
section+section{border-top:1px solid var(--line)}
h2{font-size:clamp(2.1rem,5vw,3.6rem);font-weight:700;letter-spacing:-.03em;line-height:1.05;margin-bottom:48px;max-width:18ch}
.about{display:grid;grid-template-columns:1.3fr 1fr;gap:64px;align-items:start}
.lede{font-size:clamp(1.25rem,2.3vw,1.6rem);line-height:1.4;letter-spacing:-.01em}
.about .body{margin-top:24px;color:var(--muted);max-width:60ch}
.about .body b{color:var(--text);font-weight:600}
dl div{padding:18px 0;border-top:1px solid var(--line)}
dt{font-size:.88rem;color:var(--muted)}
dd{font-size:1.05rem;font-weight:500;margin-top:2px}

/* Rows */
.row{display:grid;grid-template-columns:minmax(160px,240px) 1fr;gap:12px 40px;padding:30px 0;border-top:1px solid var(--line)}
.row h3{font-size:1.2rem;font-weight:600;line-height:1.3}
.muted{color:var(--muted);font-size:.95rem}
.tags{display:flex;flex-wrap:wrap;gap:10px 22px;font-size:1.1rem;font-weight:500}
.tags span{transition:color .25s}
.tags span:hover{color:var(--signal)}
.bul{display:grid;gap:10px;margin:18px 0;color:var(--muted)}
.bul li{position:relative;padding-left:22px}
.bul li::before{content:"";position:absolute;left:0;top:.72em;width:9px;height:2px;background:var(--signal)}
.stack{font-size:.92rem;color:var(--ember)}

/* Projects */
.list{border-bottom:1px solid var(--line)}
.proj{border-top:1px solid var(--line)}
.proj summary{list-style:none;cursor:pointer;display:grid;grid-template-columns:1fr auto;align-items:center;gap:8px 24px;padding:28px 0;transition:padding .35s ease}
.proj summary::-webkit-details-marker{display:none}
.proj summary:hover{padding-left:12px}
.pn{grid-column:1;grid-row:1;font-size:clamp(1.4rem,3vw,2.2rem);font-weight:700;letter-spacing:-.02em;transition:color .25s}
.pd{grid-column:1;grid-row:2;color:var(--muted);font-size:.98rem}
.pmark{grid-column:2;grid-row:1/3;font-size:1.8rem;line-height:1;color:var(--muted);transition:transform .35s ease,color .25s}
.proj summary:hover .pn,.proj[open] .pn{color:var(--signal)}
.proj[open] .pmark{transform:rotate(45deg);color:var(--signal)}
.pbody{padding:0 0 32px;max-width:72ch;color:var(--muted)}
.proj[open] .pbody{animation:open .5s cubic-bezier(.2,.7,.2,1)}
@keyframes open{from{opacity:0;transform:translateY(-8px)}}
.pbody p+p{margin-top:8px}

/* Contact */
.mail{font-size:clamp(1.3rem,4.6vw,3.4rem);font-weight:700;letter-spacing:-.03em;line-height:1.2}
.contact .intro{margin-bottom:36px}
footer{border-top:1px solid var(--line);padding:28px 0;color:var(--muted);font-size:.9rem}
footer .wrap{display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px}

/* Responsive */
@media (max-width:900px){
  .burger{display:block}
  .links{position:absolute;top:100%;left:0;right:0;flex-direction:column;gap:0;padding:8px 24px 20px;background:rgba(8,12,22,.98);border-bottom:1px solid var(--line);opacity:0;visibility:hidden;pointer-events:none;transform:translateY(-6px);transition:opacity .3s,transform .3s,visibility .3s}
  .links a{display:block;padding:14px 0;border-top:1px solid var(--line);color:var(--text);font-size:1.05rem}
  .open .links{opacity:1;visibility:visible;pointer-events:auto;transform:none}
  .hero .wrap,.about{grid-template-columns:1fr;gap:48px}
  .row{grid-template-columns:1fr;gap:10px}
}
@media (max-width:560px){
  section{padding:88px 0}
  .wrap{padding:0 20px}
  .hero{padding:110px 0 56px}
  h2{margin-bottom:36px}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important;scroll-behavior:auto!important}
}
</style>
</head>
<body>

<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="i-mail" viewBox="0 0 24 24"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m22 6-10 7L2 6"/></symbol>
  <symbol id="i-code" viewBox="0 0 24 24"><path d="m16 18 6-6-6-6M8 6l-6 6 6 6"/></symbol>
</svg>

<div id="prog"></div>

<header class="nav">
  <div class="wrap">
    <a class="brand" href="#top">Mahammadali</a>
    <nav>
      <ul class="links" id="links">
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#work">Work</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#education">Education</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
    <button class="burger" type="button" aria-label="Toggle navigation menu" aria-controls="links" aria-expanded="false"><span></span><span></span><span></span></button>
  </div>
</header>

<section class="hero" id="top">
  <div class="wrap">
    <div>
      <h1 class="hi" style="--d:.05s">Mahammadali<br>Aglodiya</h1>
      <p class="role hi" style="--d:.25s">I build <span id="typed">full-stack web applications.</span></p>
      <p class="intro hi" style="--d:.4s">Full-stack developer and AI/ML enthusiast turning ideas into practical, user-friendly applications across React interfaces, FastAPI and PHP backends, relational databases and AI-powered workflows.</p>
      <div class="actions hi" style="--d:.55s">
        <a class="btn btn-p" href="#work">See selected work</a>
        <a class="btn btn-o" href="mailto:mohammadaliaglodiya51@gmail.com"><svg class="ic" viewBox="0 0 24 24"><use href="#i-mail"/></svg>Email me</a>
      </div>
      <div class="socials hi" style="--d:.7s">
        <a class="u" href="https://github.com/TheTomCodes" target="_blank" rel="noopener"><svg class="ic" viewBox="0 0 24 24"><use href="#i-code"/></svg>github.com/TheTomCodes</a>
      </div>
    </div>
    <div class="console hi" style="--d:.35s">
      <div class="console-bar"><span>portfolio.sh</span><span class="live">online</span></div>
      <pre><span class="p">$</span> whoami
<span class="v">Mahammadali Aglodiya</span>

<span class="p">$</span> cat focus.txt
Full-stack web applications
AI/ML and computer vision
Document intelligence with Gemini

<span class="p">$</span> status
<span class="v">open to opportunities</span></pre>
    </div>
  </div>
</section>

<div class="ticker" aria-hidden="true">
  <div class="track">
    <span>Python</span><span>React</span><span>FastAPI</span><span>PostgreSQL</span><span>YOLOv8</span><span>OpenCV</span><span>Gemini API</span><span>Tesseract OCR</span><span>Flask</span><span>Leaflet.js</span>
    <span>Python</span><span>React</span><span>FastAPI</span><span>PostgreSQL</span><span>YOLOv8</span><span>OpenCV</span><span>Gemini API</span><span>Tesseract OCR</span><span>Flask</span><span>Leaflet.js</span>
  </div>
</div>

<section id="about">
  <div class="wrap about">
    <div>
      <h2>Building software that solves real problems.</h2>
      <p class="lede">I enjoy turning ideas into applications people actually use, with clean interfaces, solid APIs and data that holds together.</p>
      <div class="body">
        <p>My hands-on experience includes a <b>3-month Python Developer internship at BISAG-N, Gandhinagar</b>, where I worked on satellite-image object detection and backend API development.</p>
        <p style="margin-top:16px">I have also built projects involving <b>YOLOv8 computer vision</b>, <b>OCR-based document processing</b> and <b>LLM-powered document understanding</b> with the Google Gemini API.</p>
      </div>
    </div>
    <dl>
      <div><dt>Internship</dt><dd>Python Developer at BISAG-N, 3 months</dd></div>
      <div><dt>Focus</dt><dd>Full-stack apps and AI/ML integration</dd></div>
      <div><dt>Strengths</dt><dd>Backend APIs, databases, computer vision, document AI</dd></div>
      <div><dt>Education</dt><dd>MCA, 2024 to 2026</dd></div>
    </dl>
  </div>
</section>

<section id="skills">
  <div class="wrap">
    <h2>Tools I reach for</h2>
    <div class="row"><h3>Languages and frontend</h3><div class="tags"><span>Python</span><span>PHP</span><span>JavaScript</span><span>HTML5</span><span>CSS3</span><span>React</span><span>Tailwind CSS</span><span>Bootstrap</span><span>Leaflet.js</span></div></div>
    <div class="row"><h3>Backend and data</h3><div class="tags"><span>FastAPI</span><span>Flask</span><span>SQLAlchemy</span><span>JWT</span><span>MySQL</span><span>PostgreSQL</span><span>WordPress</span></div></div>
    <div class="row"><h3>AI and document intelligence</h3><div class="tags"><span>YOLOv8</span><span>OpenCV</span><span>Tesseract OCR</span><span>Google Gemini API</span></div></div>
    <div class="row"><h3>Tools</h3><div class="tags"><span>Git</span><span>GitHub</span><span>VS Code</span><span>Jupyter</span><span>XAMPP</span></div></div>
  </div>
</section>

<section id="work">
  <div class="wrap">
    <h2>Selected work</h2>
    <div class="list">
      <details class="proj" open>
        <summary><span class="pn">NeuroScan AI</span><span class="pd">Brain tumour detection and classification platform</span><span class="pmark" aria-hidden="true">+</span></summary>
        <div class="pbody">
          <ul class="bul">
            <li>React dashboard for scan analysis, patient records and analytics.</li>
            <li>Flask and YOLOv8 inference service with detection and classification model routing.</li>
            <li>OpenCV fallback for lesion segmentation.</li>
            <li>FastAPI with JWT authentication, bcrypt hashing and role-based access.</li>
            <li>SQLAlchemy and PostgreSQL records with ICD-10 codes, risk scoring and PDF report export.</li>
          </ul>
          <p class="stack">Python, React, FastAPI, Flask, YOLOv8, PostgreSQL</p>
        </div>
      </details>
      <details class="proj">
        <summary><span class="pn">Scanline</span><span class="pd">AI document processing with OCR and Gemini</span><span class="pmark" aria-hidden="true">+</span></summary>
        <div class="pbody">
          <ul class="bul">
            <li>OCR and Google Gemini API for document classification and key-field extraction.</li>
            <li>Low-confidence extractions flagged for human review.</li>
            <li>Full-text search, CSV export and an audit log.</li>
            <li>Admin dashboard on a FastAPI and PostgreSQL backend with a React interface.</li>
          </ul>
          <p class="stack">FastAPI, PostgreSQL, React, Tesseract OCR, Gemini API</p>
        </div>
      </details>
      <details class="proj">
        <summary><span class="pn">Satellite Image Detection</span><span class="pd">GIS platform running custom YOLOv8 models on satellite imagery</span><span class="pmark" aria-hidden="true">+</span></summary>
        <div class="pbody">
          <ul class="bul">
            <li>React interface with an automated dashboard, statistics and report rendering.</li>
            <li>FastAPI and Flask detection pipelines.</li>
            <li>Leaflet.js map layers and client-side drawing tools.</li>
            <li>Coordinate capture that triggers real-time detection workflows.</li>
          </ul>
          <p class="stack">Python, React, YOLOv8, OpenCV, Leaflet.js</p>
        </div>
      </details>
      <details class="proj">
        <summary><span class="pn">Society Management System</span><span class="pd">Multi-role residential operations and ledger tracking</span><span class="pmark" aria-hidden="true">+</span></summary>
        <div class="pbody">
          <p>Maintenance tracking, building communication, resident profiles and ledger entries.</p>
          <p class="stack">PHP, MySQL, JavaScript, Bootstrap</p>
        </div>
      </details>
      <details class="proj">
        <summary><span class="pn">Grocery Store Management System</span><span class="pd">Inventory, point of sale and invoicing</span><span class="pmark" aria-hidden="true">+</span></summary>
        <div class="pbody">
          <p>Stock-variance detection, real-time invoicing and transaction history.</p>
          <p class="stack">PHP, SQL, JavaScript, Bootstrap</p>
        </div>
      </details>
      <details class="proj">
        <summary><span class="pn">Classroom Management System</span><span class="pd">Attendance, student records and assignments</span><span class="pmark" aria-hidden="true">+</span></summary>
        <div class="pbody">
          <p>Assignment tracking and role-based instructor and student access.</p>
          <p class="stack">PHP, MySQL, JavaScript, Tailwind CSS</p>
        </div>
      </details>
      <details class="proj">
        <summary><span class="pn">Employee Management System</span><span class="pd">HR records, organisation structure and position logs</span><span class="pmark" aria-hidden="true">+</span></summary>
        <div class="pbody">
          <p>Employee records, organisational structure, position logs and administrative tracking.</p>
          <p class="stack">PHP, MySQL, JavaScript, Tailwind CSS</p>
        </div>
      </details>
    </div>
  </div>
</section>

<section id="experience">
  <div class="wrap">
    <h2>Experience</h2>
    <div class="row">
      <div class="muted">Internship<br>3 months<br>BISAG-N, Gandhinagar, Gujarat</div>
      <div>
        <h3>Python Developer Intern</h3>
        <ul class="bul">
          <li>Developed a satellite image detection system using YOLOv8 for object detection on geospatial imagery.</li>
          <li>Built RESTful APIs with FastAPI and Flask.</li>
          <li>Worked with PostgreSQL and the SQLAlchemy ORM for relational data management.</li>
          <li>Implemented JWT-based authentication.</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section id="education">
  <div class="wrap">
    <h2>Education</h2>
    <div class="row">
      <div class="muted">2024 to 2026</div>
      <div><h3>Master of Computer Applications (MCA)</h3><p class="muted" style="margin-top:6px">L. J. Institute of Computer Applications, Ahmedabad</p></div>
    </div>
    <div class="row">
      <div class="muted">2021 to 2024</div>
      <div><h3>Bachelor of Computer Applications (BCA)</h3><p class="muted" style="margin-top:6px">I.T. Sheliya Jafari B.C.A. College, Siddhpur</p></div>
    </div>
  </div>
</section>

<section id="github">
  <div class="wrap">
    <h2>Code on GitHub</h2>
    <div class="row">
      <h3>TheTomCodes</h3>
      <div>
        <p class="muted">Repositories and projects across full-stack development, AI/ML and document automation.</p>
        <a class="u" href="https://github.com/TheTomCodes" target="_blank" rel="noopener" style="display:inline-block;margin-top:16px;font-weight:600">Open GitHub profile</a>
      </div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="wrap">
    <h2>Let's build something useful.</h2>
    <p class="intro">I'm interested in full-stack development, Python backend work and practical AI/ML applications.</p>
    <a class="mail u" href="mailto:mohammadaliaglodiya51@gmail.com">mohammadaliaglodiya51@gmail.com</a>
  </div>
</section>

<footer>
  <div class="wrap">
    <span>&copy; <span id="yr"></span> Mahammadali Aglodiya</span>
    <span>Built with HTML, CSS and JavaScript</span>
  </div>
</footer>

<script>
const nav = document.querySelector('.nav');
const burger = document.querySelector('.burger');
const prog = document.getElementById('prog');
const typed = document.getElementById('typed');

if (nav && burger) {
burger.addEventListener('click', () => {
  const open = nav.classList.toggle('open');
  burger.setAttribute('aria-expanded', String(open));
});
document.querySelectorAll('.links a').forEach(a => a.addEventListener('click', () => {
  nav.classList.remove('open');
  burger.setAttribute('aria-expanded', 'false');
}));
}

document.addEventListener('keydown', event => {
  if (event.key === 'Escape' && nav && burger) {
    nav.classList.remove('open');
    burger.setAttribute('aria-expanded', 'false');
    burger.focus();
  }
});

const onScroll = () => {
  const h = document.documentElement;
  const max = h.scrollHeight - h.clientHeight;
  if (prog) prog.style.transform = `scaleX(${max > 0 ? h.scrollTop / max : 0})`;
  if (nav) nav.classList.toggle('scrolled', window.scrollY > 10);
};
window.addEventListener('scroll', onScroll, { passive: true });
window.addEventListener('resize', () => {
  if (window.innerWidth > 900 && nav && burger) {
    nav.classList.remove('open');
    burger.setAttribute('aria-expanded', 'false');
  }
});
onScroll();

const words = [
  'full-stack web applications.',
  'AI/ML systems with real-world impact.',
  'document intelligence with Gemini.',
  'products from idea to launch.'
];
if (typed && window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
  typed.textContent = words[0];
} else if (typed) {
  let w = 0, c = 0, del = false;
  const tick = () => {
    const t = words[w];
    if (!del) {
      c++;
      typed.textContent = t.slice(0, c);
      if (c === t.length) { del = true; setTimeout(tick, 1800); return; }
    } else {
      c--;
      typed.textContent = t.slice(0, c);
      if (c === 0) { del = false; w = (w + 1) % words.length; }
    }
    setTimeout(tick, del ? 38 : 72);
  };
  tick();
}

const year = document.getElementById('yr');
if (year) year.textContent = new Date().getFullYear();
</script>
</body>
</html>
