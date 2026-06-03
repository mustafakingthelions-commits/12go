<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>حفظ القرآن الكريم – الأجزاء 26 إلى 30</title>
  <link href="https://fonts.googleapis.com/css2?family=Amiri+Quran&family=Amiri:wght@400;700&family=Cairo:wght@400;600;700&family=Dancing+Script:wght@700&family=Pinyon+Script&display=swap" rel="stylesheet"/>
  <style>

    /* ══════════════════════════════════
       SPLASH SCREEN
    ══════════════════════════════════ */
    #splash {
      position: fixed; inset: 0; z-index: 9999;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      background: #04080f;
      overflow: hidden;
    }

    /* animated starfield */
    #splash::before {
      content: '';
      position: absolute; inset: 0;
      background-image:
        radial-gradient(1px 1px at 10% 20%, rgba(255,255,255,.6) 0%, transparent 100%),
        radial-gradient(1px 1px at 30% 60%, rgba(255,255,255,.4) 0%, transparent 100%),
        radial-gradient(1px 1px at 55% 10%, rgba(255,255,255,.5) 0%, transparent 100%),
        radial-gradient(1px 1px at 70% 80%, rgba(255,255,255,.3) 0%, transparent 100%),
        radial-gradient(1px 1px at 85% 35%, rgba(255,255,255,.5) 0%, transparent 100%),
        radial-gradient(1px 1px at 20% 85%, rgba(255,255,255,.4) 0%, transparent 100%),
        radial-gradient(1px 1px at 90% 55%, rgba(255,255,255,.6) 0%, transparent 100%),
        radial-gradient(1px 1px at 45% 45%, rgba(255,255,255,.3) 0%, transparent 100%),
        radial-gradient(1.5px 1.5px at 60% 70%, rgba(201,168,76,.7) 0%, transparent 100%),
        radial-gradient(1.5px 1.5px at 15% 50%, rgba(201,168,76,.5) 0%, transparent 100%);
      animation: twinkle 4s ease-in-out infinite alternate;
    }

    /* large glowing orbs */
    #splash::after {
      content: '';
      position: absolute; inset: 0;
      background:
        radial-gradient(ellipse 55% 40% at 50% 0%,   rgba(201,168,76,.18) 0%, transparent 70%),
        radial-gradient(ellipse 35% 35% at 10% 90%,  rgba(46,204,113,.10) 0%, transparent 60%),
        radial-gradient(ellipse 40% 30% at 90% 80%,  rgba(201,168,76,.10) 0%, transparent 60%);
      pointer-events: none;
    }

    @keyframes twinkle {
      0%   { opacity: .6; }
      100% { opacity: 1; }
    }

    /* ── Geometric Islamic frame ── */
    .splash-frame {
      position: relative;
      width: min(420px, 92vw);
      padding: 3rem 2.5rem 2.5rem;
      display: flex; flex-direction: column; align-items: center; gap: 1.6rem;
      animation: splashIn 1.2s cubic-bezier(.16,1,.3,1) both;
    }

    @keyframes splashIn {
      from { opacity: 0; transform: translateY(40px) scale(.95); }
      to   { opacity: 1; transform: translateY(0)   scale(1); }
    }

    /* octagonal border SVG overlay */
    .splash-frame::before {
      content: '';
      position: absolute; inset: 0;
      border: 1px solid rgba(201,168,76,.25);
      border-radius: 24px;
      background: rgba(13,17,23,.75);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      box-shadow:
        0 0 0 1px rgba(201,168,76,.10),
        0 30px 80px rgba(0,0,0,.7),
        inset 0 1px 0 rgba(201,168,76,.15);
    }

    /* corner ornaments */
    .splash-frame::after {
      content: '✦';
      position: absolute; top: -1px; left: 50%; transform: translateX(-50%);
      font-size: 1.1rem; color: var(--gold, #c9a84c);
      background: #04080f; padding: 0 .6rem; line-height: 1;
    }

    .splash-corner {
      position: absolute;
      width: 22px; height: 22px;
      border-color: rgba(201,168,76,.5);
      border-style: solid;
    }
    .splash-corner.tl { top: 10px; right: 10px; border-width: 2px 0 0 2px; border-radius: 4px 0 0 0; }
    .splash-corner.tr { top: 10px; left: 10px;  border-width: 2px 2px 0 0; border-radius: 0 4px 0 0; }
    .splash-corner.bl { bottom: 10px; right: 10px; border-width: 0 0 2px 2px; border-radius: 0 0 0 4px; }
    .splash-corner.br { bottom: 10px; left: 10px;  border-width: 0 2px 2px 0; border-radius: 0 0 4px 0; }

    /* ── Dev credit ── */
    .dev-credit {
      position: relative; z-index: 1;
      font-family: 'Pinyon Script', 'Dancing Script', cursive;
      font-size: clamp(1.5rem, 5vw, 2rem);
      color: rgba(201,168,76,.75);
      letter-spacing: .06em;
      text-shadow: 0 0 20px rgba(201,168,76,.3);
      direction: ltr;
      animation: fadeSlide .8s .3s both;
    }

    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(-12px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* thin gold divider */
    .splash-divider {
      position: relative; z-index: 1;
      width: 60%; height: 1px;
      background: linear-gradient(90deg, transparent, rgba(201,168,76,.6), transparent);
      animation: fadeSlide .8s .4s both;
    }

    /* ── Bismillah ── */
    .splash-bismillah {
      position: relative; z-index: 1;
      font-family: 'Amiri Quran', serif;
      font-size: clamp(1.4rem, 4vw, 1.9rem);
      color: #e8dfc8;
      text-shadow: 0 0 30px rgba(201,168,76,.25);
      line-height: 1.8;
      animation: fadeSlide .8s .5s both;
    }

    /* ── Title ── */
    .splash-title {
      position: relative; z-index: 1;
      font-family: 'Cairo', sans-serif;
      font-weight: 700;
      font-size: clamp(1.1rem, 3.5vw, 1.4rem);
      color: #e8dfc8;
      text-align: center;
      line-height: 1.6;
      animation: fadeSlide .8s .6s both;
    }
    .splash-title span {
      display: block;
      font-size: .85rem;
      color: rgba(201,168,76,.7);
      font-weight: 400;
      margin-top: .2rem;
    }

    /* ── Quran verse decoration ── */
    .splash-verse {
      position: relative; z-index: 1;
      font-family: 'Amiri', serif;
      font-size: clamp(.85rem, 2.5vw, 1rem);
      color: rgba(201,168,76,.6);
      text-align: center;
      font-style: italic;
      animation: fadeSlide .8s .7s both;
    }

    /* ── CTA Button ── */
    .splash-btn {
      position: relative; z-index: 1;
      display: flex; align-items: center; gap: .7rem;
      padding: .9rem 2.2rem;
      border-radius: 50px;
      border: none;
      background: linear-gradient(135deg, #1db954, #0f9640, #17a34a);
      color: #fff;
      font-family: 'Cairo', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      letter-spacing: .03em;
      box-shadow:
        0 0 0 0 rgba(29,185,84,.4),
        0 8px 30px rgba(29,185,84,.3);
      animation: fadeSlide .8s .8s both, pulse-green 2.5s 1.5s ease-in-out infinite;
      transition: transform .2s, box-shadow .2s;
    }
    .splash-btn:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 0 0 6px rgba(29,185,84,.15), 0 12px 40px rgba(29,185,84,.4);
    }
    .splash-btn:active { transform: scale(.97); }

    .splash-btn .btn-icon {
      font-size: 1.3rem;
      animation: bounce-icon 1.8s 2s ease-in-out infinite;
    }

    @keyframes pulse-green {
      0%,100% { box-shadow: 0 0 0 0 rgba(29,185,84,.3), 0 8px 30px rgba(29,185,84,.25); }
      50%      { box-shadow: 0 0 0 8px rgba(29,185,84,.0), 0 8px 30px rgba(29,185,84,.35); }
    }
    @keyframes bounce-icon {
      0%,100% { transform: translateX(0); }
      50%      { transform: translateX(-4px); }
    }

    /* ── Bottom dot ornament ── */
    .splash-dots {
      position: relative; z-index: 1;
      display: flex; gap: .4rem;
      animation: fadeSlide .8s .9s both;
    }
    .splash-dots span {
      width: 5px; height: 5px; border-radius: 50%;
      background: rgba(201,168,76,.35);
    }
    .splash-dots span:nth-child(2) { background: rgba(201,168,76,.6); width: 8px; border-radius: 3px; }

    /* ── Splash exit animation ── */
    #splash.hiding {
      animation: splashOut .6s cubic-bezier(.4,0,1,1) forwards;
    }
    @keyframes splashOut {
      to { opacity: 0; transform: scale(1.04); pointer-events: none; }
    }

    :root {
      --gold:   #c9a84c;
      --gold2:  #e8c97a;
      --dark:   #0d1117;
      --card:   #131a22;
      --card2:  #1a2535;
      --border: #2a3a50;
      --green:  #2ecc71;
      --red:    #e74c3c;
      --text:   #e8dfc8;
      --muted:  #8a9bb0;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Cairo', sans-serif;
      background: var(--dark);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* ── Background ornament ── */
    body::before {
      content: '';
      position: fixed; inset: 0;
      background:
        radial-gradient(ellipse 80% 60% at 50% -10%, rgba(201,168,76,.12) 0%, transparent 70%),
        radial-gradient(ellipse 60% 40% at 90% 80%,  rgba(201,168,76,.07) 0%, transparent 60%);
      pointer-events: none; z-index: 0;
    }

    /* ── Header ── */
    header {
      position: relative; z-index: 1;
      text-align: center;
      padding: 2.5rem 1rem 1.5rem;
      border-bottom: 1px solid var(--border);
    }
    header .bismillah {
      font-family: 'Amiri Quran', serif;
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      color: var(--gold);
      letter-spacing: .05em;
      text-shadow: 0 0 20px rgba(201,168,76,.4);
      margin-bottom: .5rem;
    }
    header h1 {
      font-size: clamp(1.1rem, 3vw, 1.5rem);
      font-weight: 700;
      color: var(--text);
    }
    header p { font-size: .9rem; color: var(--muted); margin-top: .3rem; }

    /* ── Layout ── */
    .container {
      position: relative; z-index: 1;
      max-width: 900px;
      margin: 0 auto;
      padding: 1.5rem 1rem 4rem;
    }

    /* ── Progress bar ── */
    .progress-wrap {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1rem 1.4rem;
      margin-bottom: 1.5rem;
      display: flex; align-items: center; gap: 1rem;
    }
    .progress-label { font-size: .85rem; color: var(--muted); white-space: nowrap; }
    .progress-bar-bg {
      flex: 1; height: 8px;
      background: var(--border);
      border-radius: 99px; overflow: hidden;
    }
    .progress-bar-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--gold), var(--gold2));
      border-radius: 99px;
      transition: width .5s ease;
    }
    .progress-count { font-size: .85rem; color: var(--gold); font-weight: 700; white-space: nowrap; }

    /* ── Surah / Juz selector ── */
    .selectors {
      display: flex; gap: .8rem; flex-wrap: wrap;
      margin-bottom: 1.5rem;
    }
    .selectors select {
      flex: 1; min-width: 160px;
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--text);
      padding: .65rem .9rem;
      border-radius: 10px;
      font-family: 'Cairo', sans-serif;
      font-size: .9rem;
      cursor: pointer;
      outline: none;
      transition: border-color .2s;
      appearance: none;
      -webkit-appearance: none;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' fill='none'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%23c9a84c' stroke-width='1.5' stroke-linecap='round'/%3E%3C/svg%3E");
      background-repeat: no-repeat;
      background-position: left .9rem center;
      padding-left: 2.2rem;
    }
    .selectors select:focus { border-color: var(--gold); }

    /* ── Ayah card ── */
    .ayah-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 2rem;
      margin-bottom: 1.5rem;
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    .ayah-card::before {
      content: '';
      position: absolute; top: 0; left: 0; right: 0; height: 3px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
    }
    .ayah-meta {
      font-size: .8rem; color: var(--muted);
      margin-bottom: 1rem;
      display: flex; justify-content: center; gap: 1rem; flex-wrap: wrap;
    }
    .ayah-meta span {
      background: var(--card2);
      border: 1px solid var(--border);
      padding: .25rem .7rem;
      border-radius: 99px;
    }
    .ayah-text {
      font-family: 'Amiri Quran', serif;
      font-size: clamp(1.5rem, 4vw, 2.2rem);
      line-height: 2.2;
      color: var(--text);
      margin-bottom: 1.2rem;
      min-height: 80px;
    }
    .ayah-hint-btn {
      background: none;
      border: 1px dashed var(--border);
      color: var(--muted);
      font-family: 'Cairo', sans-serif;
      font-size: .8rem;
      padding: .35rem .9rem;
      border-radius: 8px;
      cursor: pointer;
      transition: all .2s;
    }
    .ayah-hint-btn:hover { border-color: var(--gold); color: var(--gold); }

    /* ── Input area ── */
    .input-wrap {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.5rem;
      margin-bottom: 1.2rem;
      transition: border-color .3s;
    }
    .input-wrap.correct  { border-color: var(--green); box-shadow: 0 0 20px rgba(46,204,113,.15); }
    .input-wrap.wrong    { border-color: var(--red);   box-shadow: 0 0 20px rgba(231,76,60,.15); }

    .input-label { font-size: .85rem; color: var(--muted); margin-bottom: .7rem; }

    textarea {
      width: 100%;
      background: var(--card2);
      border: 1px solid var(--border);
      border-radius: 10px;
      color: var(--text);
      font-family: 'Amiri Quran', serif;
      font-size: clamp(1.2rem, 3vw, 1.7rem);
      line-height: 2;
      padding: .9rem 1rem;
      resize: vertical;
      min-height: 100px;
      outline: none;
      transition: border-color .2s, background .2s;
      direction: rtl;
      text-align: right;
    }
    textarea:focus { border-color: var(--gold); }
    textarea.correct-input { background: rgba(46,204,113,.08); border-color: var(--green); color: #a8f0c6; }
    textarea.wrong-input   { background: rgba(231,76,60,.08);  border-color: var(--red);   color: #f5b0aa; }

    /* ── Feedback banner ── */
    .feedback {
      display: none;
      border-radius: 10px;
      padding: .8rem 1rem;
      margin-top: .8rem;
      font-size: .9rem;
      font-weight: 600;
      text-align: center;
      animation: fadeIn .3s ease;
    }
    .feedback.correct { display: block; background: rgba(46,204,113,.15); color: var(--green); border: 1px solid rgba(46,204,113,.3); }
    .feedback.wrong   { display: block; background: rgba(231,76,60,.15);  color: var(--red);   border: 1px solid rgba(231,76,60,.3); }
    .feedback.wrong .correct-answer { color: #aed6f1; margin-top: .5rem; font-weight: 400; font-family: 'Amiri Quran', serif; font-size: 1.1rem; line-height: 1.8; }

    @keyframes fadeIn { from { opacity: 0; transform: translateY(-6px); } to { opacity: 1; transform: translateY(0); } }

    /* ── Buttons ── */
    .btn-row {
      display: flex; gap: .8rem; flex-wrap: wrap;
    }
    .btn {
      flex: 1; min-width: 120px;
      padding: .75rem 1rem;
      border-radius: 10px;
      border: none;
      font-family: 'Cairo', sans-serif;
      font-size: .95rem;
      font-weight: 700;
      cursor: pointer;
      transition: all .2s;
    }
    .btn-primary {
      background: linear-gradient(135deg, var(--gold), #a8722a);
      color: #0d1117;
      box-shadow: 0 4px 16px rgba(201,168,76,.25);
    }
    .btn-primary:hover { transform: translateY(-1px); box-shadow: 0 6px 20px rgba(201,168,76,.35); }
    .btn-secondary {
      background: var(--card2);
      color: var(--text);
      border: 1px solid var(--border);
    }
    .btn-secondary:hover { border-color: var(--gold); color: var(--gold); }
    .btn:active { transform: scale(.97); }
    .btn:disabled { opacity: .4; cursor: not-allowed; transform: none; }

    /* ── Score board ── */
    .scoreboard {
      display: flex; gap: .8rem; flex-wrap: wrap;
      margin-top: 1.5rem;
    }
    .score-card {
      flex: 1; min-width: 100px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: .9rem;
      text-align: center;
    }
    .score-card .val { font-size: 1.6rem; font-weight: 700; }
    .score-card .lbl { font-size: .75rem; color: var(--muted); margin-top: .2rem; }
    .score-card.green .val { color: var(--green); }
    .score-card.red   .val { color: var(--red); }
    .score-card.gold  .val { color: var(--gold); }

    /* ── Decoration ornament ── */
    .ornament {
      text-align: center;
      font-size: 1.4rem;
      color: var(--gold);
      opacity: .5;
      margin: 1.5rem 0 .5rem;
      letter-spacing: .2em;
    }

    /* ── Voice / Mic ── */
    .mode-tabs {
      display: flex; gap: .6rem;
      margin-bottom: 1rem;
    }
    .mode-tab {
      flex: 1;
      padding: .55rem .8rem;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--card2);
      color: var(--muted);
      font-family: 'Cairo', sans-serif;
      font-size: .85rem;
      font-weight: 600;
      cursor: pointer;
      transition: all .2s;
      text-align: center;
    }
    .mode-tab.active {
      background: linear-gradient(135deg, var(--gold), #a8722a);
      color: #0d1117;
      border-color: var(--gold);
    }
    .voice-wrap {
      display: none;
      flex-direction: column;
      align-items: center;
      gap: 1rem;
      padding: 1.2rem 0 .4rem;
    }
    .voice-wrap.active { display: flex; }
    .mic-btn {
      width: 80px; height: 80px;
      border-radius: 50%;
      border: 3px solid var(--gold);
      background: var(--card2);
      cursor: pointer;
      display: flex; align-items: center; justify-content: center;
      font-size: 2rem;
      transition: all .25s;
      position: relative;
      outline: none;
    }
    .mic-btn:hover { background: rgba(201,168,76,.12); transform: scale(1.06); }
    .mic-btn.recording {
      border-color: var(--red);
      background: rgba(231,76,60,.15);
      animation: pulse-mic 1s ease-in-out infinite;
    }
    .mic-btn.recording::after {
      content: '';
      position: absolute; inset: -8px;
      border-radius: 50%;
      border: 2px solid rgba(231,76,60,.4);
      animation: ripple 1s ease-out infinite;
    }
    @keyframes pulse-mic {
      0%,100% { box-shadow: 0 0 0 0 rgba(231,76,60,.4); }
      50%      { box-shadow: 0 0 0 14px rgba(231,76,60,0); }
    }
    @keyframes ripple {
      0%   { transform: scale(1); opacity: 1; }
      100% { transform: scale(1.6); opacity: 0; }
    }
    .mic-status {
      font-size: .85rem; color: var(--muted);
      min-height: 1.4em; text-align: center;
    }
    .mic-status.listening { color: var(--red); font-weight: 600; }
    .mic-status.got-text  { color: var(--gold); }
    .voice-transcript {
      width: 100%;
      background: var(--card2);
      border: 1px solid var(--border);
      border-radius: 10px;
      color: var(--text);
      font-family: 'Amiri Quran', serif;
      font-size: clamp(1.1rem, 3vw, 1.6rem);
      line-height: 2;
      padding: .9rem 1rem;
      min-height: 80px;
      direction: rtl; text-align: right;
      white-space: pre-wrap; word-break: break-word;
    }
    .voice-transcript.correct-input { background: rgba(46,204,113,.08); border-color: var(--green); color: #a8f0c6; }
    .voice-transcript.wrong-input   { background: rgba(231,76,60,.08);  border-color: var(--red);   color: #f5b0aa; }
    .word-diff { display: inline; }
    .word-ok   { color: var(--green); }
    .word-bad  { color: var(--red); text-decoration: underline wavy var(--red); }
    .word-miss { color: #f0a500; font-style: italic; }
    .no-support-msg {
      background: rgba(231,76,60,.1);
      border: 1px solid rgba(231,76,60,.3);
      color: #f5b0aa;
      border-radius: 10px;
      padding: .8rem 1rem;
      font-size: .85rem;
      text-align: center;
      display: none;
    }

    /* ── Responsive ── */
    @media (max-width: 500px) {
      .ayah-card { padding: 1.2rem; }
      .input-wrap { padding: 1rem; }
    }
  </style>
</head>
<body>

<!-- ══════════════════════════════════
     SPLASH / INTRO SCREEN
══════════════════════════════════ -->
<div id="splash">
  <div class="splash-frame">
    <div class="splash-corner tl"></div>
    <div class="splash-corner tr"></div>
    <div class="splash-corner bl"></div>
    <div class="splash-corner br"></div>

    <!-- اسم المطور بخط مشبك -->
    <div class="dev-credit">en/ Mustafa Fekry</div>

    <div class="splash-divider"></div>

    <!-- بسملة -->
    <div class="splash-bismillah">بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ</div>

    <!-- عنوان -->
    <div class="splash-title">
      برنامج حفظ القرآن الكريم
      <span>الأجزاء من السادس والعشرين حتى الثلاثين</span>
    </div>

    <!-- آية قرآنية -->
    <div class="splash-verse">
      ﴿ وَلَقَدْ يَسَّرْنَا الْقُرْآنَ لِلذِّكْرِ فَهَلْ مِن مُّدَّكِرٍ ﴾
    </div>

    <!-- زرار البداية -->
    <button class="splash-btn" onclick="startApp()">
      <span class="btn-icon">📖</span>
      يلا نلم حسنات
    </button>

    <div class="splash-dots">
      <span></span><span></span><span></span>
    </div>
  </div>
</div>

<header>
  <div class="bismillah">بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ</div>
  <h1>برنامج حفظ القرآن الكريم</h1>
  <p>الأجزاء من السادس والعشرين إلى الثلاثين</p>
</header>

<div class="container">

  <!-- Progress -->
  <div class="progress-wrap">
    <span class="progress-label">التقدم</span>
    <div class="progress-bar-bg">
      <div class="progress-bar-fill" id="progressFill" style="width:0%"></div>
    </div>
    <span class="progress-count" id="progressCount">0 / 0</span>
  </div>

  <!-- Selectors -->
  <div class="selectors">
    <select id="juzSelect" onchange="onJuzChange()">
      <option value="">— اختر الجزء —</option>
      <option value="26">الجزء السادس والعشرون</option>
      <option value="27">الجزء السابع والعشرون</option>
      <option value="28">الجزء الثامن والعشرون</option>
      <option value="29">الجزء التاسع والعشرون</option>
      <option value="30">الجزء الثلاثون</option>
    </select>
    <select id="surahSelect" onchange="onSurahChange()" disabled>
      <option value="">— اختر السورة —</option>
    </select>
  </div>

  <!-- Ayah display -->
  <div class="ayah-card" id="ayahCard">
    <div class="ayah-meta" id="ayahMeta"><span>اختر جزءاً وسورة للبدء</span></div>
    <div class="ayah-text" id="ayahDisplay">✦</div>
    <button class="ayah-hint-btn" id="hintBtn" onclick="showHint()" style="display:none">عرض التلميح</button>
  </div>

  <!-- Input -->
  <div class="input-wrap" id="inputWrap">

    <!-- Mode tabs -->
    <div class="mode-tabs">
      <button class="mode-tab active" id="tabText"  onclick="switchMode('text')" >✏️ كتابة</button>
      <button class="mode-tab"        id="tabVoice" onclick="switchMode('voice')">🎙️ صوت</button>
    </div>

    <!-- Text mode -->
    <div id="textMode">
      <div class="input-label">اكتب الآية كاملةً من ذاكرتك:</div>
      <textarea id="userInput" placeholder="اكتب الآية هنا…" rows="3" oninput="resetFeedback()" onkeydown="handleKey(event)" disabled></textarea>
    </div>

    <!-- Voice mode -->
    <div id="voiceMode" class="voice-wrap">
      <div class="no-support-msg" id="noSupportMsg">
        ⚠️ متصفحك لا يدعم التعرف على الصوت. جرب Chrome أو Edge.
      </div>
      <button class="mic-btn" id="micBtn" onclick="toggleRecording()" title="اضغط للتسجيل">🎙️</button>
      <div class="mic-status" id="micStatus">اضغط الميكروفون وانطق الآية</div>
      <div class="voice-transcript" id="voiceTranscript">…</div>
    </div>

    <div class="feedback" id="feedback"></div>
  </div>

  <!-- Buttons -->
  <div class="btn-row">
    <button class="btn btn-primary" id="checkBtn" onclick="checkAnswer()" disabled>✓ تحقق</button>
    <button class="btn btn-secondary" id="nextBtn" onclick="nextAyah()" disabled>التالية ◄</button>
    <button class="btn btn-secondary" id="prevBtn" onclick="prevAyah()" disabled>► السابقة</button>
    <button class="btn btn-secondary" onclick="shuffleMode()">🔀 عشوائي</button>
  </div>

  <!-- Scoreboard -->
  <div class="scoreboard">
    <div class="score-card green"><div class="val" id="scoreCorrect">0</div><div class="lbl">✓ صحيح</div></div>
    <div class="score-card red">  <div class="val" id="scoreWrong">0</div>  <div class="lbl">✗ خطأ</div></div>
    <div class="score-card gold"> <div class="val" id="scoreTotal">0</div>  <div class="lbl">مجموع المحاولات</div></div>
  </div>

  <div class="ornament">❧ ✦ ❧</div>

</div><!-- /container -->

<script>
/* ═══════════════════════════════════════════
   DATA – sample ayahs from Juz 26-30
   (expand this object with all ayahs as needed)
═══════════════════════════════════════════ */
const QURAN_DATA = {
  26: {
    name: "الجزء 26",
    surahs: {
      46: { name: "سورة الأحقاف", ayahs: [
        "حم", "تَنزِيلُ الْكِتَابِ مِنَ اللَّهِ الْعَزِيزِ الْحَكِيمِ",
        "مَا خَلَقْنَا السَّمَاوَاتِ وَالْأَرْضَ وَمَا بَيْنَهُمَا إِلَّا بِالْحَقِّ وَأَجَلٍ مُّسَمًّى ۚ وَالَّذِينَ كَفَرُوا عَمَّا أُنذِرُوا مُعْرِضُونَ",
        "قُلْ أَرَأَيْتُم مَّا تَدْعُونَ مِن دُونِ اللَّهِ أَرُونِي مَاذَا خَلَقُوا مِنَ الْأَرْضِ أَمْ لَهُمْ شِرْكٌ فِي السَّمَاوَاتِ ائْتُونِي بِكِتَابٍ مِّن قَبْلِ هَٰذَا أَوْ أَثَارَةٍ مِّنْ عِلْمٍ إِن كُنتُمْ صَادِقِينَ",
        "وَمَنْ أَضَلُّ مِمَّن يَدْعُو مِن دُونِ اللَّهِ مَن لَّا يَسْتَجِيبُ لَهُ إِلَىٰ يَوْمِ الْقِيَامَةِ وَهُمْ عَن دُعَائِهِمْ غَافِلُونَ",
      ]},
      47: { name: "سورة محمد", ayahs: [
        "الَّذِينَ كَفَرُوا وَصَدُّوا عَن سَبِيلِ اللَّهِ أَضَلَّ أَعْمَالَهُمْ",
        "وَالَّذِينَ آمَنُوا وَعَمِلُوا الصَّالِحَاتِ وَآمَنُوا بِمَا نُزِّلَ عَلَىٰ مُحَمَّدٍ وَهُوَ الْحَقُّ مِن رَّبِّهِمْ ۙ كَفَّرَ عَنْهُمْ سَيِّئَاتِهِمْ وَأَصْلَحَ بَالَهُمْ",
        "ذَٰلِكَ بِأَنَّ الَّذِينَ كَفَرُوا اتَّبَعُوا الْبَاطِلَ وَأَنَّ الَّذِينَ آمَنُوا اتَّبَعُوا الْحَقَّ مِن رَّبِّهِمْ ۚ كَذَٰلِكَ يَضْرِبُ اللَّهُ لِلنَّاسِ أَمْثَالَهُمْ",
      ]},
      48: { name: "سورة الفتح", ayahs: [
        "إِنَّا فَتَحْنَا لَكَ فَتْحًا مُّبِينًا",
        "لِّيَغْفِرَ لَكَ اللَّهُ مَا تَقَدَّمَ مِن ذَنبِكَ وَمَا تَأَخَّرَ وَيُتِمَّ نِعْمَتَهُ عَلَيْكَ وَيَهْدِيَكَ صِرَاطًا مُّسْتَقِيمًا",
        "وَيَنصُرَكَ اللَّهُ نَصْرًا عَزِيزًا",
        "هُوَ الَّذِي أَنزَلَ السَّكِينَةَ فِي قُلُوبِ الْمُؤْمِنِينَ لِيَزْدَادُوا إِيمَانًا مَّعَ إِيمَانِهِمْ ۗ وَلِلَّهِ جُنُودُ السَّمَاوَاتِ وَالْأَرْضِ ۚ وَكَانَ اللَّهُ عَلِيمًا حَكِيمًا",
      ]},
    }
  },
  27: {
    name: "الجزء 27",
    surahs: {
      51: { name: "سورة الذاريات", ayahs: [
        "وَالذَّارِيَاتِ ذَرْوًا",
        "فَالْحَامِلَاتِ وِقْرًا",
        "فَالْجَارِيَاتِ يُسْرًا",
        "فَالْمُقَسِّمَاتِ أَمْرًا",
        "إِنَّمَا تُوعَدُونَ لَصَادِقٌ",
        "وَإِنَّ الدِّينَ لَوَاقِعٌ",
        "وَالسَّمَاءِ ذَاتِ الْحُبُكِ",
      ]},
      52: { name: "سورة الطور", ayahs: [
        "وَالطُّورِ",
        "وَكِتَابٍ مَّسْطُورٍ",
        "فِي رَقٍّ مَّنشُورٍ",
        "وَالْبَيْتِ الْمَعْمُورِ",
        "وَالسَّقْفِ الْمَرْفُوعِ",
        "وَالْبَحْرِ الْمَسْجُورِ",
        "إِنَّ عَذَابَ رَبِّكَ لَوَاقِعٌ",
        "مَّا لَهُ مِن دَافِعٍ",
      ]},
      53: { name: "سورة النجم", ayahs: [
        "وَالنَّجْمِ إِذَا هَوَىٰ",
        "مَا ضَلَّ صَاحِبُكُمْ وَمَا غَوَىٰ",
        "وَمَا يَنطِقُ عَنِ الْهَوَىٰ",
        "إِنْ هُوَ إِلَّا وَحْيٌ يُوحَىٰ",
        "عَلَّمَهُ شَدِيدُ الْقُوَىٰ",
      ]},
    }
  },
  28: {
    name: "الجزء 28",
    surahs: {
      58: { name: "سورة المجادلة", ayahs: [
        "قَدْ سَمِعَ اللَّهُ قَوْلَ الَّتِي تُجَادِلُكَ فِي زَوْجِهَا وَتَشْتَكِي إِلَى اللَّهِ وَاللَّهُ يَسْمَعُ تَحَاوُرَكُمَا ۚ إِنَّ اللَّهَ سَمِيعٌ بَصِيرٌ",
        "الَّذِينَ يُظَاهِرُونَ مِنكُم مِّن نِّسَائِهِم مَّا هُنَّ أُمَّهَاتِهِمْ ۖ إِنْ أُمَّهَاتُهُمْ إِلَّا اللَّائِي وَلَدْنَهُمْ ۚ وَإِنَّهُمْ لَيَقُولُونَ مُنكَرًا مِّنَ الْقَوْلِ وَزُورًا ۚ وَإِنَّ اللَّهَ لَعَفُوٌّ غَفُورٌ",
      ]},
      59: { name: "سورة الحشر", ayahs: [
        "سَبَّحَ لِلَّهِ مَا فِي السَّمَاوَاتِ وَمَا فِي الْأَرْضِ ۖ وَهُوَ الْعَزِيزُ الْحَكِيمُ",
        "هُوَ اللَّهُ الَّذِي لَا إِلَٰهَ إِلَّا هُوَ ۖ عَالِمُ الْغَيْبِ وَالشَّهَادَةِ ۖ هُوَ الرَّحْمَٰنُ الرَّحِيمُ",
        "هُوَ اللَّهُ الَّذِي لَا إِلَٰهَ إِلَّا هُوَ الْمَلِكُ الْقُدُّوسُ السَّلَامُ الْمُؤْمِنُ الْمُهَيْمِنُ الْعَزِيزُ الْجَبَّارُ الْمُتَكَبِّرُ ۚ سُبْحَانَ اللَّهِ عَمَّا يُشْرِكُونَ",
        "هُوَ اللَّهُ الْخَالِقُ الْبَارِئُ الْمُصَوِّرُ ۖ لَهُ الْأَسْمَاءُ الْحُسْنَىٰ ۚ يُسَبِّحُ لَهُ مَا فِي السَّمَاوَاتِ وَالْأَرْضِ ۖ وَهُوَ الْعَزِيزُ الْحَكِيمُ",
      ]},
      60: { name: "سورة الممتحنة", ayahs: [
        "يَا أَيُّهَا الَّذِينَ آمَنُوا لَا تَتَّخِذُوا عَدُوِّي وَعَدُوَّكُمْ أَوْلِيَاءَ تُلْقُونَ إِلَيْهِم بِالْمَوَدَّةِ وَقَدْ كَفَرُوا بِمَا جَاءَكُم مِّنَ الْحَقِّ",
      ]},
    }
  },
  29: {
    name: "الجزء 29",
    surahs: {
      67: { name: "سورة الملك", ayahs: [
        "تَبَارَكَ الَّذِي بِيَدِهِ الْمُلْكُ وَهُوَ عَلَىٰ كُلِّ شَيْءٍ قَدِيرٌ",
        "الَّذِي خَلَقَ الْمَوْتَ وَالْحَيَاةَ لِيَبْلُوَكُمْ أَيُّكُمْ أَحْسَنُ عَمَلًا ۚ وَهُوَ الْعَزِيزُ الْغَفُورُ",
        "الَّذِي خَلَقَ سَبْعَ سَمَاوَاتٍ طِبَاقًا ۖ مَّا تَرَىٰ فِي خَلْقِ الرَّحْمَٰنِ مِن تَفَاوُتٍ ۖ فَارْجِعِ الْبَصَرَ هَلْ تَرَىٰ مِن فُطُورٍ",
        "ثُمَّ ارْجِعِ الْبَصَرَ كَرَّتَيْنِ يَنقَلِبْ إِلَيْكَ الْبَصَرُ خَاسِئًا وَهُوَ حَسِيرٌ",
        "وَلَقَدْ زَيَّنَّا السَّمَاءَ الدُّنْيَا بِمَصَابِيحَ وَجَعَلْنَاهَا رُجُومًا لِّلشَّيَاطِينِ ۖ وَأَعْتَدْنَا لَهُمْ عَذَابَ السَّعِيرِ",
      ]},
      68: { name: "سورة القلم", ayahs: [
        "ن ۚ وَالْقَلَمِ وَمَا يَسْطُرُونَ",
        "مَا أَنتَ بِنِعْمَةِ رَبِّكَ بِمَجْنُونٍ",
        "وَإِنَّ لَكَ لَأَجْرًا غَيْرَ مَمْنُونٍ",
        "وَإِنَّكَ لَعَلَىٰ خُلُقٍ عَظِيمٍ",
      ]},
      69: { name: "سورة الحاقة", ayahs: [
        "الْحَاقَّةُ",
        "مَا الْحَاقَّةُ",
        "وَمَا أَدْرَاكَ مَا الْحَاقَّةُ",
        "كَذَّبَتْ ثَمُودُ وَعَادٌ بِالْقَارِعَةِ",
      ]},
      70: { name: "سورة المعارج", ayahs: [
        "سَأَلَ سَائِلٌ بِعَذَابٍ وَاقِعٍ",
        "لِّلْكَافِرِينَ لَيْسَ لَهُ دَافِعٌ",
        "مِّنَ اللَّهِ ذِي الْمَعَارِجِ",
        "تَعْرُجُ الْمَلَائِكَةُ وَالرُّوحُ إِلَيْهِ فِي يَوْمٍ كَانَ مِقْدَارُهُ خَمْسِينَ أَلْفَ سَنَةٍ",
      ]},
    }
  },
  30: {
    name: "الجزء 30",
    surahs: {
      78: { name: "سورة النبأ", ayahs: [
        "عَمَّ يَتَسَاءَلُونَ",
        "عَنِ النَّبَإِ الْعَظِيمِ",
        "الَّذِي هُمْ فِيهِ مُخْتَلِفُونَ",
        "كَلَّا سَيَعْلَمُونَ",
        "ثُمَّ كَلَّا سَيَعْلَمُونَ",
        "أَلَمْ نَجْعَلِ الْأَرْضَ مِهَادًا",
        "وَالْجِبَالَ أَوْتَادًا",
        "وَخَلَقْنَاكُمْ أَزْوَاجًا",
        "وَجَعَلْنَا نَوْمَكُمْ سُبَاتًا",
        "وَجَعَلْنَا اللَّيْلَ لِبَاسًا",
        "وَجَعَلْنَا النَّهَارَ مَعَاشًا",
      ]},
      79: { name: "سورة النازعات", ayahs: [
        "وَالنَّازِعَاتِ غَرْقًا",
        "وَالنَّاشِطَاتِ نَشْطًا",
        "وَالسَّابِحَاتِ سَبْحًا",
        "فَالسَّابِقَاتِ سَبْقًا",
        "فَالْمُدَبِّرَاتِ أَمْرًا",
      ]},
      80: { name: "سورة عبس", ayahs: [
        "عَبَسَ وَتَوَلَّىٰ",
        "أَن جَاءَهُ الْأَعْمَىٰ",
        "وَمَا يُدْرِيكَ لَعَلَّهُ يَزَّكَّىٰ",
        "أَوْ يَذَّكَّرُ فَتَنفَعَهُ الذِّكْرَىٰ",
        "أَمَّا مَنِ اسْتَغْنَىٰ",
        "فَأَنتَ لَهُ تَصَدَّىٰ",
        "وَمَا عَلَيْكَ أَلَّا يَزَّكَّىٰ",
      ]},
      81: { name: "سورة التكوير", ayahs: [
        "إِذَا الشَّمْسُ كُوِّرَتْ",
        "وَإِذَا النُّجُومُ انكَدَرَتْ",
        "وَإِذَا الْجِبَالُ سُيِّرَتْ",
        "وَإِذَا الْعِشَارُ عُطِّلَتْ",
        "وَإِذَا الْوُحُوشُ حُشِرَتْ",
        "وَإِذَا الْبِحَارُ سُجِّرَتْ",
        "وَإِذَا النُّفُوسُ زُوِّجَتْ",
        "وَإِذَا الْمَوْءُودَةُ سُئِلَتْ",
      ]},
      82: { name: "سورة الانفطار", ayahs: [
        "إِذَا السَّمَاءُ انفَطَرَتْ",
        "وَإِذَا الْكَوَاكِبُ انتَثَرَتْ",
        "وَإِذَا الْبِحَارُ فُجِّرَتْ",
        "وَإِذَا الْقُبُورُ بُعْثِرَتْ",
        "عَلِمَتْ نَفْسٌ مَّا قَدَّمَتْ وَأَخَّرَتْ",
      ]},
      83: { name: "سورة المطففين", ayahs: [
        "وَيْلٌ لِّلْمُطَفِّفِينَ",
        "الَّذِينَ إِذَا اكْتَالُوا عَلَى النَّاسِ يَسْتَوْفُونَ",
        "وَإِذَا كَالُوهُمْ أَو وَّزَنُوهُمْ يُخْسِرُونَ",
      ]},
      84: { name: "سورة الانشقاق", ayahs: [
        "إِذَا السَّمَاءُ انشَقَّتْ",
        "وَأَذِنَتْ لِرَبِّهَا وَحُقَّتْ",
        "وَإِذَا الْأَرْضُ مُدَّتْ",
        "وَأَلْقَتْ مَا فِيهَا وَتَخَلَّتْ",
        "وَأَذِنَتْ لِرَبِّهَا وَحُقَّتْ",
        "يَا أَيُّهَا الْإِنسَانُ إِنَّكَ كَادِحٌ إِلَىٰ رَبِّكَ كَدْحًا فَمُلَاقِيهِ",
      ]},
      85: { name: "سورة البروج", ayahs: [
        "وَالسَّمَاءِ ذَاتِ الْبُرُوجِ",
        "وَالْيَوْمِ الْمَوْعُودِ",
        "وَشَاهِدٍ وَمَشْهُودٍ",
        "قُتِلَ أَصْحَابُ الْأُخْدُودِ",
      ]},
      86: { name: "سورة الطارق", ayahs: [
        "وَالسَّمَاءِ وَالطَّارِقِ",
        "وَمَا أَدْرَاكَ مَا الطَّارِقُ",
        "النَّجْمُ الثَّاقِبُ",
        "إِن كُلُّ نَفْسٍ لَّمَّا عَلَيْهَا حَافِظٌ",
      ]},
      87: { name: "سورة الأعلى", ayahs: [
        "سَبِّحِ اسْمَ رَبِّكَ الْأَعْلَى",
        "الَّذِي خَلَقَ فَسَوَّىٰ",
        "وَالَّذِي قَدَّرَ فَهَدَىٰ",
        "وَالَّذِي أَخْرَجَ الْمَرْعَىٰ",
        "فَجَعَلَهُ غُثَاءً أَحْوَىٰ",
        "سَنُقْرِئُكَ فَلَا تَنسَىٰ",
      ]},
      88: { name: "سورة الغاشية", ayahs: [
        "هَلْ أَتَاكَ حَدِيثُ الْغَاشِيَةِ",
        "وُجُوهٌ يَوْمَئِذٍ خَاشِعَةٌ",
        "عَامِلَةٌ نَّاصِبَةٌ",
        "تَصْلَىٰ نَارًا حَامِيَةً",
        "تُسْقَىٰ مِنْ عَيْنٍ آنِيَةٍ",
      ]},
      89: { name: "سورة الفجر", ayahs: [
        "وَالْفَجْرِ",
        "وَلَيَالٍ عَشْرٍ",
        "وَالشَّفْعِ وَالْوَتْرِ",
        "وَاللَّيْلِ إِذَا يَسْرِ",
        "هَلْ فِي ذَٰلِكَ قَسَمٌ لِّذِي حِجْرٍ",
      ]},
      90: { name: "سورة البلد", ayahs: [
        "لَا أُقْسِمُ بِهَٰذَا الْبَلَدِ",
        "وَأَنتَ حِلٌّ بِهَٰذَا الْبَلَدِ",
        "وَوَالِدٍ وَمَا وَلَدَ",
        "لَقَدْ خَلَقْنَا الْإِنسَانَ فِي كَبَدٍ",
      ]},
      91: { name: "سورة الشمس", ayahs: [
        "وَالشَّمْسِ وَضُحَاهَا",
        "وَالْقَمَرِ إِذَا تَلَاهَا",
        "وَالنَّهَارِ إِذَا جَلَّاهَا",
        "وَاللَّيْلِ إِذَا يَغْشَاهَا",
        "وَالسَّمَاءِ وَمَا بَنَاهَا",
        "وَالْأَرْضِ وَمَا طَحَاهَا",
        "وَنَفْسٍ وَمَا سَوَّاهَا",
        "فَأَلْهَمَهَا فُجُورَهَا وَتَقْوَاهَا",
        "قَدْ أَفْلَحَ مَن زَكَّاهَا",
        "وَقَدْ خَابَ مَن دَسَّاهَا",
      ]},
      92: { name: "سورة الليل", ayahs: [
        "وَاللَّيْلِ إِذَا يَغْشَىٰ",
        "وَالنَّهَارِ إِذَا تَجَلَّىٰ",
        "وَمَا خَلَقَ الذَّكَرَ وَالْأُنثَىٰ",
        "إِنَّ سَعْيَكُمْ لَشَتَّىٰ",
      ]},
      93: { name: "سورة الضحى", ayahs: [
        "وَالضُّحَىٰ",
        "وَاللَّيْلِ إِذَا سَجَىٰ",
        "مَا وَدَّعَكَ رَبُّكَ وَمَا قَلَىٰ",
        "وَلَلْآخِرَةُ خَيْرٌ لَّكَ مِنَ الْأُولَىٰ",
        "وَلَسَوْفَ يُعْطِيكَ رَبُّكَ فَتَرْضَىٰ",
      ]},
      94: { name: "سورة الشرح", ayahs: [
        "أَلَمْ نَشْرَحْ لَكَ صَدْرَكَ",
        "وَوَضَعْنَا عَنكَ وِزْرَكَ",
        "الَّذِي أَنقَضَ ظَهْرَكَ",
        "وَرَفَعْنَا لَكَ ذِكْرَكَ",
        "فَإِنَّ مَعَ الْعُسْرِ يُسْرًا",
        "إِنَّ مَعَ الْعُسْرِ يُسْرًا",
        "فَإِذَا فَرَغْتَ فَانصَبْ",
        "وَإِلَىٰ رَبِّكَ فَارْغَبْ",
      ]},
      95: { name: "سورة التين", ayahs: [
        "وَالتِّينِ وَالزَّيْتُونِ",
        "وَطُورِ سِينِينَ",
        "وَهَٰذَا الْبَلَدِ الْأَمِينِ",
        "لَقَدْ خَلَقْنَا الْإِنسَانَ فِي أَحْسَنِ تَقْوِيمٍ",
        "ثُمَّ رَدَدْنَاهُ أَسْفَلَ سَافِلِينَ",
      ]},
      96: { name: "سورة العلق", ayahs: [
        "اقْرَأْ بِاسْمِ رَبِّكَ الَّذِي خَلَقَ",
        "خَلَقَ الْإِنسَانَ مِنْ عَلَقٍ",
        "اقْرَأْ وَرَبُّكَ الْأَكْرَمُ",
        "الَّذِي عَلَّمَ بِالْقَلَمِ",
        "عَلَّمَ الْإِنسَانَ مَا لَمْ يَعْلَمْ",
      ]},
      97: { name: "سورة القدر", ayahs: [
        "إِنَّا أَنزَلْنَاهُ فِي لَيْلَةِ الْقَدْرِ",
        "وَمَا أَدْرَاكَ مَا لَيْلَةُ الْقَدْرِ",
        "لَيْلَةُ الْقَدْرِ خَيْرٌ مِّنْ أَلْفِ شَهْرٍ",
        "تَنَزَّلُ الْمَلَائِكَةُ وَالرُّوحُ فِيهَا بِإِذْنِ رَبِّهِم مِّن كُلِّ أَمْرٍ",
        "سَلَامٌ هِيَ حَتَّىٰ مَطْلَعِ الْفَجْرِ",
      ]},
      98: { name: "سورة البينة", ayahs: [
        "لَمْ يَكُنِ الَّذِينَ كَفَرُوا مِنْ أَهْلِ الْكِتَابِ وَالْمُشْرِكِينَ مُنفَكِّينَ حَتَّىٰ تَأْتِيَهُمُ الْبَيِّنَةُ",
        "رَسُولٌ مِّنَ اللَّهِ يَتْلُو صُحُفًا مُّطَهَّرَةً",
        "فِيهَا كُتُبٌ قَيِّمَةٌ",
      ]},
      99: { name: "سورة الزلزلة", ayahs: [
        "إِذَا زُلْزِلَتِ الْأَرْضُ زِلْزَالَهَا",
        "وَأَخْرَجَتِ الْأَرْضُ أَثْقَالَهَا",
        "وَقَالَ الْإِنسَانُ مَا لَهَا",
        "يَوْمَئِذٍ تُحَدِّثُ أَخْبَارَهَا",
        "بِأَنَّ رَبَّكَ أَوْحَىٰ لَهَا",
        "يَوْمَئِذٍ يَصْدُرُ النَّاسُ أَشْتَاتًا لِّيُرَوْا أَعْمَالَهُمْ",
        "فَمَن يَعْمَلْ مِثْقَالَ ذَرَّةٍ خَيْرًا يَرَهُ",
        "وَمَن يَعْمَلْ مِثْقَالَ ذَرَّةٍ شَرًّا يَرَهُ",
      ]},
      100: { name: "سورة العاديات", ayahs: [
        "وَالْعَادِيَاتِ ضَبْحًا",
        "فَالْمُورِيَاتِ قَدْحًا",
        "فَالْمُغِيرَاتِ صُبْحًا",
        "فَأَثَرْنَ بِهِ نَقْعًا",
        "فَوَسَطْنَ بِهِ جَمْعًا",
      ]},
      101: { name: "سورة القارعة", ayahs: [
        "الْقَارِعَةُ",
        "مَا الْقَارِعَةُ",
        "وَمَا أَدْرَاكَ مَا الْقَارِعَةُ",
        "يَوْمَ يَكُونُ النَّاسُ كَالْفَرَاشِ الْمَبْثُوثِ",
        "وَتَكُونُ الْجِبَالُ كَالْعِهْنِ الْمَنفُوشِ",
      ]},
      102: { name: "سورة التكاثر", ayahs: [
        "أَلْهَاكُمُ التَّكَاثُرُ",
        "حَتَّىٰ زُرْتُمُ الْمَقَابِرَ",
        "كَلَّا سَوْفَ تَعْلَمُونَ",
        "ثُمَّ كَلَّا سَوْفَ تَعْلَمُونَ",
        "كَلَّا لَوْ تَعْلَمُونَ عِلْمَ الْيَقِينِ",
        "لَتَرَوُنَّ الْجَحِيمَ",
        "ثُمَّ لَتَرَوُنَّهَا عَيْنَ الْيَقِينِ",
        "ثُمَّ لَتُسْأَلُنَّ يَوْمَئِذٍ عَنِ النَّعِيمِ",
      ]},
      103: { name: "سورة العصر", ayahs: [
        "وَالْعَصْرِ",
        "إِنَّ الْإِنسَانَ لَفِي خُسْرٍ",
        "إِلَّا الَّذِينَ آمَنُوا وَعَمِلُوا الصَّالِحَاتِ وَتَوَاصَوْا بِالْحَقِّ وَتَوَاصَوْا بِالصَّبْرِ",
      ]},
      104: { name: "سورة الهمزة", ayahs: [
        "وَيْلٌ لِّكُلِّ هُمَزَةٍ لُّمَزَةٍ",
        "الَّذِي جَمَعَ مَالًا وَعَدَّدَهُ",
        "يَحْسَبُ أَنَّ مَالَهُ أَخْلَدَهُ",
        "كَلَّا ۖ لَيُنبَذَنَّ فِي الْحُطَمَةِ",
        "وَمَا أَدْرَاكَ مَا الْحُطَمَةُ",
        "نَارُ اللَّهِ الْمُوقَدَةُ",
      ]},
      105: { name: "سورة الفيل", ayahs: [
        "أَلَمْ تَرَ كَيْفَ فَعَلَ رَبُّكَ بِأَصْحَابِ الْفِيلِ",
        "أَلَمْ يَجْعَلْ كَيْدَهُمْ فِي تَضْلِيلٍ",
        "وَأَرْسَلَ عَلَيْهِمْ طَيْرًا أَبَابِيلَ",
        "تَرْمِيهِم بِحِجَارَةٍ مِّن سِجِّيلٍ",
        "فَجَعَلَهُمْ كَعَصْفٍ مَّأْكُولٍ",
      ]},
      106: { name: "سورة قريش", ayahs: [
        "لِإِيلَافِ قُرَيْشٍ",
        "إِيلَافِهِمْ رِحْلَةَ الشِّتَاءِ وَالصَّيْفِ",
        "فَلْيَعْبُدُوا رَبَّ هَٰذَا الْبَيْتِ",
        "الَّذِي أَطْعَمَهُم مِّن جُوعٍ وَآمَنَهُم مِّنْ خَوْفٍ",
      ]},
      107: { name: "سورة الماعون", ayahs: [
        "أَرَأَيْتَ الَّذِي يُكَذِّبُ بِالدِّينِ",
        "فَذَٰلِكَ الَّذِي يَدُعُّ الْيَتِيمَ",
        "وَلَا يَحُضُّ عَلَىٰ طَعَامِ الْمِسْكِينِ",
        "فَوَيْلٌ لِّلْمُصَلِّينَ",
        "الَّذِينَ هُمْ عَن صَلَاتِهِمْ سَاهُونَ",
        "الَّذِينَ هُمْ يُرَاءُونَ",
        "وَيَمْنَعُونَ الْمَاعُونَ",
      ]},
      108: { name: "سورة الكوثر", ayahs: [
        "إِنَّا أَعْطَيْنَاكَ الْكَوْثَرَ",
        "فَصَلِّ لِرَبِّكَ وَانْحَرْ",
        "إِنَّ شَانِئَكَ هُوَ الْأَبْتَرُ",
      ]},
      109: { name: "سورة الكافرون", ayahs: [
        "قُلْ يَا أَيُّهَا الْكَافِرُونَ",
        "لَا أَعْبُدُ مَا تَعْبُدُونَ",
        "وَلَا أَنتُمْ عَابِدُونَ مَا أَعْبُدُ",
        "وَلَا أَنَا عَابِدٌ مَّا عَبَدتُّمْ",
        "وَلَا أَنتُمْ عَابِدُونَ مَا أَعْبُدُ",
        "لَكُمْ دِينُكُمْ وَلِيَ دِينِ",
      ]},
      110: { name: "سورة النصر", ayahs: [
        "إِذَا جَاءَ نَصْرُ اللَّهِ وَالْفَتْحُ",
        "وَرَأَيْتَ النَّاسَ يَدْخُلُونَ فِي دِينِ اللَّهِ أَفْوَاجًا",
        "فَسَبِّحْ بِحَمْدِ رَبِّكَ وَاسْتَغْفِرْهُ ۚ إِنَّهُ كَانَ تَوَّابًا",
      ]},
      111: { name: "سورة المسد", ayahs: [
        "تَبَّتْ يَدَا أَبِي لَهَبٍ وَتَبَّ",
        "مَا أَغْنَىٰ عَنْهُ مَالُهُ وَمَا كَسَبَ",
        "سَيَصْلَىٰ نَارًا ذَاتَ لَهَبٍ",
        "وَامْرَأَتُهُ حَمَّالَةَ الْحَطَبِ",
        "فِي جِيدِهَا حَبْلٌ مِّن مَّسَدٍ",
      ]},
      112: { name: "سورة الإخلاص", ayahs: [
        "قُلْ هُوَ اللَّهُ أَحَدٌ",
        "اللَّهُ الصَّمَدُ",
        "لَمْ يَلِدْ وَلَمْ يُولَدْ",
        "وَلَمْ يَكُن لَّهُ كُفُوًا أَحَدٌ",
      ]},
      113: { name: "سورة الفلق", ayahs: [
        "قُلْ أَعُوذُ بِرَبِّ الْفَلَقِ",
        "مِن شَرِّ مَا خَلَقَ",
        "وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ",
        "وَمِن شَرِّ النَّفَّاثَاتِ فِي الْعُقَدِ",
        "وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ",
      ]},
      114: { name: "سورة الناس", ayahs: [
        "قُلْ أَعُوذُ بِرَبِّ النَّاسِ",
        "مَلِكِ النَّاسِ",
        "إِلَٰهِ النَّاسِ",
        "مِن شَرِّ الْوَسْوَاسِ الْخَنَّاسِ",
        "الَّذِي يُوَسْوِسُ فِي صُدُورِ النَّاسِ",
        "مِنَ الْجِنَّةِ وَالنَّاسِ",
      ]},
    }
  }
};

/* ═══════════════════════════════════════════
   STATE
═══════════════════════════════════════════ */
let currentJuz    = null;
let currentSurah  = null;
let ayahList      = [];
let currentIndex  = 0;
let scoreCorrect  = 0;
let scoreWrong    = 0;
let answered      = false;
let shuffled      = false;

/* ═══════════════════════════════════════════
   HELPERS
═══════════════════════════════════════════ */
function normalizeArabic(text) {
  return text
    // حذف التشكيل وعلامات الوقف القرآنية
    .replace(/[\u064B-\u065F\u0610-\u061A\u06D6-\u06ED]/g, '')
    // توحيد كل أشكال الألف (أ إ آ ٱ ا) → ا
    .replace(/[\u0621\u0622\u0623\u0624\u0625\u0626\u0671]/g, '\u0627')
    // واو بهمزة → واو
    .replace(/\u0624/g, '\u0648')
    // ياء بهمزة → ياء
    .replace(/\u0626/g, '\u064A')
    // تاء مربوطة → هاء
    .replace(/\u0629/g, '\u0647')
    // ألف مقصورة → ياء
    .replace(/\u0649/g, '\u064A')
    // حذف الهمزة المستقلة ء
    .replace(/\u0621/g, '')
    // حذف الشدة المتبقية
    .replace(/\u0651/g, '')
    // مسافات متعددة
    .replace(/\s+/g, ' ')
    .trim();
}

/* ═══════════════════════════════════════════
   UI BUILDERS
═══════════════════════════════════════════ */
function onJuzChange() {
  const juz = parseInt(document.getElementById('juzSelect').value);
  const surahSel = document.getElementById('surahSelect');
  surahSel.innerHTML = '<option value="">— اختر السورة —</option>';

  if (!juz || !QURAN_DATA[juz]) { surahSel.disabled = true; return; }

  currentJuz = juz;
  const surahs = QURAN_DATA[juz].surahs;
  Object.entries(surahs).forEach(([num, s]) => {
    const opt = document.createElement('option');
    opt.value = num;
    opt.textContent = s.name;
    surahSel.appendChild(opt);
  });
  surahSel.disabled = false;
  resetDisplay();
}

function onSurahChange() {
  const num = parseInt(document.getElementById('surahSelect').value);
  if (!num) { resetDisplay(); return; }
  currentSurah = num;
  ayahList = QURAN_DATA[currentJuz].surahs[num].ayahs.map((text, i) => ({ text, index: i }));
  shuffled = false;
  currentIndex = 0;
  scoreCorrect = 0;
  scoreWrong   = 0;
  updateScoreBoard();
  loadAyah();
  document.getElementById('userInput').disabled = false;
  document.getElementById('checkBtn').disabled  = false;
  document.getElementById('nextBtn').disabled   = false;
  document.getElementById('prevBtn').disabled   = false;
}

/* ═══════════════════════════════════════════
   DISPLAY
═══════════════════════════════════════════ */
function loadAyah() {
  answered = false;
  stopRecording();
  const ayah = ayahList[currentIndex];
  const surahName = QURAN_DATA[currentJuz].surahs[currentSurah].name;

  document.getElementById('ayahMeta').innerHTML =
    `<span>${surahName}</span><span>الآية ${ayah.index + 1}</span><span>${currentIndex + 1} / ${ayahList.length}</span>`;
  document.getElementById('ayahDisplay').textContent = '؟';
  document.getElementById('hintBtn').style.display = 'inline-block';

  const ta = document.getElementById('userInput');
  ta.value = '';
  ta.className = '';
  ta.disabled = false;
  ta.focus();

  const vt = document.getElementById('voiceTranscript');
  vt.textContent = '…';
  vt.className = 'voice-transcript';
  vt.dataset.raw = '';
  document.getElementById('micStatus').textContent = 'اضغط الميكروفون وانطق الآية';
  document.getElementById('micStatus').className = 'mic-status';

  document.getElementById('feedback').className = 'feedback';
  document.getElementById('inputWrap').className = 'input-wrap';
  updateProgress();
}

function showHint() {
  const ayah = ayahList[currentIndex];
  const words = ayah.text.split(' ');
  const hint  = words.slice(0, Math.min(3, words.length)).join(' ') + '…';
  document.getElementById('ayahDisplay').textContent = hint;
}

function resetDisplay() {
  currentSurah = null; ayahList = []; currentIndex = 0;
  stopRecording();
  document.getElementById('ayahMeta').innerHTML = '<span>اختر جزءاً وسورة للبدء</span>';
  document.getElementById('ayahDisplay').textContent = '✦';
  document.getElementById('hintBtn').style.display = 'none';
  document.getElementById('userInput').value = '';
  document.getElementById('userInput').disabled = true;
  document.getElementById('checkBtn').disabled  = true;
  document.getElementById('nextBtn').disabled   = true;
  document.getElementById('prevBtn').disabled   = true;
  document.getElementById('feedback').className = 'feedback';
  document.getElementById('inputWrap').className = 'input-wrap';
  const vt = document.getElementById('voiceTranscript');
  vt.textContent = '…'; vt.className = 'voice-transcript'; vt.dataset.raw = '';
  document.getElementById('micStatus').textContent = 'اضغط الميكروفون وانطق الآية';
  document.getElementById('micStatus').className = 'mic-status';
  updateProgress();
}

/* ═══════════════════════════════════════════
   MODE SWITCHING
═══════════════════════════════════════════ */
let currentMode = 'text'; // 'text' | 'voice'

function switchMode(mode) {
  currentMode = mode;
  document.getElementById('tabText').classList.toggle('active',  mode === 'text');
  document.getElementById('tabVoice').classList.toggle('active', mode === 'voice');
  document.getElementById('textMode').style.display  = mode === 'text'  ? 'block' : 'none';
  document.getElementById('voiceMode').classList.toggle('active', mode === 'voice');
  document.getElementById('feedback').className = 'feedback';
  document.getElementById('inputWrap').className = 'input-wrap';
  if (mode === 'voice') {
    document.getElementById('voiceTranscript').textContent = '…';
    document.getElementById('voiceTranscript').className = 'voice-transcript';
    document.getElementById('micStatus').textContent = 'اضغط الميكروفون وانطق الآية';
    document.getElementById('micStatus').className = 'mic-status';
    if (!('webkitSpeechRecognition' in window) && !('SpeechRecognition' in window)) {
      document.getElementById('noSupportMsg').style.display = 'block';
    }
  }
  if (mode === 'text') stopRecording();
  resetFeedback();
}

/* ═══════════════════════════════════════════
   CHECK ANSWER  (text + voice)
═══════════════════════════════════════════ */
const WORD_THRESHOLD = 0.75; // كلمة تعتبر صح لو تشابهها >= 75%

function checkAnswer() {
  if (!ayahList.length || answered) return;

  let userRaw = '';
  if (currentMode === 'text') {
    userRaw = document.getElementById('userInput').value.trim();
  } else {
    userRaw = document.getElementById('voiceTranscript').dataset.raw || '';
  }

  if (!userRaw) return;
  answered = true;

  const correct  = ayahList[currentIndex].text;
  const userNorm = normalizeArabic(userRaw);
  const corNorm  = normalizeArabic(correct);

  // حساب التشابه على مستوى الكلمات
  const result   = wordLevelResult(userNorm, corNorm);
  const isCorrect = result.pct >= 80;

  const fb = document.getElementById('feedback');
  const iw = document.getElementById('inputWrap');
  document.getElementById('ayahDisplay').textContent = correct;

  if (currentMode === 'text') {
    const ta = document.getElementById('userInput');
    ta.className = isCorrect ? 'correct-input' : 'wrong-input';
  } else {
    const vt = document.getElementById('voiceTranscript');
    vt.className = 'voice-transcript ' + (isCorrect ? 'correct-input' : 'wrong-input');
    vt.innerHTML = result.html;
  }

  if (isCorrect) {
    scoreCorrect++;
    iw.className = 'input-wrap correct';
    fb.className = 'feedback correct';
    fb.innerHTML = result.pct === 100
      ? '✓ ممتاز! الإجابة صحيحة تماماً 🌟'
      : `✓ صحيح — نسبة التشابه ${result.pct}% 👍`;
  } else {
    scoreWrong++;
    iw.className = 'input-wrap wrong';
    fb.className = 'feedback wrong';
    fb.innerHTML = `✗ يوجد خطأ — نسبة التشابه ${result.pct}%<div class="correct-answer">الصحيح: ${correct}</div>`;
  }

  updateScoreBoard();
}

/* ── Levenshtein distance بين كلمتين ── */
function levenshtein(a, b) {
  const m = a.length, n = b.length;
  const dp = Array.from({length: m+1}, (_, i) => [i, ...Array(n).fill(0)]);
  for (let j = 0; j <= n; j++) dp[0][j] = j;
  for (let i = 1; i <= m; i++)
    for (let j = 1; j <= n; j++)
      dp[i][j] = a[i-1] === b[j-1]
        ? dp[i-1][j-1]
        : 1 + Math.min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]);
  return dp[m][n];
}

/* ── تشابه كلمتين كنسبة 0-1 ── */
function wordSim(a, b) {
  if (!a && !b) return 1;
  if (!a || !b) return 0;
  const maxLen = Math.max(a.length, b.length);
  return 1 - levenshtein(a, b) / maxLen;
}

/* ── مقارنة كلمة بكلمة وإرجاع html + نسبة ── */
function wordLevelResult(userNorm, corNorm) {
  const uWords = userNorm.split(' ');
  const cWords = corNorm.split(' ');
  const maxLen = Math.max(uWords.length, cWords.length);

  let goodCount = 0;
  let html = '';

  for (let i = 0; i < maxLen; i++) {
    const u = uWords[i] || '';
    const c = cWords[i] || '';
    const sim = wordSim(u, c);

    if (!u) {
      // كلمة ناقصة
      html += `<span class="word-miss">[${c}] </span>`;
    } else if (sim >= WORD_THRESHOLD) {
      // كلمة صح (تشابه كافي)
      goodCount++;
      html += `<span class="word-ok">${u} </span>`;
    } else {
      // كلمة غلط
      html += `<span class="word-bad" title="الصحيح: ${c}">${u} </span>`;
    }
  }

  const pct = Math.round((goodCount / maxLen) * 100);
  return { pct, html };
}

/* ── Simple similarity % (للتوافق) ── */
function similarityPct(a, b) {
  return wordLevelResult(a, b).pct;
}

/* ═══════════════════════════════════════════
   SPEECH RECOGNITION
═══════════════════════════════════════════ */
let recognition = null;
let isRecording = false;

function initRecognition() {
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!SR) return null;
  const r = new SR();
  r.lang = 'ar-SA';
  r.continuous = false;
  r.interimResults = true;
  r.maxAlternatives = 1;

  r.onstart = () => {
    isRecording = true;
    document.getElementById('micBtn').classList.add('recording');
    document.getElementById('micBtn').textContent = '⏹️';
    document.getElementById('micStatus').textContent = '🔴 جارٍ التسجيل… انطق الآية';
    document.getElementById('micStatus').className = 'mic-status listening';
    document.getElementById('voiceTranscript').textContent = '…';
    document.getElementById('voiceTranscript').dataset.raw = '';
  };

  r.onresult = (e) => {
    let interim = '', final = '';
    for (let i = e.resultIndex; i < e.results.length; i++) {
      const t = e.results[i][0].transcript;
      if (e.results[i].isFinal) final += t;
      else interim += t;
    }
    const display = final || interim;
    document.getElementById('voiceTranscript').textContent = display;
    if (final) {
      document.getElementById('voiceTranscript').dataset.raw = final.trim();
      document.getElementById('micStatus').textContent = '✅ تم التسجيل — اضغط "تحقق"';
      document.getElementById('micStatus').className = 'mic-status got-text';
    }
  };

  r.onerror = (e) => {
    stopRecording();
    const msgs = {
      'not-allowed':  '⚠️ لم يُسمح بالوصول للميكروفون',
      'no-speech':    'لم يُسمع صوت، حاول مجدداً',
      'network':      'خطأ في الشبكة',
    };
    document.getElementById('micStatus').textContent = msgs[e.error] || 'حدث خطأ، حاول مجدداً';
    document.getElementById('micStatus').className = 'mic-status';
  };

  r.onend = () => { stopRecording(); };
  return r;
}

function toggleRecording() {
  if (!ayahList.length) return;
  if (isRecording) { recognition && recognition.stop(); return; }

  recognition = initRecognition();
  if (!recognition) {
    document.getElementById('noSupportMsg').style.display = 'block'; return;
  }
  answered = false;
  document.getElementById('feedback').className = 'feedback';
  document.getElementById('inputWrap').className = 'input-wrap';
  document.getElementById('voiceTranscript').className = 'voice-transcript';
  recognition.start();
}

function stopRecording() {
  isRecording = false;
  const btn = document.getElementById('micBtn');
  if (btn) { btn.classList.remove('recording'); btn.textContent = '🎙️'; }
}

/* ═══════════════════════════════════════════
   NAVIGATION
═══════════════════════════════════════════ */
function nextAyah() {
  if (!ayahList.length) return;
  if (currentIndex < ayahList.length - 1) { currentIndex++; loadAyah(); }
}
function prevAyah() {
  if (!ayahList.length) return;
  if (currentIndex > 0) { currentIndex--; loadAyah(); }
}
function handleKey(e) {
  if (e.key === 'Enter' && e.shiftKey) { e.preventDefault(); checkAnswer(); }
}
function resetFeedback() {
  if (!answered) {
    document.getElementById('feedback').className = 'feedback';
    document.getElementById('inputWrap').className = 'input-wrap';
    document.getElementById('userInput').className = '';
    const vt = document.getElementById('voiceTranscript');
    vt.className = 'voice-transcript';
  }
}

/* ═══════════════════════════════════════════
   SHUFFLE
═══════════════════════════════════════════ */
function shuffleMode() {
  if (!ayahList.length) return;
  for (let i = ayahList.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [ayahList[i], ayahList[j]] = [ayahList[j], ayahList[i]];
  }
  shuffled = true;
  currentIndex = 0;
  loadAyah();
}

/* ═══════════════════════════════════════════
   SCORE / PROGRESS
═══════════════════════════════════════════ */
function updateScoreBoard() {
  document.getElementById('scoreCorrect').textContent = scoreCorrect;
  document.getElementById('scoreWrong').textContent   = scoreWrong;
  document.getElementById('scoreTotal').textContent   = scoreCorrect + scoreWrong;
}
function updateProgress() {
  const total = ayahList.length;
  const done  = currentIndex;
  const pct   = total ? Math.round((done / total) * 100) : 0;
  document.getElementById('progressFill').style.width = pct + '%';
  document.getElementById('progressCount').textContent = `${done} / ${total}`;
}

/* ═══════════════════════════════════════════
   SPLASH → APP
═══════════════════════════════════════════ */
function startApp() {
  const splash = document.getElementById('splash');
  splash.classList.add('hiding');
  setTimeout(() => { splash.style.display = 'none'; }, 600);
}
</script>
</body>
</html>
