# thelondonfinancecup
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The London Finance Cup</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root{
  --gold:#C9A84C;--gold-light:#E8C87A;--gold-dim:rgba(201,168,76,0.12);
  --dark:#080808;--dark2:#0F0F0F;--dark3:#161616;--dark4:#1E1E1E;
  --white:#F4EFE6;--muted:#888880;--border:rgba(201,168,76,0.12);
}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{background:var(--dark);color:var(--white);font-family:'DM Sans',sans-serif;overflow-x:hidden;}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:200;display:flex;justify-content:space-between;align-items:center;padding:1.1rem 3rem;background:rgba(8,8,8,0.92);backdrop-filter:blur(16px);border-bottom:1px solid var(--border);}
.nav-logo{font-family:'Playfair Display',serif;font-size:1rem;color:var(--gold);letter-spacing:0.06em;text-decoration:none;}
.nav-links{display:flex;gap:2rem;list-style:none;}
.nav-links a{color:var(--muted);text-decoration:none;font-size:0.8rem;letter-spacing:0.08em;text-transform:uppercase;transition:color 0.2s;}
.nav-links a:hover{color:var(--gold);}
.nav-cta{background:var(--gold);color:var(--dark);padding:0.5rem 1.4rem;border-radius:2px;font-size:0.78rem;letter-spacing:0.1em;text-transform:uppercase;font-weight:500;text-decoration:none;transition:background 0.2s;}
.nav-cta:hover{background:var(--gold-light);}
.hamburger{display:none;flex-direction:column;gap:5px;cursor:pointer;background:none;border:none;padding:4px;}
.hamburger span{display:block;width:22px;height:1.5px;background:var(--white);}

/* MOBILE MENU */
.mobile-menu{display:none;position:fixed;inset:0;background:var(--dark);z-index:300;flex-direction:column;align-items:center;justify-content:center;gap:2rem;}
.mobile-menu.open{display:flex;}
.mobile-menu a{font-size:1.4rem;color:var(--white);text-decoration:none;font-family:'Playfair Display',serif;}
.mobile-close{position:absolute;top:1.5rem;right:1.5rem;background:none;border:none;color:var(--white);font-size:1.5rem;cursor:pointer;}

/* HERO */
#home{min-height:100vh;display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden;padding:6rem 2rem 4rem;}
.hero-bg{position:absolute;inset:0;background:radial-gradient(ellipse at 65% 40%,rgba(201,168,76,0.07) 0%,transparent 55%),radial-gradient(ellipse at 20% 75%,rgba(201,168,76,0.03) 0%,transparent 45%);}
.hero-ring{position:absolute;border-radius:50%;border:1px solid var(--border);pointer-events:none;}
.hero-inner{text-align:center;max-width:860px;position:relative;z-index:1;}
.hero-badge{display:inline-flex;align-items:center;gap:0.5rem;border:1px solid rgba(201,168,76,0.3);padding:0.4rem 1.1rem;border-radius:2px;font-size:0.65rem;letter-spacing:0.25em;text-transform:uppercase;color:var(--gold-light);margin-bottom:2rem;}
.pulse{width:6px;height:6px;border-radius:50%;background:var(--gold);animation:pd 2s infinite;}
@keyframes pd{0%,100%{opacity:1;}50%{opacity:0.3;}}
h1.hero-title{font-family:'Playfair Display',serif;font-size:clamp(3rem,9vw,7rem);font-weight:900;line-height:0.95;margin-bottom:1.5rem;}
h1.hero-title em{font-style:italic;color:var(--gold);}
.hero-sub{font-size:clamp(0.95rem,2vw,1.15rem);color:var(--muted);line-height:1.8;max-width:580px;margin:0 auto 2.5rem;}
.hero-actions{display:flex;gap:1rem;justify-content:center;flex-wrap:wrap;margin-bottom:4rem;}
.btn-gold{background:var(--gold);color:var(--dark);padding:0.8rem 2rem;border-radius:2px;font-size:0.82rem;letter-spacing:0.1em;text-transform:uppercase;font-weight:500;text-decoration:none;transition:background 0.2s;display:inline-block;}
.btn-gold:hover{background:var(--gold-light);}
.btn-outline{border:1px solid rgba(201,168,76,0.4);color:var(--gold-light);padding:0.8rem 2rem;border-radius:2px;font-size:0.82rem;letter-spacing:0.1em;text-transform:uppercase;font-weight:500;text-decoration:none;transition:all 0.2s;display:inline-block;}
.btn-outline:hover{border-color:var(--gold);background:var(--gold-dim);}
.hero-stats{display:flex;gap:3rem;justify-content:center;flex-wrap:wrap;padding-top:2rem;border-top:1px solid var(--border);}
.hstat-num{font-family:'Playfair Display',serif;font-size:2rem;font-weight:700;color:var(--gold);}
.hstat-label{font-size:0.68rem;letter-spacing:0.2em;text-transform:uppercase;color:var(--muted);margin-top:0.2rem;}

