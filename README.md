<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Engagement Invitation - Faizan ali &amp; Ashfiya</title>
  <link href="https://fonts.googleapis.com/css2?family=Alex+Brush&family=Amiri:wght@700&family=Cinzel:wght@500;600;700&family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500&display=swap" rel="stylesheet">
  <style>
    :root {
      --maroon: #4e0a16;
      --maroon-dark: #260309;
      --gold: #d4af37;
      --gold-light: #f6df96;
      --cream: #fcf7f0;
      --text-dark: #382020;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Cormorant Garamond', serif;
      background: radial-gradient(circle at top, #3b0912, #140206);
      color: var(--text-dark);
      overflow-x: hidden;
    }

    body.locked {
      overflow: hidden;
      height: 100vh;
    }

    /* -------- 3D ENVELOPE SCREEN -------- */
    .envelope-screen {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, #6c1423 0%, #240308 100%);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      perspective: 1400px;
      z-index: 1000;
      transition: opacity 0.9s ease, visibility 0.9s ease;
    }

    .envelope-screen.hidden {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    .envelope-3d {
      position: relative;
      width: min(360px, 86vw);
      height: 240px;
      transform-style: preserve-3d;
      transition: transform 0.9s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.9s ease;
      box-shadow: 0 30px 70px rgba(0, 0, 0, 0.65);
      border-radius: 14px;
    }

    .envelope-base {
      position: absolute;
      inset: 0;
      background: linear-gradient(160deg, #5a0d1b, #2e040c);
      border: 2px solid rgba(212, 175, 55, 0.55);
      border-radius: 14px;
      overflow: hidden;
    }

    .envelope-pocket {
      position: absolute;
      inset: 0;
      clip-path: polygon(0 35%, 50% 68%, 100% 35%, 100% 100%, 0 100%);
      background: linear-gradient(180deg, #6e1525, #3b0711);
      border-top: 1px solid rgba(246, 223, 150, 0.35);
      z-index: 2;
    }

    .envelope-flap-3d {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 62%;
      clip-path: polygon(0 0, 100% 0, 50% 100%);
      background: linear-gradient(180deg, #831a2c, #4b0b16);
      transform-origin: top center;
      transform-style: preserve-3d;
      backface-visibility: hidden;
      transition: transform 0.95s cubic-bezier(0.22, 1, 0.36, 1);
      z-index: 3;
      border-bottom: 2px solid rgba(212, 175, 55, 0.45);
    }

    .envelope-screen.opening .envelope-flap-3d {
      transform: rotateX(-175deg);
    }

    .envelope-screen.opening .envelope-3d {
      transform: translateY(120px) scale(0.92) rotateX(18deg);
      opacity: 0;
    }

    .wax-seal-3d {
      position: absolute;
      top: 56%;
      left: 50%;
      transform: translate(-50%, -50%) translateZ(35px);
      width: 96px;
      height: 96px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 28%, #fff3c9, #d4af37 55%, #8b6512 100%);
      border: 3px solid #f7e4a3;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.5), 0 0 35px rgba(246, 223, 150, 0.65);
      display: flex;
      justify-content: center;
      align-items: center;
      cursor: pointer;
      z-index: 5;
      transition: transform 0.35s ease, opacity 0.45s ease;
      animation: sealFloat 2.4s ease-in-out infinite;
    }

    .wax-seal-3d:hover {
      transform: translate(-50%, -50%) scale(1.08) translateZ(50px);
    }

    .wax-seal-3d span {
      font-family: 'Alex Brush', cursive;
      font-size: 2.2rem;
      color: #4f3305;
    }

    .envelope-screen.opening .wax-seal-3d {
      opacity: 0;
      transform: translate(-50%, -90%) scale(1.35);
    }

    .tap-hint {
      margin-top: 28px;
      font-family: 'Cinzel', serif;
      font-size: 0.82rem;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--gold-light);
    }

    @keyframes sealFloat {
      0%, 100% { box-shadow: 0 12px 28px rgba(0,0,0,0.5), 0 0 25px rgba(246,223,150,0.5); }
      50% { box-shadow: 0 18px 36px rgba(0,0,0,0.6), 0 0 50px rgba(246,223,150,0.95); }
    }

    /* -------- MAIN CARD & 3D SCROLL REVEAL -------- */
    .card-wrapper {
      max-width: 480px;
      margin: 0 auto;
      background: var(--cream);
      box-shadow: 0 25px 80px rgba(0, 0, 0, 0.55);
      perspective: 1200px;
      overflow: hidden;
    }

    .reveal-3d {
      opacity: 0;
      transform: translateY(36px) rotateX(10deg) scale(0.97);
      transform-origin: center bottom;
      transition: opacity 0.8s ease, transform 0.85s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .reveal-3d.visible {
      opacity: 1;
      transform: translateY(0) rotateX(0deg) scale(1);
    }

    /* -------- HERO -------- */
    .hero {
      min-height: 92vh;
      background:
        linear-gradient(180deg, rgba(38,3,9,0.65), rgba(140,68,52,0.35), rgba(252,247,240,1)),
        radial-gradient(circle at 50% 60%, #f5b97d, #7c2d36 62%, #240308 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 36px 22px;
      color: #fff;
    }

    .hero-arch {
      width: 100%;
      border: 2px solid rgba(246, 223, 150, 0.75);
      border-radius: 220px 220px 18px 18px;
      padding: 56px 24px 46px;
      background: rgba(255, 255, 255, 0.12);
      backdrop-filter: blur(6px);
      transform-style: preserve-3d;
      transition: transform 0.35s ease;
      box-shadow: 0 22px 45px rgba(0, 0, 0, 0.32);
    }

    .bismillah {
      font-family: 'Amiri', serif;
      font-size: 1.95rem;
      color: var(--gold-light);
      margin-bottom: 12px;
    }

    .subtitle {
      font-family: 'Cinzel', serif;
      font-size: 1rem;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: #ffe9c7;
    }

    .date-top {
      font-family: 'Cinzel', serif;
      font-size: 0.9rem;
      letter-spacing: 2.5px;
      margin: 8px 0 22px;
    }

    .hero h1 {
      font-family: 'Alex Brush', cursive;
      font-size: 3.9rem;
      line-height: 1.08;
      color: #fffaf2;
      text-shadow: 0 8px 20px rgba(0, 0, 0, 0.45);
    }

    .amp {
      display: block;
      font-family: 'Cinzel', serif;
      font-size: 1.4rem;
      color: var(--gold-light);
      margin: 6px 0;
    }

    .scroll-hint {
      margin-top: 32px;
      font-family: 'Cinzel', serif;
      font-size: 0.8rem;
      letter-spacing: 2px;
      text-transform: uppercase;
    }

    /* -------- SECTIONS -------- */
    .section {
      padding: 54px 24px;
      text-align: center;
    }

    .heading-3d {
      font-family: 'Cinzel', serif;
      font-size: 1.65rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: var(--maroon);
      margin-bottom: 10px;
    }

    .divider {
      width: 90px;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
      margin: 16px auto;
    }

    .couple-names {
      font-family: 'Alex Brush', cursive;
      font-size: 3.6rem;
      color: var(--maroon);
      line-height: 1.05;
      margin: 18px 0;
    }

    .details-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-top: 24px;
      padding: 20px 6px;
      border-top: 1px solid rgba(212, 175, 55, 0.5);
      border-bottom: 1px solid rgba(212, 175, 55, 0.5);
    }

    .detail-box:not(:last-child) {
      border-right: 1px solid rgba(212, 175, 55, 0.45);
    }

    .detail-label {
      font-family: 'Cinzel', serif;
      font-size: 0.72rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: #8c6623;
    }

    .detail-main {
      font-family: 'Cinzel', serif;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--maroon);
      margin-top: 6px;
    }

    .detail-sub {
      font-size: 0.95rem;
      font-style: italic;
      color: #5a3e3e;
    }

    /* -------- COUNTDOWN -------- */
    .countdown-box {
      background: linear-gradient(145deg, var(--maroon), var(--maroon-dark));
      color: var(--gold-light);
      padding: 44px 18px;
      text-align: center;
      border-top: 3px solid var(--gold);
      border-bottom: 3px solid var(--gold);
    }

    .countdown-box h2 {
      font-family: 'Cinzel', serif;
      font-size: 1.25rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 22px;
    }

    .timer {
      display: flex;
      justify-content: center;
      gap: 12px;
    }

    .time-unit {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(212, 175, 55, 0.35);
      border-radius: 10px;
      padding: 10px 8px;
      min-width: 68px;
      transform: translateZ(0);
    }

    .time-unit span {
      display: block;
      font-family: 'Cinzel', serif;
      font-size: 1.65rem;
      color: #fff;
    }

    .time-unit label {
      font-family: 'Cinzel', serif;
      font-size: 0.65rem;
      letter-spacing: 1.5px;
      color: var(--gold-light);
    }

    /* -------- VENUE & RSVP -------- */
    .venue-section {
      background: linear-gradient(180deg, #f4e6d3, #e6c69f);
      padding: 54px 24px;
      text-align: center;
    }

    .venue-title {
      font-family: 'Alex Brush', cursive;
      font-size: 3.3rem;
      color: var(--maroon);
      margin-top: 6px;
    }

    .venue-address {
      font-size: 1.15rem;
      color: #492f29;
      line-height: 1.65;
      margin-top: 8px;
    }

    .rsvp-section {
      background: linear-gradient(145deg, var(--maroon), var(--maroon-dark));
      color: #fff;
      padding: 58px 24px;
      text-align: center;
    }

    .rsvp-section .heading-3d {
      color: var(--gold-light);
    }

    .rsvp-section p {
      font-size: 1.1rem;
      margin-bottom: 24px;
      opacity: 0.92;
    }

    .btn-gold {
      background: linear-gradient(135deg, #f6df96, #c59b27);
      color: #2f0b06;
      border: none;
      padding: 13px 44px;
      border-radius: 30px;
      font-family: 'Cinzel', serif;
      font-weight: 700;
      letter-spacing: 2px;
      cursor: pointer;
      box-shadow: 0 12px 25px rgba(0, 0, 0, 0.35);
      transition: transform 0.25s ease;
    }

    .btn-gold:hover {
      transform: translateY(-3px) scale(1.03);
    }

    /* -------- MODAL -------- */
    .modal {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.7);
      display: none;
      justify-content: center;
      align-items: center;
      padding: 20px;
      z-index: 2000;
    }

    .modal.active {
      display: flex;
    }

    .modal-box {
      background: var(--cream);
      width: 100%;
      max-width: 390px;
      border-radius: 16px;
      padding: 26px 22px;
      position: relative;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
    }

    .close-btn {
      position: absolute;
      top: 10px;
      right: 14px;
      font-size: 1.6rem;
      border: none;
      background: none;
      color: var(--maroon);
      cursor: pointer;
    }

    .modal-box h3 {
      font-family: 'Cinzel', serif;
      color: var(--maroon);
      text-align: center;
      margin-bottom: 16px;
    }

    .form-group {
      margin-bottom: 14px;
      text-align: left;
    }

    .form-group label {
      display: block;
      font-family: 'Cinzel', serif;
      font-size: 0.78rem;
      color: #492f29;
      margin-bottom: 5px;
    }

    .form-group input[type="text"],
    .form-group input[type="number"] {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #d2b8a3;
      border-radius: 8px;
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.05rem;
    }

    .radio-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .submit-btn {
      width: 100%;
      background: linear-gradient(135deg, #d4af37, #ad8218);
      color: #fff;
      border: none;
      padding: 12px;
      border-radius: 8px;
      font-family: 'Cinzel', serif;
      font-weight: 700;
      letter-spacing: 1.5px;
      cursor: pointer;
    }

    #rsvpMsg {
      display: none;
      margin-top: 12px;
      text-align: center;
      color: #1b6b2b;
      font-weight: 600;
    }
  </style>
</head>
<body class="locked">

  <!-- 3D Envelope Intro -->
  <div class="envelope-screen" id="envelope">
    <div class="envelope-3d">
      <div class="envelope-base"></div>
      <div class="envelope-flap-3d"></div>
      <div class="envelope-pocket"></div>
      <div class="wax-seal-3d" id="openBtn" title="Tap to open">
        <span>F&amp;A</span>
      </div>
    </div>
    <div class="tap-hint">Tap seal to open 3D card</div>
  </div>

  <!-- Main Invitation Card -->
  <div class="card-wrapper">

    <section class="hero">
      <div class="hero-arch" id="heroArch">
        <div class="bismillah">بِسْمِ اللّٰهِ الرَّحْمٰنِ الرَّحِیْمِ</div>
        <div class="subtitle">Engagement Ceremony</div>
        <div class="date-top">17.01.2027</div>
        <h1>
          Faizan ali
          <span class="amp">&amp;</span>
          Ashfiya
        </h1>
        <div class="scroll-hint">Scroll down ↓</div>
      </div>
    </section>

    <section class="section reveal-3d">
      <h2 class="heading-3d">Welcome</h2>
      <p style="font-style: italic; font-size: 1.15rem;">With the blessings of Allah and the love of our families,</p>
      <p style="font-family: 'Cinzel', serif; font-size: 0.85rem; letter-spacing: 2px; margin-top: 6px; color: #6b4848;">
        WE CORDIALLY INVITE YOU TO THE
      </p>
      <div class="divider"></div>
      <p style="font-size: 1.1rem;">Your presence will make our special moment even more beautiful.</p>

      <div class="couple-names">
        Faizan ali<br>
        <span style="font-family: 'Cinzel', serif; font-size: 1.25rem;">&amp;</span><br>
        Ashfiya
      </div>

      <div class="details-grid">
        <div class="detail-box">
          <div class="detail-label">Date</div>
          <div class="detail-main">17/01/2027</div>
          <div class="detail-sub">(Sunday)</div>
        </div>
        <div class="detail-box">
          <div class="detail-label">Chand</div>
          <div class="detail-main">8</div>
          <div class="detail-sub">Sha'ban</div>
        </div>
        <div class="detail-box">
          <div class="detail-label">Time</div>
          <div class="detail-main">7:00 PM</div>
          <div class="detail-sub">(Shaam)</div>
        </div>
      </div>
    </section>

    <section class="countdown-box reveal-3d">
      <h2>The Celebration Begins In</h2>
      <div class="timer">
        <div class="time-unit"><span id="days">00</span><label>Days</label></div>
        <div class="time-unit"><span id="hours">00</span><label>Hours</label></div>
        <div class="time-unit"><span id="minutes">00</span><label>Mins</label></div>
        <div class="time-unit"><span id="seconds">00</span><label>Secs</label></div>
      </div>
    </section>

    <section class="venue-section reveal-3d">
      <div class="detail-label">Venue</div>
      <div class="venue-title">Bahiyal</div>
      <p class="venue-address">
        Kumar sara ni pachhar,<br>
        near alankar farm
      </p>
      <p style="font-style: italic; margin-top: 22px; color: var(--maroon); font-size: 1.15rem;">
        We look forward to your gracious presence
      </p>
    </section>

    <section class="rsvp-section reveal-3d">
      <h2 class="heading-3d">Confirm Attendance</h2>
      <p>To help us prepare for a joyful celebration, kindly confirm your attendance.</p>
      <button class="btn-gold" id="openRsvp">RSVP</button>
    </section>

  </div>

  <!-- RSVP Modal -->
  <div class="modal" id="rsvpModal">
    <div class="modal-box">
      <button class="close-btn" id="closeRsvp">&times;</button>
      <h3>Confirm Attendance</h3>
      <form id="rsvpForm">
        <div class="form-group">
          <label for="guestName">Your Full Name</label>
          <input type="text" id="guestName" placeholder="Enter your name" required />
        </div>
        <div class="form-group">
          <label>Will you come?</label>
          <div class="radio-group">
            <label><input type="radio" name="attending" value="yes" required /> Yes, I will</label>
            <label><input type="radio" name="attending" value="no" /> Unfortunately, I can't</label>
          </div>
        </div>
        <div class="form-group">
          <label for="guestCount">Number of guests</label>
          <input type="number" id="guestCount" min="1" max="15" value="1" required />
        </div>
        <button type="submit" class="submit-btn">Submit</button>
        <p id="rsvpMsg">Thank you! Your response has been saved.</p>
      </form>
    </div>
  </div>

  <script>
    // 1. 3D Envelope Open
    const openBtn = document.getElementById('openBtn');
    const envelope = document.getElementById('envelope');
    openBtn.addEventListener('click', () => {
      envelope.classList.add('opening');
      setTimeout(() => {
        envelope.classList.add('hidden');
        document.body.classList.remove('locked');
      }, 950);
    });

    // 2. Subtle 3D Tilt on Hero Arch
    const heroArch = document.getElementById('heroArch');
    heroArch.addEventListener('mousemove', (e) => {
      const rect = heroArch.getBoundingClientRect();
      const x = (e.clientX - rect.left) / rect.width - 0.5;
      const y = (e.clientY - rect.top) / rect.height - 0.5;
      heroArch.style.transform = `rotateY(${x * 12}deg) rotateX(${-y * 12}deg)`;
    });
    heroArch.addEventListener('mouseleave', () => {
      heroArch.style.transform = 'rotateY(0deg) rotateX(0deg)';
    });

    // 3. 3D Scroll Reveal
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) entry.target.classList.add('visible');
      });
    }, { threshold: 0.15 });
    document.querySelectorAll('.reveal-3d').forEach(el => observer.observe(el));

    // 4. Countdown Timer (17 Jan 2027, 7:00 PM)
    const eventDate = new Date('January 17, 2027 19:00:00').getTime();
    function updateCountdown() {
      const diff = Math.max(0, eventDate - Date.now());
      const d = Math.floor(diff / 86400000);
      const h = Math.floor((diff % 86400000) / 3600000);
      const m = Math.floor((diff % 3600000) / 60000);
      const s = Math.floor((diff % 60000) / 1000);
      document.getElementById('days').textContent = String(d).padStart(2, '0');
      document.getElementById('hours').textContent = String(h).padStart(2, '0');
      document.getElementById('minutes').textContent = String(m).padStart(2, '0');
      document.getElementById('seconds').textContent = String(s).padStart(2, '0');
    }
    updateCountdown();
    setInterval(updateCountdown, 1000);

    // 5. RSVP Modal
    const rsvpModal = document.getElementById('rsvpModal');
    document.getElementById('openRsvp').addEventListener('click', () => rsvpModal.classList.add('active'));
    document.getElementById('closeRsvp').addEventListener('click', () => rsvpModal.classList.remove('active'));
    window.addEventListener('click', (e) => { if (e.target === rsvpModal) rsvpModal.classList.remove('active'); });
    document.getElementById('rsvpForm').addEventListener('submit', (e) => {
      e.preventDefault();
      document.getElementById('rsvpMsg').style.display = 'block';
      e.target.reset();
      setTimeout(() => {
        document.getElementById('rsvpMsg').style.display = 'none';
        rsvpModal.classList.remove('active');
      }, 1800);
    });
  </script>
</body>
</html>
