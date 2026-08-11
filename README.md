# https-www.globalconstructionmgmtinc.com-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Global Construction and Management Inc. | NY &amp; NJ General Contractor</title>
<meta name="description" content="Full-service general construction for New York & New Jersey — interior, exterior, and everything in between. Fully bonded and insured. Free estimates.">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Libre+Franklin:wght@400;500;600;700;800&family=Source+Serif+4:wght@600;700&display=swap" rel="stylesheet">

<style>

/* ==========================================================================
   EDITABLE DESIGN TOKENS
   Change colors/fonts here and they update across the whole site.
   ========================================================================== */
:root{
  --navy:#0F2F4E;        /* primary brand navy */
  --navy-deep:#0A2138;   /* darker navy for footer/top-bar */
  --navy-light:#1C4970;
  --gold:#D79A2C;        /* accent — CTAs, tags, highlights */
  --gold-dark:#B87F1A;
  --paper:#FFFFFF;
  --offwhite:#F4F6F8;
  --line:#DFE4E9;
  --ink:#152534;
  --ink-soft:#546374;

  --font-display:'Source Serif 4', serif;
  --font-body:'Libre Franklin', sans-serif;

  --max:1180px;
}

*{box-sizing:border-box;}
html{scroll-behavior:smooth;}
@media (prefers-reduced-motion: reduce){
  html{scroll-behavior:auto;}
  *{animation-duration:0.001ms !important; transition-duration:0.001ms !important;}
}
body{
  margin:0;
  font-family:var(--font-body);
  color:var(--ink);
  background:var(--paper);
  line-height:1.6;
  -webkit-font-smoothing:antialiased;
}
h1,h2,h3,h4{
  font-family:var(--font-display);
  margin:0;
  color:var(--navy);
  line-height:1.15;
}
p{margin:0;}
a{color:inherit; text-decoration:none;}
img{max-width:100%; display:block;}
.wrap{max-width:var(--max); margin:0 auto; padding:0 28px;}
.eyebrow{
  font-size:12.5px;
  font-weight:700;
  letter-spacing:0.14em;
  text-transform:uppercase;
  color:var(--gold-dark);
}
.section{padding:88px 0;}
@media (max-width:720px){ .section{padding:56px 0;} }