/* SECTIONS */
section{padding:6rem 2rem;}
.si{max-width:1020px;margin:0 auto;}
.slabel{font-size:0.65rem;letter-spacing:0.3em;text-transform:uppercase;color:var(--gold);margin-bottom:0.8rem;}
.gline{width:50px;height:2px;background:var(--gold);margin-bottom:1.5rem;}
.stitle{font-family:'Playfair Display',serif;font-size:clamp(2rem,5vw,3rem);font-weight:700;line-height:1.1;margin-bottom:1.2rem;}
.sbody{color:var(--muted);font-size:1rem;line-height:1.8;max-width:640px;}
.divider{width:100%;height:1px;background:linear-gradient(to right,transparent,rgba(201,168,76,0.15),transparent);}

/* ABOUT */
#about{background:var(--dark2);}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:start;margin-top:3rem;}
.about-list{list-style:none;margin-top:1.5rem;display:flex;flex-direction:column;gap:0.9rem;}
.about-list li{display:flex;gap:1rem;align-items:flex-start;font-size:0.92rem;color:var(--muted);line-height:1.6;}
.about-list li::before{content:'→';color:var(--gold);flex-shrink:0;}
.highlight-box{background:var(--dark3);border:1px solid var(--border);border-radius:4px;padding:1.8rem;margin-bottom:1.2rem;position:relative;overflow:hidden;}
.highlight-box::before{content:'';position:absolute;top:0;left:0;width:3px;height:100%;background:var(--gold);}
.highlight-box h4{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--white);margin-bottom:0.5rem;}
.highlight-box p{font-size:0.88rem;color:var(--muted);line-height:1.7;}
.unique-tag{display:inline-block;background:rgba(201,168,76,0.1);border:1px solid rgba(201,168,76,0.3);color:var(--gold);font-size:0.62rem;letter-spacing:0.15em;text-transform:uppercase;padding:0.25rem 0.7rem;border-radius:2px;margin-bottom:0.8rem;}

/* CALENDAR */
#calendar{background:var(--dark);}
.cal-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:1.5rem;margin-top:3rem;}
.cal-card{background:var(--dark3);border:1px solid var(--border);border-radius:4px;padding:1.8rem;transition:border-color 0.3s;}
.cal-card:hover{border-color:rgba(201,168,76,0.35);}
.cal-month{font-size:0.62rem;letter-spacing:0.25em;text-transform:uppercase;color:var(--gold);margin-bottom:0.6rem;}
.cal-title{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--white);margin-bottom:1rem;}
.cal-weeks{display:flex;flex-direction:column;gap:0.5rem;}
.cal-week{display:flex;gap:0.8rem;align-items:flex-start;}
.week-label{font-size:0.68rem;letter-spacing:0.1em;text-transform:uppercase;color:var(--gold);flex-shrink:0;min-width:60px;margin-top:0.1rem;}
.week-desc{font-size:0.84rem;color:var(--muted);line-height:1.5;}
.event-num{display:inline-block;background:var(--gold);color:var(--dark);font-size:0.65rem;font-weight:500;padding:0.15rem 0.5rem;border-radius:2px;margin-bottom:0.6rem;}

/* FORMAT / STRUCTURE */
#format{background:var(--dark2);}
.format-flow{margin-top:3rem;}
.flow-stage{background:var(--dark3);border:1px solid var(--border);border-radius:4px;padding:1.5rem 2rem;margin-bottom:1rem;display:flex;gap:2rem;align-items:flex-start;transition:border-color 0.3s;}
.flow-stage:hover{border-color:rgba(201,168,76,0.3);}
.flow-num{font-family:'Playfair Display',serif;font-size:2.5rem;font-weight:900;color:rgba(201,168,76,0.15);line-height:1;flex-shrink:0;min-width:50px;}
.flow-content h4{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--white);margin-bottom:0.4rem;}
.flow-content p{font-size:0.88rem;color:var(--muted);line-height:1.7;}
.flow-tag{display:inline-block;background:rgba(201,168,76,0.08);border:1px solid rgba(201,168,76,0.2);color:var(--gold-light);font-size:0.62rem;letter-spacing:0.12em;text-transform:uppercase;padding:0.2rem 0.6rem;border-radius:2px;margin-bottom:0.5rem;}
.arrow-down{text-align:center;color:rgba(201,168,76,0.3);font-size:1.5rem;margin:0.3rem 0;}

/* DEBATE NIGHT */
#debate{background:var(--dark);}
.bracket{margin-top:3rem;}
.bracket-row{display:grid;grid-template-columns:1fr auto 1fr;gap:1rem;align-items:center;margin-bottom:1rem;}
.bracket-match{background:var(--dark3);border:1px solid var(--border);border-radius:4px;padding:1.2rem 1.5rem;}
.bracket-match.finale{border-color:var(--gold);background:rgba(201,168,76,0.05);}
.match-label{font-size:0.62rem;letter-spacing:0.2em;text-transform:uppercase;color:var(--gold);margin-bottom:0.5rem;}
.match-title{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--white);margin-bottom:0.4rem;}
.match-detail{font-size:0.82rem;color:var(--muted);line-height:1.6;}
.match-reveal{display:inline-flex;align-items:center;gap:0.4rem;background:rgba(201,168,76,0.08);border:1px solid rgba(201,168,76,0.2);padding:0.3rem 0.7rem;border-radius:2px;font-size:0.72rem;color:var(--gold-light);margin-top:0.6rem;}
.bracket-arrow{text-align:center;color:rgba(201,168,76,0.4);font-size:1.2rem;}
.finale-box{background:var(--dark3);border:2px solid var(--gold);border-radius:4px;padding:2rem;text-align:center;margin-top:1.5rem;position:relative;overflow:hidden;}
.finale-box::before{content:'GRAND FINALE';position:absolute;top:-0.5rem;left:50%;transform:translateX(-50%);background:var(--gold);color:var(--dark);font-size:0.6rem;font-weight:500;letter-spacing:0.2em;padding:0.2rem 0.8rem;border-radius:2px;}
.finale-box h3{font-family:'Playfair Display',serif;font-size:1.6rem;color:var(--gold);margin-bottom:0.5rem;margin-top:0.5rem;}
.finale-box p{font-size:0.9rem;color:var(--muted);line-height:1.7;max-width:500px;margin:0 auto;}
.reveal-badge{display:inline-flex;align-items:center;gap:0.5rem;background:var(--gold);color:var(--dark);padding:0.4rem 1rem;border-radius:2px;font-size:0.72rem;font-weight:500;letter-spacing:0.1em;text-transform:uppercase;margin-top:1rem;}

