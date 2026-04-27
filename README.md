# desh-cultural
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DESH Cultural Centre</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400;1,600&family=Oswald:wght@300;400;600;700&family=Noto+Serif+Bengali:wght@400;600;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --green: #1a6b2f;
    --green-dark: #0e4420;
    --green-light: #2a8c45;
    --red: #c8102e;
    --red-dark: #8b0000;
    --gold: #c9a84c;
    --gold-light: #e8c97a;
    --black: #0d0d0d;
    --white: #ffffff;
    --cream: #faf7f2;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }

  body {
    font-family: 'Cormorant Garamond', serif;
    background: var(--cream);
    color: var(--black);
    overflow-x: hidden;
  }

  /* ===== NAVBAR ===== */
  nav {
    position: sticky;
    top: 0;
    z-index: 100;
    background: var(--green-dark);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 24px;
    height: 60px;
    box-shadow: 0 2px 20px rgba(0,0,0,0.4);
  }

  .nav-logo { display: flex; align-items: center; gap: 12px; }

  .badge { width: 40px; height: 40px; flex-shrink: 0; }
  .badge svg { width: 100%; height: 100%; }

  .nav-brand-name {
    font-family: 'Oswald', sans-serif;
    font-size: 22px;
    font-weight: 700;
    color: var(--white);
    letter-spacing: 6px;
    display: block;
    line-height: 1;
  }

  .nav-brand-tag {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 10px;
    color: var(--gold-light);
    letter-spacing: 0.5px;
    display: block;
    margin-top: 2px;
  }

  .nav-links { display: flex; align-items: center; gap: 2px; }

  .nav-links a {
    text-decoration: none;
    font-family: 'Oswald', sans-serif;
    font-size: 11.5px;
    font-weight: 400;
    letter-spacing: 2px;
    color: rgba(255,255,255,0.68);
    padding: 6px 11px;
    transition: color 0.2s;
  }

  .nav-links a:hover { color: var(--gold-light); }

  .nav-links .btn-join {
    background: var(--red);
    color: var(--white) !important;
    border-radius: 3px;
    padding: 7px 14px;
    margin-left: 4px;
  }

  .nav-links .btn-join:hover { background: var(--red-dark); }

  /* ===== HERO ===== */
  .hero {
    position: relative;
    background: var(--green-dark);
    min-height: 92vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 60px 24px 100px;
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute;
    inset: 0;
    background-image:
      repeating-linear-gradient(0deg, transparent, transparent 40px, rgba(255,255,255,0.012) 40px, rgba(255,255,255,0.012) 41px),
      repeating-linear-gradient(90deg, transparent, transparent 40px, rgba(255,255,255,0.012) 40px, rgba(255,255,255,0.012) 41px);
  }

  .hero-circle {
    position: absolute;
    border-radius: 50%;
    border: 1px solid rgba(201,168,76,0.13);
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
  }

  .c1 { width: 520px; height: 520px; }
  .c2 { width: 370px; height: 370px; border-color: rgba(201,168,76,0.09); }
  .c3 { width: 230px; height: 230px; border-color: rgba(201,168,76,0.17); }

  .hero-inner {
    position: relative;
    z-index: 2;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .hero-badge {
    width: 110px; height: 110px;
    margin-bottom: 28px;
    filter: drop-shadow(0 8px 30px rgba(0,0,0,0.5));
    animation: floatUp 1s ease both;
  }

  .hero-badge svg { width: 100%; height: 100%; }

  .hero-pre {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 14px;
    color: var(--gold);
    letter-spacing: 4px;
    margin-bottom: 10px;
    animation: fadeUp 0.7s 0.2s ease both;
    opacity: 0; animation-fill-mode: forwards;
  }

  .hero h1 {
    font-family: 'Oswald', sans-serif;
    font-size: clamp(60px, 18vw, 110px);
    font-weight: 700;
    letter-spacing: 20px;
    color: var(--white);
    line-height: 0.9;
    text-shadow: 0 6px 30px rgba(0,0,0,0.5);
    animation: fadeUp 0.7s 0.32s ease both;
    opacity: 0; animation-fill-mode: forwards;
  }

  .hero-acronym {
    display: flex;
    flex-direction: column;
    gap: 4px;
    margin-top: 22px;
    animation: fadeUp 0.7s 0.48s ease both;
    opacity: 0; animation-fill-mode: forwards;
  }

  .acronym-row {
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(12px, 2.5vw, 15px);
    color: rgba(255,255,255,0.72);
    letter-spacing: 1px;
  }

  .acronym-row .letter {
    font-family: 'Oswald', sans-serif;
    font-weight: 600;
    font-size: clamp(14px, 3vw, 18px);
    color: var(--gold);
    width: 22px;
    text-align: right;
    margin-right: 10px;
    letter-spacing: 0;
  }

  .hero-sub {
    margin-top: 28px;
    font-style: italic;
    font-size: clamp(13px, 2.5vw, 16px);
    color: rgba(255,255,255,0.55);
    letter-spacing: 1px;
    animation: fadeUp 0.7s 0.62s ease both;
    opacity: 0; animation-fill-mode: forwards;
  }

  .hero-line {
    display: flex;
    align-items: center;
    gap: 14px;
    margin-top: 26px;
    animation: fadeUp 0.7s 0.75s ease both;
    opacity: 0; animation-fill-mode: forwards;
  }

  .hero-line .hl { width: 60px; height: 1px; background: linear-gradient(to right, transparent, var(--gold)); }
  .hero-line .hl:last-child { background: linear-gradient(to left, transparent, var(--gold)); }
  .hero-line .dot { color: var(--gold); font-size: 10px; }

  .hero-wave {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 60px;
    background: var(--cream);
    clip-path: ellipse(55% 100% at 50% 100%);
  }

  /* ===== MISSION STRIP ===== */
  .mission-strip {
    background: var(--red);
    padding: 20px 24px;
    text-align: center;
  }

  .mission-strip p {
    font-style: italic;
    font-size: clamp(14px, 3vw, 18px);
    color: rgba(255,255,255,0.92);
    max-width: 600px;
    margin: 0 auto;
    line-height: 1.65;
  }

  /* ===== PILLARS ===== */
  .pillars {
    background: var(--green-dark);
    padding: 52px 20px;
  }

  .pillars-inner { max-width: 580px; margin: 0 auto; }

  .sec-head-light {
    text-align: center;
    margin-bottom: 32px;
  }

  .sec-head-light .over {
    font-family: 'Oswald', sans-serif;
    font-size: 11px;
    letter-spacing: 4px;
    color: var(--gold);
    margin-bottom: 8px;
  }

  .sec-head-light h2 {
    font-size: 28px;
    font-weight: 600;
    color: var(--white);
    font-style: italic;
  }

  .pillars-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }

  .pillar-card {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(201,168,76,0.2);
    border-radius: 10px;
    padding: 24px 16px;
    text-align: center;
    transition: background 0.25s, border-color 0.25s;
  }

  .pillar-card:hover {
    background: rgba(201,168,76,0.09);
    border-color: rgba(201,168,76,0.5);
  }

  .pillar-letter {
    font-family: 'Oswald', sans-serif;
    font-size: 44px;
    font-weight: 700;
    color: var(--gold);
    line-height: 1;
    margin-bottom: 6px;
  }

  .pillar-word {
    font-size: 17px;
    font-weight: 600;
    color: var(--white);
    letter-spacing: 1px;
  }

  .pillar-desc {
    font-size: 12px;
    color: rgba(255,255,255,0.48);
    margin-top: 5px;
    font-style: italic;
    line-height: 1.5;
  }

  /* ===== CONTACT ===== */
  .contact-section {
    padding: 60px 20px 44px;
    max-width: 580px;
    margin: 0 auto;
  }

  .sec-head { text-align: center; margin-bottom: 36px; }

  .sec-head .over {
    font-family: 'Oswald', sans-serif;
    font-size: 11px;
    letter-spacing: 4px;
    color: var(--red);
    margin-bottom: 8px;
  }

  .sec-head h2 {
    font-size: 30px;
    font-weight: 600;
    font-style: italic;
    color: var(--green-dark);
  }

  .underline-bar {
    width: 40px; height: 2px;
    background: var(--gold);
    margin: 10px auto 0;
    border-radius: 2px;
  }

  .contact-cards { display: flex; flex-direction: column; gap: 14px; }

  .contact-card {
    background: var(--white);
    border-radius: 10px;
    padding: 24px 20px;
    display: flex;
    align-items: center;
    gap: 18px;
    box-shadow: 0 2px 16px rgba(0,0,0,0.06);
    border-left: 4px solid var(--green);
    transition: transform 0.22s, box-shadow 0.22s, border-color 0.22s;
    animation: fadeUp 0.5s ease both;
  }

  .contact-card:nth-child(1) { animation-delay: 0.08s; }
  .contact-card:nth-child(2) { animation-delay: 0.18s; }
  .contact-card:nth-child(3) { animation-delay: 0.28s; }

  .contact-card:hover {
    transform: translateX(5px);
    box-shadow: 0 6px 24px rgba(14,68,32,0.13);
    border-color: var(--gold);
  }

  .card-icon {
    flex-shrink: 0;
    width: 50px; height: 50px;
    border-radius: 10px;
    background: var(--green-dark);
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .card-icon svg { width: 22px; height: 22px; fill: var(--gold-light); }

  .card-body h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 3px;
    color: var(--red);
    margin-bottom: 4px;
  }

  .card-body p, .card-body a {
    font-size: 16px;
    color: #444;
    text-decoration: none;
    line-height: 1.6;
    transition: color 0.2s;
  }

  .card-body a:hover { color: var(--green); }

  /* Office note */
  .office-note {
    background: #fff;
    border-radius: 10px;
    padding: 16px 20px;
    display: flex;
    align-items: flex-start;
    gap: 12px;
    border: 1px dashed rgba(201,168,76,0.5);
    margin-top: 8px;
  }

  .office-note svg { width: 18px; height: 18px; fill: var(--gold); flex-shrink: 0; margin-top: 2px; }

  .office-note p {
    font-style: italic;
    font-size: 14px;
    color: #777;
    line-height: 1.6;
  }

  .office-note strong { color: var(--green-dark); font-style: normal; }

  /* ===== MAP ===== */
  .map-section {
    max-width: 580px;
    margin: 0 auto;
    padding: 0 20px 60px;
  }

  .map-label {
    font-family: 'Oswald', sans-serif;
    font-size: 11px;
    letter-spacing: 3.5px;
    color: var(--green-dark);
    font-weight: 600;
    margin-bottom: 10px;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .map-label::before {
    content: '';
    width: 16px; height: 2px;
    background: var(--gold);
    display: inline-block;
    border-radius: 2px;
  }

  .map-wrapper {
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 6px 28px rgba(0,0,0,0.12);
    border: 2px solid var(--green-dark);
    height: 260px;
  }

  .map-wrapper iframe { width: 100%; height: 100%; border: none; }

  /* ===== FOOTER ===== */
  footer {
    background: var(--green-dark);
    color: rgba(255,255,255,0.65);
    padding: 56px 24px 28px;
    text-align: center;
  }

  .footer-badge { width: 72px; height: 72px; margin: 0 auto 14px; filter: drop-shadow(0 4px 12px rgba(0,0,0,0.5)); }
  .footer-badge svg { width: 100%; height: 100%; }

  .footer-name {
    font-family: 'Oswald', sans-serif;
    font-size: 28px;
    font-weight: 700;
    letter-spacing: 10px;
    color: var(--white);
  }

  .footer-tagline {
    font-style: italic;
    font-size: 13px;
    color: var(--gold);
    letter-spacing: 1px;
    margin-top: 4px;
  }

  /* Office note in footer */
  .footer-office {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(201,168,76,0.2);
    border-radius: 6px;
    padding: 8px 14px;
    margin-top: 12px;
    margin-bottom: 4px;
  }

  .footer-office svg { width: 14px; height: 14px; fill: var(--gold); opacity: 0.7; }

  .footer-office span {
    font-size: 12px;
    color: rgba(255,255,255,0.5);
    letter-spacing: 0.5px;
  }

  .footer-desc {
    font-style: italic;
    font-size: 15px;
    line-height: 1.85;
    max-width: 360px;
    margin: 18px auto 28px;
    color: rgba(255,255,255,0.5);
  }

  .footer-divider {
    display: flex;
    align-items: center;
    gap: 12px;
    max-width: 280px;
    margin: 0 auto 28px;
  }

  .fd-line { flex: 1; height: 1px; background: rgba(201,168,76,0.28); }
  .fd-gem { width: 6px; height: 6px; background: var(--gold); transform: rotate(45deg); opacity: 0.55; }

  .social-row {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-bottom: 32px;
  }

  .social-row a {
    width: 40px; height: 40px;
    border: 1px solid rgba(201,168,76,0.22);
    border-radius: 6px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: rgba(255,255,255,0.52);
    text-decoration: none;
    transition: all 0.2s;
  }

  .social-row a:hover { border-color: var(--gold); color: var(--gold); background: rgba(201,168,76,0.08); }
  .social-row svg { width: 16px; height: 16px; fill: currentColor; }

  .footer-nav {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 4px 18px;
    margin-bottom: 28px;
  }

  .footer-nav a {
    font-family: 'Oswald', sans-serif;
    font-size: 11px;
    letter-spacing: 2px;
    color: rgba(255,255,255,0.4);
    text-decoration: none;
    transition: color 0.2s;
  }

  .footer-nav a:hover { color: var(--gold-light); }
  .footer-nav a.active { color: var(--gold); }

  .footer-bottom {
    font-size: 11px;
    color: rgba(255,255,255,0.22);
    border-top: 1px solid rgba(255,255,255,0.06);
    padding-top: 20px;
    letter-spacing: 0.8px;
    font-style: italic;
  }

  /* ===== ANIMATIONS ===== */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(22px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @keyframes floatUp {
    from { opacity: 0; transform: translateY(32px) scale(0.85); }
    to { opacity: 1; transform: translateY(0) scale(1); }
  }

  @media (max-width: 440px) {
    .nav-links a:not(.btn-join) { display: none; }
    .hero h1 { letter-spacing: 12px; }
    .pillars-grid { grid-template-columns: 1fr 1fr; }
  }
</style>
</head>
<body>

<!-- NAVBAR -->
<nav>
  <div class="nav-logo">
    <div class="badge">
      <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
        <circle cx="50" cy="50" r="48" fill="#0e4420" stroke="#c9a84c" stroke-width="2"/>
        <path d="M50 2 A48 48 0 0 1 98 50 L50 50 Z" fill="#c8102e" opacity="0.88"/>
        <circle cx="50" cy="50" r="32" fill="#0e4420" stroke="#c9a84c" stroke-width="1.5" stroke-opacity="0.5"/>
        <text x="50" y="62" text-anchor="middle" font-family="Oswald,sans-serif" font-size="30" font-weight="700" fill="#c9a84c">D</text>
      </svg>
    </div>
    <div>
      <span class="nav-brand-name">DESH</span>
      <span class="nav-brand-tag">Cultural Centre</span>
    </div>
  </div>
  <div class="nav-links">
    <a href="#">About</a>
    <a href="#">Events</a>
    <a href="#">Gallery</a>
    <a href="#" class="btn-join">JOIN US</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-circle c1"></div>
  <div class="hero-circle c2"></div>
  <div class="hero-circle c3"></div>

  <div class="hero-inner">
    <div class="hero-badge">
      <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
        <circle cx="100" cy="100" r="96" fill="#0e4420" stroke="#c9a84c" stroke-width="3"/>
        <path d="M100 4 A96 96 0 0 1 196 100 L100 100 Z" fill="#c8102e" opacity="0.88"/>
        <circle cx="100" cy="100" r="70" fill="#0e4420" stroke="#c9a84c" stroke-width="2" stroke-opacity="0.5"/>
        <text x="100" y="38" text-anchor="middle" font-size="10" fill="#c9a84c" opacity="0.65">✦</text>
        <text x="162" y="106" text-anchor="middle" font-size="10" fill="#c9a84c" opacity="0.65">✦</text>
        <text x="38" y="106" text-anchor="middle" font-size="10" fill="#c9a84c" opacity="0.65">✦</text>
        <text x="100" y="172" text-anchor="middle" font-size="10" fill="#c9a84c" opacity="0.65">✦</text>
        <text x="100" y="122" text-anchor="middle" font-family="Oswald,sans-serif" font-size="72" font-weight="700" fill="#c9a84c">D</text>
      </svg>
    </div>

    <p class="hero-pre">An Independent Cultural Centre</p>
    <h1>DESH</h1>

    <div class="hero-acronym">
      <div class="acronym-row"><span class="letter">D</span>ignity</div>
      <div class="acronym-row"><span class="letter">E</span>quality</div>
      <div class="acronym-row"><span class="letter">S</span>overeignty</div>
      <div class="acronym-row"><span class="letter">H</span>umanity</div>
    </div>

    <p class="hero-sub">Narsingdi, Bangladesh</p>

    <div class="hero-line">
      <span class="hl"></span>
      <span class="dot">✦</span>
      <span class="hl"></span>
    </div>
  </div>

  <div class="hero-wave"></div>
</section>

<!-- MISSION -->
<div class="mission-strip">
  <p>"A space where culture meets conscience — we stand for the dignity of every individual, the equality of all peoples, the sovereignty of our nation, and the humanity that binds us."</p>
</div>

<!-- PILLARS -->
<section class="pillars">
  <div class="pillars-inner">
    <div class="sec-head-light">
      <p class="over">OUR FOUNDATION</p>
      <h2>The Four Pillars of DESH</h2>
    </div>
    <div class="pillars-grid">
      <div class="pillar-card">
        <div class="pillar-letter">D</div>
        <div class="pillar-word">Dignity</div>
        <div class="pillar-desc">Honouring the worth of every human being</div>
      </div>
      <div class="pillar-card">
        <div class="pillar-letter">E</div>
        <div class="pillar-word">Equality</div>
        <div class="pillar-desc">Equal rights and opportunities for all</div>
      </div>
      <div class="pillar-card">
        <div class="pillar-letter">S</div>
        <div class="pillar-word">Sovereignty</div>
        <div class="pillar-desc">Guarding the freedom of our nation</div>
      </div>
      <div class="pillar-card">
        <div class="pillar-letter">H</div>
        <div class="pillar-word">Humanity</div>
        <div class="pillar-desc">Compassion and care for all people</div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact-section">
  <div class="sec-head">
    <div class="over">GET IN TOUCH</div>
    <h2>Contact Us</h2>
    <div class="underline-bar"></div>
  </div>

  <div class="contact-cards">

    <div class="contact-card">
      <div class="card-icon">
        <svg viewBox="0 0 24 24"><path d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.57 3.58.57a1 1 0 011 1V20a1 1 0 01-1 1C10.61 21 3 13.39 3 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.46.57 3.58a1 1 0 01-.25 1.01l-2.2 2.2z"/></svg>
      </div>
      <div class="card-body">
        <h3>PHONE</h3>
        <p><a href="tel:+8801540626150">+88 015 40 62 61 50</a></p>
      </div>
    </div>

    <div class="contact-card">
      <div class="card-icon">
        <svg viewBox="0 0 24 24"><path d="M20 4H4a2 2 0 00-2 2v12a2 2 0 002 2h16a2 2 0 002-2V6a2 2 0 00-2-2zm0 4.7l-8 5.33L4 8.7V6.5l8 5.33L20 6.5V8.7z"/></svg>
      </div>
      <div class="card-body">
        <h3>EMAIL</h3>
        <p><a href="mailto:desh.cultural@gmail.com">desh.cultural@gmail.com</a></p>
      </div>
    </div>

    <div class="contact-card">
      <div class="card-icon">
        <svg viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5A2.5 2.5 0 119.5 9 2.5 2.5 0 0112 11.5z"/></svg>
      </div>
      <div class="card-body">
        <h3>OFFICE ADDRESS</h3>
        <p>205/3, West, Narsingdi — 1602</p>
      </div>
    </div>

    <!-- Office note -->
    <div class="office-note">
      <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-6h2v6zm0-8h-2V7h2v2z"/></svg>
      <p>Our office is located within the premises of <strong>Narsingdi Government College</strong>. DESH Cultural Centre is an independent organisation.</p>
    </div>

  </div>
</section>

<!-- MAP -->
<section class="map-section">
  <div class="map-label">OFFICE LOCATION</div>
  <div class="map-wrapper">
    <iframe
      src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3644.5!2d90.7163!3d23.9207!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3755eb5a4e2b9a1f%3A0x1234abcd5678ef!2sNarsingdi%20Government%20College!5e0!3m2!1sen!2sbd!4v1680000000001!5m2!1sen!2sbd"
      allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"
      title="DESH Cultural Centre Office">
    </iframe>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-badge">
    <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
      <circle cx="100" cy="100" r="96" fill="#1a6b2f" stroke="#c9a84c" stroke-width="3"/>
      <path d="M100 4 A96 96 0 0 1 196 100 L100 100 Z" fill="#c8102e" opacity="0.85"/>
      <circle cx="100" cy="100" r="68" fill="#0e4420" stroke="#c9a84c" stroke-width="2" stroke-opacity="0.5"/>
      <text x="100" y="122" text-anchor="middle" font-family="Oswald,sans-serif" font-size="70" font-weight="700" fill="#c9a84c">D</text>
    </svg>
  </div>

  <div class="footer-name">DESH</div>
  <div class="footer-tagline">Dignity · Equality · Sovereignty · Humanity</div>

  <div class="footer-office">
    <svg viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5A2.5 2.5 0 119.5 9 2.5 2.5 0 0112 11.5z"/></svg>
    <span>Office: 205/3, West, Narsingdi Government College, 1602</span>
  </div>

  <p class="footer-desc">
    "A cultural centre rooted in the values of our people — building a Bangladesh where every voice is heard and every life has dignity."
  </p>

  <div class="footer-divider">
    <span class="fd-line"></span>
    <span class="fd-gem"></span>
    <span class="fd-line"></span>
  </div>

  <div class="social-row">
    <a href="#" aria-label="Facebook">
      <svg viewBox="0 0 24 24"><path d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z"/></svg>
    </a>
    <a href="#" aria-label="Instagram">
      <svg viewBox="0 0 24 24"><rect x="2" y="2" width="20" height="20" rx="5"/><path d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37z" fill="#0e4420"/><circle cx="17.5" cy="6.5" r="1" fill="#0e4420"/></svg>
    </a>
    <a href="#" aria-label="YouTube">
      <svg viewBox="0 0 24 24"><path d="M22.54 6.42a2.78 2.78 0 00-1.95-1.96C18.88 4 12 4 12 4s-6.88 0-8.59.46A2.78 2.78 0 001.46 6.42 29 29 0 001 12a29 29 0 00.46 5.58 2.78 2.78 0 001.95 1.96C5.12 20 12 20 12 20s6.88 0 8.59-.46a2.78 2.78 0 001.95-1.96A29 29 0 0023 12a29 29 0 00-.46-5.58zM9.75 15.02V8.98L15.5 12l-5.75 3.02z"/></svg>
    </a>
    <a href="#" aria-label="X">
      <svg viewBox="0 0 24 24"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
    </a>
  </div>

  <nav class="footer-nav">
    <a href="#">ABOUT</a>
    <a href="#">EVENTS</a>
    <a href="#">GALLERY</a>
    <a href="#">BLOG</a>
    <a href="#" class="active">CONTACT</a>
    <a href="#">NEWS</a>
  </nav>

  <div class="footer-bottom">
    &copy; 2025 DESH Cultural Centre · An Independent Organisation · All Rights Reserved
  </div>
</footer>

</body>
</html>
