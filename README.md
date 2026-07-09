# HEMA-BOOSHAN

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HEMABOOSHAN_N :: root@portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,100..800;1,100..800&family=Bebas+Neue&family=Oxanium:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#060a08;
    --bg-panel:#0b120e;
    --bg-panel-2:#0e1712;
    --green:#39ff9e;
    --green-dim:#1c6b47;
    --cyan:#4be3ff;
    --cyan-dim:#155a6b;
    --amber:#ffb020;
    --amber-dim:#7a5416;
    --text:#c8ffe4;
    --text-dim:#5f8f79;
    --line:#12241a;
    --danger:#ff4d5e;
    --mono: 'JetBrains Mono', monospace;
    --display: 'Bebas Neue', sans-serif;
    --ui: 'Oxanium', sans-serif;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:
      radial-gradient(ellipse at top left, rgba(57,255,158,0.05), transparent 45%),
      radial-gradient(ellipse at bottom right, rgba(75,227,255,0.05), transparent 45%),
      var(--bg);
    color:var(--text);
    font-family:var(--mono);
    overflow-x:hidden;
    min-height:100vh;
  }
  ::selection{background:var(--green);color:#04140b;}
  ::-webkit-scrollbar{width:10px;}
  ::-webkit-scrollbar-track{background:var(--bg);}
  ::-webkit-scrollbar-thumb{background:var(--green-dim);border:2px solid var(--bg);}

  /* scanline / crt overlay */
  .crt{
    pointer-events:none;
    position:fixed; inset:0; z-index:9999;
    background:repeating-linear-gradient(
      to bottom,
      rgba(0,0,0,0) 0px,
      rgba(0,0,0,0) 2px,
      rgba(0,0,0,0.10) 3px
    );
    mix-blend-mode:overlay;
    opacity:0.5;
  }
  .noise-vignette{
    pointer-events:none;
    position:fixed; inset:0; z-index:9998;
    box-shadow: inset 0 0 180px rgba(0,0,0,0.75);
  }

  a{color:inherit;}
  .hidden{display:none !important;}

  /* ============ BIOS BOOT SCREEN ============ */
  #boot{
    position:fixed; inset:0; z-index:10000;
    background:#000;
    color:#3dffa0;
    font-family:var(--mono);
    padding:28px 34px;
    font-size:14px;
    line-height:1.55;
    white-space:pre-wrap;
    overflow:hidden;
  }
  #boot .boot-header{color:var(--cyan);margin-bottom:10px;}
  #boot .boot-ok{color:var(--green);}
  #boot .boot-warn{color:var(--amber);}
  #boot .boot-line{opacity:0;animation:fadeIn .05s forwards;}
  #boot-bar-wrap{
    margin-top:16px;
    border:1px solid var(--green-dim);
    width:100%; max-width:520px; height:14px;
    position:relative;
  }
  #boot-bar{
    height:100%; width:0%;
    background:repeating-linear-gradient(45deg,var(--green),var(--green) 6px,#0a2a1a 6px,#0a2a1a 12px);
    transition:width .12s linear;
  }
  #boot-skip{
    position:absolute; bottom:28px; right:34px;
    color:var(--text-dim); font-size:11px;
    border:1px solid var(--line); padding:6px 10px;
    cursor:pointer; background:transparent; font-family:var(--mono);
  }
  #boot-skip:hover{color:var(--green);border-color:var(--green-dim);}
  @keyframes fadeIn{to{opacity:1;}}
  #boot.fade-out{
    animation:bootFadeOut .5s ease forwards;
  }
  @keyframes bootFadeOut{
    0%{opacity:1; filter:brightness(3);}
    100%{opacity:0; filter:brightness(1); visibility:hidden;}
  }

  /* ============ SITE WRAPPER ============ */
  #site{opacity:0; transition:opacity .6s ease;}
  #site.visible{opacity:1;}

  /* ============ NAVBAR ============ */
  header.osbar{
    position:sticky; top:0; z-index:500;
    background:rgba(6,10,8,0.9);
    backdrop-filter:blur(6px);
    border-bottom:1px solid var(--line);
    display:flex; align-items:center; justify-content:space-between;
    padding:10px 22px;
    font-family:var(--ui);
  }
  .osbar-left{display:flex; align-items:center; gap:10px;}
  .os-dot{width:9px;height:9px;border-radius:50%;background:var(--green);box-shadow:0 0 8px var(--green);}
  .os-title{font-weight:700; letter-spacing:.12em; font-size:13px; color:var(--green);}
  .os-title span{color:var(--text-dim); font-weight:500;}
  nav.os-tabs{display:flex; gap:2px;}
  nav.os-tabs a{
    font-family:var(--ui); font-size:11.5px; letter-spacing:.08em;
    text-decoration:none; color:var(--text-dim);
    padding:8px 12px; border:1px solid transparent;
    text-transform:uppercase; font-weight:600;
    transition:.15s;
  }
  nav.os-tabs a:hover{color:var(--green); border-color:var(--green-dim); background:rgba(57,255,158,0.05);}
  .osbar-right{display:flex; align-items:center; gap:16px; font-size:12px; color:var(--cyan);}
  #clock{font-variant-numeric:tabular-nums; letter-spacing:.05em;}
  .status-pill{
    border:1px solid var(--amber-dim); color:var(--amber);
    padding:3px 8px; font-size:10px; letter-spacing:.1em; font-family:var(--ui);
  }
  .menu-btn{display:none; background:none; border:1px solid var(--line); color:var(--green); font-family:var(--mono); padding:6px 10px;}

  @media (max-width:820px){
    nav.os-tabs{position:fixed; top:52px; left:0; right:0; background:#060a08; border-bottom:1px solid var(--line); flex-direction:column; padding:8px; display:none;}
    nav.os-tabs.open{display:flex;}
    .menu-btn{display:block;}
    .osbar-right span.hide-mobile{display:none;}
  }

  section{padding:90px 8vw; position:relative;}
  .section-tag{
    font-family:var(--ui); font-size:11px; letter-spacing:.25em; color:var(--amber);
    text-transform:uppercase; margin-bottom:10px; display:flex; align-items:center; gap:10px;
  }
  .section-tag::before{content:'//'; color:var(--green-dim);}
  h2.section-title{
    font-family:var(--display); font-size:clamp(32px,5vw,54px);
    letter-spacing:.03em; margin:0 0 40px 0; color:var(--text);
    text-transform:uppercase;
  }
  h2.section-title .accent{color:var(--green); text-shadow:0 0 18px rgba(57,255,158,0.5);}

  /* ============ HERO ============ */
  .hero{
    min-height:92vh;
    display:flex; flex-direction:column; justify-content:center;
    padding:60px 8vw;
    border-bottom:1px solid var(--line);
    position:relative;
  }
  .hero-eyebrow{
    font-family:var(--ui); color:var(--cyan); font-size:12px; letter-spacing:.3em;
    text-transform:uppercase; margin-bottom:18px; display:flex; gap:10px; align-items:center;
  }
  .hero-eyebrow .blinker{width:8px;height:8px;background:var(--cyan);animation:blink 1s steps(1) infinite;}
  @keyframes blink{50%{opacity:0;}}

  .glitch-title{
    font-family:var(--display);
    font-size:clamp(48px,10vw,128px);
    line-height:0.92;
    text-transform:uppercase;
    letter-spacing:.01em;
    color:var(--text);
    position:relative;
    margin:0;
    text-shadow:0 0 30px rgba(57,255,158,0.15);
  }
  .glitch-title .g{
    position:relative;
    display:inline-block;
  }
  .glitch-title .g::before, .glitch-title .g::after{
    content:attr(data-text);
    position:absolute; left:0; top:0; width:100%; height:100%;
    overflow:hidden; background:var(--bg);
  }
  .glitch-title .g::before{
    left:2px; text-shadow:-2px 0 var(--cyan); animation:glitchTop 4.5s infinite linear alternate-reverse;
  }
  .glitch-title .g::after{
    left:-2px; text-shadow:2px 0 var(--amber); animation:glitchBot 3.7s infinite linear alternate-reverse;
  }
  @keyframes glitchTop{
    0%,90%,100%{clip-path:inset(0 0 100% 0); opacity:0;}
    91%{clip-path:inset(10% 0 60% 0); opacity:1;}
    93%{clip-path:inset(40% 0 20% 0); opacity:1;}
    95%{clip-path:inset(70% 0 5% 0); opacity:1;}
    97%{opacity:0;}
  }
  @keyframes glitchBot{
    0%,85%,100%{clip-path:inset(0 0 100% 0); opacity:0;}
    86%{clip-path:inset(60% 0 10% 0); opacity:1;}
    89%{clip-path:inset(20% 0 55% 0); opacity:1;}
    92%{opacity:0;}
  }

  .hero-sub{
    font-family:var(--ui); font-size:clamp(14px,2vw,18px); color:var(--text-dim);
    max-width:620px; margin:22px 0 34px 0; line-height:1.6;
  }
  .hero-sub b{color:var(--green); font-weight:600;}

  .terminal{
    background:var(--bg-panel);
    border:1px solid var(--line);
    max-width:640px;
    box-shadow:0 0 0 1px rgba(57,255,158,0.03), 0 20px 60px rgba(0,0,0,0.5);
  }
  .term-bar{
    display:flex; align-items:center; gap:8px;
    padding:9px 12px; border-bottom:1px solid var(--line);
    background:var(--bg-panel-2);
    font-family:var(--ui); font-size:11px; color:var(--text-dim);
  }
  .term-dot{width:10px;height:10px;border-radius:50%;}
  .term-dot.r{background:#ff5f57;}
  .term-dot.y{background:#febc2e;}
  .term-dot.g{background:#28c840;}
  .term-body{padding:16px 18px; font-size:13.5px; min-height:110px;}
  .term-line{color:var(--text-dim); margin-bottom:6px;}
  .term-line .prompt{color:var(--green); margin-right:8px;}
  #typing{color:var(--cyan);}
  .cursor{display:inline-block; width:8px; height:15px; background:var(--green); margin-left:2px; animation:blink 0.9s steps(1) infinite; vertical-align:middle;}

  .hero-cta{display:flex; gap:14px; margin-top:30px; flex-wrap:wrap;}
  .btn{
    font-family:var(--ui); font-weight:700; font-size:12px; letter-spacing:.1em;
    text-transform:uppercase; padding:13px 22px; text-decoration:none;
    border:1px solid var(--green); color:var(--green); background:rgba(57,255,158,0.06);
    transition:.15s;
  }
  .btn:hover{background:var(--green); color:#03110a; box-shadow:0 0 22px rgba(57,255,158,0.4);}
  .btn.alt{border-color:var(--cyan); color:var(--cyan); background:rgba(75,227,255,0.05);}
  .btn.alt:hover{background:var(--cyan); color:#031319; box-shadow:0 0 22px rgba(75,227,255,0.4);}

  .scroll-hint{
    position:absolute; bottom:26px; left:8vw; font-family:var(--ui);
    font-size:10.5px; color:var(--text-dim); letter-spacing:.2em; text-transform:uppercase;
    display:flex; align-items:center; gap:8px;
  }
  .scroll-hint .bar{width:1px;height:26px;background:linear-gradient(var(--green),transparent); animation:scrollDown 1.6s infinite;}
  @keyframes scrollDown{0%{transform:translateY(-6px); opacity:0;}50%{opacity:1;}100%{transform:translateY(10px); opacity:0;}}

  /* ============ SKILLS ============ */
  .skills-grid{
    display:grid; grid-template-columns:repeat(auto-fit, minmax(240px,1fr)); gap:18px;
  }
  .skill-card{
    background:var(--bg-panel); border:1px solid var(--line); padding:18px 20px;
    transition:.2s;
  }
  .skill-card:hover{border-color:var(--green-dim); transform:translateY(-3px);}
  .skill-card-head{display:flex; justify-content:space-between; align-items:center; margin-bottom:14px; font-family:var(--ui);}
  .skill-card-head h3{margin:0; font-size:13px; letter-spacing:.1em; color:var(--text); text-transform:uppercase;}
  .skill-card-head .tag{font-size:10px; color:var(--amber); border:1px solid var(--amber-dim); padding:2px 6px;}
  .skill-item{margin-bottom:12px;}
  .skill-item:last-child{margin-bottom:0;}
  .skill-item-top{display:flex; justify-content:space-between; font-size:12px; margin-bottom:5px; color:var(--text-dim);}
  .skill-item-top span:last-child{color:var(--cyan); font-family:var(--mono);}
  .bar-track{height:6px; background:#0d1811; border:1px solid var(--line); position:relative; overflow:hidden;}
  .bar-fill{height:100%; background:linear-gradient(90deg,var(--green-dim),var(--green)); width:0%; transition:width 1.1s ease;}

  /* ============ EXPERIENCE TIMELINE ============ */
  .timeline{position:relative; max-width:820px; margin-left:6px; padding-left:26px; border-left:1px dashed var(--green-dim);}
  .tl-item{position:relative; padding-bottom:44px;}
  .tl-item:last-child{padding-bottom:0;}
  .tl-item::before{
    content:''; position:absolute; left:-32px; top:2px; width:11px; height:11px;
    background:var(--bg); border:2px solid var(--green); border-radius:50%;
    box-shadow:0 0 10px rgba(57,255,158,0.5);
  }
  .tl-log{font-family:var(--mono); font-size:11px; color:var(--text-dim); margin-bottom:6px; letter-spacing:.03em;}
  .tl-log .ok{color:var(--green);}
  .tl-title{font-family:var(--ui); font-size:16px; font-weight:700; color:var(--text); margin:0 0 4px 0; text-transform:uppercase; letter-spacing:.03em;}
  .tl-org{font-size:12.5px; color:var(--cyan); margin-bottom:10px; font-family:var(--ui);}
  .tl-desc{font-size:13px; color:var(--text-dim); line-height:1.7; max-width:600px;}
  .tl-desc li{margin-bottom:4px;}
  .tl-meta{display:inline-block; font-size:10.5px; color:var(--amber); border:1px solid var(--amber-dim); padding:2px 7px; margin-top:8px; font-family:var(--ui);}

  /* ============ PROJECTS ============ */
  .projects-grid{display:grid; grid-template-columns:repeat(auto-fit, minmax(320px,1fr)); gap:22px;}
  .proj-card{
    background:var(--bg-panel); border:1px solid var(--line); display:flex; flex-direction:column;
    transition:.2s; position:relative; overflow:hidden;
  }
  .proj-card:hover{border-color:var(--cyan-dim); box-shadow:0 0 25px rgba(75,227,255,0.08);}
  .proj-fbar{
    display:flex; align-items:center; justify-content:space-between;
    padding:10px 16px; border-bottom:1px solid var(--line); background:var(--bg-panel-2);
    font-family:var(--ui); font-size:11px; color:var(--text-dim);
  }
  .proj-fbar .path::before{content:'📁 '; opacity:.6;}
  .proj-body{padding:22px; flex:1; display:flex; flex-direction:column;}
  .proj-body h3{font-family:var(--display); letter-spacing:.03em; font-size:26px; color:var(--green); margin:0 0 10px 0; text-transform:uppercase;}
  .proj-body p{font-size:13px; color:var(--text-dim); line-height:1.7; flex:1;}
  .tech-tags{display:flex; flex-wrap:wrap; gap:7px; margin-top:14px;}
  .tech-tags span{
    font-size:10.5px; font-family:var(--mono); color:var(--cyan); border:1px solid var(--cyan-dim);
    padding:3px 8px; background:rgba(75,227,255,0.04);
  }

  /* ============ EDUCATION strip ============ */
  .edu-strip{display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:18px; margin-top:10px;}
  .edu-card{border:1px solid var(--line); padding:16px 18px; background:var(--bg-panel);}
  .edu-card .sc{font-family:var(--ui); font-size:10px; color:var(--amber); letter-spacing:.15em; margin-bottom:6px;}
  .edu-card .name{font-family:var(--ui); font-weight:700; font-size:14px; color:var(--text);}
  .edu-card .yrs{font-size:11px; color:var(--text-dim); margin:5px 0;}
  .edu-card .score{font-family:var(--mono); font-size:12px; color:var(--green);}

  /* ============ CONTACT / TERMINAL ============ */
  .contact-wrap{max-width:760px;}
  .contact-term{
    background:var(--bg-panel); border:1px solid var(--green-dim);
    box-shadow:0 0 40px rgba(57,255,158,0.06);
  }
  .contact-term .term-body{min-height:280px; max-height:380px; overflow-y:auto; font-size:13px;}
  .contact-term .term-body .out{color:var(--text-dim); margin:0 0 4px 0; white-space:pre-wrap; line-height:1.6;}
  .contact-term .term-body .out.ok{color:var(--green);}
  .contact-term .term-body .out.hl{color:var(--cyan);}
  .contact-term .term-body .out.warn{color:var(--amber);}
  .input-row{display:flex; align-items:center; border-top:1px solid var(--line); padding:10px 16px; gap:8px;}
  .input-row .prompt{color:var(--green); font-size:13px;}
  .input-row input{
    flex:1; background:transparent; border:none; outline:none; color:var(--text);
    font-family:var(--mono); font-size:13px; caret-color:var(--green);
  }
  .contact-hint{font-size:11px; color:var(--text-dim); margin-top:12px; font-family:var(--ui); letter-spacing:.03em;}
  .contact-hint code{color:var(--amber); background:rgba(255,176,32,0.06); padding:1px 5px;}
  .direct-links{display:flex; gap:14px; margin-top:24px; flex-wrap:wrap;}
  .direct-links a{
    font-family:var(--ui); font-size:11.5px; color:var(--text-dim); text-decoration:none;
    border:1px solid var(--line); padding:9px 14px; letter-spacing:.05em; transition:.15s;
  }
  .direct-links a:hover{color:var(--green); border-color:var(--green-dim);}

  footer{
    padding:26px 8vw; border-top:1px solid var(--line); text-align:center;
    font-family:var(--ui); font-size:11px; color:var(--text-dim); letter-spacing:.08em;
  }
  footer .accent{color:var(--green);}

  @media (max-width:600px){
    section{padding:70px 6vw;}
    .hero{padding:100px 6vw 60px;}
  }
</style>
</head>
<body>

<div class="crt"></div>
<div class="noise-vignette"></div>

<!-- ============ BIOS BOOT SCREEN ============ -->
<div id="boot">
  <div id="boot-log"></div>
  <div id="boot-bar-wrap"><div id="boot-bar"></div></div>
  <button id="boot-skip">SKIP [ENTER]</button>
</div>

<!-- ============ SITE ============ -->
<div id="site">

  <header class="osbar">
    <div class="osbar-left">
      <span class="os-dot"></span>
      <span class="os-title">HEMABOOSHAN_OS <span>v1.0</span></span>
    </div>
    <nav class="os-tabs" id="navTabs">
      <a href="#home">Home</a>
      <a href="#skills">Skills</a>
      <a href="#experience">Experience</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
    <div class="osbar-right">
      <span class="status-pill">STATUS: OPEN_TO_WORK</span>
      <span id="clock" class="hide-mobile">--:--:--</span>
      <button class="menu-btn" id="menuBtn">≡</button>
    </div>
  </header>

  <!-- ============ HERO ============ -->
  <section class="hero" id="home">
    <div class="hero-eyebrow"><span class="blinker"></span> SESSION AUTHENTICATED — WELCOME, GUEST</div>
    <h1 class="glitch-title">
      <span class="g" data-text="HEMABOOSHAN">HEMABOOSHAN</span><br>
      <span class="g" data-text="N.exe" style="color:var(--green);">N<span style="color:var(--cyan);">.</span>exe</span>
    </h1>
    <p class="hero-sub">
      Aspiring <b>Data Scientist</b> based in Chennai, India — training in Python, SQL, and applied
      machine learning through the MSA Program. Building predictive models, cleaning messy data,
      and learning to turn numbers into decisions.
    </p>

    <div class="terminal">
      <div class="term-bar">
        <span class="term-dot r"></span><span class="term-dot y"></span><span class="term-dot g"></span>
        &nbsp;guest@portfolio: ~
      </div>
      <div class="term-body">
        <div class="term-line"><span class="prompt">$</span>whoami</div>
        <div class="term-line">hemaboooshan_n — <span id="typing"></span><span class="cursor"></span></div>
      </div>
    </div>

    <div class="hero-cta">
      <a href="#projects" class="btn">./view_projects</a>
      <a href="#contact" class="btn alt">$ contact --init</a>
    </div>

    <div class="scroll-hint"><div class="bar"></div>SCROLL</div>
  </section>

  <!-- ============ SKILLS ============ -->
  <section id="skills">
    <div class="section-tag">module_02</div>
    <h2 class="section-title">Skill <span class="accent">Tree</span></h2>

    <div class="skills-grid">
      <div class="skill-card">
        <div class="skill-card-head"><h3>Languages</h3><span class="tag">core</span></div>
        <div class="skill-item"><div class="skill-item-top"><span>Python</span><span>75%</span></div><div class="bar-track"><div class="bar-fill" data-fill="75"></div></div></div>
        <div class="skill-item"><div class="skill-item-top"><span>SQL</span><span>65%</span></div><div class="bar-track"><div class="bar-fill" data-fill="65"></div></div></div>
        <div class="skill-item"><div class="skill-item-top"><span>HTML / CSS</span><span>60%</span></div><div class="bar-track"><div class="bar-fill" data-fill="60"></div></div></div>
      </div>

      <div class="skill-card">
        <div class="skill-card-head"><h3>Data Science</h3><span class="tag">applied</span></div>
        <div class="skill-item"><div class="skill-item-top"><span>Pandas / NumPy</span><span>70%</span></div><div class="bar-track"><div class="bar-fill" data-fill="70"></div></div></div>
        <div class="skill-item"><div class="skill-item-top"><span>Data Cleaning</span><span>72%</span></div><div class="bar-track"><div class="bar-fill" data-fill="72"></div></div></div>
        <div class="skill-item"><div class="skill-item-top"><span>Visualization</span><span>68%</span></div><div class="bar-track"><div class="bar-fill" data-fill="68"></div></div></div>
      </div>

      <div class="skill-card">
        <div class="skill-card-head"><h3>ML Toolkit</h3><span class="tag">growing</span></div>
        <div class="skill-item"><div class="skill-item-top"><span>Scikit-learn</span><span>55%</span></div><div class="bar-track"><div class="bar-fill" data-fill="55"></div></div></div>
        <div class="skill-item"><div class="skill-item-top"><span>TensorFlow / Keras</span><span>50%</span></div><div class="bar-track"><div class="bar-fill" data-fill="50"></div></div></div>
        <div class="skill-item"><div class="skill-item-top"><span>XGBoost</span><span>48%</span></div><div class="bar-track"><div class="bar-fill" data-fill="48"></div></div></div>
      </div>

      <div class="skill-card">
        <div class="skill-card-head"><h3>Database</h3><span class="tag">infra</span></div>
        <div class="skill-item"><div class="skill-item-top"><span>MySQL</span><span>62%</span></div><div class="bar-track"><div class="bar-fill" data-fill="62"></div></div></div>
        <div class="skill-item"><div class="skill-item-top"><span>Matplotlib / Seaborn</span><span>66%</span></div><div class="bar-track"><div class="bar-fill" data-fill="66"></div></div></div>
        <div class="skill-item"><div class="skill-item-top"><span>Git / GitHub</span><span>58%</span></div><div class="bar-track"><div class="bar-fill" data-fill="58"></div></div></div>
      </div>
    </div>
  </section>

  <!-- ============ EXPERIENCE / EDUCATION ============ -->
  <section id="experience">
    <div class="section-tag">module_03</div>
    <h2 class="section-title">Execution <span class="accent">Log</span></h2>

    <div class="timeline">
      <div class="tl-item">
        <div class="tl-log">[2026] <span class="ok">PROCESS_STARTED</span> :: training_pipeline.py</div>
        <h3 class="tl-title">MSA Program — Ongoing</h3>
        <div class="tl-org">Apollo Institute, Anna Nagar</div>
        <ul class="tl-desc">
          <li>Learning Python programming fundamentals</li>
          <li>Learning SQL and database concepts</li>
          <li>Building foundational skills for a career in Data Science</li>
          <li>Gaining hands-on experience through practical exercises and projects</li>
        </ul>
        <span class="tl-meta">STATUS: IN_PROGRESS</span>
      </div>

      <div class="tl-item">
        <div class="tl-log">[2024 → 2028] <span class="ok">PROCESS_RUNNING</span> :: degree.exe</div>
        <h3 class="tl-title">B.E. Computer Science and Design</h3>
        <div class="tl-org">SRM Easwari Engineering College, Chennai</div>
        <ul class="tl-desc">
          <li>Coursework spanning core CS fundamentals and design-oriented computing</li>
          <li>Current CGPA: 6.88</li>
        </ul>
      </div>

      <div class="tl-item">
        <div class="tl-log">[2024] <span class="ok">PROCESS_COMPLETE</span> :: hsc_exit.log</div>
        <h3 class="tl-title">Higher Secondary Certificate (12th Grade)</h3>
        <div class="tl-org">Velammal Matriculation Higher Secondary School, Ponneri — 57.0%</div>
      </div>

      <div class="tl-item">
        <div class="tl-log">[2022] <span class="ok">PROCESS_COMPLETE</span> :: ssc_exit.log</div>
        <h3 class="tl-title">Secondary School Leaving Certificate (10th Grade)</h3>
        <div class="tl-org">Velammal Matriculation Higher Secondary School, Ponneri — 60.8%</div>
      </div>
    </div>
  </section>

  <!-- ============ PROJECTS ============ -->
  <section id="projects">
    <div class="section-tag">module_04</div>
    <h2 class="section-title">Deployed <span class="accent">Builds</span></h2>

    <div class="projects-grid">
      <div class="proj-card">
        <div class="proj-fbar"><span class="path">projects/freshguard</span><span>.py</span></div>
        <div class="proj-body">
          <h3>FreshGuard</h3>
          <p>AI-powered shelf-life prediction for fruits &amp; vegetables. Classifies fresh vs. rotten
          produce and predicts remaining shelf-life to help reduce food waste, using a MobileNetV2
          transfer-learning pipeline over augmented image data.</p>
          <div class="tech-tags">
            <span>Python</span><span>TensorFlow/Keras</span><span>MobileNetV2</span><span>ImageDataGenerator</span><span>NumPy</span><span>Matplotlib</span>
          </div>
        </div>
      </div>

      <div class="proj-card">
        <div class="proj-fbar"><span class="path">projects/flight-fare-ml</span><span>.py</span></div>
        <div class="proj-body">
          <h3>Flight Fare Prediction</h3>
          <p>Machine learning model that predicts flight ticket prices from airline, route, duration,
          and booking details — covering data cleaning, feature engineering, and gradient-boosted
          regression for tighter fare estimates.</p>
          <div class="tech-tags">
            <span>Python</span><span>Pandas</span><span>NumPy</span><span>Scikit-learn</span><span>XGBoost</span><span>Matplotlib</span><span>Seaborn</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ CONTACT ============ -->
  <section id="contact">
    <div class="section-tag">module_05</div>
    <h2 class="section-title">Open <span class="accent">Channel</span></h2>

    <div class="contact-wrap">
      <div class="terminal contact-term">
        <div class="term-bar">
          <span class="term-dot r"></span><span class="term-dot y"></span><span class="term-dot g"></span>
          &nbsp;guest@portfolio: ~/contact
        </div>
        <div class="term-body" id="termOutput">
          <p class="out ok">Contact shell v1.0 — type <span style="color:var(--amber)">help</span> to see available commands.</p>
        </div>
        <div class="input-row">
          <span class="prompt">guest@portfolio:~$</span>
          <input type="text" id="termInput" autocomplete="off" spellcheck="false" placeholder="type a command...">
        </div>
      </div>
      <p class="contact-hint">Try <code>help</code>, <code>email</code>, <code>linkedin</code>, <code>github</code>, <code>whoami</code>, or <code>clear</code></p>

      <div class="direct-links">
        <a href="mailto:booshan11807@gmail.com">✉ booshan11807@gmail.com</a>
        <a href="tel:+916379124350">☎ +91-6379124350</a>
        <a href="https://linkedin.com/in/hemabooshan" target="_blank" rel="noopener">⧉ linkedin.com/in/hemabooshan</a>
        <a href="https://github.com/booshan1q1807" target="_blank" rel="noopener">⧉ github.com/booshan1q1807</a>
      </div>
    </div>
  </section>

  <footer>
    <span class="accent">root@hemabooshan</span>:~$ echo "Chennai, Tamil Nadu — built line by line."
  </footer>

</div>

<script>
(function(){
  "use strict";

  /* ---------- BIOS BOOT SEQUENCE ---------- */
  var bootLines = [
    {t:"HEMABOOSHAN-OS BIOS v2.3.1 — Copyright (C) 2026", cls:"boot-header"},
    {t:"CPU: Neural-Core i9 @ 4.4GHz — DATA-SCI EXTENSIONS: ENABLED", cls:""},
    {t:"Memory Test: 65536MB OK", cls:"boot-ok"},
    {t:"Detecting primary drive... FOUND: /dev/skills (Python, SQL)", cls:""},
    {t:"Detecting secondary drive... FOUND: /dev/projects (2 builds)", cls:""},
    {t:"Loading modules: pandas ... numpy ... sklearn ... keras", cls:""},
    {t:"Mounting filesystem /home/hemabooshan ... OK", cls:"boot-ok"},
    {t:"Checking credentials for MSA_PROGRAM ... VERIFIED", cls:"boot-ok"},
    {t:"WARNING: caffeine levels below optimal threshold", cls:"boot-warn"},
    {t:"Initializing portfolio.exe ...", cls:""},
    {t:"Booting HEMABOOSHAN_OS ...", cls:"boot-ok"}
  ];

  var bootLog = document.getElementById('boot-log');
  var bootBar = document.getElementById('boot-bar');
  var bootEl = document.getElementById('boot');
  var siteEl = document.getElementById('site');
  var skipBtn = document.getElementById('boot-skip');
  var i = 0;
  var finished = false;

  function printLine(){
    if(i >= bootLines.length){
      bootBar.style.width = "100%";
      setTimeout(finishBoot, 350);
      return;
    }
    var ln = bootLines[i];
    var div = document.createElement('div');
    div.className = 'boot-line ' + ln.cls;
    div.textContent = "[ " + String(i+1).padStart(2,'0') + " ] " + ln.t;
    bootLog.appendChild(div);
    bootBar.style.width = Math.round(((i+1)/bootLines.length)*100) + "%";
    i++;
    setTimeout(printLine, 180 + Math.random()*160);
  }

  function finishBoot(){
    if(finished) return;
    finished = true;
    bootEl.classList.add('fade-out');
    setTimeout(function(){
      bootEl.style.display = 'none';
      siteEl.classList.add('visible');
      animateSkillBars();
      startTyping();
    }, 480);
  }

  skipBtn.addEventListener('click', finishBoot);
  document.addEventListener('keydown', function(e){
    if(!finished && (e.key === 'Enter' || e.key === ' ')) finishBoot();
  });

  setTimeout(printLine, 300);
  // safety net in case something stalls
  setTimeout(finishBoot, 6000);

  /* ---------- LIVE CLOCK ---------- */
  function pad(n){ return n < 10 ? '0'+n : n; }
  function tickClock(){
    var d = new Date();
    var el = document.getElementById('clock');
    if(el) el.textContent = pad(d.getHours())+':'+pad(d.getMinutes())+':'+pad(d.getSeconds());
  }
  tickClock();
  setInterval(tickClock, 1000);

  /* ---------- MOBILE NAV ---------- */
  var menuBtn = document.getElementById('menuBtn');
  var navTabs = document.getElementById('navTabs');
  if(menuBtn){
    menuBtn.addEventListener('click', function(){
      navTabs.classList.toggle('open');
    });
  }
  navTabs.querySelectorAll('a').forEach(function(a){
    a.addEventListener('click', function(){ navTabs.classList.remove('open'); });
  });

  /* ---------- HERO TYPING TERMINAL ---------- */
  var typingPhrases = [
    "aspiring data scientist",
    "python + sql learner",
    "building ml models, one dataset at a time",
    "turning raw data into decisions",
    "MSA program trainee @ Apollo Institute"
  ];
  var typingEl = document.getElementById('typing');
  var pIdx = 0, cIdx = 0, deleting = false;

  function startTyping(){
    typeStep();
  }
  function typeStep(){
    var phrase = typingPhrases[pIdx];
    if(!deleting){
      cIdx++;
      typingEl.textContent = phrase.slice(0, cIdx);
      if(cIdx === phrase.length){
        deleting = true;
        setTimeout(typeStep, 1400);
        return;
      }
      setTimeout(typeStep, 55 + Math.random()*45);
    } else {
      cIdx--;
      typingEl.textContent = phrase.slice(0, cIdx);
      if(cIdx === 0){
        deleting = false;
        pIdx = (pIdx+1) % typingPhrases.length;
        setTimeout(typeStep, 350);
        return;
      }
      setTimeout(typeStep, 28);
    }
  }

  /* ---------- SKILL BARS (animate on load) ---------- */
  function animateSkillBars(){
    document.querySelectorAll('.bar-fill').forEach(function(bar){
      var fill = bar.getAttribute('data-fill');
      setTimeout(function(){ bar.style.width = fill + '%'; }, 200);
    });
  }

  /* ---------- CONTACT TERMINAL ---------- */
  var termOutput = document.getElementById('termOutput');
  var termInput = document.getElementById('termInput');

  var commands = {
    help: function(){
      return [
        "AVAILABLE COMMANDS:",
        "  whoami      -- short bio",
        "  email       -- get email address",
        "  phone       -- get phone number",
        "  linkedin    -- open linkedin profile",
        "  github      -- open github profile",
        "  skills      -- list core skills",
        "  projects    -- list projects",
        "  education   -- show education summary",
        "  clear       -- clear the terminal",
        "  sudo        -- try it"
      ].join("\\n");
    },
    whoami: function(){
      return "Hemaboooshan N — aspiring Data Scientist from Chennai, Tamil Nadu.\\nCurrently training in Python & SQL via the MSA Program at Apollo Institute.";
    },
    email: function(){
      return "→ booshan11807@gmail.com  [opening mail client...]";
    },
    phone: function(){
      return "→ +91-6379124350";
    },
    linkedin: function(){
      return "→ linkedin.com/in/hemabooshan  [opening in new tab...]";
    },
    github: function(){
      return "→ github.com/booshan1q1807  [opening in new tab...]";
    },
    skills: function(){
      return "Python · SQL · HTML/CSS · Pandas · NumPy · Matplotlib · Seaborn · MySQL";
    },
    projects: function(){
      return "1. FreshGuard — AI shelf-life prediction (TensorFlow/Keras, MobileNetV2)\\n2. Flight Fare Prediction — ML fare estimator (Scikit-learn, XGBoost)";
    },
    education: function(){
      return "B.E. CSD @ SRM Easwari Engineering College (2024–2028) — CGPA 6.88\\nHSC @ Velammal MHSS, Ponneri (2024) — 57.0%\\nSSC @ Velammal MHSS, Ponneri (2022) — 60.8%";
    },
    sudo: function(){
      return "Nice try. Permission denied — this terminal runs as guest.";
    },
    clear: function(){
      termOutput.innerHTML = "";
      return null;
    }
  };

  function printOut(text, cls){
    if(text === null || text === undefined) return;
    var p = document.createElement('p');
    p.className = 'out' + (cls ? ' ' + cls : '');
    p.textContent = text;
    termOutput.appendChild(p);
    termOutput.scrollTop = termOutput.scrollHeight;
  }

  function handleCommand(raw){
    var cmd = raw.trim().toLowerCase();
    var echo = document.createElement('p');
    echo.className = 'out hl';
    echo.textContent = "guest@portfolio:~$ " + raw;
    termOutput.appendChild(echo);

    if(cmd === ''){ termOutput.scrollTop = termOutput.scrollHeight; return; }

    if(commands.hasOwnProperty(cmd)){
      var result = commands[cmd]();
      if(result !== null) printOut(result, cmd==='sudo' ? 'warn' : 'ok');
      if(cmd === 'email') window.location.href = 'mailto:booshan11807@gmail.com';
      if(cmd === 'linkedin') window.open('https://linkedin.com/in/hemabooshan','_blank');
      if(cmd === 'github') window.open('https://github.com/booshan1q1807','_blank');
    } else {
      printOut("command not found: " + cmd + "  (type 'help' for options)", 'warn');
    }
    termOutput.scrollTop = termOutput.scrollHeight;
  }

  termInput.addEventListener('keydown', function(e){
    if(e.key === 'Enter'){
      var val = termInput.value;
      handleCommand(val);
      termInput.value = '';
    }
  });

  document.querySelector('.contact-term').addEventListener('click', function(){
    termInput.focus();
  });

})();
</script>

</body>
</html>
