# Chummy-chum-s-Olive-
Special 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Just Because ✨</title>
  <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@600;700&family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --dot-color: #8abce6;
      --ink: #1e3a5f;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      font-family: 'Plus Jakarta Sans', sans-serif;
      color: var(--ink);
      background-color: #f4faff;
      background-image: radial-gradient(var(--dot-color) 2.2px, transparent 2.2px);
      background-size: 28px 28px;
      overflow-x: hidden;
      position: relative;
    }

    .gingham-tl, .gingham-br {
      position: fixed;
      width: 190px;
      height: 150px;
      z-index: 0;
      pointer-events: none;
      background-color: rgba(168, 209, 245, 0.45);
      background-image:
        linear-gradient(90deg, rgba(110, 168, 224, 0.45) 50%, transparent 50%),
        linear-gradient(rgba(110, 168, 224, 0.45) 50%, transparent 50%);
      background-size: 24px 24px;
      border: 2px solid #8bbbe8;
    }
    .gingham-tl { top: 0; left: 0; border-top: none; border-left: none; }
    .gingham-br { bottom: 0; right: 0; border-bottom: none; border-right: none; }

    .screen {
      display: none;
      min-height: 100vh;
      width: 100%;
      padding: 36px 24px;
      position: relative;
      z-index: 1;
      align-items: center;
      justify-content: center;
      flex-direction: column;
    }
    .screen.active { display: flex; }

    .btn {
      font-family: 'Fredoka', sans-serif;
      border: 2.5px solid var(--ink);
      background: #fff;
      color: var(--ink);
      padding: 12px 28px;
      border-radius: 999px;
      font-size: 1.05rem;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 4px 0 var(--ink);
      transition: transform 0.12s ease, box-shadow 0.12s ease, background 0.15s ease;
    }
    .btn:hover { transform: translateY(-2px); background: #eef7ff; }
    .btn:active { transform: translateY(2px); box-shadow: 0 1px 0 var(--ink); }
    .btn-primary { background: #9ecbff; }

    /* Screen 1: Intro Collage */
    .intro-box {
      max-width: 980px;
      width: 100%;
      display: grid;
      grid-template-columns: 1fr 1.15fr;
      gap: 32px;
      align-items: center;
    }

    .photo-frame {
      background: #fff;
      padding: 14px 14px 36px;
      border: 2.5px solid var(--ink);
      box-shadow: 8px 8px 0 rgba(30, 58, 95, 0.15);
      transform: rotate(-2deg);
      position: relative;
    }

    .photo-frame img {
      width: 100%;
      height: 330px;
      object-fit: cover;
      display: block;
      background: #e3f1fd;
    }

    .sticker-badge {
      position: absolute;
      top: -16px;
      left: 50%;
      transform: translateX(-50%) rotate(-3deg);
      background: #fff7b2;
      border: 2px solid var(--ink);
      padding: 4px 14px;
      font-family: 'Fredoka', sans-serif;
      font-weight: 700;
      font-size: 0.9rem;
      border-radius: 8px;
    }

    .hero-title {
      font-family: 'Fredoka', sans-serif;
      font-size: clamp(2.5rem, 6vw, 4.2rem);
      line-height: 1.05;
      font-weight: 700;
      color: #2563eb;
      text-shadow: 3px 3px 0 #fff, 5px 5px 0 var(--ink);
      letter-spacing: 1.5px;
    }

    /* Screen 2: Tap to Reveal Moment */
    .heading-script {
      font-family: 'Caveat', cursive;
      font-size: clamp(2.4rem, 5vw, 3.6rem);
      font-weight: 700;
      margin-bottom: 14px;
      text-align: center;
    }

    .surprise-box {
      width: 240px;
      height: 190px;
      background: #fff;
      border: 3px solid var(--ink);
      border-radius: 22px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 10px;
      cursor: pointer;
      box-shadow: 8px 8px 0 rgba(30, 58, 95, 0.14);
      margin: 12px 0 22px;
      transition: transform 0.15s ease;
    }
    .surprise-box:hover { transform: scale(1.03); }

    /* Screen 3: Prompt */
    .prompt-card {
      text-align: center;
      max-width: 520px;
      background: rgba(255, 255, 255, 0.9);
      padding: 32px;
      border-radius: 24px;
      border: 2.5px solid var(--ink);
      box-shadow: 8px 8px 0 rgba(30, 58, 95, 0.14);
    }

    .btn-row {
      display: flex;
      gap: 18px;
      justify-content: center;
      margin-top: 22px;
    }

    /* Screen 4: Choose Gift */
    .gifts-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(180px, 240px));
      gap: 28px;
      margin-top: 24px;
    }

    .gift-item {
      background: #fff;
      border: 2.5px solid var(--ink);
      border-radius: 20px;
      padding: 24px 16px;
      text-align: center;
      cursor: pointer;
      box-shadow: 6px 6px 0 rgba(30, 58, 95, 0.14);
      transition: transform 0.15s ease;
    }
    .gift-item:hover { transform: translateY(-6px); background: #f0f8ff; }
    .gift-icon { font-size: 3.4rem; margin-bottom: 10px; }
    .gift-label { font-family: 'Caveat', cursive; font-size: 1.8rem; font-weight: 700; }

    /* Screen 5: Gift Views */
    .detail-wrapper {
      max-width: 960px;
      width: 100%;
      background: rgba(255, 255, 255, 0.92);
      border: 2.5px solid var(--ink);
      border-radius: 24px;
      padding: 28px;
      box-shadow: 10px 10px 0 rgba(30, 58, 95, 0.15);
    }

    .letter-layout {
      display: grid;
      grid-template-columns: 1.25fr 0.85fr;
      gap: 24px;
      align-items: start;
    }

    .notepad {
      background: #fffdf5;
      border: 2px solid var(--ink);
      border-radius: 14px;
      padding: 22px;
      background-image: repeating-linear-gradient(
        transparent,
        transparent 31px,
        rgba(120, 165, 215, 0.35) 32px
      );
      font-family: 'Caveat', cursive;
      font-size: 1.55rem;
      line-height: 32px;
      min-height: 340px;
      white-space: pre-line;
    }

    .side-photos { display: flex; flex-direction: column; gap: 16px; }
    .side-photos img {
      width: 100%;
      height: 175px;
      object-fit: cover;
      border: 2px solid var(--ink);
      border-radius: 10px;
      background: #e3f1fd;
    }

    .flowers-layout {
      display: grid;
      grid-template-columns: 220px 1fr;
      gap: 24px;
      align-items: center;
    }

    .filmstrip {
      background: #1e293b;
      padding: 12px;
      border-radius: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      border: 2px solid var(--ink);
    }

    .filmstrip img {
      width: 100%;
      height: 125px;
      object-fit: cover;
      border-radius: 6px;
      background: #334155;
    }

    .scrapbook-spread {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
      align-items: center;
    }

    .scrapbook-spread img {
      width: 100%;
      height: 240px;
      object-fit: cover;
      border: 2px solid var(--ink);
      border-radius: 12px;
      background: #e3f1fd;
    }

    .top-bar {
      width: 100%;
      max-width: 960px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }

    @media (max-width: 768px) {
      .intro-box, .gifts-grid, .letter-layout, .flowers-layout, .scrapbook-spread {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="gingham-tl"></div>
  <div class="gingham-br"></div>

  <!-- SCREEN 1: INTRO -->
  <section id="screen-intro" class="screen active">
    <div class="intro-box">
      <div class="photo-frame">
        <span class="sticker-badge">JUST FOR YOU</span>
        <img src="photo1.jpg" alt="Photo 1">
      </div>
      <div>
        <div class="hero-title">JUST<br>BECAUSE</div>
        <p style="margin: 14px 0 22px; font-size: 1.05rem;">No special occasion needed—just wanted to make you smile today.</p>
        <button class="btn btn-primary" onclick="goTo('screen-open')">Next →</button>
      </div>
    </div>
  </section>

  <!-- SCREEN 2: TAP TO OPEN -->
  <section id="screen-open" class="screen">
    <h1 id="open-title" class="heading-script">Tap to open your little surprise</h1>
    <div class="surprise-box" onclick="revealMoment()">
      <div id="open-emoji" style="font-size: 3.6rem;">🩵✨</div>
      <span id="open-hint" style="font-size: 0.95rem; font-weight: 600;">Click here</span>
    </div>
    <button id="open-next-btn" class="btn" style="display:none;" onclick="goTo('screen-prompt')">Continue →</button>
  </section>

  <!-- SCREEN 3: ACCEPT PROMPT -->
  <section id="screen-prompt" class="screen">
    <div class="prompt-card">
      <div style="font-size: 3.5rem;">🐱💙</div>
      <h2 class="heading-script">Accept your little gifts?</h2>
      <div class="btn-row">
        <button class="btn btn-primary" onclick="goTo('screen-gifts')">YES</button>
        <button class="btn" onclick="goTo('screen-retry')">NO</button>
      </div>
    </div>
  </section>

  <!-- SCREEN 3B: TRY AGAIN -->
  <section id="screen-retry" class="screen">
    <div class="prompt-card">
      <div style="font-size: 3.5rem;">🐱🥺</div>
      <h2 class="heading-script">Please try again</h2>
      <div class="btn-row">
        <button class="btn btn-primary" onclick="goTo('screen-prompt')">OKAY</button>
      </div>
    </div>
  </section>

  <!-- SCREEN 4: CHOOSE GIFT -->
  <section id="screen-gifts" class="screen">
    <h2 class="heading-script">Pick one to open</h2>
    <div class="gifts-grid">
      <div class="gift-item" onclick="openGift('gift-1')">
        <div class="gift-icon">✉️</div>
        <div class="gift-label">Gift 1</div>
      </div>
      <div class="gift-item" onclick="openGift('gift-2')">
        <div class="gift-icon">💐</div>
        <div class="gift-label">Gift 2</div>
      </div>
      <div class="gift-item" onclick="openGift('gift-3')">
        <div class="gift-icon">🎁</div>
        <div class="gift-label">Gift 3</div>
      </div>
    </div>
  </section>

  <!-- GIFT 1: LETTER + PHOTOS -->
  <section id="gift-1" class="screen">
    <div class="top-bar">
      <button class="btn" onclick="goTo('screen-gifts')">← Back to Gifts</button>
    </div>
    <div class="detail-wrapper letter-layout">
      <div id="letter-text" class="notepad"></div>
      <div class="side-photos">
        <img src="photo2.jpg" alt="Memory 2">
        <img src="photo3.jpg" alt="Memory 3">
      </div>
    </div>
  </section>

  <!-- GIFT 2: FLOWERS + FILMSTRIP -->
  <section id="gift-2" class="screen">
    <div class="top-bar">
      <button class="btn" onclick="goTo('screen-gifts')">← Back to Gifts</button>
    </div>
    <div class="detail-wrapper flowers-layout">
      <div class="filmstrip">
        <img src="photo4.jpg" alt="Film 1">
        <img src="photo5.jpg" alt="Film 2">
      </div>
      <div style="text-align:center;">
        <h2 class="heading-script">Some flowers for you!!</h2>
        <div style="font-size: 4.5rem; margin: 14px 0;">🐱🩵💐</div>
        <p style="font-size: 1.05rem;">Hope your day feels light, warm, and a little extra special.</p>
      </div>
    </div>
  </section>

  <!-- GIFT 3: SCRAPBOOK SPREAD -->
  <section id="gift-3" class="screen">
    <div class="top-bar">
      <button class="btn" onclick="goTo('screen-gifts')">← Back to Gifts</button>
    </div>
    <div class="detail-wrapper scrapbook-spread">
      <img src="photo6.jpg" alt="Scrapbook photo">
      <div>
        <h2 class="heading-script" style="text-align:left;">Always Appreciated</h2>
        <p style="font-size: 1.05rem; line-height: 1.7;">
          Just a small reminder that you matter and your presence brings so much good energy.
        </p>
      </div>
    </div>
  </section>

  <script>
    const letterContent = `Hey [Name],

Nothing special happening today—I just wanted to send something small to remind you that you're appreciated.

I really value your company, your kindness, and the easy moments we share.

Take care of yourself, smile a little extra today, and know I'm always rooting for you.

Warmly,
[Your Name]`;

    let typingTimer = null;

    function goTo(id) {
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      document.getElementById(id).classList.add('active');
    }

    function revealMoment() {
      document.getElementById('open-title').textContent = 'Yay!! Here we go ✨';
      document.getElementById('open-emoji').textContent = '🐾💙🎉';
      document.getElementById('open-hint').textContent = 'Opened!';
      document.getElementById('open-next-btn').style.display = 'inline-block';
    }

    function openGift(id) {
      goTo(id);
      if (id === 'gift-1') {
        clearInterval(typingTimer);
        const target = document.getElementById('letter-text');
        target.textContent = '';
        let i = 0;
        typingTimer = setInterval(() => {
          target.textContent += letterContent[i];
          i++;
          if (i >= letterContent.length) clearInterval(typingTimer);
        }, 24);
      }
    }
  </script>
</body>
</html>