/* INTERMISSION */
.intermission{background:var(--dark4);border:1px dashed rgba(201,168,76,0.2);border-radius:4px;padding:1.5rem 2rem;margin-top:1.5rem;display:grid;grid-template-columns:1fr 1fr 1fr;gap:1.5rem;}
.inter-item h5{font-size:0.72rem;letter-spacing:0.15em;text-transform:uppercase;color:var(--gold);margin-bottom:0.4rem;}
.inter-item p{font-size:0.82rem;color:var(--muted);line-height:1.5;}

/* SELECTION */
#selection{background:var(--dark2);}
.selection-grid{display:grid;grid-template-columns:1fr 1fr;gap:2rem;margin-top:3rem;}
.sel-card{background:var(--dark3);border:1px solid var(--border);border-radius:4px;padding:2rem;}
.sel-card h4{font-family:'Playfair Display',serif;font-size:1.2rem;color:var(--white);margin-bottom:0.8rem;}
.sel-card p{font-size:0.88rem;color:var(--muted);line-height:1.7;}
.sel-card .sel-num{font-family:'Playfair Display',serif;font-size:3.5rem;font-weight:900;color:rgba(201,168,76,0.1);line-height:1;margin-bottom:-0.5rem;}
.quiz-rules{margin-top:1rem;display:flex;flex-direction:column;gap:0.6rem;}
.quiz-rule{display:flex;gap:0.8rem;align-items:flex-start;font-size:0.85rem;color:var(--muted);}
.quiz-rule span:first-child{color:var(--gold);flex-shrink:0;}

/* VISION */
#vision{background:var(--dark);}
.vision-phases{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:1.2rem;margin-top:3rem;}
.vphase{background:var(--dark3);border:1px solid var(--border);border-radius:4px;padding:1.5rem;transition:border-color 0.3s;}
.vphase:hover{border-color:rgba(201,168,76,0.3);}
.vphase:last-child{border-color:var(--gold);background:rgba(201,168,76,0.04);}
.vphase-num{font-size:0.62rem;letter-spacing:0.25em;text-transform:uppercase;color:var(--gold);margin-bottom:0.5rem;}
.vphase-title{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--white);margin-bottom:0.5rem;}
.vphase-desc{font-size:0.84rem;color:var(--muted);line-height:1.6;}
.city-pills{display:flex;flex-wrap:wrap;gap:0.4rem;margin-top:0.8rem;}
.cpill{background:var(--dark4);border:1px solid var(--border);border-radius:2px;padding:0.2rem 0.6rem;font-size:0.7rem;color:var(--muted);}

/* PRIZES */
#prizes{background:var(--dark2);}
.prizes-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:1.5rem;margin-top:3rem;}
.prize-card{background:var(--dark3);border:1px solid var(--border);border-radius:4px;padding:2rem;text-align:center;transition:border-color 0.3s;}
.prize-card:hover{border-color:rgba(201,168,76,0.35);}
.prize-card.main{border-color:var(--gold);}
.prize-icon{font-size:2rem;margin-bottom:1rem;}
.prize-title{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--white);margin-bottom:0.5rem;}
.prize-desc{font-size:0.84rem;color:var(--muted);line-height:1.6;}

/* REGISTER */
#register{background:var(--dark);position:relative;overflow:hidden;}
.reg-bg{position:absolute;inset:0;background:radial-gradient(ellipse at 50% 50%,rgba(201,168,76,0.05) 0%,transparent 60%);}
.reg-inner{position:relative;z-index:1;max-width:640px;margin:0 auto;text-align:center;}
.reg-inner .stitle{margin-bottom:0.8rem;}
.reg-form{background:var(--dark2);border:1px solid var(--border);border-radius:4px;padding:2.5rem;text-align:left;margin-top:2rem;}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:1rem;}
.fg{margin-bottom:1rem;}
.fg label{display:block;font-size:0.68rem;letter-spacing:0.15em;text-transform:uppercase;color:var(--muted);margin-bottom:0.4rem;}
.fg input,.fg select,.fg textarea{width:100%;background:var(--dark3);border:1px solid rgba(201,168,76,0.15);border-radius:2px;padding:0.75rem 1rem;color:var(--white);font-family:'DM Sans',sans-serif;font-size:0.9rem;outline:none;transition:border-color 0.2s;}
.fg input:focus,.fg select:focus,.fg textarea:focus{border-color:rgba(201,168,76,0.5);}
.fg select option{background:var(--dark3);}
.fg textarea{resize:vertical;min-height:90px;}
.fsub{width:100%;background:var(--gold);color:var(--dark);border:none;padding:0.9rem;border-radius:2px;font-family:'DM Sans',sans-serif;font-size:0.82rem;letter-spacing:0.1em;text-transform:uppercase;font-weight:500;cursor:pointer;transition:background 0.2s;margin-top:0.5rem;}
.fsub:hover{background:var(--gold-light);}
.fnote{font-size:0.74rem;color:var(--muted);text-align:center;margin-top:0.8rem;line-height:1.6;}
.success-msg{display:none;background:rgba(201,168,76,0.06);border:1px solid rgba(201,168,76,0.3);border-radius:4px;padding:2rem;text-align:center;margin-top:2rem;}
.success-msg h4{font-family:'Playfair Display',serif;font-size:1.4rem;color:var(--gold);margin-bottom:0.5rem;}
.success-msg p{color:var(--muted);font-size:0.9rem;}

