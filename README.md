
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <meta name="apple-mobile-web-app-title" content="HappyOS v6.3">
  <title>HappyOS v6.3</title>
  <style>
    :root {
      --bg1: #070d19;
      --bg2: #064e3b;
      --accent: #22c55e;
      --glass: rgba(255, 255, 255, 0.12);
      --glass-strong: #0a1222;
      --border: rgba(255, 255, 255, 0.18);
      --text: #f8fafc;
      --muted: #cbd5e1;
      --dim: 0;
    }
    body.theme-green  { --bg2: #064e3b; --accent: #22c55e; }
    body.theme-red    { --bg2: #7f1d1d; --accent: #f43f5e; }
    body.theme-gold   { --bg2: #78350f; --accent: #facc15; }
    body.theme-cyan   { --bg2: #0c4a6e; --accent: #38bdf8; }
    body.theme-violet { --bg2: #4c1d95; --accent: #a78bfa; }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      -webkit-tap-highlight-color: transparent;
      touch-action: manipulation;
      user-select: none;
      -webkit-user-select: none;
    }
    textarea, input, select {
      user-select: text;
      -webkit-user-select: text;
      touch-action: auto;
    }
    html, body {
      width: 100%;
      height: 100%;
      min-height: 100%;
      margin: 0;
      padding: 0;
      overflow: hidden;
      background: radial-gradient(circle at 20% 15%, var(--bg2), var(--bg1) 72%);
      color: var(--text);
    }
    .phone {
      width: 100%;
      height: 100%;
      background: rgba(15, 23, 42, 0.96);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      position: relative;
    }
    .screen-dim {
      position: absolute;
      inset: 0;
      background: rgba(2, 6, 23, var(--dim));
      pointer-events: none;
      z-index: 55;
    }
    .lock-screen {
      position: absolute;
      inset: 0;
      z-index: 65;
      background: radial-gradient(circle at 50% 20%, var(--bg2), #020617 82%);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: center;
      padding: 28px 20px calc(24px + env(safe-area-inset-bottom));
      text-align: center;
      transition: opacity 0.2s ease, transform 0.2s ease;
    }
    .lock-screen.unlocked {
      opacity: 0;
      transform: translateY(-16px);
      pointer-events: none;
    }
    .lock-time {
      font-size: clamp(2.8rem, 9vw, 4.6rem);
      font-weight: 800;
      line-height: 1.05;
      font-variant-numeric: tabular-nums;
    }
    .lock-date {
      font-size: 1rem;
      color: var(--muted);
      margin-top: 6px;
    }
    .unlock-btn {
      width: min(320px, 92%);
      padding: 14px 20px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--accent);
      color: #07111a;
      font-weight: 900;
      font-size: 1rem;
      cursor: pointer;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.4);
    }
    .status-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 16px;
      font-size: 0.85rem;
      font-weight: 700;
      z-index: 50;
      background: rgba(2, 6, 23, 0.55);
      flex-shrink: 0;
    }
    .cc-trigger {
      border: 1px solid var(--border);
      background: var(--glass);
      color: var(--text);
      border-radius: 999px;
      padding: 5px 12px;
      font-size: 0.78rem;
      font-weight: 800;
      cursor: pointer;
    }
    .cc-backdrop {
      position: absolute;
      inset: 0;
      background: rgba(2, 6, 23, 0.68);
      z-index: 58;
      display: flex;
      flex-direction: column;
      justify-content: flex-start;
      padding: 54px 14px 14px;
      overflow-y: auto;
    }
    .cc-panel {
      width: min(560px, 100%);
      margin: 0 auto;
      background: rgba(15, 23, 42, 0.98);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .cc-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }
    .cc-tile {
      border: 1px solid var(--border);
      background: var(--glass);
      color: var(--text);
      border-radius: 16px;
      padding: 12px 6px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
      font-weight: 800;
      font-size: 0.8rem;
      cursor: pointer;
    }
    .cc-tile.active {
      background: var(--accent);
      color: #07111a;
      border-color: transparent;
    }
    .home {
      flex: 1;
      min-height: 0;
      padding: 12px 16px 8px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
    }
    .widget {
      width: min(820px, 100%);
      margin: 0 auto;
      background: var(--glass);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 12px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-shrink: 0;
    }
    .widget-time {
      font-size: clamp(1.7rem, 4.5vw, 2.3rem);
      font-weight: 800;
      line-height: 1;
      font-variant-numeric: tabular-nums;
    }
    .widget-sub {
      font-size: 0.82rem;
      color: var(--muted);
      margin-top: 3px;
    }
    .pages {
      width: min(820px, 100%);
      margin: 0 auto;
      display: flex;
      overflow-x: auto;
      scroll-snap-type: x mandatory;
      scrollbar-width: none;
      gap: 12px;
      flex: 1;
      min-height: 0;
    }
    .pages::-webkit-scrollbar { display: none; }
    .page {
      flex: 0 0 100%;
      min-width: 100%;
      scroll-snap-align: start;
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      grid-auto-rows: max-content;
      gap: 14px 10px;
      align-content: start;
    }
    @media (min-width: 700px) {
      .page { grid-template-columns: repeat(6, minmax(0, 1fr)); }
    }
    .app-icon-btn {
      background: none;
      border: none;
      color: var(--text);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 5px;
      cursor: pointer;
      padding: 0;
    }
    .icon-box {
      width: 60px;
      height: 60px;
      border-radius: 17px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 1.7rem;
      border: 1px solid rgba(255, 255, 255, 0.2);
    }
    .app-label { font-size: 0.76rem; font-weight: 600; text-align: center; }
    .dots { display: flex; justify-content: center; gap: 8px; flex-shrink: 0; }
    .dot { width: 8px; height: 8px; border-radius: 999px; background: rgba(255,255,255,0.35); border: none; padding: 0; cursor: pointer; }
    .dot.active { width: 20px; background: var(--accent); }
    .dock {
      width: min(560px, calc(100% - 24px));
      margin: 0 auto calc(10px + env(safe-area-inset-bottom));
      padding: 9px 10px;
      border-radius: 24px;
      background: rgba(30, 41, 59, 0.94);
      border: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      flex-shrink: 0;
    }
    .dock .icon-box { width: 52px; height: 52px; margin: 0 auto; border-radius: 15px; font-size: 1.5rem; }
    .app-view {
      position: absolute;
      inset: 0;
      background: var(--glass-strong);
      display: flex;
      flex-direction: column;
      z-index: 40;
      overflow: hidden;
    }
    .hidden { display: none !important; }
    .app-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 16px;
      background: #0f172a;
      border-bottom: 1px solid var(--border);
      font-weight: 800;
      flex-shrink: 0;
    }
    .close-btn {
      border: 1px solid var(--border);
      background: var(--glass);
      color: var(--text);
      border-radius: 999px;
      padding: 6px 14px;
      font-weight: 700;
      cursor: pointer;
    }
    .app-content {
      flex: 1;
      min-height: 0;
      width: min(860px, 100%);
      margin: 0 auto;
      padding: 14px;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .bottom-close-bar {
      width: 100%;
      padding: 10px 14px calc(12px + env(safe-area-inset-bottom));
      background: #0f172a;
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: center;
      flex-shrink: 0;
    }
    .bottom-close-btn {
      width: min(360px, 95%);
      height: 46px;
      border-radius: 999px;
      border: none;
      background: var(--accent);
      color: #07111a;
      font-size: 0.96rem;
      font-weight: 900;
      cursor: pointer;
    }
    textarea, input, select {
      width: 100%;
      border-radius: 13px;
      border: 1px solid var(--border);
      background: #020617;
      color: var(--text);
      padding: 11px;
      font-size: 0.94rem;
      outline: none;
    }
    textarea { min-height: 140px; resize: none; }
    .btn {
      padding: 10px 12px;
      border-radius: 13px;
      border: 1px solid var(--border);
      background: var(--glass);
      color: var(--text);
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
      text-align: center;
      font-size: 0.88rem;
    }
    .btn.accent { background: var(--accent); color: #07111a; border: none; }
    .row { display: flex; gap: 8px; flex-wrap: wrap; }
    .row > * { flex: 1; min-width: 72px; }
    .stat-card, .section-box {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 11px 13px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .stat-card { flex-direction: row; justify-content: space-between; align-items: center; }
    .browser-frame { width: 100%; height: 360px; border-radius: 14px; border: 1px solid var(--border); background: #020617; }
    video#camVideo { width: 100%; height: 300px; border-radius: 14px; background: #020617; object-fit: cover; }
    .shots { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; }
    .shots img { width: 100%; aspect-ratio: 1; object-fit: cover; border-radius: 10px; }
    canvas#qrCanvas { width: 180px; height: 180px; margin: 0 auto; background: #fff; border-radius: 12px; display: block; }
    .torch-overlay { position: fixed; inset: 0; background: #fff; z-index: 999; display: flex; flex-direction: column; justify-content: center; align-items: center; color: #020617; gap: 14px; }
    .toast { position: absolute; bottom: 76px; left: 50%; transform: translateX(-50%); background: #020617; border: 1px solid var(--accent); color: var(--text); padding: 7px 14px; border-radius: 999px; font-size: 0.84rem; font-weight: 700; z-index: 80; pointer-events: none; }
  </style>
</head>
<body class="theme-green">
  <div class="torch-overlay hidden" id="torchOverlay">
    <div style="font-size:1.9rem;font-weight:900;">🔦 إضاءة الفلاش</div>
    <button type="button" class="btn accent" id="torchOffBtn">إطفاء الفلاش</button>
  </div>

  <div class="phone">
    <div class="screen-dim" id="screenDim"></div>
    <div class="toast hidden" id="toast"></div>

    <section class="lock-screen" id="lockScreen">
      <div>
        <div style="font-size:0.95rem;color:var(--muted);margin-bottom:8px;">🔒 HappyOS v6.3</div>
        <div class="lock-time" id="lockTime">--:--</div>
        <div class="lock-date" id="lockDate">...</div>
      </div>
      <div style="width:100%;display:flex;flex-direction:column;align-items:center;gap:10px;">
        <div style="font-size:0.9rem;color:var(--muted);" id="lockGreeting">أهلاً مرتضى</div>
        <button type="button" class="unlock-btn" id="unlockBtn">فتح القفل ↑</button>
      </div>
    </section>

    <div class="status-bar">
      <span id="statusTime">--:--</span>
      <div style="display:flex;align-items:center;gap:8px;">
        <button type="button" class="cc-trigger" id="ccToggle">التحكم</button>
        <span id="lockMini" style="cursor:pointer;">🔒</span>
      </div>
    </div>

    <div class="cc-backdrop hidden" id="ccBackdrop">
      <div class="cc-panel">
        <div style="display:flex;justify-content:space-between;align-items:center;font-weight:800;">
          <span>⚡ مركز التحكم</span>
          <button type="button" class="close-btn" id="ccClose">إغلاق</button>
        </div>
        <div class="cc-grid">
          <button type="button" class="cc-tile" id="ccFlash"><span>🔦</span><span>الفلاش</span></button>
          <button type="button" class="cc-tile" id="ccSound"><span>🔊</span><span>الصوت</span></button>
          <button type="button" class="cc-tile" id="ccDnd"><span>🌙</span><span>عدم الإزعاج</span></button>
          <button type="button" class="cc-tile" data-cc-open="camera"><span>📷</span><span>الكاميرا</span></button>
          <button type="button" class="cc-tile" data-cc-open="ai"><span>🤖</span><span>Iraq AI</span></button>
          <button type="button" class="cc-tile" data-cc-open="tiktok"><span>🎵</span><span>تيك توك</span></button>
        </div>
        <div class="section-box">
          <div style="display:flex;justify-content:space-between;font-size:0.82rem;font-weight:700;">
            <span>تعتيم الشاشة</span><span id="dimVal">0%</span>
          </div>
          <input type="range" id="dimSlider" min="0" max="65" value="0">
        </div>
        <div class="row">
          <button type="button" class="btn" data-theme="theme-green">🟢</button>
          <button type="button" class="btn" data-theme="theme-cyan">🔵</button>
          <button type="button" class="btn" data-theme="theme-violet">🟣</button>
          <button type="button" class="btn" data-theme="theme-gold">🟡</button>
          <button type="button" class="btn" data-theme="theme-red">🔴</button>
        </div>
      </div>
    </div>

    <main class="home">
      <div class="widget">
        <div>
          <div class="widget-time" id="widgetTime">--:--</div>
          <div class="widget-sub" id="widgetDate">HappyOS v6.3</div>
        </div>
        <div style="text-align:left;">
          <div style="font-weight:800;" id="ownerLabel">مرتضى</div>
          <div class="widget-sub">ملء المساحة • 16 أداة</div>
        </div>
      </div>

      <div class="pages" id="pages">
        <div class="page">
          <button type="button" class="app-icon-btn" data-open="browser"><div class="icon-box" style="background:linear-gradient(135deg,#0ea5e9,#2563eb);">🌐</div><span class="app-label">المتصفح</span></button>
          <button type="button" class="app-icon-btn" data-open="ai"><div class="icon-box" style="background:linear-gradient(135deg,#06b6d4,#1d4ed8);">🤖</div><span class="app-label">Iraq AI</span></button>
          <button type="button" class="app-icon-btn" data-open="youtube"><div class="icon-box" style="background:linear-gradient(135deg,#ef4444,#991b1b);">▶️</div><span class="app-label">يوتيوب</span></button>
          <button type="button" class="app-icon-btn" data-open="tiktok"><div class="icon-box" style="background:linear-gradient(135deg,#111827,#ec4899);">🎵</div><span class="app-label">تيك توك</span></button>
          <button type="button" class="app-icon-btn" data-open="hub"><div class="icon-box" style="background:linear-gradient(135deg,#6366f1,#4338ca);">🎮</div><span class="app-label">الألعاب</span></button>
          <button type="button" class="app-icon-btn" data-open="camera"><div class="icon-box" style="background:linear-gradient(135deg,#475569,#1e293b);">📷</div><span class="app-label">الكاميرا</span></button>
          <button type="button" class="app-icon-btn" data-open="flash"><div class="icon-box" style="background:linear-gradient(135deg,#eab308,#854d0e);">🔦</div><span class="app-label">الفلاش</span></button>
          <button type="button" class="app-icon-btn" data-open="physics"><div class="icon-box" style="background:linear-gradient(135deg,#10b981,#065f46);">⚛️</div><span class="app-label">الفيزياء</span></button>
          <button type="button" class="app-icon-btn" data-open="fractions"><div class="icon-box" style="background:linear-gradient(135deg,#3b82f6,#1e40af);">➗</div><span class="app-label">الكسور</span></button>
          <button type="button" class="app-icon-btn" data-open="notes"><div class="icon-box" style="background:linear-gradient(135deg,#f59e0b,#d97706);">📝</div><span class="app-label">المفكرة</span></button>
          <button type="button" class="app-icon-btn" data-open="todo"><div class="icon-box" style="background:linear-gradient(135deg,#16a34a,#047857);">✅</div><span class="app-label">المهام</span></button>
          <button type="button" class="app-icon-btn" data-open="settings"><div class="icon-box" style="background:linear-gradient(135deg,#64748b,#334155);">⚙️</div><span class="app-label">الإعدادات</span></button>
        </div>
        <div class="page">
          <button type="button" class="app-icon-btn" data-open="calc"><div class="icon-box" style="background:linear-gradient(135deg,#334155,#0f172a);">🧮</div><span class="app-label">الحاسبة</span></button>
          <button type="button" class="app-icon-btn" data-open="qr"><div class="icon-box" style="background:linear-gradient(135deg,#14b8a6,#134e4a);">🧾</div><span class="app-label">مولّد QR</span></button>
          <button type="button" class="app-icon-btn" data-open="clip"><div class="icon-box" style="background:linear-gradient(135deg,#a855f7,#581c87);">📋</div><span class="app-label">الحافظة</span></button>
          <button type="button" class="app-icon-btn" data-open="timer"><div class="icon-box" style="background:linear-gradient(135deg,#e11d48,#9f1239);">⏱️</div><span class="app-label">المؤقت</span></button>
          <button type="button" class="app-icon-btn" data-open="touchtest"><div class="icon-box" style="background:linear-gradient(135deg,#f97316,#9a3412);">⚡</div><span class="app-label">فحص اللمس</span></button>
          <button type="button" class="app-icon-btn" data-open="sysmon"><div class="icon-box" style="background:linear-gradient(135deg,#06b6d4,#164e63);">📊</div><span class="app-label">النظام</span></button>
        </div>
      </div>
      <div class="dots">
        <button type="button" class="dot active" data-page="0"></button>
        <button type="button" class="dot" data-page="1"></button>
      </div>
    </main>

    <nav class="dock">
      <button type="button" class="app-icon-btn" data-open="ai"><div class="icon-box" style="background:linear-gradient(135deg,#06b6d4,#1d4ed8);">🤖</div></button>
      <button type="button" class="app-icon-btn" data-open="tiktok"><div class="icon-box" style="background:linear-gradient(135deg,#111827,#ec4899);">🎵</div></button>
      <button type="button" class="app-icon-btn" data-open="camera"><div class="icon-box" style="background:linear-gradient(135deg,#475569,#1e293b);">📷</div></button>
      <button type="button" class="app-icon-btn" data-open="hub"><div class="icon-box" style="background:linear-gradient(135deg,#6366f1,#4338ca);">🎮</div></button>
    </nav>

    <section class="app-view hidden" id="appView">
      <div class="app-header">
        <span id="appTitle">تطبيق</span>
        <button type="button" class="close-btn" id="closeApp">إغلاق</button>
      </div>
      <div class="app-content" id="appContent">
        <div id="view-browser" class="app-screen hidden">
          <div class="row">
            <input type="url" id="urlInput" value="https://mumu66223-ship-it.github.io/Mtrus-ai/">
            <button type="button" class="btn accent" id="goUrl" style="flex:0 0 auto;">اذهب</button>
          </div>
          <div class="row">
            <button type="button" class="btn" data-url="https://mumu66223-ship-it.github.io/Mtrus-ai/">الألعاب</button>
            <button type="button" class="btn" data-url="https://mumu66223-ship-it.github.io/Iraq-ai/">Iraq AI</button>
            <a class="btn" id="extLink" href="https://mumu66223-ship-it.github.io/Mtrus-ai/" target="_blank" rel="noopener">فتح خارجي</a>
          </div>
          <iframe id="webFrame" class="browser-frame" src="about:blank"></iframe>
        </div>
        <div id="view-ai" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>النظام</span><b>Iraq AI</b></div>
          <a class="btn accent" href="https://mumu66223-ship-it.github.io/Iraq-ai/" target="_blank" rel="noopener">فتح Iraq AI</a>
          <button type="button" class="btn" id="copyAiUrl">نسخ رابط Iraq AI</button>
        </div>
        <div id="view-youtube" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>التطبيق</span><b>YouTube</b></div>
          <button type="button" class="btn accent" id="openYtApp">فتح تطبيق يوتيوب</button>
        </div>
        <div id="view-tiktok" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>التطبيق</span><b>TikTok</b></div>
          <button type="button" class="btn accent" id="openTtApp">فتح تطبيق تيك توك</button>
        </div>
        <div id="view-hub" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>المركز</span><b>Mtrus AI Games</b></div>
          <a class="btn accent" href="https://mumu66223-ship-it.github.io/Mtrus-ai/" target="_blank" rel="noopener">فتح مركز الألعاب</a>
        </div>
        <div id="view-camera" class="app-screen hidden">
          <video id="camVideo" autoplay playsinline muted></video>
          <div class="row">
            <button type="button" class="btn accent" id="camStartBtn">تشغيل الكاميرا</button>
            <button type="button" class="btn" id="camSwitchBtn">تبديل العدسة</button>
            <button type="button" class="btn" id="camSnapBtn">التقاط</button>
          </div>
          <p id="camStatus" style="color:var(--muted);font-size:0.85rem;"></p>
          <div class="shots" id="camShots"></div>
        </div>
        <div id="view-flash" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>الحالة</span><b id="flashStatus">مطفأ</b></div>
          <button type="button" class="btn accent" id="flashToggleBtn">تشغيل / إطفاء الفلاش</button>
        </div>
        <div id="view-physics" class="app-screen hidden">
          <div class="section-box">
            <b>الضغط (P = F / A)</b>
            <div class="row"><input type="number" id="phF" placeholder="القوة F"><input type="number" id="phA" placeholder="المساحة A"></div>
            <button type="button" class="btn accent" id="phCalcP">احسب الضغط</button>
            <div class="stat-card"><span>الضغط</span><b id="phOutP">-- Pa</b></div>
          </div>
          <div class="section-box">
            <b>الكثافة (ρ = m / V)</b>
            <div class="row"><input type="number" id="phM" placeholder="الكتلة m"><input type="number" id="phV" placeholder="الحجم V"></div>
            <button type="button" class="btn" id="phCalcD">احسب الكثافة</button>
            <div class="stat-card"><span>الكثافة</span><b id="phOutD">-- kg/m³</b></div>
          </div>
        </div>
        <div id="view-fractions" class="app-screen hidden">
          <div class="section-box">
            <div class="row"><input type="number" id="frN1" placeholder="بسط 1"><input type="number" id="frD1" placeholder="مقام 1"></div>
            <div class="row"><input type="number" id="frN2" placeholder="بسط 2"><input type="number" id="frD2" placeholder="مقام 2"></div>
            <select id="frOp">
              <option value="add">جمع (+)</option><option value="sub">طرح (-)</option>
              <option value="mul">ضرب (×)</option><option value="div">قسمة (÷)</option>
              <option value="cmp">مقارنة</option>
            </select>
            <button type="button" class="btn accent" id="frCalcBtn">احسب وبسّط</button>
            <div class="stat-card"><span>النتيجة</span><b id="frOut">--</b></div>
          </div>
        </div>
        <div id="view-notes" class="app-screen hidden">
          <textarea id="notesArea" placeholder="اكتب ملاحظاتك..."></textarea>
          <div class="row">
            <button type="button" class="btn accent" id="saveNotes">حفظ</button>
            <button type="button" class="btn" id="clearNotes">مسح</button>
          </div>
        </div>
        <div id="view-todo" class="app-screen hidden">
          <div class="row"><input type="text" id="todoInput" placeholder="أضف مهمة..."><button type="button" class="btn accent" id="addTodo" style="flex:0 0 auto;">إضافة</button></div>
          <div id="todoList" style="display:flex;flex-direction:column;gap:7px;"></div>
        </div>
        <div id="view-calc" class="app-screen hidden">
          <div id="calcDisp" style="background:#020617;border:1px solid var(--border);border-radius:14px;padding:12px;font-size:1.6rem;text-align:left;direction:ltr;">0</div>
          <div id="calcGrid" style="display:grid;grid-template-columns:repeat(4,1fr);gap:7px;"></div>
        </div>
        <div id="view-qr" class="app-screen hidden">
          <input type="text" id="qrText" placeholder="نص أو رابط...">
          <button type="button" class="btn accent" id="qrGen">توليد رمز</button>
          <canvas id="qrCanvas" width="180" height="180"></canvas>
        </div>
        <div id="view-clip" class="app-screen hidden">
          <textarea id="clipArea" placeholder="الحافظة..."></textarea>
          <button type="button" class="btn accent" id="clipSave">حفظ</button>
        </div>
        <div id="view-timer" class="app-screen hidden" style="text-align:center;">
          <div style="font-size:2.6rem;font-weight:800;" id="timerDisp">00:00</div>
          <div class="row">
            <button type="button" class="btn accent" id="timerStart">ابدأ / إيقاف</button>
            <button type="button" class="btn" id="timerReset">تصفير</button>
          </div>
        </div>
        <div id="view-touchtest" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>النقرات</span><b id="ttCount">0</b><span>أفضل زمن</span><b id="ttBest">-- ms</b></div>
          <button type="button" class="btn accent" id="ttZone" style="height:160px;font-size:1.2rem;">اضغط هنا</button>
        </div>
        <div id="view-sysmon" class="app-screen hidden">
          <div class="stat-card"><span>الاتصال</span><b id="sysNet">--</b></div>
          <div class="stat-card"><span>التخزين</span><b id="sysStore">--</b></div>
        </div>
        <div id="view-settings" class="app-screen hidden">
          <input type="text" id="nameInput" placeholder="مرتضى">
          <div class="row">
            <button type="button" class="btn" data-theme="theme-green">🟢</button>
            <button type="button" class="btn" data-theme="theme-cyan">🔵</button>
            <button type="button" class="btn" data-theme="theme-violet">🟣</button>
            <button type="button" class="btn" data-theme="theme-gold">🟡</button>
            <button type="button" class="btn" data-theme="theme-red">🔴</button>
          </div>
          <button type="button" class="btn accent" id="saveSettings">حفظ</button>
        </div>
      </div>
      <div class="bottom-close-bar">
        <button type="button" class="bottom-close-btn" id="bottomCloseBtn">✕ إغلاق التطبيق</button>
      </div>
    </section>
  </div>

  <script>
    (function () {
      const GAMES_URL = "https://mumu66223-ship-it.github.io/Mtrus-ai/";
      const AI_URL = "https://mumu66223-ship-it.github.io/Iraq-ai/";
      const byId = (id) => document.getElementById(id);
      const titles = { browser:"المتصفح", ai:"Iraq AI", youtube:"يوتيوب", tiktok:"تيك توك", hub:"الألعاب", camera:"الكاميرا", flash:"الفلاش", physics:"الفيزياء", fractions:"الكسور", notes:"المفكرة", todo:"المهام", calc:"الحاسبة", qr:"QR", clip:"الحافظة", timer:"المؤقت", touchtest:"فحص اللمس", sysmon:"النظام", settings:"الإعدادات" };

      let soundOn = localStorage.getItem("happy_sound") !== "off";
      let dndOn = localStorage.getItem("happy_dnd") === "on";
      let audioCtx = null, toastTimer = null;
      const showToast = (msg) => { const el = byId("toast"); el.textContent = msg; el.classList.remove("hidden"); clearTimeout(toastTimer); toastTimer = setTimeout(() => el.classList.add("hidden"), 1700); };
      const beep = (f = 520, ms = 35) => { if (!soundOn || dndOn) return; try { if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)(); const o = audioCtx.createOscillator(), g = audioCtx.createGain(); o.frequency.value = f; g.gain.value = 0.04; o.connect(g); g.connect(audioCtx.destination); o.start(); o.stop(audioCtx.currentTime + ms / 1000); } catch {} };

      byId("unlockBtn").addEventListener("click", () => { beep(660, 45); byId("lockScreen").classList.add("unlocked"); });
      byId("lockMini").addEventListener("click", () => { beep(380, 40); byId("lockScreen").classList.remove("unlocked"); });

      function syncClock() {
        const now = new Date();
        const hm = now.toLocaleTimeString("ar-IQ", { hour: "2-digit", minute: "2-digit" });
        const dt = now.toLocaleDateString("ar-IQ", { weekday: "long", month: "short", day: "numeric" });
        byId("statusTime").textContent = hm; byId("widgetTime").textContent = hm; byId("lockTime").textContent = hm;
        byId("widgetDate").textContent = dt; byId("lockDate").textContent = dt;
      }
      syncClock(); setInterval(syncClock, 15000);

      const openExt = (scheme, web) => { const t = Date.now(); window.location.href = scheme; setTimeout(() => { if (Date.now() - t < 1800) window.open(web, "_blank", "noopener"); }, 900); };
      byId("openYtApp").addEventListener("click", () => openExt("vnd.youtube://", "https://www.youtube.com"));
      byId("openTtApp").addEventListener("click", () => openExt("snssdk1233://", "https://www.tiktok.com"));
      byId("copyAiUrl").addEventListener("click", async () => { try { await navigator.clipboard.writeText(AI_URL); showToast("تم النسخ"); } catch {} });

      const loadUrl = (u) => { const c = /^https?:\/\//i.test(u) ? u : "https://" + u; byId("urlInput").value = c; byId("extLink").href = c; byId("webFrame").src = c; };
      byId("goUrl").addEventListener("click", () => loadUrl(byId("urlInput").value.trim() || GAMES_URL));
      document.querySelectorAll("[data-url]").forEach((b) => b.addEventListener("click", () => loadUrl(b.getAttribute("data-url"))));

      let camStream = null, facing = "environment";
      const videoEl = byId("camVideo");
      const stopCam = () => { if (camStream) { camStream.getTracks().forEach((t) => t.stop()); camStream = null; } videoEl.srcObject = null; };
      async function startCam() {
        if (!navigator.mediaDevices?.getUserMedia) { byId("camStatus").textContent = "الكاميرا غير مدعومة."; return; }
        stopCam();
        try { camStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: facing }, audio: false }); videoEl.srcObject = camStream; byId("camStatus").textContent = "الكاميرا شغالة."; }
        catch { byId("camStatus").textContent = "تم رفض الإذن."; }
      }
      byId("camStartBtn").addEventListener("click", startCam);
      byId("camSwitchBtn").addEventListener("click", () => { facing = facing === "environment" ? "user" : "environment"; startCam(); });
      byId("camSnapBtn").addEventListener("click", () => { if (!camStream) return; const c = document.createElement("canvas"); c.width = videoEl.videoWidth || 640; c.height = videoEl.videoHeight || 480; c.getContext("2d").drawImage(videoEl, 0, 0, c.width, c.height); const img = document.createElement("img"); img.src = c.toDataURL("image/jpeg", 0.85); byId("camShots").prepend(img); showToast("تم الالتقاط"); });

      let torchTrack = null, flashOn = false;
      async function toggleFlash() {
        flashOn = !flashOn; let hw = false;
        try { if (!torchTrack && navigator.mediaDevices?.getUserMedia) { const s = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "environment" } }); torchTrack = s.getVideoTracks()[0]; } if (torchTrack?.applyConstraints) { await torchTrack.applyConstraints({ advanced: [{ torch: flashOn }] }); hw = true; } } catch {}
        if (!hw) byId("torchOverlay").classList.toggle("hidden", !flashOn);
        byId("flashStatus").textContent = flashOn ? (hw ? "شغال (فلاش)" : "شغال (شاشة)") : "مطفأ";
        byId("ccFlash").classList.toggle("active", flashOn);
        if (!flashOn && torchTrack) { torchTrack.stop(); torchTrack = null; }
      }
      byId("flashToggleBtn").addEventListener("click", toggleFlash);
      byId("torchOffBtn").addEventListener("click", () => { if (flashOn) toggleFlash(); });
      byId("ccFlash").addEventListener("click", toggleFlash);

      const cc = byId("ccBackdrop");
      const syncCc = () => { byId("ccSound").classList.toggle("active", soundOn && !dndOn); byId("ccDnd").classList.toggle("active", dndOn); byId("ccFlash").classList.toggle("active", flashOn); };
      byId("ccToggle").addEventListener("click", () => { syncCc(); cc.classList.toggle("hidden"); });
      byId("ccClose").addEventListener("click", () => cc.classList.add("hidden"));
      byId("ccSound").addEventListener("click", () => { soundOn = !soundOn; localStorage.setItem("happy_sound", soundOn ? "on" : "off"); syncCc(); });
      byId("ccDnd").addEventListener("click", () => { dndOn = !dndOn; localStorage.setItem("happy_dnd", dndOn ? "on" : "off"); syncCc(); });
      document.querySelectorAll("[data-cc-open]").forEach((b) => b.addEventListener("click", () => { cc.classList.add("hidden"); openView(b.getAttribute("data-cc-open")); }));
      byId("dimSlider").addEventListener("input", (e) => { const v = Number(e.target.value); document.documentElement.style.setProperty("--dim", String(v / 100)); byId("dimVal").textContent = v + "%"; });

      function openView(name) {
        beep(520, 25);
        document.querySelectorAll(".app-screen").forEach((el) => el.classList.add("hidden"));
        byId("view-" + name)?.classList.remove("hidden");
        byId("appTitle").textContent = titles[name] || "HappyOS";
        byId("appView").classList.remove("hidden");
        if (name === "sysmon") {
          byId("sysNet").textContent = navigator.onLine ? "متصل" : "أوفلاين";
          let bytes = 0; for (let i = 0; i < localStorage.length; i++) { const k = localStorage.key(i); bytes += (k.length + (localStorage.getItem(k) || "").length) * 2; }
          byId("sysStore").textContent = (bytes / 1024).toFixed(1) + " KB";
        }
      }
      const closeView = () => { stopCam(); byId("appView").classList.add("hidden"); };
      document.querySelectorAll("[data-open]").forEach((b) => b.addEventListener("click", () => openView(b.getAttribute("data-open"))));
      byId("closeApp").addEventListener("click", closeView);
      byId("bottomCloseBtn").addEventListener("click", closeView);

      const pagesEl = byId("pages"), dots = document.querySelectorAll(".dot");
      pagesEl.addEventListener("scroll", () => { const idx = Math.round(Math.abs(pagesEl.scrollLeft) / Math.max(pagesEl.clientWidth, 1)); dots.forEach((d, i) => d.classList.toggle("active", i === idx)); }, { passive: true });
      dots.forEach((d) => d.addEventListener("click", () => pagesEl.scrollTo({ left: Number(d.getAttribute("data-page")) * pagesEl.clientWidth, behavior: "smooth" })));

      byId("phCalcP").addEventListener("click", () => { const f = +byId("phF").value, a = +byId("phA").value; byId("phOutP").textContent = (!a || Number.isNaN(f)) ? "خطأ" : (f / a).toFixed(2) + " Pa"; });
      byId("phCalcD").addEventListener("click", () => { const m = +byId("phM").value, v = +byId("phV").value; byId("phOutD").textContent = (!v || Number.isNaN(m)) ? "خطأ" : (m / v).toFixed(2) + " kg/m³"; });

      const gcd = (a, b) => { a = Math.abs(a); b = Math.abs(b); while (b) [a, b] = [b, a % b]; return a || 1; };
      byId("frCalcBtn").addEventListener("click", () => {
        const n1 = +byId("frN1").value, d1 = +byId("frD1").value, n2 = +byId("frN2").value, d2 = +byId("frD2").value, op = byId("frOp").value;
        if (!d1 || !d2) { byId("frOut").textContent = "خطأ"; return; }
        if (op === "cmp") { byId("frOut").textContent = n1 * d2 > n2 * d1 ? "الأول أكبر" : n1 * d2 < n2 * d1 ? "الثاني أكبر" : "متساويان"; return; }
        let rn = 0, rd = 1;
        if (op === "add") { rn = n1 * d2 + n2 * d1; rd = d1 * d2; }
        if (op === "sub") { rn = n1 * d2 - n2 * d1; rd = d1 * d2; }
        if (op === "mul") { rn = n1 * n2; rd = d1 * d2; }
        if (op === "div") { if (!n2) { byId("frOut").textContent = "خطأ"; return; } rn = n1 * d2; rd = d1 * n2; }
        const g = gcd(rn, rd); rn /= g; rd /= g;
        byId("frOut").textContent = rd === 1 ? String(rn) : `${rn}/${rd}`;
      });

      const notesArea = byId("notesArea"); notesArea.value = localStorage.getItem("happy_phone_notes") || "";
      byId("saveNotes").addEventListener("click", () => { localStorage.setItem("happy_phone_notes", notesArea.value); showToast("تم الحفظ"); });
      byId("clearNotes").addEventListener("click", () => { notesArea.value = ""; localStorage.removeItem("happy_phone_notes"); });

      let todos = []; try { todos = JSON.parse(localStorage.getItem("happy_phone_todos") || "[]"); } catch {}
      const renderTodos = () => { const list = byId("todoList"); list.innerHTML = ""; todos.forEach((t, i) => { const b = document.createElement("button"); b.type = "button"; b.className = "btn"; b.style.textDecoration = t.done ? "line-through" : "none"; b.textContent = (t.done ? "✓ " : "○ ") + t.text; b.onclick = () => { todos[i].done = !todos[i].done; localStorage.setItem("happy_phone_todos", JSON.stringify(todos)); renderTodos(); }; list.appendChild(b); }); };
      byId("addTodo").addEventListener("click", () => { const v = byId("todoInput").value.trim(); if (!v) return; todos.unshift({ text: v, done: false }); localStorage.setItem("happy_phone_todos", JSON.stringify(todos)); byId("todoInput").value = ""; renderTodos(); });
      renderTodos();

      let expr = ""; const cg = byId("calcGrid");
      ["7","8","9","/","4","5","6","*","1","2","3","-","C","0","=","+"].forEach((k) => { const b = document.createElement("button"); b.type = "button"; b.className = "btn" + (k === "=" ? " accent" : ""); b.textContent = k; b.onclick = () => { if (k === "C") { expr = ""; byId("calcDisp").textContent = "0"; return; } if (k === "=") { try { if (!/^[0-9+\-*/().\s]+$/.test(expr)) return; expr = String(Function('"use strict";return (' + expr + ')')()); byId("calcDisp").textContent = expr; } catch { byId("calcDisp").textContent = "خطأ"; expr = ""; } return; } expr += k; byId("calcDisp").textContent = expr; }; cg.appendChild(b); });

      const drawQr = (txt) => { const c = byId("qrCanvas"), ctx = c.getContext("2d"), n = 21, cell = c.width / n; ctx.fillStyle = "#fff"; ctx.fillRect(0,0,c.width,c.height); ctx.fillStyle = "#020617"; let h = 2166136261; for (let i = 0; i < txt.length; i++) { h ^= txt.charCodeAt(i); h = Math.imul(h, 16777619); } for (let r = 0; r < n; r++) for (let col = 0; col < n; col++) if (((h >>> ((r*n+col)%31))^(r*7+col*13))&1) ctx.fillRect(col*cell,r*cell,cell,cell); };
      byId("qrGen").addEventListener("click", () => drawQr(byId("qrText").value.trim() || AI_URL)); drawQr(AI_URL);

      byId("clipArea").value = localStorage.getItem("happy_clip") || "";
      byId("clipSave").addEventListener("click", () => { localStorage.setItem("happy_clip", byId("clipArea").value); showToast("تم الحفظ"); });

      let sec = 0, tInt = null;
      byId("timerStart").addEventListener("click", () => { if (tInt) { clearInterval(tInt); tInt = null; return; } tInt = setInterval(() => { sec++; byId("timerDisp").textContent = String(Math.floor(sec/60)).padStart(2,"0")+":"+String(sec%60).padStart(2,"0"); }, 1000); });
      byId("timerReset").addEventListener("click", () => { clearInterval(tInt); tInt = null; sec = 0; byId("timerDisp").textContent = "00:00"; });

      let ttc = 0, ttl = 0, ttb = 0;
      byId("ttZone").addEventListener("pointerdown", () => { const now = performance.now(); if (ttl) { const d = Math.round(now - ttl); if (!ttb || d < ttb) ttb = d; byId("ttBest").textContent = ttb + " ms"; } ttl = now; ttc++; byId("ttCount").textContent = String(ttc); });

      const themes = ["theme-green","theme-red","theme-gold","theme-cyan","theme-violet"];
      let th = localStorage.getItem("happy_phone_theme") || "theme-green";
      const applyTh = (t) => { th = themes.includes(t) ? t : "theme-green"; document.body.classList.remove(...themes); document.body.classList.add(th); localStorage.setItem("happy_phone_theme", th); };
      applyTh(th); syncCc();
      const nm = localStorage.getItem("happy_phone_name") || "مرتضى"; byId("nameInput").value = nm; byId("ownerLabel").textContent = nm; byId("lockGreeting").textContent = "أهلاً " + nm;
      document.querySelectorAll("[data-theme]").forEach((b) => b.addEventListener("click", () => applyTh(b.getAttribute("data-theme"))));
      byId("saveSettings").addEventListener("click", () => { const n = byId("nameInput").value.trim() || "مرتضى"; localStorage.setItem("happy_phone_name", n); byId("ownerLabel").textContent = n; byId("lockGreeting").textContent = "أهلاً " + n; showToast("تم الحفظ"); });
    })();
  </script>
</body>
</html>