.btn{
  display:inline-flex;
  align-items:center;
  gap:8px;
  font-weight:700;
  font-size:14.5px;
  padding:15px 30px;
  border-radius:3px;
  border:2px solid transparent;
  cursor:pointer;
  transition:transform .15s ease, background .2s ease, color .2s ease, border-color .2s ease;
}
.btn-gold{background:var(--gold); color:var(--navy-deep);}
.btn-gold:hover{background:var(--gold-dark); color:#fff; transform:translateY(-2px);}
.btn-outline{background:transparent; color:var(--paper); border-color:rgba(255,255,255,0.5);}
.btn-outline:hover{border-color:var(--gold); color:var(--gold);}
.btn-navy{background:var(--navy); color:#fff;}
.btn-navy:hover{background:var(--navy-light); transform:translateY(-2px);}

.reveal{opacity:0; transform:translateY(16px); transition:opacity .6s ease, transform .6s ease;}
.reveal.is-visible{opacity:1; transform:translateY(0);}

/* ==========================================================================
   TOP BAR
   ========================================================================== */
.topbar{
  background:var(--navy-deep);
  color:#B9C6D3;
  font-size:13px;
}
.topbar .wrap{
  display:flex; justify-content:space-between; align-items:center;
  padding-top:9px; padding-bottom:9px;
  flex-wrap:wrap; gap:8px;
}
.topbar a{color:#B9C6D3;}
.topbar a:hover{color:#fff;}
.topbar .tb-item{display:flex; align-items:center; gap:7px;}

/* ==========================================================================
   NAV
   ========================================================================== */
header{
  position:sticky; top:0; z-index:50;
  background:var(--paper);
  border-bottom:1px solid var(--line);
  box-shadow:0 1px 0 rgba(15,47,78,0.03);
}
.nav{
  display:flex; align-items:center; justify-content:space-between;
  padding:16px 28px;
  max-width:var(--max); margin:0 auto;
}
.logo{
  display:flex; align-items:center; gap:12px;
}
.logo-mark{
  width:42px; height:42px; flex:none;
  background:var(--navy);
  color:var(--gold);
  display:flex; align-items:center; justify-content:center;
  font-family:var(--font-display); font-weight:700; font-size:18px;
  border-radius:3px;
}
.logo-text{
  font-family:var(--font-display);
  font-weight:700;
  font-size:16.5px;
  color:var(--navy);
  line-height:1.2;
}
.logo-text small{
  display:block;
  font-family:var(--font-body);
  font-weight:600;
  font-size:11px;
  letter-spacing:0.1em;
  text-transform:uppercase;
  color:var(--ink-soft);
  margin-top:2px;
}
.nav-links{display:flex; align-items:center; gap:32px;}
.nav-links a{
  font-size:14.5px;
  font-weight:600;
  color:var(--ink);
  padding:6px 0;
  border-bottom:2px solid transparent;
  transition:color .2s ease, border-color .2s ease;
}
.nav-links a:hover{color:var(--navy); border-color:var(--gold);}
.nav-cta{display:flex; align-items:center; gap:18px;}
.menu-toggle{display:none; background:none; border:none; color:var(--navy); font-size:26px; cursor:pointer;}
@media (max-width:900px){
  .nav-links{
    position:absolute; top:100%; left:0; right:0;
    flex-direction:column; align-items:flex-start; gap:0;
    background:var(--paper);
    border-bottom:1px solid var(--line);
    max-height:0; overflow:hidden;
    transition:max-height .3s ease;
  }
  .nav-links.open{max-height:400px;}
  .nav-links a{width:100%; padding:16px 28px; border-bottom:1px solid var(--line);}
  .menu-toggle{display:block;}
  .nav-cta .btn{display:none;}
}

/* ==========================================================================
   HERO — photo-style backdrop (original line-art skyline, not a stock photo)
   ========================================================================== */
.hero{
  position:relative;
  background:var(--navy);
  color:#fff;
  overflow:hidden;
  min-height:560px;
  display:flex;
  align-items:center;
  padding:80px 0;
}
.hero-art{
  position:absolute; inset:0; z-index:0;
}
.hero-art svg{width:100%; height:100%;}
.hero::after{
  /* darken toward the left so text stays readable, like a photo hero overlay */
  content:"";
  position:absolute; inset:0; z-index:1;
  background:linear-gradient(90deg, rgba(10,33,56,0.94) 0%, rgba(10,33,56,0.78) 42%, rgba(10,33,56,0.35) 100%);
}
.hero-content{position:relative; z-index:2; max-width:640px;}
.hero .eyebrow{color:var(--gold);}
.hero h1{
  font-size:clamp(34px,5vw,54px);
  color:#fff;
  margin-top:14px;
}
.hero-sub{
  margin-top:18px;
  font-size:17px;
  color:#CBD8E4;
  max-width:50ch;
}
.hero-actions{margin-top:30px; display:flex; gap:14px; flex-wrap:wrap;}
.hero-address{
  margin-top:36px;
  font-size:14px;
  color:#9FB3C6;
  display:flex; flex-wrap:wrap; gap:22px;
}
.hero-address strong{color:#fff;}

/* service tag pills, matching the reference site's tag list */
.tag-row{
  margin-top:34px;
  display:flex; flex-wrap:wrap; gap:10px;
}
.tag{
  font-size:13px; font-weight:600;
  padding:9px 16px;
  border:1px solid rgba(255,255,255,0.35);
  border-radius:999px;
  color:#fff;
  background:rgba(255,255,255,0.06);
}

/* ==========================================================================
   ABOUT — image + text, matching reference's sidebar photo layout
   ========================================================================== */
.about-split{
  display:grid;
  grid-template-columns:0.85fr 1.15fr;
  gap:56px;
  align-items:start;
}
@media (max-width:860px){ .about-split{grid-template-columns:1fr; gap:30px;} }

.about-photo{
  background:var(--offwhite);
  border:1px solid var(--line);
  aspect-ratio:4/5;
  position:relative;
  overflow:hidden;
}
.about-photo svg{width:100%; height:100%;}
.about-photo figcaption{
  position:absolute; left:0; right:0; bottom:0;
  background:rgba(15,47,78,0.88);
  color:#fff;
  font-size:12px;
  padding:10px 14px;
}

.about-text h2{font-size:clamp(26px,3.4vw,36px);}
.about-text p{font-size:16px; color:var(--ink-soft); margin-top:16px; max-width:64ch;}
.mission{
  margin-top:22px;
  background:var(--offwhite);
  border-left:4px solid var(--gold);
  padding:20px 22px;
  font-size:15.5px;
  color:var(--ink);
}
.mission strong{color:var(--navy); font-family:var(--font-display);}

/* members / certifications badge row */
.members-label{
  margin-top:30px;
  font-size:12.5px; font-weight:700; letter-spacing:0.1em; text-transform:uppercase;
  color:var(--ink-soft);
}
.badge-row{
  margin-top:14px;
  display:flex; flex-wrap:wrap; gap:10px;
}
.badge{
  font-size:13px; font-weight:600;
  padding:10px 16px;
  background:var(--navy);
  color:#fff;
  border-radius:3px;
}

/* ==========================================================================
   SERVICES SNAPSHOT
   ========================================================================== */
.services-band{background:var(--offwhite);}
.card-grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:1px;
  background:var(--line);
  border:1px solid var(--line);
  margin-top:40px;
}
@media (max-width:900px){ .card-grid{grid-template-columns:repeat(2,1fr);} }
@media (max-width:520px){ .card-grid{grid-template-columns:1fr;} }
.card{background:var(--paper); padding:30px 26px; transition:background .2s ease;}
.card:hover{background:var(--offwhite);}
.card .icon{
  width:44px; height:44px;
  background:var(--navy);
  display:flex; align-items:center; justify-content:center;
  border-radius:3px; margin-bottom:16px;
}
.card .icon svg{width:22px; height:22px; stroke:var(--gold); fill:none; stroke-width:1.7;}
.card h3{font-size:16.5px; margin-bottom:10px; font-family:var(--font-body); font-weight:700;}
.card ul{margin:0; padding:0; list-style:none;}
.card li{font-size:14px; color:var(--ink-soft); padding:4px 0 4px 14px; position:relative;}
.card li::before{content:"–"; position:absolute; left:0; color:var(--gold-dark);}

/* ==========================================================================
   WHY CHOOSE US
   ========================================================================== */
.checklist{list-style:none; margin:30px 0 0; padding:0; display:grid; grid-template-columns:1fr 1fr; gap:14px;}
@media (max-width:640px){ .checklist{grid-template-columns:1fr;} }
.checklist li{
  display:flex; align-items:flex-start; gap:12px;
  font-size:15.5px; color:var(--ink);
  padding:14px 0; border-bottom:1px solid var(--line);
}
.checklist li .mark{
  flex:none; width:20px; height:20px;
  background:var(--gold); color:var(--navy-deep);
  display:flex; align-items:center; justify-content:center;
  font-size:12px; font-weight:800; border-radius:50%;
}

/* ==========================================================================
   CERTIFICATIONS
   ========================================================================== */
.certs{background:var(--navy); color:#fff;}
.certs h2{color:#fff;}
.certs .lead{color:#B9C6D3; font-size:16.5px; max-width:62ch; margin-top:14px;}
.chip-row{margin-top:32px; display:flex; flex-wrap:wrap; gap:12px;}
.chip{
  font-size:13px; padding:11px 16px;
  border:1px solid rgba(255,255,255,0.3);
  color:#fff; background:rgba(255,255,255,0.05);
  border-radius:3px;
}
.certs .footnote{
  margin-top:28px; font-size:14px; color:#B9C6D3;
  border-left:3px solid var(--gold); padding-left:16px;
}

/* ==========================================================================
   MID CTA — "want to learn more" band, matching reference
   ========================================================================== */
.midcta{
  background:var(--offwhite);
  text-align:center;
  padding:70px 0;
  border-top:1px solid var(--line);
  border-bottom:1px solid var(--line);
}
.midcta h2{font-size:clamp(22px,3vw,30px);}
.midcta p{margin-top:6px; color:var(--ink-soft); font-size:15.5px;}
.midcta a{
  display:inline-block; margin-top:20px;
  font-weight:700; color:var(--navy);
  border-bottom:2px solid var(--gold);
  padding-bottom:2px;
}
.midcta a:hover{color:var(--gold-dark);}

/* ==========================================================================
   SERVICES (FULL)
   ========================================================================== */
.panel-grid{display:grid; grid-template-columns:repeat(3,1fr); gap:20px; margin-top:40px;}
@media (max-width:960px){ .panel-grid{grid-template-columns:repeat(2,1fr);} }
@media (max-width:620px){ .panel-grid{grid-template-columns:1fr;} }
.panel{background:var(--offwhite); border:1px solid var(--line); padding:24px 22px;}
.panel h3{
  font-size:15px; font-family:var(--font-body); font-weight:700; letter-spacing:0.02em;
  color:var(--navy); padding-bottom:12px; margin-bottom:14px; border-bottom:2px solid var(--gold);
}
.panel ul{list-style:none; margin:0; padding:0; display:grid; gap:9px;}
.panel li{font-size:14.5px; color:var(--ink-soft); padding-left:16px; position:relative;}
.panel li::before{content:"▸"; color:var(--gold-dark); position:absolute; left:0;}

/* ==========================================================================
   CONTACT — matching reference's Name / Email / Subject / Message form
   ========================================================================== */
.contact-band{background:var(--navy-deep); color:#fff;}
.contact-band h2{color:#fff;}
.contact-grid{display:grid; grid-template-columns:0.8fr 1.2fr; gap:56px; margin-top:36px;}
@media (max-width:860px){ .contact-grid{grid-template-columns:1fr;} }
.contact-info p{color:#B9C6D3; font-size:15.5px;}
.contact-info dl{margin:26px 0 0; display:grid; gap:18px;}
.contact-info dt{font-size:11.5px; letter-spacing:0.1em; text-transform:uppercase; color:var(--gold); margin-bottom:4px;}
.contact-info dd{margin:0; font-size:16.5px; color:#fff;}
.contact-info a{border-bottom:1px solid rgba(255,255,255,0.3);}
.contact-info a:hover{border-color:var(--gold);}

form{background:rgba(255,255,255,0.04); border:1px solid rgba(255,255,255,0.12); padding:32px; border-radius:4px;}
.field{margin-bottom:18px;}
.field label{display:block; font-size:12.5px; font-weight:700; letter-spacing:0.05em; text-transform:uppercase; color:#B9C6D3; margin-bottom:8px;}
.field input, .field textarea{
  width:100%; background:rgba(255,255,255,0.06); border:1px solid rgba(255,255,255,0.2);
  color:#fff; font-family:var(--font-body); font-size:15px; padding:12px 14px; border-radius:3px;
}
.field input::placeholder, .field textarea::placeholder{color:#8FA3B6;}
.field input:focus, .field textarea:focus{outline:2px solid var(--gold); outline-offset:1px; border-color:var(--gold);}
.field textarea{resize:vertical; min-height:120px;}
form .btn-gold{width:100%; justify-content:center;}
.form-status{
  margin-top:16px; font-size:14px; padding:12px 14px; border-radius:3px; display:none;
}
.form-status.success{display:block; background:rgba(84,178,120,0.15); color:#8FDBA9; border:1px solid rgba(84,178,120,0.4);}
.form-status.error{display:block; background:rgba(214,88,88,0.15); color:#F0A7A7; border:1px solid rgba(214,88,88,0.4);}
.form-note{font-size:12px; color:#7A90A4; margin-top:14px; text-align:center;}

/* ==========================================================================
   FOOTER
   ========================================================================== */
footer{background:var(--navy-deep); color:#7A90A4; padding:26px 0; border-top:1px solid rgba(255,255,255,0.08);}
.footer-grid{display:flex; justify-content:space-between; flex-wrap:wrap; gap:10px; font-size:13px;}
.footer-grid a:hover{color:#fff;}
.back-top{color:#B9C6D3; font-weight:600;}
.back-top:hover{color:var(--gold);}

</style>
</head>
<body>

<!-- ==========================================================================
     TOP BAR — address / phone, mirrors the reference site's info strip
     ========================================================================== -->
<div class="topbar">
  <div class="wrap">
    <div class="tb-item">📍 Serving New York &amp; New Jersey</div>
    <div class="tb-item">✉️ <a href="mailto:info@globalconstructionmgmt.com">info@globalconstructionmgmt.com</a></div>
    <div class="tb-item">☎ <a href="tel:+17189545874">(718) 954-5874</a></div>
  </div>
</div>

<!-- ==========================================================================
     NAV
     ========================================================================== -->
<header>
  <div class="nav">
    <div class="logo">
      <div class="logo-mark">G</div>
      <div class="logo-text">Global Construction<br>&amp; Management Inc.
        <small>General Contractor</small>
      </div>
    </div>
    <nav class="nav-links" id="navLinks">
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
    <div class="nav-cta">
      <a href="#contact" class="btn btn-navy">Get a Free Estimate</a>
      <button class="menu-toggle" id="menuToggle" aria-label="Toggle menu">☰</button>
    </div>
  </div>
</header>

<!-- ==========================================================================
     HERO
     ========================================================================== -->
<section class="hero" id="home">
  <div class="hero-art" aria-hidden="true">
    <!-- Original line-art skyline/crane illustration standing in for a project photo.
         Swap this <svg> block for a real <img src="your-photo.jpg"> of a job site whenever you have one. -->
    <svg viewBox="0 0 1400 700" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
      <rect width="1400" height="700" fill="#0F2F4E"/>
      <g opacity="0.5" stroke="#2E547A" stroke-width="1">
        <line x1="0" y1="580" x2="1400" y2="580"/>
      </g>
      <g fill="#153A5E">
        <rect x="760" y="330" width="120" height="250"/>
        <rect x="900" y="260" width="150" height="320"/>
        <rect x="1070" y="380" width="100" height="200"/>
        <rect x="1190" y="300" width="140" height="280"/>
      </g>
      <g fill="#1C4970" opacity="0.85">
        <rect x="780" y="360" width="18" height="18"/><rect x="815" y="360" width="18" height="18"/><rect x="850" y="360" width="18" height="18"/>
        <rect x="780" y="410" width="18" height="18"/><rect x="815" y="410" width="18" height="18"/><rect x="850" y="410" width="18" height="18"/>
        <rect x="780" y="460" width="18" height="18"/><rect x="815" y="460" width="18" height="18"/><rect x="850" y="460" width="18" height="18"/>
        <rect x="925" y="300" width="18" height="18"/><rect x="965" y="300" width="18" height="18"/><rect x="1005" y="300" width="18" height="18"/>
        <rect x="925" y="350" width="18" height="18"/><rect x="965" y="350" width="18" height="18"/><rect x="1005" y="350" width="18" height="18"/>
        <rect x="925" y="400" width="18" height="18"/><rect x="965" y="400" width="18" height="18"/><rect x="1005" y="400" width="18" height="18"/>
        <rect x="925" y="450" width="18" height="18"/><rect x="965" y="450" width="18" height="18"/><rect x="1005" y="450" width="18" height="18"/>
        <rect x="1215" y="330" width="18" height="18"/><rect x="1255" y="330" width="18" height="18"/><rect x="1295" y="330" width="18" height="18"/>
        <rect x="1215" y="380" width="18" height="18"/><rect x="1255" y="380" width="18" height="18"/><rect x="1295" y="380" width="18" height="18"/>
        <rect x="1215" y="430" width="18" height="18"/><rect x="1255" y="430" width="18" height="18"/><rect x="1295" y="430" width="18" height="18"/>
      </g>
      <!-- crane -->
      <g stroke="#D79A2C" stroke-width="4" fill="none" opacity="0.9">
        <line x1="560" y1="580" x2="560" y2="180"/>
        <line x1="560" y1="200" x2="900" y2="140"/>
        <line x1="560" y1="200" x2="480" y2="230"/>
        <line x1="560" y1="220" x2="600" y2="260"/>
        <line x1="780" y1="163" x2="780" y2="330"/>
      </g>
      <circle cx="560" cy="180" r="5" fill="#D79A2C"/>
    </svg>
  </div>

  <div class="wrap hero-content reveal">
    <p class="eyebrow">General Contractor · New York &amp; New Jersey</p>
    <h1>Get the contractor you deserve &amp; need</h1>
    <p class="hero-sub">Full-service general construction for New York &amp; New Jersey — interior, exterior, and everything in between.</p>
    <div class="hero-actions">
      <a href="#contact" class="btn btn-gold">Get a Free Estimate</a>
      <a href="#services" class="btn btn-outline">See Our Services</a>
    </div>
    <div class="tag-row">
      <span class="tag">General Contractor</span>
      <span class="tag">Interior Renovation</span>
      <span class="tag">Exterior &amp; Roofing</span>
      <span class="tag">Compliance &amp; Permits</span>
      <span class="tag">Bonded &amp; Insured</span>
    </div>
    <div class="hero-address">
      <span><strong>Call:</strong> (718) 954-5874 — Ask for Mohammad</span>
      <span><strong>Serving:</strong> New York &amp; New Jersey</span>
    </div>
  </div>
</section>

<!-- ==========================================================================
     ABOUT
     ========================================================================== -->
<section class="section" id="about">
  <div class="wrap about-split reveal">
    <figure class="about-photo">
      <!-- Placeholder graphic standing in for a team/job-site photo.
           Replace with: <img src="your-photo.jpg" alt="Our crew on site"> -->
      <svg viewBox="0 0 400 500" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
        <rect width="400" height="500" fill="#0F2F4E"/>
        <rect x="40" y="220" width="90" height="180" fill="#1C4970"/>
        <rect x="150" y="160" width="100" height="240" fill="#153A5E"/>
        <rect x="270" y="260" width="90" height="140" fill="#1C4970"/>
        <g stroke="#D79A2C" stroke-width="3">
          <line x1="200" y1="60" x2="200" y2="160"/>
          <line x1="200" y1="80" x2="330" y2="50"/>
        </g>
        <circle cx="200" cy="60" r="4" fill="#D79A2C"/>
      </svg>
      <figcaption>Add a photo of your crew or a recent project here</figcaption>
    </figure>

    <div class="about-text">
      <p class="eyebrow">About us</p>
      <h2 style="margin-top:12px;">Built on reliability</h2>
      <p>Global Construction and Management Inc. is a full-service general contracting company serving property owners, developers, and property managers across New York and New Jersey. We handle projects of every size — from a single window replacement to complete building renovations — with the same commitment to quality, safety, and clear communication.</p>
      <p>Our team combines hands-on construction expertise with in-house permit and compliance support, so clients get one accountable partner instead of managing multiple vendors.</p>

      <div class="mission">
        <strong>Our commitment.</strong> We treat every job — residential or commercial, small repair or ground-up renovation — with the same standard of craftsmanship and accountability.
      </div>

      <p class="members-label">What sets us apart</p>
      <div class="badge-row">
        <span class="badge">Fully Bonded &amp; Insured</span>
        <span class="badge">Licensed NY &amp; NJ</span>
        <span class="badge">OSHA-Certified Staff</span>
        <span class="badge">In-House Permit Expediting</span>
        <span class="badge">Free Estimates</span>
      </div>

      <a href="#services" class="btn btn-navy" style="margin-top:30px;">Learn More</a>
    </div>
  </div>
</section>

<!-- ==========================================================================
     MID CTA
     ========================================================================== -->
<section class="midcta reveal">
  <div class="wrap">
    <h2>Want to learn more about Global Construction and Management Inc.?</h2>
    <p>Free, no-obligation estimates on every project.</p>
    <a href="#contact">Get in touch →</a>
  </div>
</section>

<!-- ==========================================================================
     SERVICES SNAPSHOT
     ========================================================================== -->
<section class="section services-band">
  <div class="wrap reveal">
    <p class="eyebrow">What we do</p>
    <h2 style="margin-top:12px; font-size:clamp(26px,3.4vw,36px);">A crew for every part of the job</h2>

    <div class="card-grid">
      <div class="card">
        <div class="icon"><svg viewBox="0 0 24 24"><rect x="3" y="9" width="8" height="5"/><rect x="13" y="9" width="8" height="5"/><rect x="7" y="4" width="8" height="5"/><rect x="3" y="16" width="8" height="4"/><rect x="13" y="16" width="8" height="4"/></svg></div>
        <h3>Structural &amp; Exterior</h3>
        <ul>
          <li>Brick work &amp; brick pointing</li>
          <li>Stucco siding</li>
          <li>Roofing</li>
          <li>Scaffold &amp; sidewalk shed installation</li>
        </ul>
      </div>
      <div class="card">
        <div class="icon"><svg viewBox="0 0 24 24"><path d="M14 6l4 4"/><path d="M4 20l6-1 9-9-5-5-9 9-1 6z"/></svg></div>
        <h3>Interior Renovation</h3>
        <ul>
          <li>Complete bathroom &amp; kitchen remodels</li>
          <li>Sheetrock &amp; framing</li>
          <li>Tile &amp; ceilings</li>
        </ul>
      </div>
      <div class="card">
        <div class="icon"><svg viewBox="0 0 24 24"><path d="M13 2 4 14h6l-1 8 9-12h-6l1-8z"/></svg></div>
        <h3>Systems</h3>
        <ul>
          <li>Electrical</li>
          <li>Plumbing</li>
          <li>Window &amp; door installation</li>
          <li>Window caulking</li>
        </ul>
      </div>
      <div class="card">
        <div class="icon"><svg viewBox="0 0 24 24"><path d="M12 3l7 3v6c0 5-3.5 7.5-7 9-3.5-1.5-7-4-7-9V6l7-3z"/></svg></div>
        <h3>Compliance &amp; Safety</h3>
        <ul>
          <li>Local Law 11 facade restoration</li>
          <li>Local Law 126 inspections</li>
          <li>Asbestos abatement</li>
          <li>Site safety management</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ==========================================================================
     WHY CHOOSE US
     ========================================================================== -->
<section class="section">
  <div class="wrap reveal">
    <p class="eyebrow">Why us</p>
    <h2 style="margin-top:12px; font-size:clamp(26px,3.2vw,34px);">Why property owners choose us</h2>
    <ul class="checklist">
      <li><span class="mark">✓</span> Free estimates on every project</li>
      <li><span class="mark">✓</span> Fully bonded and insured</li>
      <li><span class="mark">✓</span> Affordable, transparent pricing</li>
      <li><span class="mark">✓</span> Licensed to operate in New York &amp; New Jersey</li>
      <li><span class="mark">✓</span> In-house permit expediting (D.O.B, D.O.T, CD5)</li>
      <li><span class="mark">✓</span> OSHA-trained safety staff on every job site</li>
    </ul>
  </div>
</section>

<!-- ==========================================================================
     CERTIFICATIONS
     ========================================================================== -->
<section class="section certs">
  <div class="wrap reveal">
    <p class="eyebrow" style="color:#7FA8C9;">Certifications &amp; training</p>
    <h2 style="margin-top:12px;">Safety and compliance built in</h2>
    <p class="lead">Our team is trained and certified to the highest industry standards, including:</p>
    <div class="chip-row">
      <span class="chip">Site Safety Manager Service</span>
      <span class="chip">Rigging Service</span>
      <span class="chip">10/30-Hour OSHA Class Training</span>
      <span class="chip">32-Hour Rigger Foreman Class</span>
      <span class="chip">30-Hour Scaffold Class</span>
    </div>
    <p class="footnote">We also handle TR2 &amp; TR3 filings and expedite D.O.B, D.O.T, and CD5 permits, so your project stays compliant from day one.</p>
  </div>
</section>

<!-- ==========================================================================
     SERVICES (FULL)
     ========================================================================== -->
<section class="section" id="services">
  <div class="wrap reveal">
    <p class="eyebrow">Services</p>
    <h2 style="margin-top:12px; font-size:clamp(28px,4vw,40px);">Full-service general construction</h2>

    <div class="panel-grid">
      <div class="panel">
        <h3>Structural &amp; Exterior</h3>
        <ul>
          <li>Pipe scaffold &amp; sidewalk shed installation</li>
          <li>Brick work &amp; brick pointing</li>
          <li>Stucco siding</li>
          <li>Sidewalk / cement work</li>
          <li>Roofing work</li>
        </ul>
      </div>
      <div class="panel">
        <h3>Interior Renovation</h3>
        <ul>
          <li>Sheetrock, compound &amp; framing</li>
          <li>Tile floors &amp; ceilings</li>
          <li>Parquet flooring</li>
          <li>Complete bathroom &amp; kitchen remodels</li>
        </ul>
      </div>
      <div class="panel">
        <h3>Windows, Doors &amp; Systems</h3>
        <ul>
          <li>Window &amp; door installation</li>
          <li>Window caulking</li>
          <li>All types of electrical work</li>
          <li>Plumbing work</li>
        </ul>
      </div>
      <div class="panel">
        <h3>Compliance &amp; Restoration</h3>
        <ul>
          <li>Asbestos abatement</li>
          <li>Lead paint removal</li>
          <li>Local Law 11: Facade Restoration</li>
          <li>Local Law 126: Parking Garage &amp; Parapet Inspections &amp; Repairs</li>
        </ul>
      </div>
      <div class="panel">
        <h3>Safety &amp; Training Services</h3>
        <ul>
          <li>Site Safety Manager Service</li>
          <li>Rigging Service</li>
          <li>10/30-Hour OSHA Class Training</li>
          <li>32-Hour Rigger Foreman Class</li>
          <li>30-Hour Scaffold Class</li>
        </ul>
      </div>
      <div class="panel">
        <h3>Permit Expediting</h3>
        <ul>
          <li>D.O.B / D.O.T / CD5 Permits</li>
          <li>TR2 &amp; TR3 Filings</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ==========================================================================
     CONTACT — Name / Email / Subject / Message, with success/fail states
     ========================================================================== -->
<section class="section contact-band" id="contact">
  <div class="wrap reveal">
    <p class="eyebrow" style="color:#7FA8C9;">Contact</p>
    <h2 style="margin-top:12px; font-size:clamp(28px,4vw,40px);">Let's talk about your project</h2>

    <div class="contact-grid">
      <div class="contact-info">
        <p>Fill out the form or give us a call — we'll get back to you with a free estimate.</p>
        <dl>
          <div>
            <dt>Phone</dt>
            <dd><a href="tel:+17189545874">(718) 954-5874</a> — Ask for Mohammad</dd>
          </div>
          <div>
            <dt>Email</dt>
            <dd><a href="mailto:info@globalconstructionmgmt.com">info@globalconstructionmgmt.com</a></dd>
          </div>
          <div>
            <dt>Service Area</dt>
            <dd>New York &amp; New Jersey</dd>
          </div>
        </dl>
      </div>

      <form id="quoteForm" novalidate>
        <div class="field">
          <label for="name">Name *</label>
          <input type="text" id="name" name="name" placeholder="Your full name" required>
        </div>
        <div class="field">
          <label for="email">Email *</label>
          <input type="email" id="email" name="email" placeholder="you@example.com" required>
        </div>
        <div class="field">
          <label for="subject">Subject *</label>
          <input type="text" id="subject" name="subject" placeholder="e.g. Kitchen remodel estimate" required>
        </div>
        <div class="field">
          <label for="message">Message</label>
          <textarea id="message" name="message" placeholder="Tell us about your project..."></textarea>
        </div>
        <button type="submit" class="btn btn-gold">Send Message</button>
        <div class="form-status success" id="statusSuccess">Success, your message was sent. Thanks!</div>
        <div class="form-status error" id="statusError">Sorry, we failed to send your message. Please call us instead.</div>
        <p class="form-note">This form displays a confirmation only. Connect it to an email service or backend to receive real submissions.</p>
      </form>
    </div>
  </div>
</section>

<!-- ==========================================================================
     FOOTER
     ========================================================================== -->
<footer>
  <div class="wrap footer-grid">
    <span>Global Construction and Management Inc. © <span id="year"></span></span>
    <a href="#home" class="back-top">Back to Top ↑</a>
  </div>
</footer>

<script>
document.getElementById('menuToggle').addEventListener('click', function(){
  document.getElementById('navLinks').classList.toggle('open');
});
document.querySelectorAll('#navLinks a').forEach(function(a){
  a.addEventListener('click', function(){
    document.getElementById('navLinks').classList.remove('open');
  });
});

document.getElementById('year').textContent = new Date().getFullYear();

var form = document.getElementById('quoteForm');
var success = document.getElementById('statusSuccess');
var error = document.getElementById('statusError');
form.addEventListener('submit', function(e){
  e.preventDefault();
  success.style.display = 'none';
  error.style.display = 'none';
  var name = document.getElementById('name').value.trim();
  var email = document.getElementById('email').value.trim();
  var subject = document.getElementById('subject').value.trim();
  if (name && email && subject){
    success.style.display = 'block';
    form.reset();
  } else {
    error.style.display = 'block';
  }
});

if ('IntersectionObserver' in window){
  var io = new IntersectionObserver(function(entries){
    entries.forEach(function(entry){
      if (entry.isIntersecting){
        entry.target.classList.add('is-visible');
        io.unobserve(entry.target);
      }
    });
  }, {threshold:0.12});
  document.querySelectorAll('.reveal').forEach(function(el){ io.observe(el); });
} else {
  document.querySelectorAll('.reveal').forEach(function(el){ el.classList.add('is-visible'); });
}
</script>

</body>
</html>
