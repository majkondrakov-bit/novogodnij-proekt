<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#102c2b">
  <title>С Новым годом, Ирина Николаевна!</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&family=Playfair+Display:wght@500;600;700&display=swap');

    :root {
      --night: #102c2b;
      --deep: #173d38;
      --cream: #fff8eb;
      --gold: #f2c66d;
      --muted: #d7e2d8;
    }

    * { box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      color: var(--cream);
      background:
        radial-gradient(ellipse at 75% 15%, #285546 0, transparent 34%),
        radial-gradient(ellipse at 10% 65%, #193f39 0, transparent 35%),
        var(--night);
      font-family: "Manrope", sans-serif;
      overflow-x: hidden;
    }

    button { font: inherit; }

    .snow {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 5;
      overflow: hidden;
    }

    .flake {
      position: absolute;
      top: -20px;
      color: #fff;
      opacity: .7;
      animation: fall linear infinite;
      text-shadow: 0 0 12px #d8fff0;
    }

    @keyframes fall {
      to { transform: translateY(110vh) rotate(360deg); }
    }

    .wrap {
      width: min(1120px, calc(100% - 40px));
      margin: auto;
    }

    header {
      min-height: 78px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid #ffffff1c;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      font-size: 13px;
      letter-spacing: .12em;
      text-transform: uppercase;
      color: var(--muted);
    }

    .brand-mark {
      width: 34px;
      height: 34px;
      display: grid;
      place-items: center;
      border: 1px solid #f2c66d88;
      border-radius: 50%;
      color: var(--gold);
      font-size: 18px;
    }

    .year {
      color: var(--gold);
      font-size: 13px;
      font-weight: 700;
      letter-spacing: .12em;
    }

    .hero {
      min-height: 690px;
      display: grid;
      grid-template-columns: 1.1fr .9fr;
      align-items: center;
      gap: 35px;
      padding: 65px 0 80px;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      color: var(--gold);
      font-size: 12px;
      font-weight: 800;
      letter-spacing: .17em;
      text-transform: uppercase;
    }

    .eyebrow::before {
      content: "";
      width: 28px;
      height: 1px;
      background: var(--gold);
    }

    h1, h2, h3, p { margin-top: 0; }

    h1 {
      max-width: 680px;
      margin: 22px 0;
      font-family: "Playfair Display", Georgia, serif;
      font-size: clamp(48px, 7vw, 88px);
      font-weight: 600;
      line-height: .99;
      letter-spacing: -.045em;
    }

    h1 span { color: var(--gold); }

    .intro {
      max-width: 540px;
      color: var(--muted);
      font-size: 17px;
      line-height: 1.8;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 18px;
      margin-top: 32px;
    }

    .button {
      display: inline-flex;
      min-height: 50px;
      align-items: center;
      justify-content: center;
      gap: 9px;
      padding: 0 22px;
      border: 0;
      border-radius: 999px;
      color: #17352e;
      background: var(--gold);
      font-weight: 800;
      text-decoration: none;
      cursor: pointer;
      transition: transform .2s, box-shadow .2s;
    }

    .button:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 28px #0003;
    }

    .hint { color: #b5c9bc; font-size: 13px; }

    .visual {
      position: relative;
      min-height: 440px;
      display: grid;
      place-items: center;
    }

    .orb {
      position: relative;
      width: min(350px, 78vw);
      aspect-ratio: 1;
      display: grid;
      place-items: center;
      border: 1px solid #f2c66d55;
      border-radius: 50%;
      background:
        radial-gradient(circle at 40% 35%, #f6d995 0 2px, transparent 3px),
        radial-gradient(circle at 65% 27%, #f6d995 0 2px, transparent 3px),
        radial-gradient(circle at 70% 60%, #f6d995 0 2px, transparent 3px),
        radial-gradient(circle at 30% 68%, #f6d995 0 2px, transparent 3px),
        radial-gradient(circle, #205248 0, #153b35 58%, #102c2b 72%);
      box-shadow: 0 0 100px #9bc9a522, inset 0 0 60px #f2c66d12;
    }

    .orb::before, .orb::after {
      content: "";
      position: absolute;
      inset: 18px;
      border: 1px solid #f2c66d35;
      border-radius: 50%;
      transform: rotate(-28deg) scaleY(.38);
    }

    .orb::after {
      transform: rotate(48deg) scaleY(.38);
    }

    .ornament {
      position: relative;
      z-index: 1;
      width: 162px;
      height: 162px;
      display: grid;
      place-items: center;
      border: 2px solid #f8dda0;
      border-radius: 50%;
      color: #f8dda0;
      background: radial-gradient(circle at 35% 30%, #f5d992, #bd8a38 63%, #81551f);
      box-shadow: 0 18px 55px #0005, inset 0 0 0 9px #fff2;
      font-family: "Playfair Display", Georgia, serif;
      font-size: 74px;
    }

    .ornament::before {
      content: "";
      position: absolute;
      width: 32px;
      height: 13px;
      top: -13px;
      border: 2px solid #e6c574;
      border-bottom: 0;
      border-radius: 8px 8px 0 0;
    }

    .orbit-label {
      position: absolute;
      right: 0;
      bottom: 54px;
      padding: 13px 18px;
      border: 1px solid #ffffff25;
      border-radius: 14px;
      color: var(--cream);
      background: #102c2bcc;
      backdrop-filter: blur(10px);
      font-size: 13px;
    }

    .orbit-label strong { color: var(--gold); }

    section { padding: 80px 0; }

    .section-top {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 25px;
      margin-bottom: 32px;
    }

    .section-top h2 {
      margin: 13px 0 0;
      font-family: "Playfair Display", Georgia, serif;
      font-size: clamp(35px, 5vw, 56px);
      font-weight: 500;
      letter-spacing: -.035em;
    }

    .section-note {
      max-width: 320px;
      margin: 0;
      color: #b8cbbd;
      font-size: 14px;
      line-height: 1.7;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
    }

    .card {
      min-height: 230px;
      padding: 25px;
      border: 1px solid #ffffff20;
      border-radius: 20px;
      background: linear-gradient(145deg, #ffffff0e, #ffffff04);
      transition: transform .2s, border-color .2s;
    }

    .card:hover {
      transform: translateY(-5px);
      border-color: #f2c66d77;
    }

    .card-icon { font-size: 25px; }

    .card h3 {
      margin: 24px 0 10px;
      font-family: "Playfair Display", Georgia, serif;
      font-size: 23px;
      font-weight: 500;
    }

    .card p {
      margin: 0;
      color: #c1d0c4;
      font-size: 14px;
      line-height: 1.75;
    }

    .message {
      position: relative;
      overflow: hidden;
      padding: 55px;
      border: 1px solid #f2c66d40;
      border-radius: 26px;
      background:
        radial-gradient(ellipse at 100% 0%, #e8bc5d22, transparent 40%),
        #ffffff08;
    }

    .message::after {
      content: "✦";
      position: absolute;
      right: 40px;
      bottom: -70px;
      color: #f2c66d18;
      font-size: 250px;
    }

    .message blockquote {
      position: relative;
      z-index: 1;
      max-width: 780px;
      margin: 22px 0 0;
      font-family: "Playfair Display", Georgia, serif;
      font-size: clamp(26px, 4vw, 43px);
      line-height: 1.35;
    }

    .message blockquote span { color: var(--gold); }

    .signature {
      position: relative;
      z-index: 1;
      margin-top: 24px;
      color: #c4d3c7;
      font-size: 14px;
    }

    .final {
      padding: 90px 20px 95px;
      text-align: center;
    }

    .final .star {
      color: var(--gold);
      font-size: 28px;
    }

    .final h2 {
      max-width: 760px;
      margin: 18px auto;
      font-family: "Playfair Display", Georgia, serif;
      font-size: clamp(36px, 6vw, 68px);
      font-weight: 500;
      line-height: 1.08;
    }

    .final p {
      color: var(--muted);
      font-size: 16px;
      line-height: 1.7;
    }

    .confetti {
      margin-top: 20px;
      padding: 11px 18px;
      border: 1px solid #f2c66d70;
      border-radius: 999px;
      color: var(--gold);
      background: transparent;
      cursor: pointer;
      transition: background .2s, color .2s;
    }

    .confetti:hover {
      color: var(--night);
      background: var(--gold);
    }

    footer {
      padding: 22px 0 30px;
      border-top: 1px solid #ffffff1c;
      color: #a9beb0;
      font-size: 12px;
    }

    .footer-inner {
      display: flex;
      justify-content: space-between;
      gap: 20px;
    }

    @media (max-width: 760px) {
      .hero {
        min-height: auto;
        grid-template-columns: 1fr;
        padding-top: 65px;
      }

      .visual { min-height: 350px; }
      .orb { width: 280px; }
      .ornament { width: 135px; height: 135px; font-size: 60px; }
      .orbit-label { right: 4%; bottom: 25px; }
      .cards { grid-template-columns: 1fr; }
      .card { min-height: auto; }
      .section-top { align-items: start; flex-direction: column; }
      .message { padding: 32px 24px; }
      .footer-inner { flex-direction: column; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        scroll-behavior: auto !important;
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: .01ms !important;
      }
    }
  </style>
</head>
<body>
  <div class="snow" id="snow" aria-hidden="true"></div>

  <div class="wrap">
    <header>
      <div class="brand">
        <span class="brand-mark">✦</span>
        <span>История с теплом</span>
      </div>
      <div class="year">НОВОГОДНИЙ ПРОЕКТ · 6 «СГ»</div>
    </header>

    <main>
      <section class="hero">
        <div>
          <div class="eyebrow">Праздник уже близко</div>
          <h1>С Новым годом,<br><span>Ирина Николаевна!</span></h1>
          <p class="intro">
            В истории есть даты, которые хочется помнить. А есть люди,
            благодаря которым хочется узнавать новое. Этот небольшой
            новогодний проект — для нашего учителя истории.
          </p>
          <div class="hero-actions">
            <a class="button" href="#pozdravlenie">Открыть поздравление <span>→</span></a>
            <span class="hint">С теплом, 6 «СГ»</span>
          </div>
        </div>

        <div class="visual" aria-label="Новогодний золотой шар">
          <div class="orb">
            <div class="ornament">В</div>
          </div>
          <div class="orbit-label">Для <strong>Ирины Николаевны</strong> ✨</div>
        </div>
      </section>

      <section>
        <div class="section-top">
          <div>
            <div class="eyebrow">Немного о главном</div>
            <h2>История — это больше, чем даты</h2>
          </div>
          <p class="section-note">
            Это открытия, удивительные события и люди, чьи истории продолжают жить.
          </p>
        </div>

        <div class="cards">
          <article class="card">
            <div class="card-icon">⌛</div>
            <h3>Путешествие во времени</h3>
            <p>На уроках можно заглянуть в разные эпохи и увидеть, как менялся мир.</p>
          </article>
          <article class="card">
            <div class="card-icon">📜</div>
            <h3>Истории прошлого</h3>
            <p>За каждым событием стоят люди, их решения, мечты и открытия.</p>
          </article>
          <article class="card">
            <div class="card-icon">🌟</div>
            <h3>Знания на будущее</h3>
            <p>История помогает лучше понимать настоящее и с интересом смотреть вперёд.</p>
          </article>
        </div>
      </section>

      <section id="pozdravlenie">
        <div class="message">
          <div class="eyebrow">От всего класса</div>
          <blockquote>
            Ирина Николаевна, пусть новый год принесёт
            <span>радость, вдохновение и много счастливых событий!</span>
          </blockquote>
          <p class="signature">С уважением и благодарностью, ученики 6 «СГ»</p>
        </div>
      </section>

      <section class="final">
        <div class="star">✦ &nbsp; ✧ &nbsp; ✦</div>
        <h2>Пусть впереди будет год, полный добрых историй!</h2>
        <p>С Новым годом и самыми тёплыми пожеланиями!</p>
        <button class="confetti" id="wishButton">Нажмите для праздничного сюрприза ✨</button>
      </section>
    </main>

    <footer>
      <div class="footer-inner">
        <span>Новогодний проект для Ирины Николаевны Вдовиной</span>
        <span>Сделано с теплом · 6 «СГ»</span>
      </div>
    </footer>
  </div>

  <script>
    // Лёгкий снегопад
    const snow = document.getElementById("snow");

    for (let i = 0; i < 42; i++) {
      const flake = document.createElement("span");
      flake.className = "flake";
      flake.textContent = Math.random() > 0.5 ? "❄" : "·";
      flake.style.left = Math.random() * 100 + "%";
      flake.style.fontSize = (8 + Math.random() * 13) + "px";
      flake.style.animationDuration = (8 + Math.random() * 13) + "s";
      flake.style.animationDelay = (-Math.random() * 18) + "s";
      snow.appendChild(flake);
    }

    // Праздничное сообщение
    document.getElementById("wishButton").addEventListener("click", () => {
      alert("С Новым годом, Ирина Николаевна! Желаем счастья, здоровья и прекрасного настроения! 🎄");
    });
  </script>
</body>
</html>