/* CONTACT */
#contact{background:var(--dark2);}
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:4rem;margin-top:3rem;align-items:start;}
.contact-info p{color:var(--muted);font-size:0.95rem;line-height:1.8;margin-bottom:1.5rem;}
.cdetails{display:flex;flex-direction:column;gap:1.2rem;}
.cdetail{display:flex;gap:1rem;align-items:flex-start;}
.cicon{width:36px;height:36px;border:1px solid var(--border);border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:0.8rem;color:var(--gold);}
.cdetail-text strong{display:block;font-size:0.68rem;letter-spacing:0.15em;text-transform:uppercase;color:var(--gold);margin-bottom:0.2rem;}
.cdetail-text span{font-size:0.88rem;color:var(--muted);}
.cform{background:var(--dark3);border:1px solid var(--border);border-radius:4px;padding:2rem;}
.cform .fg input,.cform .fg select,.cform .fg textarea{background:var(--dark4);}
.csub{width:100%;background:var(--gold);color:var(--dark);border:none;padding:0.85rem;border-radius:2px;font-family:'DM Sans',sans-serif;font-size:0.8rem;letter-spacing:0.1em;text-transform:uppercase;font-weight:500;cursor:pointer;transition:background 0.2s;}
.csub:hover{background:var(--gold-light);}

/* FOOTER */
footer{background:var(--dark2);border-top:1px solid var(--border);padding:2.5rem 3rem;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:1rem;}
.flogo{font-family:'Playfair Display',serif;font-size:0.9rem;color:var(--gold);}
.fcopy{font-size:0.74rem;color:var(--muted);}
.flinks{display:flex;gap:1.5rem;}
.flinks a{font-size:0.74rem;color:var(--muted);text-decoration:none;transition:color 0.2s;}
.flinks a:hover{color:var(--gold);}

/* RESPONSIVE */
@media(max-width:768px){
  nav{padding:1rem 1.5rem;}
  .nav-links,.nav-cta{display:none;}
  .hamburger{display:flex;}
  .about-grid,.contact-grid,.selection-grid,.bracket-row,.intermission{grid-template-columns:1fr;}
  .bracket-arrow{transform:rotate(90deg);}
  section{padding:4rem 1.5rem;}
  footer{flex-direction:column;text-align:center;padding:2rem 1.5rem;}
  .form-row{grid-template-columns:1fr;}
}
</style>
</head>
<body>

<div class="mobile-menu" id="mobileMenu">
  <button class="mobile-close" onclick="document.getElementById('mobileMenu').classList.remove('open')">✕</button>
  <a href="#home" onclick="document.getElementById('mobileMenu').classList.remove('open')">Home</a>
  <a href="#about" onclick="document.getElementById('mobileMenu').classList.remove('open')">About</a>
  <a href="#calendar" onclick="document.getElementById('mobileMenu').classList.remove('open')">Calendar</a>
  <a href="#format" onclick="document.getElementById('mobileMenu').classList.remove('open')">Format</a>
  <a href="#debate" onclick="document.getElementById('mobileMenu').classList.remove('open')">Debate Night</a>
  <a href="#vision" onclick="document.getElementById('mobileMenu').classList.remove('open')">Vision</a>
  <a href="#register" onclick="document.getElementById('mobileMenu').classList.remove('open')">Register</a>
</div>

<nav>
  <a href="#home" class="nav-logo">LFC</a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#calendar">Calendar</a></li>
    <li><a href="#format">Format</a></li>
    <li><a href="#debate">Debate Night</a></li>
    <li><a href="#selection">Selection</a></li>
    <li><a href="#vision">Vision</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="#register" class="nav-cta">Register Now</a>
  <button class="hamburger" onclick="document.getElementById('mobileMenu').classList.add('open')">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- HERO -->
