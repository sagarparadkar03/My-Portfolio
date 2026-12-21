<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Sagar Paradkar — Software Developer, Computer Science Engineering Student (RGPV / SIRTE), Java & DSA, Full-Stack & AI/ML Enthusiast." />
  <meta name="keywords" content="Sagar Paradkar, Software Developer, Computer Science, RGPV, SIRTE, React, Spring Boot, AI ML, Generative AI, Java, DSA" />
  <meta name="author" content="Sagar Paradkar" />
  <title>SAGAR — Sagar Paradkar | 3D Interactive Developer Portfolio</title>

  <!-- Google Fonts: Manrope, Space Grotesk, DM Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=DM+Mono:ital,wght@0,400;0,500;1,400&family=Manrope:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet" />

  <!-- React 18, ReactDOM, Babel Standalone, Three.js, GSAP + ScrollTrigger -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>

  <style>
    :root {
      --bg-primary: #080B09;
      --bg-secondary: #101510;
      --accent: #B7FF55;
      --accent-soft: rgba(183, 255, 85, 0.14);
      --accent-glow: rgba(183, 255, 85, 0.28);
      --text-primary: #FFFFFF;
      --text-secondary: #A0A99C;
      --border-subtle: rgba(183, 255, 85, 0.14);
      --border-hover: rgba(183, 255, 85, 0.45);
      --font-display: 'Space Grotesk', sans-serif;
      --font-sans: 'Manrope', sans-serif;
      --font-mono: 'DM Mono', monospace;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      background-color: var(--bg-primary);
      color: var(--text-primary);
      font-family: var(--font-sans);
    }

    body {
      background-color: var(--bg-primary);
      color: var(--text-primary);
      font-family: var(--font-sans);
      overflow-x: hidden;
      line-height: 1.6;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: var(--bg-primary);
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(183, 255, 85, 0.25);
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: var(--accent);
    }

    /* Reduced Motion Support */
    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      .spin-slow, .spin-reverse, .pulse-dot, .float-badge {
        animation: none !important;
      }
    }

    /* 3D Background Canvas */
    #three-bg-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }

    .app-content {
      position: relative;
      z-index: 1;
    }

    .container {
      width: 100%;
      max-width: 1240px;
      margin: 0 auto;
      padding: 0 1.5rem;
    }

    section {
      padding: 5.5rem 0;
      position: relative;
    }

    .section-tag {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      font-family: var(--font-mono);
      font-size: 0.78rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 0.75rem;
    }

    .section-heading {
      font-family: var(--font-display);
      font-size: clamp(1.9rem, 4vw, 3.1rem);
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1.12;
      color: var(--text-primary);
      margin-bottom: 2.75rem;
    }

    .glass-panel {
      background: rgba(16, 21, 16, 0.72);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid var(--border-subtle);
      border-radius: 20px;
      transition: border-color 0.3s ease, transform 0.3s ease, box-shadow 0.3s ease;
    }

    .glass-panel:hover {
      border-color: var(--border-hover);
      box-shadow: 0 16px 40px rgba(0, 0, 0, 0.45), 0 0 24px rgba(183, 255, 85, 0.08);
    }

    /* Navbar */
    .navbar {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      z-index: 100;
      padding: 1rem 0;
      transition: background 0.3s ease, border-color 0.3s ease, backdrop-filter 0.3s ease;
      border-bottom: 1px solid transparent;
    }

    .navbar.scrolled {
      background: rgba(8, 11, 9, 0.85);
      backdrop-filter: blur(14px);
      border-bottom-color: var(--border-subtle);
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .brand-logo {
      font-family: var(--font-display);
      font-size: 1.55rem;
      font-weight: 700;
      letter-spacing: -0.03em;
      color: var(--text-primary);
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      transition: transform 0.25s ease;
    }

    .brand-logo:hover {
      transform: translateY(-1px);
    }

    .brand-logo span {
      color: var(--accent);
      margin-left: 1px;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 1.75rem;
    }

    .nav-links a {
      color: var(--text-secondary);
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 500;
      position: relative;
      transition: color 0.25s ease;
    }

    .nav-links a::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -4px;
      width: 0;
      height: 2px;
      background: var(--accent);
      transition: width 0.25s ease;
    }

    .nav-links a:hover {
      color: var(--text-primary);
    }

    .nav-links a:hover::after {
      width: 100%;
    }

    .btn-primary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.8rem 1.5rem;
      border-radius: 999px;
      background: var(--accent);
      color: #080B09;
      font-family: var(--font-sans);
      font-weight: 700;
      font-size: 0.88rem;
      text-decoration: none;
      border: none;
      cursor: pointer;
      box-shadow: 0 0 22px var(--accent-glow);
      transition: transform 0.25s ease, background 0.25s ease, box-shadow 0.25s ease;
    }

    .btn-primary:hover {
      background: #c8ff78;
      transform: translateY(-2px);
      box-shadow: 0 0 30px rgba(183, 255, 85, 0.42);
    }

    .btn-secondary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.8rem 1.5rem;
      border-radius: 999px;
      background: rgba(16, 21, 16, 0.8);
      color: var(--text-primary);
      font-family: var(--font-sans);
      font-weight: 600;
      font-size: 0.88rem;
      text-decoration: none;
      border: 1px solid var(--border-hover);
      cursor: pointer;
      transition: transform 0.25s ease, background 0.25s ease, border-color 0.25s ease;
    }

    .btn-secondary:hover {
      background: var(--accent-soft);
      border-color: var(--accent);
      transform: translateY(-2px);
    }

    .hamburger-btn {
      display: none;
      background: var(--bg-secondary);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      width: 42px;
      height: 42px;
      border-radius: 10px;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }

    .mobile-drawer {
      display: none;
      flex-direction: column;
      gap: 1rem;
      background: rgba(8, 11, 9, 0.96);
      backdrop-filter: blur(18px);
      border-bottom: 1px solid var(--border-subtle);
      padding: 1.5rem;
    }

    .mobile-drawer.open {
      display: flex;
    }

    .mobile-drawer a {
      color: var(--text-secondary);
      text-decoration: none;
      font-size: 1.05rem;
      font-weight: 500;
      padding: 0.4rem 0;
    }

    .mobile-drawer a:hover {
      color: var(--accent);
    }

    /* Hero Section */
    .hero-section {
      min-height: 100vh;
      display: flex;
      align-items: center;
      padding-top: 6.5rem;
      padding-bottom: 3.5rem;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 3rem;
      align-items: center;
    }

    .intro-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.35rem 0.9rem;
      border-radius: 999px;
      background: var(--bg-secondary);
      border: 1px solid var(--border-subtle);
      font-family: var(--font-mono);
      font-size: 0.78rem;
      letter-spacing: 0.16em;
      color: var(--accent);
      margin-bottom: 1.25rem;
    }

    .pulse-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 10px var(--accent);
      animation: pulseGlow 2s infinite ease-in-out;
    }

    @keyframes pulseGlow {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.35); opacity: 0.65; }
    }

    .hero-title {
      font-family: var(--font-display);
      font-size: clamp(2.8rem, 6vw, 4.9rem);
      font-weight: 700;
      line-height: 1.04;
      letter-spacing: -0.03em;
      margin-bottom: 1rem;
    }

    .hero-title .accent-word {
      color: var(--accent);
    }

    .hero-role {
      font-family: var(--font-mono);
      font-size: clamp(0.85rem, 1.5vw, 1rem);
      color: var(--accent);
      margin-bottom: 1.25rem;
    }

    .hero-bio {
      color: var(--text-secondary);
      font-size: 1.05rem;
      max-width: 580px;
      margin-bottom: 2rem;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      margin-bottom: 2rem;
    }

    .social-row {
      display: flex;
      align-items: center;
      gap: 0.85rem;
    }

    .social-icon-btn {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: var(--bg-secondary);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      transition: all 0.25s ease;
    }

    .social-icon-btn:hover {
      color: var(--accent);
      border-color: var(--accent);
      transform: translateY(-3px);
      box-shadow: 0 8px 20px rgba(183, 255, 85, 0.14);
    }

    /* Profile Frame & 3D Rings */
    .profile-stage {
      display: flex;
      justify-content: center;
      align-items: center;
      position: relative;
      min-height: 390px;
    }

    .profile-tilt-box {
      position: relative;
      width: 320px;
      height: 320px;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.2s ease-out;
      transform-style: preserve-3d;
    }

    .ring-outer {
      position: absolute;
      inset: -16px;
      border-radius: 50%;
      border: 1.5px dashed rgba(183, 255, 85, 0.45);
      animation: spinSlow 26s linear infinite;
      pointer-events: none;
    }

    .ring-inner {
      position: absolute;
      inset: -6px;
      border-radius: 50%;
      border: 2px solid transparent;
      border-top-color: var(--accent);
      border-right-color: rgba(183, 255, 85, 0.35);
      animation: spinReverse 14s linear infinite;
      box-shadow: 0 0 24px rgba(183, 255, 85, 0.15);
      pointer-events: none;
    }

    .profile-glow-halo {
      position: absolute;
      inset: 8px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(183, 255, 85, 0.22) 0%, rgba(183, 255, 85, 0) 70%);
      filter: blur(14px);
      pointer-events: none;
    }

    .profile-photo-frame {
      position: relative;
      width: 288px;
      height: 288px;
      border-radius: 50%;
      overflow: hidden;
      border: 3px solid var(--accent);
      background: var(--bg-secondary);
      box-shadow: 0 0 36px rgba(183, 255, 85, 0.22);
    }

    .profile-photo-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center top;
      display: block;
    }

    .floating-chip {
      position: absolute;
      padding: 0.4rem 0.85rem;
      border-radius: 999px;
      background: rgba(16, 21, 16, 0.92);
      border: 1px solid var(--border-hover);
      font-family: var(--font-mono);
      font-size: 0.72rem;
      color: var(--accent);
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.45);
      animation: floatChip 4s ease-in-out infinite;
      pointer-events: none;
    }

    .chip-top { top: 8px; right: -10px; }
    .chip-bottom { bottom: 10px; left: -12px; animation-delay: 1.5s; }

    @keyframes spinSlow {
      to { transform: rotate(360deg); }
    }
    @keyframes spinReverse {
      to { transform: rotate(-360deg); }
    }
    @keyframes floatChip {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-7px); }
    }

    /* Infinite Video Section */
    .video-box {
      position: relative;
      border-radius: 24px;
      overflow: hidden;
      border: 1.5px solid rgba(183, 255, 85, 0.35);
      box-shadow: 0 0 40px rgba(183, 255, 85, 0.1);
      background: var(--bg-secondary);
      aspect-ratio: 21 / 9;
      min-height: 280px;
    }

    .video-box video {
      width: 100%;
      height: 100%;
      object-fit: cover;
      opacity: 0.58;
      display: block;
    }

    .video-overlay {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at center, rgba(8, 11, 9, 0.35) 0%, rgba(8, 11, 9, 0.82) 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 1.5rem;
    }

    .video-heading {
      font-family: var(--font-display);
      font-size: clamp(1.8rem, 4.5vw, 3.6rem);
      font-weight: 700;
      letter-spacing: 0.04em;
      color: var(--text-primary);
    }

    /* About Section */
    .about-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 2.5rem;
      align-items: start;
    }

    .about-list {
      list-style: none;
      display: grid;
      gap: 0.75rem;
    }

    .about-list li {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      padding: 0.8rem 1rem;
      border-radius: 12px;
      background: var(--bg-primary);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      font-size: 0.95rem;
    }

    .about-list li span.bullet {
      color: var(--accent);
      font-family: var(--font-mono);
      font-weight: 600;
    }

    /* Education Timeline */
    .edu-timeline {
      position: relative;
      padding-left: 2rem;
      border-left: 2px solid rgba(183, 255, 85, 0.3);
    }

    .edu-node {
      position: relative;
      padding: 2rem;
    }

    .edu-node::before {
      content: '';
      position: absolute;
      left: -2.55rem;
      top: 2.35rem;
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 16px var(--accent);
    }

    .edu-meta-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 1.25rem;
      margin: 1.5rem 0;
    }

    .edu-link {
      color: var(--text-primary);
      text-decoration: none;
      font-weight: 600;
      border-bottom: 1px dashed rgba(183, 255, 85, 0.5);
      padding-bottom: 2px;
      transition: color 0.2s ease, border-color 0.2s ease;
    }

    .edu-link:hover {
      color: var(--accent);
      border-color: var(--accent);
    }

    /* Skills Grid */
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 1.5rem;
    }

    .skill-card {
      padding: 1.5rem;
    }

    .skill-card h3 {
      font-family: var(--font-display);
      font-size: 1.15rem;
      margin-bottom: 1rem;
      padding-bottom: 0.7rem;
      border-bottom: 1px solid var(--border-subtle);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .skill-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .skill-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      padding: 0.42rem 0.75rem;
      border-radius: 999px;
      font-size: 0.82rem;
      background: var(--bg-primary);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
    }

    .skill-badge.learning {
      border-style: dashed;
      border-color: rgba(183, 255, 85, 0.35);
      color: var(--text-secondary);
    }

    .badge-status {
      font-family: var(--font-mono);
      font-size: 0.68rem;
      padding: 0.1rem 0.45rem;
      border-radius: 999px;
      background: rgba(183, 255, 85, 0.14);
      color: var(--accent);
    }

    .skill-badge.learning .badge-status {
      background: rgba(255, 210, 77, 0.14);
      color: #ffd24d;
    }

    /* Experience Timeline */
    .exp-timeline {
      position: relative;
      display: grid;
      gap: 1.25rem;
      padding-left: 1.75rem;
      border-left: 2px solid rgba(183, 255, 85, 0.25);
    }

    .exp-card {
      position: relative;
      padding: 1.5rem 1.75rem;
    }

    .exp-card::before {
      content: '';
      position: absolute;
      left: -2.22rem;
      top: 1.85rem;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: var(--bg-primary);
      border: 2px solid var(--accent);
    }

    /* Projects Grid */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 1.75rem;
    }

    .project-card-wrap {
      perspective: 1000px;
    }

    .project-card {
      overflow: hidden;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transform-style: preserve-3d;
      transition: transform 0.2s ease-out, border-color 0.3s ease, box-shadow 0.3s ease;
    }

    .project-preview {
      height: 195px;
      background: linear-gradient(135deg, #121a12 0%, #0a0e0a 100%);
      border-bottom: 1px solid var(--border-subtle);
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .project-preview img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .project-fallback-art {
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 0.4rem;
      background:
        radial-gradient(circle at 20% 20%, rgba(183, 255, 85, 0.14), transparent 55%),
        linear-gradient(135deg, #111811 0%, #080b09 100%);
      font-family: var(--font-mono);
      color: var(--accent);
      font-size: 0.85rem;
    }

    .project-body {
      padding: 1.5rem;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 1.25rem;
    }

    .tech-pill-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      margin-top: 0.75rem;
    }

    .tech-pill {
      font-family: var(--font-mono);
      font-size: 0.75rem;
      padding: 0.25rem 0.65rem;
      border-radius: 6px;
      background: rgba(183, 255, 85, 0.08);
      border: 1px solid rgba(183, 255, 85, 0.22);
      color: var(--accent);
    }

    .project-btns {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    /* Contact Section */
    .contact-grid {
      display: grid;
      grid-template-columns: 0.95fr 1.05fr;
      gap: 2rem;
    }

    .form-group {
      margin-bottom: 1.1rem;
    }

    .form-group label {
      display: block;
      font-family: var(--font-mono);
      font-size: 0.78rem;
      color: var(--text-secondary);
      margin-bottom: 0.4rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
    }

    .form-control {
      width: 100%;
      padding: 0.8rem 1rem;
      border-radius: 12px;
      background: var(--bg-primary);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      font-family: var(--font-sans);
      font-size: 0.95rem;
      outline: none;
      transition: border-color 0.25s ease;
    }

    .form-control:focus {
      border-color: var(--accent);
    }

    textarea.form-control {
      min-height: 120px;
      resize: vertical;
    }

    /* Certifications Grid: 3 cards first row, 2 cards second row on desktop */
    .certs-grid {
      display: grid;
      grid-template-columns: repeat(6, minmax(0, 1fr));
      gap: 1.5rem;
    }

    .cert-card {
      grid-column: span 2;
      padding: 1.35rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 1rem;
    }

    /* Center the 2 cards on the second row (columns 2-3 and 4-5) */
    .cert-card:nth-child(4) {
      grid-column: 2 / span 2;
    }

    .cert-card:nth-child(5) {
      grid-column: 4 / span 2;
    }

    .cert-thumb {
      height: 150px;
      border-radius: 12px;
      border: 1px dashed rgba(183, 255, 85, 0.3);
      background: rgba(8, 11, 9, 0.85);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: var(--text-secondary);
      font-family: var(--font-mono);
      font-size: 0.78rem;
      overflow: hidden;
    }

    .cert-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    /* Footer */
    .footer {
      border-top: 1px solid var(--border-subtle);
      background: var(--bg-secondary);
      padding: 3rem 0 2rem;
      margin-top: 2rem;
    }

    .footer-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1.5rem;
      padding-bottom: 2rem;
      border-bottom: 1px solid rgba(183, 255, 85, 0.08);
    }

    .footer-bottom {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      padding-top: 1.5rem;
      color: var(--text-secondary);
      font-size: 0.88rem;
    }

    /* Responsive Breakpoints */
    @media (max-width: 992px) {
      .hero-grid,
      .about-grid,
      .contact-grid,
      .projects-grid {
        grid-template-columns: 1fr;
      }

      .skills-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }

      .certs-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }

      .cert-card,
      .cert-card:nth-child(4),
      .cert-card:nth-child(5) {
        grid-column: span 1;
      }

      .hero-section {
        text-align: left;
      }
    }

    @media (max-width: 768px) {
      .nav-links {
        display: none;
      }
      .hamburger-btn {
        display: inline-flex;
      }
      .skills-grid,
      .certs-grid,
      .edu-meta-grid {
        grid-template-columns: 1fr;
      }
      .profile-tilt-box {
        width: 270px;
        height: 270px;
      }
      .profile-photo-frame {
        width: 240px;
        height: 240px;
      }
    }
  </style>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useRef } = React;

    // =========================================================================
    // EDITABLE MEDIA & CONFIGURATION PATHS (Easy to replace in one place)
    // =========================================================================
    const PORTFOLIO_CONFIG = {
      profilePhoto: "./assets/profile.jpg",
      fallbackPhoto: "./image.png",
      loopVideoSrc: "./assets/cinematic-loop.mp4",
      fallbackVideoSrc: "https://assets.mixkit.co/videos/preview/mixkit-digital-animation-of-futuristic-lines-42873-large.mp4",
      resumeUrl: "./assets/Sagar_Paradkar_Resume.pdf",
      email: "sagarparadkar03@gmail.com",
      linkedin: "https://www.linkedin.com/in/sagarparadkar03/",
      leetcode: "https://leetcode.com/u/SagarParadkar01/",
      github: "https://github.com/"
    };

    // =========================================================================
    // SVG ICONS
    // =========================================================================
    const Icons = {
      LinkedIn: () => (
        <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
          <path d="M19 3A2 2 0 0 1 21 5V19A2 2 0 0 1 19 21H5A2 2 0 0 1 3 19V5A2 2 0 0 1 5 3H19M18.5 18.5V13.2A3.26 3.26 0 0 0 15.24 9.94C14.39 9.94 13.4 10.46 12.92 11.24V10.13H10.13V18.5H12.92V13.57C12.92 12.8 13.54 12.17 14.31 12.17A1.4 1.4 0 0 1 15.71 13.57V18.5H18.5M6.88 8.56A1.68 1.68 0 0 0 8.56 6.88C8.56 5.95 7.81 5.19 6.88 5.19A1.69 1.69 0 0 0 5.19 6.88C5.19 7.81 5.95 8.56 6.88 8.56M8.27 18.5V10.13H5.5V18.5H8.27Z" />
        </svg>
      ),
      GitHub: () => (
        <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
          <path d="M12 2A10 10 0 0 0 2 12C2 16.42 4.87 20.17 8.84 21.5C9.34 21.58 9.52 21.27 9.52 21C9.52 20.77 9.51 19.98 9.51 19.15C6.73 19.65 6.14 18.21 6.14 18.21C5.68 17.05 5.03 16.74 5.03 16.74C4.12 16.12 5.1 16.13 5.1 16.13C6.1 16.2 6.63 17.16 6.63 17.16C7.52 18.68 8.97 18.24 9.54 17.99C9.63 17.34 9.89 16.9 10.17 16.65C7.95 16.4 5.62 15.54 5.62 11.71C5.62 10.62 6.01 9.73 6.65 9.03C6.55 8.78 6.2 7.75 6.75 6.37C6.75 6.37 7.59 6.1 9.5 7.4C10.3 7.18 11.15 7.07 12 7.07C12.85 7.07 13.7 7.18 14.5 7.4C16.41 6.1 17.25 6.37 17.25 6.37C17.8 7.75 17.45 8.78 17.35 9.03C17.99 9.73 18.38 10.62 18.38 11.71C18.38 15.55 16.04 16.39 13.81 16.64C14.17 16.95 14.5 17.57 14.5 18.51C14.5 19.86 14.49 20.94 14.49 21.27C14.49 21.54 14.67 21.85 15.18 21.75C19.14 20.42 22 16.67 22 12A10 10 0 0 0 12 2Z" />
        </svg>
      ),
      LeetCode: () => (
        <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
          <path d="M13.483 0a1.374 1.374 0 0 0-.961.438L7.116 6.226l-3.854 4.126a5.266 5.266 0 0 0-1.209 2.104 5.35 5.35 0 0 0-.125.513 5.527 5.527 0 0 0 .062 2.362 5.83 5.83 0 0 0 .349 1.017 5.938 5.938 0 0 0 1.271 1.818l4.277 4.193.039.038c2.248 2.165 5.852 2.133 8.063-.074l2.396-2.392c.54-.54.54-1.414.003-1.955a1.378 1.378 0 0 0-1.951-.003l-2.396 2.392a3.021 3.021 0 0 1-4.205.038l-.02-.019-4.276-4.193c-.652-.64-.972-1.469-.948-2.263a2.68 2.68 0 0 1 .066-.523 2.545 2.545 0 0 1 .619-1.164L9.13 8.114c1.058-1.134 3.204-1.27 4.43-.278l3.501 2.831c.593.48 1.461.387 1.94-.207a1.384 1.384 0 0 0-.207-1.943l-3.5-2.831c-.8-.647-1.766-1.045-2.774-1.202l2.015-2.158A1.384 1.384 0 0 0 13.483 0zm-2.866 12.815a1.38 1.38 0 0 0-1.38 1.382 1.38 1.38 0 0 0 1.38 1.382H20.79a1.38 1.38 0 0 0 1.38-1.382 1.38 1.38 0 0 0-1.38-1.382z" />
        </svg>
      ),
      Mail: () => (
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
          <rect width="20" height="16" x="2" y="4" rx="2" /><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7" />
        </svg>
      ),
      Download: () => (
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
          <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" /><polyline points="7 10 12 15 17 10" /><line x1="12" x2="12" y1="15" y2="3" />
        </svg>
      ),
      ArrowUp: () => (
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
          <path d="m18 15-6-6-6 6" />
        </svg>
      ),
      External: () => (
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
          <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6" /><polyline points="15 3 21 3 21 9" /><line x1="10" x2="21" y1="14" y2="3" />
        </svg>
      )
    };

    // =========================================================================
    // 12. THREE.JS BACKGROUND SCENE (With WebGL Fallback & Mouse Parallax)
    // =========================================================================
    function Scene3D() {
      const mountRef = useRef(null);
      const [webglAvailable, setWebglAvailable] = useState(true);

      useEffect(() => {
        const container = mountRef.current;
        if (!container || !window.THREE) {
          setWebglAvailable(false);
          return;
        }

        const prefersReduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
        let renderer;
        try {
          renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true, powerPreference: "high-performance" });
        } catch (err) {
          setWebglAvailable(false);
          return;
        }

        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 100);
        camera.position.z = 5;

        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
        container.innerHTML = "";
        container.appendChild(renderer.domElement);

        // Wireframe Torus
        const torusGeo = new THREE.TorusGeometry(1.45, 0.32, 16, 64);
        const torusMat = new THREE.MeshBasicMaterial({
          color: 0xB7FF55,
          wireframe: true,
          transparent: true,
          opacity: 0.12
        });
        const torus = new THREE.Mesh(torusGeo, torusMat);
        torus.position.set(2.3, 0.4, -1.5);
        scene.add(torus);

        // Wireframe Icosahedron
        const icoGeo = new THREE.IcosahedronGeometry(0.95, 1);
        const icoMat = new THREE.MeshBasicMaterial({
          color: 0xB7FF55,
          wireframe: true,
          transparent: true,
          opacity: 0.1
        });
        const ico = new THREE.Mesh(icoGeo, icoMat);
        ico.position.set(-2.6, -1.1, -1.8);
        scene.add(ico);

        // Floating Depth Particles
        const particleCount = window.innerWidth < 768 ? 450 : 1100;
        const positions = new Float32Array(particleCount * 3);
        for (let i = 0; i < particleCount * 3; i += 3) {
          positions[i] = (Math.random() - 0.5) * 14;
          positions[i + 1] = (Math.random() - 0.5) * 10;
          positions[i + 2] = (Math.random() - 0.5) * 8;
        }
        const particleGeo = new THREE.BufferGeometry();
        particleGeo.setAttribute("position", new THREE.BufferAttribute(positions, 3));
        const particleMat = new THREE.PointsMaterial({
          color: 0xB7FF55,
          size: 0.032,
          transparent: true,
          opacity: 0.55
        });
        const particles = new THREE.Points(particleGeo, particleMat);
        scene.add(particles);

        let mouseX = 0;
        let mouseY = 0;
        const onMouseMove = (e) => {
          mouseX = (e.clientX / window.innerWidth - 0.5) * 2;
          mouseY = (e.clientY / window.innerHeight - 0.5) * 2;
        };
        window.addEventListener("mousemove", onMouseMove, { passive: true });

        const onResize = () => {
          camera.aspect = window.innerWidth / window.innerHeight;
          camera.updateProjectionMatrix();
          renderer.setSize(window.innerWidth, window.innerHeight);
        };
        window.addEventListener("resize", onResize);

        let frameId;
        const animate = () => {
          frameId = requestAnimationFrame(animate);
          if (!prefersReduced) {
            torus.rotation.x += 0.003;
            torus.rotation.y += 0.004;
            ico.rotation.x -= 0.004;
            ico.rotation.y += 0.003;
            particles.rotation.y += 0.0007;
          }
          const scrollFactor = window.scrollY * 0.0012;
          camera.position.x += (mouseX * 0.45 - camera.position.x) * 0.04;
          camera.position.y += (-mouseY * 0.35 - scrollFactor - camera.position.y) * 0.04;
          camera.lookAt(scene.position);
          renderer.render(scene, camera);
        };
        animate();

        return () => {
          cancelAnimationFrame(frameId);
          window.removeEventListener("mousemove", onMouseMove);
          window.removeEventListener("resize", onResize);
          torusGeo.dispose();
          torusMat.dispose();
          icoGeo.dispose();
          icoMat.dispose();
          particleGeo.dispose();
          particleMat.dispose();
          renderer.dispose();
        };
      }, []);

      if (!webglAvailable) {
        return (
          <div
            id="three-bg-canvas"
            style={{
              background: "radial-gradient(circle at 75% 25%, rgba(183, 255, 85, 0.08), transparent 45%)"
            }}
          />
        );
      }

      return <div id="three-bg-canvas" ref={mountRef} aria-hidden="true" />;
    }

    // =========================================================================
    // 2. HEADER / NAVIGATION
    // =========================================================================
    function Navbar() {
      const [scrolled, setScrolled] = useState(false);
      const [menuOpen, setMenuOpen] = useState(false);

      useEffect(() => {
        const onScroll = () => setScrolled(window.scrollY > 30);
        window.addEventListener("scroll", onScroll, { passive: true });
        return () => window.removeEventListener("scroll", onScroll);
      }, []);

      const links = [
        { label: "About", href: "#about" },
        { label: "Education", href: "#education" },
        { label: "Skills", href: "#skills" },
        { label: "Experience", href: "#experience" },
        { label: "Projects", href: "#projects" },
        { label: "Contact", href: "#contact" }
      ];

      return (
        <header className={`navbar ${scrolled ? "scrolled" : ""}`}>
          <div className="container nav-inner">
            <a href="#hero" className="brand-logo">SAGAR<span>.</span></a>

            <nav className="nav-links" aria-label="Primary Navigation">
              {links.map((item) => (
                <a key={item.label} href={item.href}>{item.label}</a>
              ))}
              <a href="#contact" className="btn-primary" style={{ padding: "0.58rem 1.15rem", fontSize: "0.8rem" }}>
                LET'S TALK
              </a>
            </nav>

            <button
              type="button"
              className="hamburger-btn"
              aria-label="Toggle Menu"
              aria-expanded={menuOpen}
              onClick={() => setMenuOpen((prev) => !prev)}
            >
              {menuOpen ? "✕" : "☰"}
            </button>
          </div>

          <div className={`mobile-drawer ${menuOpen ? "open" : ""}`}>
            {links.map((item) => (
              <a key={item.label} href={item.href} onClick={() => setMenuOpen(false)}>
                {item.label}
              </a>
            ))}
            <a
              href="#contact"
              className="btn-primary"
              onClick={() => setMenuOpen(false)}
              style={{ marginTop: "0.4rem" }}
            >
              LET'S TALK
            </a>
          </div>
        </header>
      );
    }

    // =========================================================================
    // 3. HERO SECTION (Split Screen + Profile Photo + 3D Ring)
    // =========================================================================
    function Hero() {
      const [tilt, setTilt] = useState({ x: 0, y: 0 });

      const handleMouseMove = (e) => {
        const rect = e.currentTarget.getBoundingClientRect();
        const x = ((e.clientX - rect.left) / rect.width - 0.5) * 16;
        const y = ((e.clientY - rect.top) / rect.height - 0.5) * -16;
        setTilt({ x, y });
      };

      const handleMouseLeave = () => setTilt({ x: 0, y: 0 });

      return (
        <section id="hero" className="hero-section">
          <div className="container hero-grid">
            <div className="hero-stagger">
              <div className="intro-pill">
                <span className="pulse-dot" />
                HELLO, I'M
              </div>

              <h1 className="hero-title">
                SAGAR <span className="accent-word">PARADKAR</span>
              </h1>

              <p className="hero-role">
                Software Developer | Computer Science Student | AI/ML Enthusiast
              </p>

              <p className="hero-bio">
                I am a Computer Science Engineering student passionate about software development, problem-solving, artificial intelligence and building meaningful digital experiences.
              </p>

              <div className="hero-actions">
                <a href="#projects" className="btn-primary">
                  Explore My Work
                </a>
                <a href={PORTFOLIO_CONFIG.resumeUrl} download className="btn-secondary">
                  <Icons.Download />
                  Download Resume
                </a>
              </div>

              <div className="social-row" aria-label="Social Links">
                <a
                  href={PORTFOLIO_CONFIG.linkedin}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="social-icon-btn"
                  aria-label="LinkedIn"
                  title="LinkedIn"
                >
                  <Icons.LinkedIn />
                </a>
                <a
                  href={PORTFOLIO_CONFIG.github}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="social-icon-btn"
                  aria-label="GitHub"
                  title="GitHub"
                >
                  <Icons.GitHub />
                </a>
                <a
                  href={PORTFOLIO_CONFIG.leetcode}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="social-icon-btn"
                  aria-label="LeetCode"
                  title="LeetCode"
                >
                  <Icons.LeetCode />
                </a>
              </div>
            </div>

            <div className="profile-stage hero-stagger">
              <div
                className="profile-tilt-box"
                onMouseMove={handleMouseMove}
                onMouseLeave={handleMouseLeave}
                style={{
                  transform: `perspective(900px) rotateX(${tilt.y}deg) rotateY(${tilt.x}deg)`
                }}
              >
                <div className="ring-outer" />
                <div className="ring-inner" />
                <div className="profile-glow-halo" />

                <div className="profile-photo-frame">
                  <img
                    src={PORTFOLIO_CONFIG.profilePhoto}
                    alt="Sagar Paradkar"
                    onError={(e) => {
                      if (e.currentTarget.src !== PORTFOLIO_CONFIG.fallbackPhoto) {
                        e.currentTarget.src = PORTFOLIO_CONFIG.fallbackPhoto;
                      }
                    }}
                  />
                </div>

                <div className="floating-chip chip-top">JAVA • DSA • FULL-STACK</div>
                <div className="floating-chip chip-bottom">AI / ML • GEN-AI</div>
              </div>
            </div>
          </div>
        </section>
      );
    }

    // =========================================================================
    // 4. INFINITE VIDEO ANIMATION SECTION
    // =========================================================================
    function VideoSection() {
      const videoRef = useRef(null);

      useEffect(() => {
        if (videoRef.current) {
          videoRef.current.play().catch(() => {});
        }
      }, []);

      return (
        <section id="showreel" className="reveal-section">
          <div className="container">
            <div className="video-box">
              <video
                ref={videoRef}
                autoPlay
                muted
                loop
                playsInline
                preload="auto"
                onError={(e) => {
                  if (e.currentTarget.src !== PORTFOLIO_CONFIG.fallbackVideoSrc) {
                    e.currentTarget.src = PORTFOLIO_CONFIG.fallbackVideoSrc;
                    e.currentTarget.load();
                  }
                }}
              >
                <source src={PORTFOLIO_CONFIG.loopVideoSrc} type="video/mp4" />
              </video>

              <div className="video-overlay">
                <span className="section-tag" style={{ marginBottom: "0.4rem" }}>
                  INFINITE CREATIVE LOOP
                </span>
                <h2 className="video-heading">BUILD. CREATE. INNOVATE.</h2>
              </div>
            </div>
          </div>
        </section>
      );
    }

    // =========================================================================
    // 5. ABOUT ME SECTION
    // =========================================================================
    function About() {
      const points = [
        "Name: Sagar Paradkar",
        "B.Tech Computer Science Engineering student",
        "Passionate about Software Development",
        "Interest in Artificial Intelligence and Machine Learning",
        "Interest in Generative AI",
        "Java and Data Structures & Algorithms",
        "Frontend and Backend Development",
        "Problem Solving and continuous learning"
      ];

      return (
        <section id="about" className="reveal-section">
          <div className="container">
            <span className="section-tag">// PROFILE</span>
            <h2 className="section-heading">A LITTLE ABOUT ME</h2>

            <div className="about-grid">
              <div className="glass-panel" style={{ padding: "2rem" }}>
                <h3 style={{ fontFamily: "var(--font-display)", fontSize: "1.5rem", marginBottom: "1rem" }}>
                  Engineering Scalable Code & Intelligent Systems
                </h3>
                <p style={{ color: "var(--text-secondary)", marginBottom: "1rem" }}>
                  I am <strong>Sagar Paradkar</strong>, a dedicated Computer Science Engineering student focused on writing clean, reliable software and solving algorithmic challenges with Java and Data Structures & Algorithms.
                </p>
                <p style={{ color: "var(--text-secondary)" }}>
                  Alongside frontend and backend engineering, I actively explore Artificial Intelligence, Machine Learning, and Generative AI to build practical, modern applications with strong fundamentals and continuous learning.
                </p>
              </div>

              <div className="glass-panel" style={{ padding: "1.75rem" }}>
                <ul className="about-list">
                  {points.map((item, idx) => (
                    <li key={item}>
                      <span className="bullet">0{idx + 1}</span>
                      <span>{item}</span>
                    </li>
                  ))}
                </ul>
              </div>
            </div>
          </div>
        </section>
      );
    }

    // =========================================================================
    // 6. EDUCATION SECTION (RGPV & SIRTE — NO CGPA / SCORES)
    // =========================================================================
    function Education() {
      return (
        <section id="education" className="reveal-section">
          <div className="container">
            <span className="section-tag">// ACADEMICS</span>
            <h2 className="section-heading">EDUCATION & ACADEMIC JOURNEY</h2>

            <div className="edu-timeline">
              <article className="glass-panel edu-node">
                <div style={{ display: "flex", flexWrap: "wrap", justifyContent: "space-between", gap: "0.75rem", alignItems: "center" }}>
                  <div>
                    <span style={{ fontFamily: "var(--font-mono)", fontSize: "0.78rem", color: "var(--accent)" }}>
                      UNDERGRADUATE PROGRAM
                    </span>
                    <h3 style={{ fontFamily: "var(--font-display)", fontSize: "1.55rem", marginTop: "0.2rem" }}>
                      Bachelor of Technology (B.Tech)
                    </h3>
                  </div>
                  <span style={{
                    fontFamily: "var(--font-mono)",
                    fontSize: "0.85rem",
                    padding: "0.4rem 0.9rem",
                    borderRadius: "999px",
                    background: "var(--bg-primary)",
                    border: "1px solid var(--border-hover)",
                    color: "var(--accent)"
                  }}>
                    2024–2028
                  </span>
                </div>

                <div className="edu-meta-grid">
                  <div>
                    <div style={{ fontFamily: "var(--font-mono)", fontSize: "0.75rem", color: "var(--text-secondary)", marginBottom: "0.25rem" }}>
                      UNIVERSITY
                    </div>
                    <a
                      href="https://www.rgpv.ac.in/"
                      target="_blank"
                      rel="noopener noreferrer"
                      className="edu-link"
                    >
                      Rajiv Gandhi Proudyogiki Vishwavidyalaya (RGPV), Bhopal, Madhya Pradesh.
                    </a>
                  </div>

                  <div>
                    <div style={{ fontFamily: "var(--font-mono)", fontSize: "0.75rem", color: "var(--text-secondary)", marginBottom: "0.25rem" }}>
                      COLLEGE
                    </div>
                    <a
                      href="https://www.sirtebhopal.ac.in/"
                      target="_blank"
                      rel="noopener noreferrer"
                      className="edu-link"
                    >
                      Sagar Institute of Research and Technology – Excellence (SIRTE), Bhopal.
                    </a>
                  </div>

                  <div>
                    <div style={{ fontFamily: "var(--font-mono)", fontSize: "0.75rem", color: "var(--text-secondary)", marginBottom: "0.25rem" }}>
                      COURSE
                    </div>
                    <p style={{ fontWeight: 600 }}>Bachelor of Technology (B.Tech)</p>
                  </div>

                  <div>
                    <div style={{ fontFamily: "var(--font-mono)", fontSize: "0.75rem", color: "var(--text-secondary)", marginBottom: "0.25rem" }}>
                      BRANCH & ACADEMIC SESSION
                    </div>
                    <p style={{ fontWeight: 600 }}>Computer Science and Engineering (CSE) • 2024–2028</p>
                  </div>
                </div>
              </article>
            </div>
          </div>
        </section>
      );
    }

    // =========================================================================
    // 7. TECHNICAL SKILLS SECTION (Completed vs Currently Learning — No Fake %)
    // =========================================================================
    function Skills() {
      const categories = [
        {
          title: "Programming",
          items: [
            { name: "Java", status: "Completed" },
            { name: "Python", status: "Completed" },
            { name: "JavaScript", status: "Completed" }
          ]
        },
        {
          title: "Frontend Development",
          items: [
            { name: "HTML5", status: "Completed" },
            { name: "CSS3", status: "Completed" },
            { name: "JavaScript ES6+", status: "Completed" },
            { name: "React.js", status: "learning" },
            { name: "Responsive Web Design", status: "Completed" },
            { name: "Tailwind CSS", status: "Completed" }
          ]
        },
        {
          title: "Backend Development",
          items: [
            { name: "Java", status: "Completed" },
            { name: "Spring Boot", status: "Completed" },
            { name: "REST APIs", status: "Completed" },
            { name: "JDBC", status: "Completed" },
            { name: "Hibernate", status: "Learning" }
          ]
        },
        {
          title: "AI / Machine Learning",
          items: [
            { name: "Python", status: "Completed" },
            { name: "NumPy", status: "Completed" },
            { name: "Pandas", status: "Completed" },
            { name: "Matplotlib", status: "Completed" },
            { name: "Scikit-learn", status: "Completed" },
            { name: "Machine Learning", status: "Completed" },
            { name: "Deep Learning", status: "Learning" },
            { name: "Generative AI", status: "Learning" },
            { name: "Large Language Models", status: "Learning" }
          ]
        },
        {
          title: "Database",
          items: [
            { name: "SQL", status: "Completed" },
            { name: "PostgreSQL", status: "Completed" },
            { name: "MySQL", status: "Completed" },
            { name: "DBMS", status: "Completed" }
          ]
        },
        {
          title: "Tools",
          items: [
            { name: "Git", status: "Completed" },
            { name: "GitHub", status: "Completed" },
            { name: "VS Code", status: "Completed" },
            { name: "IntelliJ IDEA", status: "Completed" },
            { name: "Jupyter Notebook", status: "Completed" },
            { name: "Postman", status: "Completed" }
          ]
        }
      ];

      return (
        <section id="skills" className="reveal-section">
          <div className="container">
            <span className="section-tag">// CAPABILITIES</span>
            <h2 className="section-heading">TECH STACK & TECHNOLOGIES</h2>

            <div className="skills-grid">
              {categories.map((cat) => (
                <div key={cat.title} className="glass-panel skill-card">
                  <h3>
                    <span>{cat.title}</span>
                    <span style={{ color: "var(--accent)", fontFamily: "var(--font-mono)", fontSize: "0.75rem" }}>
                      {cat.items.length}
                    </span>
                  </h3>
                  <div className="skill-tags">
                    {cat.items.map((sk) => {
                      const isLearning = sk.status === "Learning";
                      return (
                        <span key={`${cat.title}-${sk.name}`} className={`skill-badge ${isLearning ? "learning" : ""}`}>
                          <span>{sk.name}</span>
                          <span className="badge-status">{isLearning ? "Learning" : "Completed"}</span>
                        </span>
                      );
                    })}
                  </div>
                </div>
              ))}
            </div>
          </div>
        </section>
      );
    }

    // =========================================================================
    // 8. EXPERIENCE SECTION (Editable Placeholders — No Invented History)
    // =========================================================================
    function Experience() {
      const tracks = [
        {
          category: "Internships",
          placeholderTitle: "Internship Details Placeholder",
          note: "Add company name, role, duration, and key responsibilities here when applicable."
        },
        {
          category: "Developer Experience",
          placeholderTitle: "Developer Experience Placeholder",
          note: "Add open-source contributions, team collaborations, or independent engineering milestones."
        },
        {
          category: "Technical Training",
          placeholderTitle: "Technical Training Placeholder",
          note: "Add structured workshops, bootcamps, or guided technical training programs."
        },
        {
          category: "Hackathons",
          placeholderTitle: "Hackathons Placeholder",
          note: "Add hackathon events, problem statements built, and team outcomes."
        },
        {
          category: "Academic Projects",
          placeholderTitle: "Academic Projects Placeholder",
          note: "Add coursework builds, lab implementations, and semester CSE engineering projects."
        }
      ];

      return (
        <section id="experience" className="reveal-section">
          <div className="container">
            <span className="section-tag">// TIMELINE</span>
            <h2 className="section-heading">EXPERIENCE & LEARNING JOURNEY</h2>

            <div className="exp-timeline">
              {tracks.map((track) => (
                <div key={track.category} className="glass-panel exp-card">
                  <div style={{ display: "flex", flexWrap: "wrap", justifyContent: "space-between", gap: "0.5rem", marginBottom: "0.45rem" }}>
                    <span style={{ fontFamily: "var(--font-mono)", fontSize: "0.78rem", color: "var(--accent)", textTransform: "uppercase" }}>
                      {track.category}
                    </span>
                    <span style={{ fontFamily: "var(--font-mono)", fontSize: "0.74rem", color: "var(--text-secondary)" }}>
                      Editable Placeholder
                    </span>
                  </div>
                  <h3 style={{ fontFamily: "var(--font-display)", fontSize: "1.2rem", marginBottom: "0.35rem" }}>
                    {track.placeholderTitle}
                  </h3>
                  <p style={{ color: "var(--text-secondary)", fontSize: "0.92rem" }}>
                    {track.note}
                  </p>
                </div>
              ))}
            </div>
          </div>
        </section>
      );
    }

    // =========================================================================
    // 9. PROJECTS SECTION (3D Tilt Cards + Editable Image/Link Paths)
    // =========================================================================
    function ProjectTiltCard({ project }) {
      const [tilt, setTilt] = useState({ x: 0, y: 0 });
      const [imgFailed, setImgFailed] = useState(false);

      const handleMove = (e) => {
        const rect = e.currentTarget.getBoundingClientRect();
        const x = ((e.clientX - rect.left) / rect.width - 0.5) * 10;
        const y = ((e.clientY - rect.top) / rect.height - 0.5) * -10;
        setTilt({ x, y });
      };

      const handleLeave = () => setTilt({ x: 0, y: 0 });

      return (
        <div
          className="project-card-wrap"
          onMouseMove={handleMove}
          onMouseLeave={handleLeave}
        >
          <article
            className="glass-panel project-card"
            style={{
              transform: `rotateX(${tilt.y}deg) rotateY(${tilt.x}deg)`
            }}
          >
            <div>
              <div className="project-preview">
                {!imgFailed && project.image ? (
                  <img
                    src={project.image}
                    alt={project.title}
                    onError={() => setImgFailed(true)}
                  />
                ) : (
                  <div className="project-fallback-art">
                    <span>[ {project.tag} ]</span>
                    <strong style={{ color: "#FFFFFF", fontFamily: "var(--font-display)", fontSize: "1.1rem" }}>
                      {project.title}
                    </strong>
                  </div>
                )}
              </div>

              <div className="project-body" style={{ paddingBottom: "0.5rem" }}>
                <div>
                  <h3 style={{ fontFamily: "var(--font-display)", fontSize: "1.35rem", marginBottom: "0.45rem" }}>
                    {project.title}
                  </h3>
                  <p style={{ color: "var(--text-secondary)", fontSize: "0.94rem" }}>
                    {project.description}
                  </p>
                  <div className="tech-pill-row">
                    {project.tech.map((t) => (
                      <span key={t} className="tech-pill">{t}</span>
                    ))}
                  </div>
                </div>
              </div>
            </div>

            <div className="project-body" style={{ paddingTop: "0.5rem" }}>
              <div className="project-btns">
                <a
                  href={project.liveUrl}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="btn-primary"
                  style={{ padding: "0.6rem 1.15rem", fontSize: "0.82rem" }}
                >
                  Live Demo <Icons.External />
                </a>
                <a
                  href={project.githubUrl}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="btn-secondary"
                  style={{ padding: "0.6rem 1.15rem", fontSize: "0.82rem" }}
                >
                  GitHub Repository
                </a>
              </div>
            </div>
          </article>
        </div>
      );
    }

    function Projects() {
      const projectsList = [
        {
          title: "Amazon Clone",
          tag: "E-COMMERCE UI & FLOW",
          description: "Responsive e-commerce storefront interface featuring product listings, category navigation, and interactive cart structure.",
          tech: ["HTML5", "CSS3", "JavaScript ES6+", "React.js"],
          image: "./assets/projects/amazon-clone.jpg",
          liveUrl: "#projects",
          githubUrl: PORTFOLIO_CONFIG.github
        },
        {
          title: "YouTube Clone",
          tag: "VIDEO PLATFORM INTERFACE",
          description: "Modern video streaming layout with search bar, category chips, responsive grid cards, and video player view.",
          tech: ["React.js", "CSS3", "JavaScript ES6+"],
          image: "./assets/projects/youtube-clone.jpg",
          liveUrl: "#projects",
          githubUrl: PORTFOLIO_CONFIG.github
        },
        {
          title: "RedBus Clone",
          tag: "BOOKING EXPERIENCE",
          description: "Bus ticket search and journey booking interface designed with clean route filters and responsive layouts.",
          tech: ["HTML5", "CSS3", "JavaScript ES6+", "React.js"],
          image: "./assets/projects/redbus-clone.jpg",
          liveUrl: "#projects",
          githubUrl: PORTFOLIO_CONFIG.github
        },
        {
          title: "Coffee Website",
          tag: "BRAND LANDING PAGE",
          description: "Minimalist cafe and coffee showcase experience with smooth sections, menu highlights, and responsive design.",
          tech: ["HTML5", "CSS3", "JavaScript ES6+"],
          image: "./assets/projects/coffee-website.jpg",
          liveUrl: "#projects",
          githubUrl: PORTFOLIO_CONFIG.github
        },
        {
          title: "Future AI/ML Projects",
          tag: "AI • ML • GEN-AI",
          description: "Dedicated showcase slot for upcoming Machine Learning, Deep Learning, and Generative AI / LLM applications.",
          tech: ["Python", "NumPy", "Pandas", "Scikit-learn", "Generative AI"],
          image: "./assets/projects/future-aiml.jpg",
          liveUrl: "#projects",
          githubUrl: PORTFOLIO_CONFIG.github
        }
      ];

      return (
        <section id="projects" className="reveal-section">
          <div className="container">
            <span className="section-tag">// WORK</span>
            <h2 className="section-heading">FEATURED PROJECTS</h2>

            <div className="projects-grid">
              {projectsList.map((proj) => (
                <ProjectTiltCard key={proj.title} project={proj} />
              ))}
            </div>
          </div>
        </section>
      );
    }

    // =========================================================================
    // 10. CONTACT SECTION
    // =========================================================================
    function Contact() {
      const [formData, setFormData] = useState({
        name: "",
        email: "",
        subject: "",
        message: ""
      });
      const [statusMsg, setStatusMsg] = useState("");

      const handleSubmit = (e) => {
        e.preventDefault();
        const mailtoLink = `mailto:${PORTFOLIO_CONFIG.email}?subject=${encodeURIComponent(
          formData.subject || `Portfolio Inquiry from ${formData.name}`
        )}&body=${encodeURIComponent(
          `Name: ${formData.name}\nEmail: ${formData.email}\n\n${formData.message}`
        )}`;
        window.location.href = mailtoLink;
        setStatusMsg("Opening your email client with your message details.");
      };

      return (
        <section id="contact" className="reveal-section">
          <div className="container">
            <span className="section-tag">// GET IN TOUCH</span>
            <h2 className="section-heading">HAVE AN IDEA? LET'S BUILD SOMETHING TOGETHER.</h2>

            <div className="contact-grid">
              <div className="glass-panel" style={{ padding: "2rem", display: "flex", flexDirection: "column", justifyContent: "space-between", gap: "1.5rem" }}>
                <div>
                  <h3 style={{ fontFamily: "var(--font-display)", fontSize: "1.4rem", marginBottom: "0.75rem" }}>
                    Direct Channels
                  </h3>
                  <p style={{ color: "var(--text-secondary)", marginBottom: "1.5rem" }}>
                    Reach out directly via email or connect on LinkedIn and LeetCode for software development, full-stack, and AI/ML opportunities.
                  </p>

                  <div style={{ display: "grid", gap: "1rem" }}>
                    <div>
                      <div style={{ fontFamily: "var(--font-mono)", fontSize: "0.75rem", color: "var(--text-secondary)" }}>EMAIL</div>
                      <a href={`mailto:${PORTFOLIO_CONFIG.email}`} className="edu-link">
                        {PORTFOLIO_CONFIG.email}
                      </a>
                    </div>
                    <div>
                      <div style={{ fontFamily: "var(--font-mono)", fontSize: "0.75rem", color: "var(--text-secondary)" }}>LINKEDIN</div>
                      <a href={PORTFOLIO_CONFIG.linkedin} target="_blank" rel="noopener noreferrer" className="edu-link">
                        {PORTFOLIO_CONFIG.linkedin}
                      </a>
                    </div>
                    <div>
                      <div style={{ fontFamily: "var(--font-mono)", fontSize: "0.75rem", color: "var(--text-secondary)" }}>LEETCODE</div>
                      <a href={PORTFOLIO_CONFIG.leetcode} target="_blank" rel="noopener noreferrer" className="edu-link">
                        {PORTFOLIO_CONFIG.leetcode}
                      </a>
                    </div>
                  </div>
                </div>

                <div>
                  <div style={{ display: "flex", flexWrap: "wrap", gap: "0.75rem", marginBottom: "1.25rem" }}>
                    <a href={`mailto:${PORTFOLIO_CONFIG.email}`} className="btn-primary">
                      <Icons.Mail /> Email Me
                    </a>
                    <a href={PORTFOLIO_CONFIG.linkedin} target="_blank" rel="noopener noreferrer" className="btn-secondary">
                      Connect on LinkedIn
                    </a>
                    <a href={PORTFOLIO_CONFIG.leetcode} target="_blank" rel="noopener noreferrer" className="btn-secondary">
                      LeetCode Profile
                    </a>
                  </div>

                  <div className="social-row">
                    <a href={PORTFOLIO_CONFIG.linkedin} target="_blank" rel="noopener noreferrer" className="social-icon-btn" aria-label="LinkedIn">
                      <Icons.LinkedIn />
                    </a>
                    <a href={PORTFOLIO_CONFIG.github} target="_blank" rel="noopener noreferrer" className="social-icon-btn" aria-label="GitHub">
                      <Icons.GitHub />
                    </a>
                    <a href={PORTFOLIO_CONFIG.leetcode} target="_blank" rel="noopener noreferrer" className="social-icon-btn" aria-label="LeetCode">
                      <Icons.LeetCode />
                    </a>
                  </div>
                </div>
              </div>

              <form onSubmit={handleSubmit} className="glass-panel" style={{ padding: "2rem" }}>
                <div className="form-group">
                  <label htmlFor="contact-name">Your Name</label>
                  <input
                    id="contact-name"
                    type="text"
                    required
                    className="form-control"
                    placeholder="Enter your name"
                    value={formData.name}
                    onChange={(e) => setFormData({ ...formData, name: e.target.value })}
                  />
                </div>

                <div className="form-group">
                  <label htmlFor="contact-email">Your Email</label>
                  <input
                    id="contact-email"
                    type="email"
                    required
                    className="form-control"
                    placeholder="you@example.com"
                    value={formData.email}
                    onChange={(e) => setFormData({ ...formData, email: e.target.value })}
                  />
                </div>

                <div className="form-group">
                  <label htmlFor="contact-subject">Subject</label>
                  <input
                    id="contact-subject"
                    type="text"
                    required
                    className="form-control"
                    placeholder="Project, Collaboration, or Opportunity"
                    value={formData.subject}
                    onChange={(e) => setFormData({ ...formData, subject: e.target.value })}
                  />
                </div>

                <div className="form-group">
                  <label htmlFor="contact-message">Message</label>
                  <textarea
                    id="contact-message"
                    required
                    className="form-control"
                    placeholder="Tell me about what you would like to build..."
                    value={formData.message}
                    onChange={(e) => setFormData({ ...formData, message: e.target.value })}
                  />
                </div>

                <button type="submit" className="btn-primary" style={{ width: "100%" }}>
                  Send Message
                </button>

                {statusMsg && (
                  <p style={{ marginTop: "0.85rem", fontSize: "0.85rem", color: "var(--accent)", fontFamily: "var(--font-mono)" }}>
                    {statusMsg}
                  </p>
                )}
              </form>
            </div>
          </div>
        </section>
      );
    }

    // =========================================================================
    // 11. CERTIFICATIONS SECTION — LAST MAIN SECTION (5 Cards: 3 + 2 Layout)
    // =========================================================================
    function Certifications() {
      const certs = [
        { id: 1, image: "./Sagarpro/certificates/manit.png", title: "Certificate Title Placeholder 01", org: "Issuing Organization Placeholder", date: "Completion Date Placeholder", link: "#certifications" },
        { id: 2, image: "./assets/certificates/cert-2.jpg", title: "Certificate Title Placeholder 02", org: "Issuing Organization Placeholder", date: "Completion Date Placeholder", link: "#certifications" },
        { id: 3, image: "./assets/certificates/cert-3.jpg", title: "Certificate Title Placeholder 03", org: "Issuing Organization Placeholder", date: "Completion Date Placeholder", link: "#certifications" },
        { id: 4, image: "./assets/certificates/cert-4.jpg", title: "Certificate Title Placeholder 04", org: "Issuing Organization Placeholder", date: "Completion Date Placeholder", link: "#certifications" },
        { id: 5, image: "./assets/certificates/cert-5.jpg", title: "Certificate Title Placeholder 05", org: "Issuing Organization Placeholder", date: "Completion Date Placeholder", link: "#certifications" }
      ];

      return (
        <section id="certifications" className="reveal-section">
          <div className="container">
            <span className="section-tag">// CREDENTIALS</span>
            <h2 className="section-heading">CERTIFICATIONS & ACHIEVEMENTS</h2>

            <div className="certs-grid">
              {certs.map((cert) => (
                <article key={cert.id} className="glass-panel cert-card">
                  <div style={{ display: "grid", gap: "0.85rem" }}>
                    <div className="cert-thumb">
                      <span>Certificate Image Placeholder #{cert.id}</span>
                      <span style={{ fontSize: "0.7rem", opacity: 0.7 }}>{cert.image}</span>
                    </div>

                    <div>
                      <h3 style={{ fontFamily: "var(--font-display)", fontSize: "1.1rem", marginBottom: "0.35rem" }}>
                        {cert.title}
                      </h3>
                      <p style={{ color: "var(--text-secondary)", fontSize: "0.88rem" }}>
                        {cert.org}
                      </p>
                      <p style={{ color: "var(--accent)", fontFamily: "var(--font-mono)", fontSize: "0.78rem", marginTop: "0.25rem" }}>
                        {cert.date}
                      </p>
                    </div>
                  </div>

                  <a
                    href={cert.link}
                    className="btn-secondary"
                    style={{ width: "100%", padding: "0.6rem 1rem", fontSize: "0.82rem" }}
                  >
                    View Certificate
                  </a>
                </article>
              ))}
            </div>
          </div>
        </section>
      );
    }

    // =========================================================================
    // 14. FOOTER
    // =========================================================================
    function Footer() {
      const scrollToTop = () => window.scrollTo({ top: 0, behavior: "smooth" });

      return (
        <footer className="footer">
          <div className="container">
            <div className="footer-top">
              <a href="#hero" className="brand-logo">SAGAR<span>.</span></a>

              <div style={{ display: "flex", flexWrap: "wrap", gap: "1.25rem", fontSize: "0.9rem" }}>
                <a href="#about" style={{ color: "var(--text-secondary)", textDecoration: "none" }}>About</a>
                <a href="#education" style={{ color: "var(--text-secondary)", textDecoration: "none" }}>Education</a>
                <a href="#skills" style={{ color: "var(--text-secondary)", textDecoration: "none" }}>Skills</a>
                <a href="#experience" style={{ color: "var(--text-secondary)", textDecoration: "none" }}>Experience</a>
                <a href="#projects" style={{ color: "var(--text-secondary)", textDecoration: "none" }}>Projects</a>
                <a href="#contact" style={{ color: "var(--text-secondary)", textDecoration: "none" }}>Contact</a>
                <a href="#certifications" style={{ color: "var(--text-secondary)", textDecoration: "none" }}>Certifications</a>
              </div>

              <div style={{ display: "flex", alignItems: "center", gap: "0.75rem" }}>
                <a href={PORTFOLIO_CONFIG.linkedin} target="_blank" rel="noopener noreferrer" className="social-icon-btn" aria-label="LinkedIn">
                  <Icons.LinkedIn />
                </a>
                <a href={PORTFOLIO_CONFIG.leetcode} target="_blank" rel="noopener noreferrer" className="social-icon-btn" aria-label="LeetCode">
                  <Icons.LeetCode />
                </a>
                <a href={`mailto:${PORTFOLIO_CONFIG.email}`} className="social-icon-btn" aria-label="Email">
                  <Icons.Mail />
                </a>
              </div>
            </div>

            <div className="footer-bottom">
              <p>Copyright © Sagar Paradkar</p>
              <button
                type="button"
                onClick={scrollToTop}
                className="btn-secondary"
                style={{ padding: "0.5rem 1rem", fontSize: "0.8rem" }}
              >
                <Icons.ArrowUp /> Back to Top
              </button>
            </div>
          </div>
        </footer>
      );
    }

    // =========================================================================
    // MAIN APP SHELL + GSAP SCROLLTRIGGER ANIMATIONS
    // =========================================================================
    function App() {
      useEffect(() => {
        const prefersReduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
        if (prefersReduced || !window.gsap || !window.ScrollTrigger) return;

        gsap.registerPlugin(ScrollTrigger);

        gsap.from(".hero-stagger", {
          y: 26,
          opacity: 0,
          duration: 0.85,
          stagger: 0.14,
          ease: "power3.out",
          clearProps: "transform"
        });

        gsap.utils.toArray(".reveal-section").forEach((sec) => {
          gsap.from(sec, {
            y: 32,
            opacity: 0,
            duration: 0.8,
            ease: "power2.out",
            clearProps: "transform",
            scrollTrigger: {
              trigger: sec,
              start: "top 85%",
              once: true
            }
          });
        });

        return () => {
          ScrollTrigger.getAll().forEach((st) => st.kill());
        };
      }, []);

      return (
        <>
          <Scene3D />
          <div className="app-content">
            <Navbar />
            <main>
              <Hero />
              <VideoSection />
              <About />
              <Education />
              <Skills />
              <Experience />
              <Projects />
              <Contact />
              <Certifications />
            </main>
            <Footer />
          </div>
        </>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById("root"));
    root.render(<App />);
  </script>
</body>
</html>
