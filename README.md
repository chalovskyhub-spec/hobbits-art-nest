# hobbits-art-nest
My art studio is working for my students 
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hobbit's Art Nest — Белград</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300&family=DM+Mono:wght@300;400&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0d0b08;
    --bg2: #13100c;
    --bg3: #1a1510;
    --cream: #f0e6d0;
    --gold: #c8972a;
    --gold2: #e8b84b;
    --rust: #a04a2a;
    --moss: #4a6741;
    --ink: #2a3a5a;
    --text: #d8cbb5;
    --text2: #8a7a65;
    --border: rgba(200,151,42,0.2);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Cormorant Garamond', serif;
    font-size: 18px;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* ── TEXTURE OVERLAY ── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 999;
    opacity: 0.6;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    padding: 1.2rem 3rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: linear-gradient(to bottom, rgba(13,11,8,0.95), transparent);
    backdrop-filter: blur(2px);
  }

  .nav-logo {
    font-family: 'Playfair Display', serif;
    font-size: 1.1rem;
    color: var(--gold);
    letter-spacing: 0.15em;
    text-decoration: none;
    font-style: italic;
  }

  .nav-links {
    display: flex;
    gap: 2.5rem;
    list-style: none;
  }

  .nav-links a {
    color: var(--text2);
    text-decoration: none;
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    transition: color 0.3s;
  }

  .nav-links a:hover { color: var(--gold2); }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    position: relative;
    padding: 6rem 3rem 4rem;
    overflow: hidden;
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 60% 80% at 70% 50%, rgba(160,74,42,0.12) 0%, transparent 70%),
      radial-gradient(ellipse 40% 60% at 20% 30%, rgba(74,103,65,0.1) 0%, transparent 60%),
      radial-gradient(ellipse 30% 40% at 80% 80%, rgba(200,151,42,0.08) 0%, transparent 50%);
  }

  /* Decorative circles */
  .hero-bg::before {
    content: '';
    position: absolute;
    width: 600px; height: 600px;
    border-radius: 50%;
    border: 1px solid rgba(200,151,42,0.06);
    top: 50%; left: 55%;
    transform: translate(-50%, -50%);
    animation: slowRotate 30s linear infinite;
  }

  .hero-bg::after {
    content: '';
    position: absolute;
    width: 400px; height: 400px;
    border-radius: 50%;
    border: 1px solid rgba(200,151,42,0.04);
    top: 50%; left: 55%;
    transform: translate(-50%, -50%);
    animation: slowRotate 20s linear infinite reverse;
  }

  @keyframes slowRotate {
    from { transform: translate(-50%, -50%) rotate(0deg); }
    to   { transform: translate(-50%, -50%) rotate(360deg); }
  }

  .hero-content {
    position: relative;
    max-width: 680px;
    animation: fadeUp 1.2s ease forwards;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .hero-eyebrow {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.5rem;
    display: flex;
    align-items: center;
    gap: 1rem;
  }

  .hero-eyebrow::before {
    content: '';
    width: 40px; height: 1px;
    background: var(--gold);
    opacity: 0.6;
  }

  h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3rem, 7vw, 5.5rem);
    line-height: 1.05;
    font-weight: 400;
    color: var(--cream);
    margin-bottom: 0.3rem;
  }

  h1 em {
    font-style: italic;
    color: var(--gold);
  }

  .hero-sub {
    font-size: 1.2rem;
    color: var(--text2);
    font-style: italic;
    margin: 1.5rem 0 2.5rem;
    max-width: 500px;
    font-weight: 300;
  }

  .hero-cta {
    display: flex;
    gap: 1.2rem;
    flex-wrap: wrap;
  }

  .btn-primary {
    padding: 0.9rem 2.2rem;
    background: var(--gold);
    color: var(--bg);
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    text-decoration: none;
    border: none;
    cursor: pointer;
    transition: all 0.3s;
    position: relative;
    overflow: hidden;
  }

  .btn-primary::after {
    content: '';
    position: absolute;
    inset: 0;
    background: var(--gold2);
    transform: translateX(-100%);
    transition: transform 0.3s;
  }

  .btn-primary:hover::after { transform: translateX(0); }
  .btn-primary span { position: relative; z-index: 1; }

  .btn-outline {
    padding: 0.9rem 2.2rem;
    border: 1px solid var(--border);
    color: var(--text);
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    text-decoration: none;
    transition: all 0.3s;
  }

  .btn-outline:hover {
    border-color: var(--gold);
    color: var(--gold);
  }

  /* ── SCROLL INDICATOR ── */
  .scroll-indicator {
    position: absolute;
    bottom: 3rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    opacity: 0.4;
    animation: fadeUp 1.5s 0.5s ease forwards;
    opacity: 0;
  }

  .scroll-indicator span {
    font-family: 'DM Mono', monospace;
    font-size: 0.55rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--text2);
  }

  .scroll-line {
    width: 1px;
    height: 40px;
    background: linear-gradient(to bottom, var(--gold), transparent);
    animation: scrollPulse 2s ease infinite;
  }

  @keyframes scrollPulse {
    0%, 100% { opacity: 0.3; transform: scaleY(0.8); }
    50% { opacity: 1; transform: scaleY(1); }
  }

  /* ── SECTION BASE ── */
  section {
    padding: 7rem 3rem;
    max-width: 1200px;
    margin: 0 auto;
  }

  .section-label {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1rem;
    display: flex;
    align-items: center;
    gap: 0.8rem;
  }

  .section-label::before {
    content: '';
    width: 25px; height: 1px;
    background: var(--gold);
    opacity: 0.6;
  }

  h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 400;
    color: var(--cream);
    line-height: 1.2;
    margin-bottom: 1.5rem;
  }

  h2 em { font-style: italic; color: var(--gold); }

  .divider {
    width: 100%;
    height: 1px;
    background: var(--border);
    margin: 0;
  }

  /* ── ABOUT ── */
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: start;
    margin-top: 3rem;
  }

  .about-text p {
    color: var(--text);
    margin-bottom: 1.2rem;
    font-weight: 300;
  }

  .about-text p strong {
    color: var(--gold2);
    font-weight: 400;
  }

  .about-stats {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
    margin-top: 3rem;
  }

  .stat-item {
    padding: 1.5rem;
    border: 1px solid var(--border);
    background: var(--bg2);
    position: relative;
    overflow: hidden;
    transition: border-color 0.3s;
  }

  .stat-item:hover { border-color: var(--gold); }

  .stat-item::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 3px; height: 100%;
    background: var(--gold);
    opacity: 0;
    transition: opacity 0.3s;
  }

  .stat-item:hover::before { opacity: 1; }

  .stat-num {
    font-family: 'Playfair Display', serif;
    font-size: 2.5rem;
    color: var(--gold);
    font-style: italic;
    line-height: 1;
  }

  .stat-desc {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text2);
    margin-top: 0.4rem;
  }

  .locations {
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
  }

  .location-card {
    padding: 1.8rem;
    border: 1px solid var(--border);
    background: var(--bg2);
    position: relative;
    transition: all 0.3s;
  }

  .location-card:hover {
    border-color: rgba(200,151,42,0.4);
    background: var(--bg3);
  }

  .location-name {
    font-family: 'Playfair Display', serif;
    font-size: 1.1rem;
    color: var(--cream);
    font-style: italic;
    margin-bottom: 0.3rem;
  }

  .location-addr {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    color: var(--gold);
    letter-spacing: 0.1em;
  }

  /* ── DIRECTIONS ── */
  .directions-section {
    max-width: 1200px;
    margin: 0 auto;
    padding: 7rem 3rem;
  }

  .directions-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    margin-bottom: 4rem;
    flex-wrap: wrap;
    gap: 2rem;
  }

  .directions-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 1.5px;
    background: var(--border);
    border: 1px solid var(--border);
  }

  .direction-card {
    background: var(--bg2);
    padding: 2.5rem;
    position: relative;
    overflow: hidden;
    cursor: pointer;
    transition: background 0.4s;
    min-height: 220px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }

  .direction-card:hover { background: var(--bg3); }

  .direction-card::before {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 3px;
    background: var(--gold);
    transform: scaleX(0);
    transition: transform 0.4s;
    transform-origin: left;
  }

  .direction-card:hover::before { transform: scaleX(1); }

  .card-icon {
    font-size: 2rem;
    margin-bottom: 1rem;
    display: block;
  }

  .card-top { }

  .card-num {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    color: var(--text2);
    letter-spacing: 0.2em;
    margin-bottom: 0.8rem;
  }

  .card-title {
    font-family: 'Playfair Display', serif;
    font-size: 1.4rem;
    color: var(--cream);
    font-style: italic;
    margin-bottom: 0.7rem;
  }

  .card-desc {
    font-size: 0.85rem;
    color: var(--text2);
    line-height: 1.6;
    font-weight: 300;
  }

  .card-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 1.5rem;
    padding-top: 1rem;
    border-top: 1px solid rgba(200,151,42,0.1);
  }

  .card-audience {
    font-family: 'DM Mono', monospace;
    font-size: 0.55rem;
    color: var(--gold);
    letter-spacing: 0.15em;
    text-transform: uppercase;
  }

  .card-arrow {
    color: var(--gold);
    opacity: 0;
    transition: opacity 0.3s, transform 0.3s;
  }

  .direction-card:hover .card-arrow {
    opacity: 1;
    transform: translateX(5px);
  }

  /* ── PORTFOLIO ── */
  .portfolio-section {
    max-width: 1200px;
    margin: 0 auto;
    padding: 7rem 3rem;
  }

  .portfolio-tabs {
    display: flex;
    gap: 0;
    margin: 2.5rem 0;
    border-bottom: 1px solid var(--border);
    overflow-x: auto;
  }

  .tab-btn {
    padding: 0.8rem 1.5rem;
    background: none;
    border: none;
    border-bottom: 2px solid transparent;
    color: var(--text2);
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    cursor: pointer;
    transition: all 0.3s;
    white-space: nowrap;
    margin-bottom: -1px;
  }

  .tab-btn.active {
    color: var(--gold);
    border-bottom-color: var(--gold);
  }

  .tab-btn:hover { color: var(--cream); }

  .portfolio-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5px;
    background: var(--border);
  }

  .portfolio-item {
    aspect-ratio: 1;
    background: var(--bg2);
    position: relative;
    overflow: hidden;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .portfolio-item:first-child {
    grid-column: span 2;
    aspect-ratio: 2/1;
  }

  .portfolio-placeholder {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.8rem;
    padding: 2rem;
    text-align: center;
    height: 100%;
    width: 100%;
    transition: all 0.4s;
  }

  .portfolio-item:hover .portfolio-placeholder {
    background: rgba(200,151,42,0.05);
  }

  .placeholder-icon {
    font-size: 2.5rem;
    opacity: 0.3;
  }

  .placeholder-label {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text2);
    opacity: 0.6;
  }

  .portfolio-overlay {
    position: absolute;
    inset: 0;
    background: rgba(13,11,8,0.85);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.4s;
    padding: 2rem;
    text-align: center;
  }

  .portfolio-item:hover .portfolio-overlay { opacity: 1; }

  .overlay-title {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    color: var(--cream);
    font-style: italic;
    margin-bottom: 0.5rem;
  }

  .overlay-tag {
    font-family: 'DM Mono', monospace;
    font-size: 0.55rem;
    color: var(--gold);
    letter-spacing: 0.15em;
    text-transform: uppercase;
  }

  /* ── PRICING ── */
  .pricing-section {
    max-width: 1200px;
    margin: 0 auto;
    padding: 7rem 3rem;
  }

  .pricing-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1.5px;
    background: var(--border);
    margin-top: 3rem;
    border: 1px solid var(--border);
  }

  .price-card {
    background: var(--bg2);
    padding: 2.5rem;
    transition: background 0.3s;
  }

  .price-card:hover { background: var(--bg3); }

  .price-type {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.5rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--border);
  }

  .price-name {
    font-family: 'Playfair Display', serif;
    font-size: 1.2rem;
    color: var(--cream);
    font-style: italic;
    margin-bottom: 0.5rem;
  }

  .price-amount {
    font-family: 'Playfair Display', serif;
    font-size: 2rem;
    color: var(--gold2);
    margin: 1rem 0 0.3rem;
  }

  .price-unit {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    color: var(--text2);
    letter-spacing: 0.1em;
  }

  .price-note {
    margin-top: 1.2rem;
    font-size: 0.85rem;
    color: var(--text2);
    font-weight: 300;
    font-style: italic;
  }

  /* ── CONTACT / SIGNUP ── */
  .contact-section {
    max-width: 1200px;
    margin: 0 auto;
    padding: 7rem 3rem;
  }

  .contact-inner {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: start;
    margin-top: 3rem;
  }

  .contact-text p {
    color: var(--text);
    font-weight: 300;
    margin-bottom: 1rem;
  }

  .contact-items {
    margin-top: 2rem;
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .contact-item {
    display: flex;
    align-items: flex-start;
    gap: 1rem;
  }

  .contact-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--gold);
    margin-top: 0.6rem;
    flex-shrink: 0;
  }

  .contact-item-label {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text2);
    margin-bottom: 0.2rem;
  }

  .contact-item-val {
    color: var(--cream);
    font-size: 0.95rem;
  }

  /* ── FORM ── */
  .signup-form {
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
  }

  .form-group {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .form-label {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text2);
  }

  .form-input, .form-select, .form-textarea {
    background: var(--bg2);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 0.9rem 1.2rem;
    font-family: 'Cormorant Garamond', serif;
    font-size: 1rem;
    outline: none;
    transition: border-color 0.3s;
    appearance: none;
  }

  .form-input:focus, .form-select:focus, .form-textarea:focus {
    border-color: var(--gold);
  }

  .form-select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%23c8972a' fill='none' stroke-width='1.5'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 1rem center;
    cursor: pointer;
  }

  .form-select option { background: var(--bg2); }

  .form-textarea { resize: vertical; min-height: 100px; }

  .form-submit {
    padding: 1rem 2rem;
    background: var(--gold);
    color: var(--bg);
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    border: none;
    cursor: pointer;
    transition: background 0.3s;
    margin-top: 0.5rem;
  }

  .form-submit:hover { background: var(--gold2); }

  /* ── FOOTER ── */
  footer {
    border-top: 1px solid var(--border);
    padding: 3rem;
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 2rem;
  }

  .footer-logo {
    font-family: 'Playfair Display', serif;
    font-size: 1.3rem;
    color: var(--gold);
    font-style: italic;
  }

  .footer-copy {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    color: var(--text2);
    letter-spacing: 0.12em;
  }

  .footer-links {
    display: flex;
    gap: 2rem;
  }

  .footer-links a {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    color: var(--text2);
    text-decoration: none;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    transition: color 0.3s;
  }

  .footer-links a:hover { color: var(--gold); }

  /* ── FULL BLEED WRAPPER ── */
  .full-bleed {
    background: var(--bg2);
    width: 100vw;
    position: relative;
    left: 50%;
    right: 50%;
    margin-left: -50vw;
    margin-right: -50vw;
  }

  /* ── QUOTE SECTION ── */
  .quote-section {
    text-align: center;
    padding: 6rem 3rem;
    max-width: 800px;
    margin: 0 auto;
  }

  .quote-text {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.4rem, 3vw, 2rem);
    font-style: italic;
    color: var(--cream);
    line-height: 1.5;
    margin-bottom: 1.5rem;
  }

  .quote-source {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
  }

  /* ── MOBILE ── */
  @media (max-width: 768px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { display: none; }
    section, .directions-section, .portfolio-section, .pricing-section, .contact-section { padding: 4rem 1.5rem; }
    .about-grid, .contact-inner { grid-template-columns: 1fr; gap: 3rem; }
    .portfolio-grid { grid-template-columns: repeat(2, 1fr); }
    .portfolio-item:first-child { grid-column: span 2; aspect-ratio: 2/1; }
    footer { flex-direction: column; align-items: flex-start; padding: 2rem 1.5rem; }
  }

  /* ── ENTRANCE ANIMATIONS ── */
  .reveal {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">Hobbit's Art Nest</a>
  <ul class="nav-links">
    <li><a href="#about">О студии</a></li>
    <li><a href="#directions">Направления</a></li>
    <li><a href="#portfolio">Работы</a></li>
    <li><a href="#pricing">Цены</a></li>
    <li><a href="#signup">Запись</a></li>
  </ul>
</nav>

<!-- HERO -->
<div class="hero">
  <div class="hero-bg"></div>
  <div class="hero-content">
    <div class="hero-eyebrow">Белград, Сербия · с 2024</div>
    <h1>Место, где<br><em>рождается</em><br>искусство</h1>
    <p class="hero-sub">Арт-студия для детей и взрослых. Творчество, боевые искусства и уличное искусство под одной крышей.</p>
    <div class="hero-cta">
      <a href="#signup" class="btn-primary"><span>Записаться на занятие</span></a>
      <a href="#directions" class="btn-outline">Все направления</a>
    </div>
  </div>
  <div class="scroll-indicator">
    <span>Scroll</span>
    <div class="scroll-line"></div>
  </div>
</div>

<div class="divider"></div>

<!-- ABOUT -->
<section id="about">
  <div class="section-label">О студии</div>
  <h2>Два пространства.<br><em>Бесконечные</em> возможности.</h2>
  <div class="about-grid reveal">
    <div class="about-text">
      <p>Hobbit's Art Nest — это не просто студия. Это <strong>живое творческое пространство</strong> в сердце Белграда, где дети открывают мир искусства, подростки находят свой голос, а взрослые наконец-то дышат.</p>
      <p>Мы объединили то, чего нет больше нигде в Белграде: <strong>визуальное искусство, боевые практики и уличное творчество</strong> — всё под одной крышей, в двух уютных локациях.</p>
      <p>Маленькие группы. Опытные мастера. Настоящие материалы. Никакого пафоса — только настоящее.</p>
      <div class="about-stats">
        <div class="stat-item">
          <div class="stat-num">7</div>
          <div class="stat-desc">направлений</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">2</div>
          <div class="stat-desc">локации</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">5+</div>
          <div class="stat-desc">лет опыта</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">∞</div>
          <div class="stat-desc">творчества</div>
        </div>
      </div>
    </div>
    <div class="locations">
      <div class="location-card">
        <div class="location-name">Отель «Кооператор»</div>
        <div class="location-addr">📍 Палмотичева 25, Белград</div>
        <p style="margin-top:0.8rem; font-size:0.85rem; color:var(--text2); font-weight:300;">Лепка · Рисование тушью · Леттеринг · Пленэр</p>
      </div>
      <div class="location-card">
        <div class="location-name">Хоббит Хаус</div>
        <div class="location-addr">📍 Драже Павловича 21, Белград</div>
        <p style="margin-top:0.8rem; font-size:0.85rem; color:var(--text2); font-weight:300;">Айкидо · Катори · Граффити</p>
      </div>
    </div>
  </div>
</section>

<div class="full-bleed">
  <div class="quote-section">
    <p class="quote-text">«Творчество — это не талант. Это смелость быть собой»</p>
    <div class="quote-source">— Hobbit's Art Nest</div>
  </div>
</div>

<!-- DIRECTIONS -->
<div class="directions-section" id="directions">
  <div class="directions-header">
    <div>
      <div class="section-label">Направления</div>
      <h2>Семь путей<br><em>к себе</em></h2>
    </div>
    <a href="#signup" class="btn-outline">Записаться</a>
  </div>
  <div class="directions-grid reveal">

    <div class="direction-card">
      <div class="card-top">
        <div class="card-num">01</div>
        <div class="card-title">Студия лепки</div>
        <div class="card-desc">Глина, руки и тишина. Лепка — это медитация и магия одновременно. Создай что-то настоящее из ничего.</div>
      </div>
      <div class="card-bottom">
        <div class="card-audience">Дети · Взрослые</div>
        <div class="card-arrow">→</div>
      </div>
    </div>

    <div class="direction-card">
      <div class="card-top">
        <div class="card-num">02</div>
        <div class="card-title">Тушь и перо</div>
        <div class="card-desc">Один инструмент, бесконечный характер. Графика тушью учит точности, смелости и видению.</div>
      </div>
      <div class="card-bottom">
        <div class="card-audience">Дети · Взрослые</div>
        <div class="card-arrow">→</div>
      </div>
    </div>

    <div class="direction-card">
      <div class="card-top">
        <div class="card-num">03</div>
        <div class="card-title">Леттеринг · Шрифт</div>
        <div class="card-desc">Создай свой авторский шрифт. Твой почерк — твой бренд. От эскиза на бумаге до цифрового файла.</div>
      </div>
      <div class="card-bottom">
        <div class="card-audience">Подростки · Взрослые</div>
        <div class="card-arrow">→</div>
      </div>
    </div>

    <div class="direction-card">
      <div class="card-top">
        <div class="card-num">04</div>
        <div class="card-title">Граффити</div>
        <div class="card-desc">Белград — твой холст. Техника, стиль, работа с баллончиком, реальные городские локации.</div>
      </div>
      <div class="card-bottom">
        <div class="card-audience">Подростки 13–18</div>
        <div class="card-arrow">→</div>
      </div>
    </div>

    <div class="direction-card">
      <div class="card-top">
        <div class="card-num">05</div>
        <div class="card-title">Пленэр · Масло</div>
        <div class="card-desc">Парки, набережные, старые улочки. Живопись маслом под открытым небом — лучшая терапия.</div>
      </div>
      <div class="card-bottom">
        <div class="card-audience">Взрослые</div>
        <div class="card-arrow">→</div>
      </div>
    </div>

    <div class="direction-card">
      <div class="card-top">
        <div class="card-num">06</div>
        <div class="card-title">Айкидо</div>
        <div class="card-desc">Дисциплина, баланс, самооборона без агрессии. Для детей от 6 лет и взрослых. Сила — не в мышцах.</div>
      </div>
      <div class="card-bottom">
        <div class="card-audience">Дети · Взрослые</div>
        <div class="card-arrow">→</div>
      </div>
    </div>

    <div class="direction-card" style="grid-column: span 1;">
      <div class="card-top">
        <div class="card-num">07</div>
        <div class="card-title">Катори с мечом</div>
        <div class="card-desc">600 лет традиции. Одна из старейших японских боевых школ в Белграде. Путь воина — не фитнес.</div>
      </div>
      <div class="card-bottom">
        <div class="card-audience">Взрослые</div>
        <div class="card-arrow">→</div>
      </div>
    </div>

  </div>
</div>

<!-- PORTFOLIO -->
<div class="portfolio-section" id="portfolio">
  <div class="section-label">Портфолио</div>
  <h2>Работы <em>студии</em></h2>
  <div class="portfolio-tabs">
    <button class="tab-btn active" onclick="setTab(this)">Все работы</button>
    <button class="tab-btn" onclick="setTab(this)">Лепка</button>
    <button class="tab-btn" onclick="setTab(this)">Графика</button>
    <button class="tab-btn" onclick="setTab(this)">Граффити</button>
    <button class="tab-btn" onclick="setTab(this)">Живопись</button>
    <button class="tab-btn" onclick="setTab(this)">Айкидо</button>
  </div>
  <div class="portfolio-grid reveal">
    <div class="portfolio-item">
      <div class="portfolio-placeholder">
        <div class="placeholder-icon">🎨</div>
        <div class="placeholder-label">Загрузите ваши фото</div>
      </div>
      <div class="portfolio-overlay">
        <div class="overlay-title">Ваша работа здесь</div>
        <div class="overlay-tag">Студия лепки</div>
      </div>
    </div>
    <div class="portfolio-item">
      <div class="portfolio-placeholder">
        <div class="placeholder-icon">✍️</div>
        <div class="placeholder-label">Работа по графике</div>
      </div>
      <div class="portfolio-overlay">
        <div class="overlay-title">Тушь и перо</div>
        <div class="overlay-tag">Графика</div>
      </div>
    </div>
    <div class="portfolio-item">
      <div class="portfolio-placeholder">
        <div class="placeholder-icon">🏙️</div>
        <div class="placeholder-label">Граффити на городе</div>
      </div>
      <div class="portfolio-overlay">
        <div class="overlay-title">Городской холст</div>
        <div class="overlay-tag">Граффити</div>
      </div>
    </div>
    <div class="portfolio-item">
      <div class="portfolio-placeholder">
        <div class="placeholder-icon">🌿</div>
        <div class="placeholder-label">Пленэр</div>
      </div>
      <div class="portfolio-overlay">
        <div class="overlay-title">Пленэр в Белграде</div>
        <div class="overlay-tag">Живопись маслом</div>
      </div>
    </div>
    <div class="portfolio-item">
      <div class="portfolio-placeholder">
        <div class="placeholder-icon">⚔️</div>
        <div class="placeholder-label">Занятия айкидо</div>
      </div>
      <div class="portfolio-overlay">
        <div class="overlay-title">Айкидо · Катори</div>
        <div class="overlay-tag">Боевые искусства</div>
      </div>
    </div>
    <div class="portfolio-item">
      <div class="portfolio-placeholder">
        <div class="placeholder-icon">🖊️</div>
        <div class="placeholder-label">Леттеринг</div>
      </div>
      <div class="portfolio-overlay">
        <div class="overlay-title">Авторский шрифт</div>
        <div class="overlay-tag">Леттеринг</div>
      </div>
    </div>
  </div>
  <p style="margin-top:1.5rem; font-size:0.8rem; color:var(--text2); font-family:'DM Mono',monospace; letter-spacing:0.1em;">* Добавьте свои фото в раздел портфолио — замените placeholder-блоки реальными изображениями.</p>
</div>

<!-- PRICING -->
<div class="full-bleed">
  <div class="pricing-section" id="pricing">
    <div class="section-label">Цены</div>
    <h2>Прозрачно.<br><em>По-честному.</em></h2>
    <div class="pricing-grid reveal">

      <div class="price-card">
        <div class="price-type">Разовое занятие</div>
        <div class="price-name">Мастер-класс</div>
        <div class="price-amount">2500–3500</div>
        <div class="price-unit">RSD / занятие</div>
        <div class="price-note">Любое направление. Без предварительного опыта.</div>
      </div>

      <div class="price-card">
        <div class="price-type">Абонемент · Взрослые</div>
        <div class="price-name">4 занятия в месяц</div>
        <div class="price-amount">6000–9000</div>
        <div class="price-unit">RSD / месяц</div>
        <div class="price-note">Творческие курсы. Малые группы.</div>
      </div>

      <div class="price-card">
        <div class="price-type">Абонемент · Дети</div>
        <div class="price-name">4 занятия в месяц</div>
        <div class="price-amount">5000–7000</div>
        <div class="price-unit">RSD / месяц</div>
        <div class="price-note">Для детей 5–14 лет. Специальные программы.</div>
      </div>

      <div class="price-card">
        <div class="price-type">Боевые искусства</div>
        <div class="price-name">Айкидо · Катори</div>
        <div class="price-amount">3000–5000</div>
        <div class="price-unit">RSD / месяц</div>
        <div class="price-note">Клубная членarina. Семейные скидки.</div>
      </div>

    </div>
    <p style="margin-top:2rem; font-size:0.85rem; color:var(--text2); font-style:italic;">Первое пробное занятие — бесплатно для новых учеников.</p>
  </div>
</div>

<!-- SIGNUP / CONTACT -->
<div class="contact-section" id="signup">
  <div class="section-label">Запись</div>
  <h2>Начни сейчас.<br><em>Первый шаг</em> — здесь.</h2>
  <div class="contact-inner reveal">
    <div class="contact-text">
      <p>Напиши нам — и мы подберём удобное время для пробного занятия. Никаких обязательств, никакого опыта не нужно.</p>
      <div class="contact-items">
        <div class="contact-item">
          <div class="contact-dot"></div>
          <div>
            <div class="contact-item-label">Локация 1</div>
            <div class="contact-item-val">Палмотичева 25 (отель «Кооператор»)</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-dot"></div>
          <div>
            <div class="contact-item-label">Локация 2</div>
            <div class="contact-item-val">Драже Павловича 21 (Хоббит Хаус)</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-dot"></div>
          <div>
            <div class="contact-item-label">Instagram</div>
            <div class="contact-item-val">@hobbits.art.nest</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-dot"></div>
          <div>
            <div class="contact-item-label">Языки</div>
            <div class="contact-item-val">Русский · Сербский · English</div>
          </div>
        </div>
      </div>
    </div>

    <form class="signup-form" onsubmit="handleSubmit(event)">
      <div class="form-group">
        <label class="form-label">Ваше имя</label>
        <input type="text" class="form-input" placeholder="Как вас зовут?">
      </div>
      <div class="form-group">
        <label class="form-label">Телефон / Email</label>
        <input type="text" class="form-input" placeholder="+381 или email">
      </div>
      <div class="form-group">
        <label class="form-label">Направление</label>
        <select class="form-select">
          <option value="">Выберите направление</option>
          <option>Студия лепки</option>
          <option>Рисование тушью и пером</option>
          <option>Леттеринг · Свой шрифт</option>
          <option>Граффити</option>
          <option>Пленэр · Живопись маслом</option>
          <option>Айкидо</option>
          <option>Катори с мечом</option>
        </select>
      </div>
      <div class="form-group">
        <label class="form-label">Для кого (вы / ребёнок / оба)</label>
        <select class="form-select">
          <option value="">Выберите...</option>
          <option>Для себя (взрослый)</option>
          <option>Для ребёнка</option>
          <option>Для подростка</option>
          <option>Для всей семьи</option>
        </select>
      </div>
      <div class="form-group">
        <label class="form-label">Комментарий (необязательно)</label>
        <textarea class="form-textarea" placeholder="Вопросы, пожелания, удобное время..."></textarea>
      </div>
      <button type="submit" class="form-submit">Отправить заявку →</button>
    </form>
  </div>
</div>

<!-- FOOTER -->
<div class="divider" style="max-width:1200px; margin:0 auto;"></div>
<footer>
  <div class="footer-logo">Hobbit's Art Nest</div>
  <div class="footer-copy">© 2024 Белград, Сербия · Все права защищены</div>
  <div class="footer-links">
    <a href="#about">О студии</a>
    <a href="#directions">Направления</a>
    <a href="https://instagram.com" target="_blank">Instagram</a>
    <a href="#signup">Контакты</a>
  </div>
</footer>

<script>
  // Tab switching
  function setTab(el) {
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    el.classList.add('active');
  }

  // Form submit
  function handleSubmit(e) {
    e.preventDefault();
    const btn = e.target.querySelector('.form-submit');
    btn.textContent = '✓ Заявка отправлена!';
    btn.style.background = 'var(--moss)';
    btn.style.color = 'var(--cream)';
    setTimeout(() => {
      btn.textContent = 'Отправить заявку →';
      btn.style.background = '';
      btn.style.color = '';
      e.target.reset();
    }, 3000);
  }

  // Scroll reveal
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

  // Staggered card animations
  document.querySelectorAll('.direction-card').forEach((card, i) => {
    card.style.animationDelay = `${i * 0.08}s`;
    card.style.opacity = '0';
    card.style.transform = 'translateY(15px)';
    card.style.transition = `opacity 0.5s ${i * 0.08}s ease, transform 0.5s ${i * 0.08}s ease, background 0.4s`;
  });

  const gridObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.querySelectorAll('.direction-card').forEach(card => {
          card.style.opacity = '1';
          card.style.transform = 'translateY(0)';
        });
      }
    });
  }, { threshold: 0.1 });

  const grid = document.querySelector('.directions-grid');
  if (grid) gridObserver.observe(grid);
</script>
</body>
</html>