<section id="home">
  <div class="hero-bg"></div>
  <div class="hero-ring" style="width:700px;height:700px;right:-250px;top:-180px;"></div>
  <div class="hero-ring" style="width:400px;height:400px;left:-120px;bottom:-100px;"></div>
  <div class="hero-inner">
    <div class="hero-badge"><span class="pulse"></span>London — Est. 2026</div>
    <h1 class="hero-title">The London<br><em>Finance Cup</em></h1>
    <p class="hero-sub">Where markets meet argument. The world's first knockout student finance debate league — from every city, to one stage, in London.</p>
    <div class="hero-actions">
      <a href="#register" class="btn-gold">Register to Compete</a>
      <a href="#format" class="btn-outline">How It Works</a>
    </div>
    <div class="hero-stats">
      <div><div class="hstat-num">6</div><div class="hstat-label">Events Per Year</div></div>
      <div><div class="hstat-num">20+</div><div class="hstat-label">Teams Per Event</div></div>
      <div><div class="hstat-num">24hr</div><div class="hstat-label">Topic Release</div></div>
      <div><div class="hstat-num">£15</div><div class="hstat-label">Entry Fee</div></div>
      <div><div class="hstat-num">Global</div><div class="hstat-label">Vision</div></div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ABOUT -->
<section id="about">
  <div class="si">
    <div class="slabel">What Is This</div>
    <div class="gline"></div>
    <h2 class="stitle">Finance students have knowledge.<br>Now they have a stage.</h2>
    <div class="about-grid">
      <div>
        <p class="sbody">The London Finance Cup is a structured knockout debate league exclusively for finance students and young professionals. Six events a year. A rigorous selection process. Live knockout rounds. And a format so unique — nobody in London has seen it before.</p>
        <ul class="about-list">
          <li>Open to all students and young professionals under 30</li>
          <li>Every team is 2 students — competing together</li>
          <li>Selection through a finance quiz with negative marking — only the sharpest qualify</li>
          <li>Topic released 24 hours before — you prepare both sides</li>
          <li>Side revealed by chit on stage — only then you know FOR or AGAINST</li>
          <li>Grand Finale topic revealed on the spot — 1 hour to prepare live</li>
          <li>Judged by real finance professionals</li>
          <li>Cash prize and certificate for the champions</li>
        </ul>
      </div>
      <div>
        <div class="highlight-box">
          <div class="unique-tag">Unique to LFC</div>
          <h4>The 24hr + Chit System</h4>
          <p>You receive the topic 24 hours before the event. You prepare both FOR and AGAINST arguments. When you step on stage you pick a chit from the bowl. Only then do you know which side you argue. No preparation advantage. Pure finance thinking under pressure.</p>
        </div>
        <div class="highlight-box">
          <div class="unique-tag">Grand Finale Only</div>
          <h4>On The Spot Topic — 1 Hour Prep</h4>
          <p>In the Grand Finale the topic is announced live in front of the audience. Both finalist teams have exactly 1 hour to prepare. They return to the stage. The chit decides their side. The audience watches in real time.</p>
        </div>
        <div class="highlight-box">
          <div class="unique-tag">Nobody Else Does This</div>
          <h4>Finance-Specific Knockout League</h4>
          <p>There is no other structured, finance-specific, student debate knockout league running in London. This is the first.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CALENDAR -->
<section id="calendar">
  <div class="si">
    <div class="slabel">The Annual Structure</div>
    <div class="gline"></div>
    <h2 class="stitle">6 Events a Year.<br>Every 2 Months.</h2>
    <p class="sbody">Each event runs across a 2-month cycle — from registration all the way through to feedback and improvement for the next round.</p>
    <div class="cal-grid">
      <div class="cal-card">
        <div class="event-num">Event Cycle</div>
        <div class="cal-title">Month 1 — Build Up</div>
        <div class="cal-weeks">
          <div class="cal-week"><span class="week-label">Week 1–3</span><span class="week-desc">Registration is open. Teams sign up and pay the £15 entry fee. Target 20+ teams per event.</span></div>
          <div class="cal-week"><span class="week-label">Week 3</span><span class="week-desc">Registration closes. All registered teams are locked in.</span></div>
          <div class="cal-week"><span class="week-label">Week 4</span><span class="week-desc">Confirmation calls — every team is contacted individually to confirm attendance. No-shows are replaced from a waitlist.</span></div>
        </div>
      </div>
      <div class="cal-card">
        <div class="event-num">Event Cycle</div>
        <div class="cal-title">Month 2 — The Event</div>
        <div class="cal-weeks">
          <div class="cal-week"><span class="week-label">Week 1</span><span class="week-desc">Finance quiz held for all confirmed teams. Negative marking applies. Top 4 teams selected for the debate night.</span></div>
          <div class="cal-week"><span class="week-label">Week 2</span><span class="week-desc">The Debate Night. Semi Finals + Grand Finale. Cash prize and certificates awarded on the night.</span></div>
          <div class="cal-week"><span class="week-label">Week 3–4</span><span class="week-desc">Feedback collected from participants, judges, and audience. Improvements made. Preparation begins for the next event cycle.</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- FORMAT / SELECTION -->
