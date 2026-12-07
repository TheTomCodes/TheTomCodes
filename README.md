<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#07090f" />
  <meta name="description" content="Mahammadali Aglodiya, full-stack developer and AI/ML enthusiast building web applications, computer vision pipelines and document intelligence tools." />
  <title>Mahammadali Aglodiya | Full-Stack Developer and AI/ML</title>

  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='24' fill='%23ffb547'/%3E%3Ctext x='50' y='64' font-size='40' text-anchor='middle' font-family='monospace' font-weight='700' fill='%2307090f'%3ETC%3C/text%3E%3C/svg%3E" />

  <!-- Fonts and icons (CDN) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400..800&amp;family=JetBrains+Mono:wght@400;500;700&amp;display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Site styles (CDN via jsDelivr) -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/TheTomCodes/thetomcodes.github.io@main/style.css" />
</head>
<body>

  <div class="bg-layer" aria-hidden="true">
    <div class="blob b1"></div>
    <div class="blob b2"></div>
    <div class="blob b3"></div>
  </div>
  <div class="cursor-glow" id="cursor-glow" aria-hidden="true"></div>
  <div class="progress" aria-hidden="true"></div>

  <!-- NAV -->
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

    <!-- HERO -->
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
          <div class="chip-float f1"><i class="fa-solid fa-eye"></i><span><b>YOLOv8</b><small>4 objects detected</small></span></div>
          <div class="chip-float f2"><i class="fa-solid fa-gem"></i><span><b>Gemini</b><small>Key fields extracted</small></span></div>

          <figure class="viewport tilt">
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

    <!-- TICKER (JS duplicates this group for a seamless loop) -->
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
      </div>
    </div>

    <!-- KPIs -->
    <section class="kpis-section" aria-label="Highlights">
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

    <!-- ABOUT -->
    <section id="about">
      <div class="container about-grid">
        <div>
          <h2 class="reveal">Ideas in, working products out.</h2>
          <p class="lead reveal" style="--d:.1s">My hands-on work includes a 3-month Python Developer internship at BISAG-N, Gandhinagar, where I built satellite-image object detection and backend APIs.</p>
          <p class="reveal" style="--d:.2s">I've also built YOLOv8 computer vision systems, OCR-based document processing and LLM-powered document understanding with the Google Gemini API.</p>

          <div class="layers">
            <div class="layer reveal" style="--c:var(--sky); --d:.1s">
              <i class="fa-solid fa-palette"></i><h4>Frontend</h4>
              <p>Responsive interfaces in React, Tailwind and Bootstrap.</p>
            </div>
            <div class="layer reveal" style="--c:var(--teal); --d:.18s">
              <i class="fa-solid fa-server"></i><h4>Backend APIs</h4>
              <p>REST services with FastAPI and Flask, secured with JWT.</p>
            </div>
            <div class="layer reveal" style="--c:var(--violet); --d:.26s">
              <i class="fa-solid fa-database"></i><h4>Database</h4>
              <p>Relational data with MySQL, PostgreSQL and SQLAlchemy.</p>
            </div>
            <div class="layer reveal" style="--c:var(--rose); --d:.34s">
              <i class="fa-solid fa-brain"></i><h4>AI and ML</h4>
              <p>YOLOv8 vision, OCR and Gemini document understanding.</p>
            </div>
            <div class="layer reveal" style="--c:var(--amber); --d:.42s">
              <i class="fa-solid fa-rocket"></i><h4>Useful product</h4>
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

    <!-- STACK -->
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

    <!-- WORK -->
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
              <div><h3>NeuroScan AI</h3><p class="p-sub">Brain tumour detection platform</p></div>
            </div>
            <p>A full-stack medical imaging project for brain tumour detection and classification, with scan analysis, patient records and analytics.</p>
            <ul class="p-list">
              <li>React dashboard for scan analysis, patient records and analytics.</li>
              <li>Flask and YOLOv8 inference with model routing, plus an OpenCV fallback for lesion segmentation.</li>
              <li>FastAPI with JWT authentication, bcrypt hashing and role-based access.</li>
              <li>SQLAlchemy and PostgreSQL records with ICD-10 codes, risk scoring and PDF report export.</li>
            </ul>
            <div class="pipe" aria-label="NeuroScan processing pipeline">
              <span class="node">Scan upload</span><i class="flow"></i>
              <span class="node">YOLOv8</span><i class="flow"></i>
              <span class="node">OpenCV</span><i class="flow"></i>
              <span class="node">PDF report</span>
            </div>
            <div class="tags">
              <span class="tag">Python</span><span class="tag">React</span><span class="tag">FastAPI</span><span class="tag">YOLOv8</span><span class="tag">PostgreSQL</span>
            </div>
          </article>

          <article class="project spot side reveal" style="--accent:var(--teal); --d:.1s">
            <div class="p-head">
              <span class="p-icon"><i class="fa-solid fa-file-lines"></i></span>
              <div><h3>Scanline</h3><p class="p-sub">AI document processing</p></div>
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
              <div><h3>Satellite Image Detection</h3><p class="p-sub">AI and GIS detection platform</p></div>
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
              <div><h3>Management systems</h3><p class="p-sub">Multi-role web apps in PHP</p></div>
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

    <!-- EXPERIENCE -->
    <section id="experience">
      <div class="container">
        <header class="sec-head reveal"><h2>Experience</h2></header>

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

    <!-- GITHUB -->
    <section id="github">
      <div class="container">
        <header class="sec-head reveal">
          <h2>On GitHub</h2>
          <p>Live numbers from my public profile, plus activity stats.</p>
        </header>

        <div class="gh-grid">
          <div class="gh-stats">
            <div class="gh-stat reveal" style="--c:var(--amber)">
              <div><strong id="gh-followers">&mdash;</strong><p>Followers</p></div>
              <i class="fa-solid fa-user-group"></i>
            </div>
            <div class="gh-stat reveal" style="--c:var(--sky); --d:.1s">
              <div><strong id="gh-repos">&mdash;</strong><p>Public repositories</p></div>
              <i class="fa-solid fa-folder-open"></i>
            </div>
            <a class="gh-stat reveal" style="--c:var(--violet); --d:.2s" href="https://github.com/TheTomCodes" target="_blank" rel="noopener">
              <div><strong><i class="fa-brands fa-github"></i></strong><p>TheTomCodes on GitHub</p></div>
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

    <!-- CONTACT -->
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

  <!-- Site script (CDN via jsDelivr) -->
  <script src="https://cdn.jsdelivr.net/gh/TheTomCodes/thetomcodes.github.io@main/app.js" defer></script>
</body>
</html>