<section id="selection">
  <div class="si">
    <div class="slabel">How You Qualify</div>
    <div class="gline"></div>
    <h2 class="stitle">Not Everyone Gets In.<br>That's the Point.</h2>
    <p class="sbody">The London Finance Cup is competitive from the very start. Selection is objective, fair, and ruthless — exactly like real finance.</p>
    <div class="selection-grid">
      <div class="sel-card">
        <div class="sel-num">20+</div>
        <h4>Open Registration</h4>
        <p>Any student or young professional under 30 can register as a team of 2. The more teams that register, the more competitive the selection becomes. Teams pay £15 to enter.</p>
      </div>
      <div class="sel-card">
        <div class="sel-num">Quiz</div>
        <h4>Finance Quiz — Negative Marking</h4>
        <p>All registered teams sit a timed finance quiz. Questions cover markets, economics, financial instruments, and current events. Negative marking applies — wrong answers cost you points.</p>
        <div class="quiz-rules">
          <div class="quiz-rule"><span>+</span><span>Correct answer: full marks awarded</span></div>
          <div class="quiz-rule"><span>0</span><span>No answer: no marks deducted</span></div>
          <div class="quiz-rule"><span>−</span><span>Wrong answer: marks deducted</span></div>
        </div>
      </div>
      <div class="sel-card">
        <div class="sel-num">4</div>
        <h4>Top 4 Teams Selected</h4>
        <p>The 4 highest-scoring teams in the quiz qualify for the Debate Night. Teams are notified immediately after the quiz. The remaining teams are thanked and invited to register for the next event.</p>
      </div>
      <div class="sel-card">
        <div class="sel-num">🎯</div>
        <h4>Why This Selection Works</h4>
        <p>Negative marking tests genuine knowledge and confidence — skills that matter in finance. Teams that guess randomly will be eliminated. Only teams with real understanding proceed.</p>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- DEBATE NIGHT -->
<section id="debate">
  <div class="si">
    <div class="slabel">The Debate Night</div>
    <div class="gline"></div>
    <h2 class="stitle">One Night.<br>Two Rounds. One Champion.</h2>
    <p class="sbody">The 4 qualified teams compete in a knockout format. Two semi finals. One grand finale. One champion crowned on the night.</p>

    <div class="bracket">
      <div class="bracket-row">
        <div class="bracket-match">
          <div class="match-label">Semi Final 1</div>
          <div class="match-title">Team A vs Team B</div>
          <div class="match-detail">Separate finance motion. Each team gets a different topic from Semi Final 2. Both teams prepare both sides.</div>
          <div class="match-reveal">⏰ Topic released 24hrs before</div>
        </div>
        <div class="bracket-arrow">→</div>
        <div class="bracket-match">
          <div class="match-label">Semi Final 2</div>
          <div class="match-title">Team C vs Team D</div>
          <div class="match-detail">Different finance motion from Semi Final 1. Same format — prepare both sides, chit decides on stage.</div>
          <div class="match-reveal">⏰ Topic released 24hrs before</div>
        </div>
      </div>

      <div class="arrow-down">↓ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ↓</div>

      <div class="bracket-row">
        <div class="bracket-match" style="border-color:rgba(201,168,76,0.25);">
          <div class="match-label">Winner 1</div>
          <div class="match-title">Advances to Final</div>
          <div class="match-detail">The winning team from Semi Final 1 goes through to the Grand Finale.</div>
        </div>
        <div class="bracket-arrow">→ FINAL ←</div>
        <div class="bracket-match" style="border-color:rgba(201,168,76,0.25);">
          <div class="match-label">Winner 2</div>
          <div class="match-title">Advances to Final</div>
          <div class="match-detail">The winning team from Semi Final 2 goes through to the Grand Finale.</div>
        </div>
      </div>

      <div class="finale-box">
        <h3>Grand Finale</h3>
        <p>Both finalist teams are seated in the room. The topic is announced live on stage in front of the full audience. Both teams have exactly <strong style="color:var(--gold);">1 hour</strong> to prepare in isolation. They return. They pick the chit. They debate.</p>
        <div class="reveal-badge">🎯 Topic Revealed On The Spot — Live</div>
      </div>

      <div class="intermission">
        <div class="inter-item">
          <h5>During The 1 Hour Gap</h5>
          <p>Live finance quiz for the audience with small prizes. Keeps energy high while finalists prepare.</p>
        </div>
        <div class="inter-item">
          <h5>Judge Panel Discussion</h5>
          <p>Judges share thoughts on the semi finals — what impressed them, what the finalists need to do.</p>
        </div>
        <div class="inter-item">
          <h5>Networking Break</h5>
          <p>Drinks and networking for all attendees. The anticipation builds before the finalists return.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- FORMAT FLOW -->
<section id="format">
  <div class="si">
    <div class="slabel">The Full Journey</div>
    <div class="gline"></div>
    <h2 class="stitle">From Registration<br>to Champion.</h2>
    <div class="format-flow">
      <div class="flow-stage">
        <div class="flow-num">01</div>
        <div class="flow-content">
          <div class="flow-tag">Registration Phase</div>
          <h4>Register as a Team of 2</h4>
          <p>Form a team with one other student under 30. Pay the £15 entry fee. Registration is open for 3 weeks per event cycle. Anyone can register — the quiz decides who competes.</p>
        </div>
      </div>
      <div class="arrow-down">↓</div>
      <div class="flow-stage">
        <div class="flow-num">02</div>
        <div class="flow-content">
          <div class="flow-tag">Confirmation Week</div>
          <h4>Attendance Confirmed</h4>
          <p>Every registered team receives a personal call in Week 4 to confirm they are attending. Teams that don't confirm are replaced from the waitlist. We make sure every spot counts.</p>
        </div>
      </div>
      <div class="arrow-down">↓</div>
      <div class="flow-stage">
        <div class="flow-num">03</div>
        <div class="flow-content">
          <div class="flow-tag">Selection Round</div>
          <h4>Finance Quiz — Negative Marking</h4>
          <p>All confirmed teams sit a timed finance quiz. Negative marking applies. The top 4 scoring teams qualify for the Debate Night. Results announced immediately.</p>
        </div>
      </div>
      <div class="arrow-down">↓</div>
      <div class="flow-stage">
        <div class="flow-num">04</div>
        <div class="flow-content">
          <div class="flow-tag">24hrs Before Event</div>
          <h4>Semi Final Topics Released</h4>
          <p>Semi Final topics are released to all 4 teams exactly 24 hours before the event. Teams prepare arguments for BOTH sides — for and against. They do not know which side they will argue until they are on stage.</p>
        </div>
      </div>
      <div class="arrow-down">↓</div>
      <div class="flow-stage">
        <div class="flow-num">05</div>
        <div class="flow-content">
          <div class="flow-tag">Event Night — Semi Finals</div>
          <h4>Pick the Chit. Argue Your Case.</h4>
          <p>Teams walk on stage and draw a chit — FOR or AGAINST. They have 2 minutes to collect their thoughts. Then 5–6 minutes to argue. Judges score each speaker. Winners advance to the Grand Finale.</p>
        </div>
      </div>
      <div class="arrow-down">↓</div>
      <div class="flow-stage">
        <div class="flow-num">06</div>
        <div class="flow-content">
          <div class="flow-tag">Event Night — Grand Finale</div>
          <h4>On The Spot. 1 Hour. One Champion.</h4>
          <p>The Grand Finale topic is revealed live on stage. Both teams prepare for 1 hour in isolation. They return, pick the chit, and debate in front of the full audience. Judges deliberate. One team is crowned champion.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- PRIZES -->
<section id="prizes">
  <div class="si">
    <div class="slabel">What You Win</div>
    <div class="gline"></div>
    <h2 class="stitle">More Than a Trophy.</h2>
    <p class="sbody">Winning the London Finance Cup means something real — on your CV, in your network, and in your pocket.</p>
    <div class="prizes-grid">
      <div class="prize-card main">
        <div class="prize-icon">🏆</div>
        <div class="prize-title">Cash Prize</div>
        <p class="prize-desc">The winning team takes home a cash prize. Amount announced per event. Grows as the series scales.</p>
      </div>
      <div class="prize-card">
        <div class="prize-icon">📜</div>
        <div class="prize-title">Official Certificate</div>
        <p class="prize-desc">London Finance Cup winner certificate — a credential that stands out on any finance CV or LinkedIn profile.</p>
      </div>
      <div class="prize-card">
        <div class="prize-icon">👥</div>
        <div class="prize-title">Judge Network</div>
        <p class="prize-desc">Direct access to the panel of finance professionals who judged you — a network most students never get.</p>
      </div>
      <div class="prize-card">
        <div class="prize-icon">🌍</div>
        <div class="prize-title">Global Qualifier</div>
        <p class="prize-desc">As the series expands, London event winners qualify for the Global Finance Cup — competing against teams from India, USA, UAE and beyond.</p>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- VISION -->
<section id="vision">
  <div class="si">
    <div class="slabel">The Big Picture</div>
    <div class="gline"></div>
    <h2 class="stitle">London for 5 Years.<br>Then the World.</h2>
    <p class="sbody">The London Finance Cup runs in London for 5 years — building the brand, the format, and the community. Then the Global Finance Cup launches.</p>
    <div class="vision-phases">
      <div class="vphase">
        <div class="vphase-num">Phase 1 — Years 1–5</div>
        <div class="vphase-title">London Finance Cup</div>
        <p class="vphase-desc">6 events per year in London. Build the brand, perfect the format, grow the community. Establish LFC as the premier student finance debate league in the UK.</p>
      </div>
      <div class="vphase">
        <div class="vphase-num">Phase 2 — Year 3+</div>
        <div class="vphase-title">India City Rounds</div>
        <p class="vphase-desc">City-level qualifying rounds launch across India. Each city runs its own LFC event. The winning team from each city qualifies for the Global Finance Cup.</p>
        <div class="city-pills">
          <span class="cpill">Mumbai</span><span class="cpill">Delhi</span><span class="cpill">Bangalore</span><span class="cpill">Hyderabad</span><span class="cpill">Chennai</span><span class="cpill">Kolkata</span>
        </div>
      </div>
      <div class="vphase">
        <div class="vphase-num">Phase 3 — Year 4+</div>
        <div class="vphase-title">Global Expansion</div>
        <p class="vphase-desc">Country-level rounds in diaspora hotspots. One team per country qualifies for the Global Finance Cup Grand Finale in London.</p>
        <div class="city-pills">
          <span class="cpill">Toronto</span><span class="cpill">Dubai</span><span class="cpill">Sydney</span><span class="cpill">New York</span><span class="cpill">Singapore</span>
        </div>
      </div>
      <div class="vphase">
        <div class="vphase-num">Phase 4 — The Crown</div>
        <div class="vphase-title">Global Finance Cup</div>
        <p class="vphase-desc">One team from each country. One stage in London. The best student finance debaters in the world. One country wins. Certificate, cash prize, and global recognition.</p>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- REGISTER -->
<section id="register">
  <div class="reg-bg"></div>
  <div class="reg-inner">
    <div class="slabel" style="text-align:center;">Join The League</div>
    <div class="gline" style="margin:0 auto 1.5rem;"></div>
    <h2 class="stitle">Register Your Interest</h2>
    <p class="sbody" style="margin:0 auto;">Be first to know when Event 01 registration opens. Spots are limited to 20 teams.</p>
    <div class="reg-form" id="regForm">
      <div class="form-row">
        <div class="fg"><label>First Name</label><input type="text" id="fname" placeholder="Your first name"></div>
        <div class="fg"><label>Last Name</label><input type="text" id="lname" placeholder="Your last name"></div>
      </div>
      <div class="fg"><label>Email Address</label><input type="email" id="email" placeholder="your@email.com"></div>
      <div class="fg"><label>University / Institution</label><input type="text" id="org" placeholder="Where do you study?"></div>
      <div class="fg"><label>Your Role</label>
        <select id="role">
          <option value="">Select your role</option>
          <option>Student — I want to compete</option>
          <option>Recent Graduate (under 30) — I want to compete</option>
          <option>Audience — I want to watch</option>
          <option>Judge — I am a finance professional</option>
          <option>Partner / Sponsor</option>
        </select>
      </div>
      <div class="fg"><label>Do you have a teammate in mind?</label>
        <select id="team">
          <option value="">Select one</option>
          <option>Yes — we will register together</option>
          <option>No — I need help finding a teammate</option>
          <option>Not sure yet</option>
        </select>
      </div>
      <div class="fg"><label>Anything else?</label><textarea id="message" placeholder="Optional — background, questions, finance interests..."></textarea></div>
      <button class="fsub" onclick="submitReg()">Submit Registration →</button>
      <p class="fnote">We'll contact you when Event 01 registration opens. No spam, ever.</p>
    </div>
    <div class="success-msg" id="successMsg">
      <h4>You're on the list.</h4>
      <p>Thank you for registering. We'll be in touch as soon as Event 01 registration opens. Stay sharp — the quiz won't be easy.</p>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CONTACT -->
<section id="contact">
  <div class="si">
    <div class="slabel">Get In Touch</div>
    <div class="gline"></div>
    <h2 class="stitle">Contact Us</h2>
    <div class="contact-grid">
      <div class="contact-info">
        <p>Whether you want to compete, partner with us, sponsor an event, or simply find out more — we'd love to hear from you.</p>
        <div class="cdetails">
          <div class="cdetail"><div class="cicon">✉</div><div class="cdetail-text"><strong>Email</strong><span>hello@londonfinancecup.com</span></div></div>
          <div class="cdetail"><div class="cicon">📍</div><div class="cdetail-text"><strong>Based In</strong><span>London, United Kingdom</span></div></div>
          <div class="cdetail"><div class="cicon">🎓</div><div class="cdetail-text"><strong>Founded By</strong><span>K P Tejas Gowda — MSc Investment Risk & Trading, Coventry University London</span></div></div>
          <div class="cdetail"><div class="cicon">🤝</div><div class="cdetail-text"><strong>Partnerships</strong><span>Open to co-hosting, sponsorship, and university collaborations</span></div></div>
        </div>
      </div>
      <div class="cform">
        <div class="fg"><label>Your Name</label><input type="text" id="cname" placeholder="Full name"></div>
        <div class="fg"><label>Email</label><input type="email" id="cemail" placeholder="your@email.com"></div>
        <div class="fg"><label>Subject</label>
          <select id="csubject">
            <option value="">Select a topic</option>
            <option>I want to compete</option>
            <option>Partnership / Co-hosting</option>
            <option>Sponsorship</option>
            <option>Become a Judge</option>
            <option>Media / Press</option>
            <option>General Enquiry</option>
          </select>
        </div>
        <div class="fg"><label>Message</label><textarea id="cmessage" placeholder="Tell us what's on your mind..."></textarea></div>
        <button class="csub" onclick="submitContact()">Send Message →</button>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="flogo">The London Finance Cup</div>
  <div class="fcopy">© 2026 K P Tejas Gowda. All rights reserved.</div>
  <div class="flinks">
    <a href="#about">About</a>
    <a href="#format">Format</a>
    <a href="#debate">Debate Night</a>
    <a href="#register">Register</a>
    <a href="#contact">Contact</a>
  </div>
</footer>

<script>
function submitReg(){
  const f=document.getElementById('fname').value;
  const e=document.getElementById('email').value;
  const r=document.getElementById('role').value;
  if(!f||!e||!r){alert('Please fill in your name, email, and role.');return;}
  document.getElementById('regForm').style.display='none';
  document.getElementById('successMsg').style.display='block';
}
function submitContact(){
  const n=document.getElementById('cname').value;
  const e=document.getElementById('cemail').value;
  const m=document.getElementById('cmessage').value;
  if(!n||!e||!m){alert('Please fill in your name, email, and message.');return;}
  alert('Thank you! We\'ll be in touch soon.');
  document.getElementById('cname').value='';
  document.getElementById('cemail').value='';
  document.getElementById('cmessage').value='';
  document.getElementById('csubject').value='';
}
document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener('click',e=>{
    e.preventDefault();
    const t=document.querySelector(a.getAttribute('href'));
    if(t)t.scrollIntoView({behavior:'smooth'});
  });
});
</script>
</body>
</html>


