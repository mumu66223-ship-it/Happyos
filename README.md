<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <meta name="apple-mobile-web-app-title" content="HappyOS v6.3">
  <link rel="manifest" href="./manifest.json?v=63">
  <link rel="icon" type="image/png" sizes="192x192" href="./icon.png?v=63">
  <link rel="apple-touch-icon" sizes="180x180" href="./icon.png?v=63">
  <title>HappyOS v6.3</title>
  <style>
    :root {
      --bg1: #070d19;
      --bg2: #064e3b;
      --accent: #22c55e;
      --glass: rgba(255, 255, 255, 0.11);
      --glass-strong: #0a1222;
      --border: rgba(255, 255, 255, 0.16);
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
      width: 100vw;
      height: 100dvh;
      margin: 0;
      padding: 0;
      overflow: hidden;
      background: radial-gradient(circle at 20% 15%, var(--bg2), var(--bg1) 72%);
      color: var(--text);
    }
    .phone {
      width: 100vw;
      height: 100dvh;
      background: rgba(15, 23, 42, 0.96);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      position: relative;
      contain: layout style paint;
    }
    .screen-dim {
      position: absolute;
      inset: 0;
      background: rgba(2, 6, 23, var(--dim));
      pointer-events: none;
      z-index: 55;
      transition: background 0.2s ease;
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
      padding: calc(64px + env(safe-area-inset-top)) 24px calc(36px + env(safe-area-inset-bottom));
      text-align: center;
      transition: opacity 0.2s ease, transform 0.2s ease;
    }
    .lock-screen.unlocked {
      opacity: 0;
      transform: translateY(-18px);
      pointer-events: none;
    }
    .lock-time {
      font-size: clamp(3.4rem, 10vw, 5.2rem);
      font-weight: 800;
      line-height: 1;
      font-variant-numeric: tabular-nums;
    }
    .lock-date {
      font-size: 1.05rem;
      color: var(--muted);
      margin-top: 8px;
    }
    .unlock-btn {
      width: 100%;
      max-width: 300px;
      padding: 15px 22px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.18);
      color: var(--text);
      font-weight: 800;
      font-size: 1.05rem;
      cursor: pointer;
    }
    .status-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: calc(10px + env(safe-area-inset-top)) 20px 8px;
      font-size: 0.85rem;
      font-weight: 700;
      z-index: 50;
      position: relative;
      background: rgba(2, 6, 23, 0.45);
      backdrop-filter: blur(8px);
    }
    .cc-trigger {
      border: 1px solid var(--border);
      background: var(--glass);
      color: var(--text);
      border-radius: 999px;
      padding: 5px 12px;
      font-size: 0.76rem;
      font-weight: 800;
      cursor: pointer;
    }
    .cc-backdrop {
      position: absolute;
      inset: 0;
      background: rgba(2, 6, 23, 0.65);
      z-index: 58;
      display: flex;
      flex-direction: column;
      justify-content: flex-start;
      padding: calc(56px + env(safe-area-inset-top)) 16px 16px;
    }
    .cc-panel {
      width: min(560px, 100%);
      margin: 0 auto;
      background: rgba(15, 23, 42, 0.98);
      border: 1px solid var(--border);
      border-radius: 26px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.65);
    }
    .cc-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }
    .cc-tile {
      border: 1px solid var(--border);
      background: var(--glass);
      color: var(--text);
      border-radius: 18px;
      padding: 14px 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 5px;
      font-weight: 800;
      font-size: 0.82rem;
      cursor: pointer;
    }
    .cc-tile.active {
      background: var(--accent);
      color: #07111a;
      border-color: transparent;
    }
    .home {
      flex: 1;
      padding: 14px 18px 10px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: none;
    }
    .home::-webkit-scrollbar { display: none; }
    .widget {
      width: min(760px, 100%);
      margin: 0 auto;
      background: var(--glass);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 14px 18px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .widget-time {
      font-size: clamp(1.9rem, 5vw, 2.5rem);
      font-weight: 800;
      line-height: 1;
      font-variant-numeric: tabular-nums;
    }
    .widget-sub {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 4px;
    }
    .pages {
      width: min(760px, 100%);
      margin: 0 auto;
      display: flex;
      overflow-x: auto;
      scroll-snap-type: x mandatory;
      scrollbar-width: none;
      gap: 14px;
      flex: 1;
    }
    .pages::-webkit-scrollbar { display: none; }
    .page {
      flex: 0 0 100%;
      min-width: 100%;
      max-width: 100%;
      scroll-snap-align: start;
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      grid-auto-rows: max-content;
      gap: 18px 12px;
      align-content: start;
      content-visibility: auto;
    }
    @media (min-width: 700px) {
      .page {
        grid-template-columns: repeat(6, minmax(0, 1fr));
      }
    }
    .app-icon-btn {
      background: none;
      border: none;
      color: var(--text);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
      cursor: pointer;
      padding: 0;
    }
    .icon-box {
      width: 64px;
      height: 64px;
      border-radius: 18px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 1.8rem;
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.32);
      border: 1px solid rgba(255, 255, 255, 0.2);
    }
    .app-label {
      font-size: 0.78rem;
      font-weight: 600;
      text-align: center;
      line-height: 1.15;
    }
    .dots {
      display: flex;
      justify-content: center;
      gap: 8px;
      padding-bottom: 4px;
    }
    .dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.35);
      border: none;
      padding: 0;
      cursor: pointer;
    }
    .dot.active {
      width: 20px;
      background: var(--accent);
    }
    .dock {
      width: min(560px, calc(100% - 24px));
      margin: 0 auto calc(12px + env(safe-area-inset-bottom));
      padding: 10px 12px;
      border-radius: 28px;
      background: rgba(30, 41, 59, 0.92);
      border: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }
    .dock .icon-box {
      width: 56px;
      height: 56px;
      margin: 0 auto;
      border-radius: 16px;
      font-size: 1.6rem;
    }
    .app-view {
      position: absolute;
      inset: 0;
      background: var(--glass-strong);
      display: flex;
      flex-direction: column;
      z-index: 30;
      contain: layout style;
    }
    .hidden { display: none !important; }
    .app-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: calc(18px + env(safe-area-inset-top)) 18px 14px;
      background: #0f172a;
      border-bottom: 1px solid var(--border);
      font-weight: 800;
      font-size: 1.05rem;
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
      width: min(860px, 100%);
      margin: 0 auto;
      padding: 16px 16px 96px;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      display: flex;
      flex-direction: column;
      gap: 12px;
      background: var(--glass-strong);
    }
    .bottom-close-bar {
      position: sticky;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 45;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 12px 16px calc(14px + env(safe-area-inset-bottom));
      background: linear-gradient(to top, rgba(2, 6, 23, 0.96) 65%, rgba(2, 6, 23, 0));
      flex-shrink: 0;
    }
    .bottom-close-btn {
      width: min(360px, 94%);
      height: 48px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.22);
      background: var(--accent);
      color: #07111a;
      font-size: 0.98rem;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 0 10px 26px rgba(0, 0, 0, 0.45);
    }
    textarea, input, select {
      width: 100%;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: #020617;
      color: var(--text);
      padding: 12px;
      font-size: 0.95rem;
      outline: none;
    }
    textarea {
      min-height: 150px;
      resize: none;
      line-height: 1.6;
    }
    .btn {
      padding: 11px 12px;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: var(--glass);
      color: var(--text);
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
      text-align: center;
      font-size: 0.88rem;
    }
    .btn.accent {
      background: var(--accent);
      color: #07111a;
      border: none;
    }
    .row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }
    .row > * {
      flex: 1;
      min-width: 72px;
    }
    .stat-card {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
      display: flex;
      justify-content: space-between;
      font-size: 0.9rem;
    }
    .section-box {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .browser-frame {
      width: 100%;
      height: min(460px, 52dvh);
      border-radius: 16px;
      border: 1px solid var(--border);
      background: #020617;
    }
    video#camVideo {
      width: 100%;
      height: min(420px, 48dvh);
      border-radius: 16px;
      background: #020617;
      border: 1px solid var(--border);
      object-fit: cover;
    }
    .shots {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }
    .shots img {
      width: 100%;
      aspect-ratio: 1;
      object-fit: cover;
      border-radius: 10px;
      border: 1px solid var(--border);
    }
    canvas#qrCanvas {
      width: 190px;
      height: 190px;
      margin: 0 auto;
      background: #ffffff;
      border-radius: 14px;
      display: block;
    }
    .torch-overlay {
      position: fixed;
      inset: 0;
      background: #ffffff;
      z-index: 999;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      color: #020617;
      gap: 14px;
    }
    .toast {
      position: absolute;
      bottom: 84px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(2, 6, 23, 0.94);
      border: 1px solid var(--accent);
      color: var(--text);
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
      z-index: 80;
      pointer-events: none;
      white-space: nowrap;
    }
  </style>
</head>
<body class="theme-green">
  <div class="torch-overlay hidden" id="torchOverlay">
    <div style="font-size:2rem;font-weight:900;">🔦 إضاءة الفلاش</div>
    <button type="button" class="btn accent" id="torchOffBtn">إطفاء الفلاش</button>
  </div>

  <div class="phone">
    <div class="screen-dim" id="screenDim"></div>
    <div class="toast hidden" id="toast"></div>

    <section class="lock-screen" id="lockScreen">
      <div>
        <div style="font-size:0.95rem;color:var(--muted);margin-bottom:10px;">🔒 HappyOS v6.3 Full HD</div>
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
            <span>تعتيم الشاشة</span>
            <span id="dimVal">0%</span>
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
          <div class="widget-sub" id="quickStatus">Full HD • 16 أداة مركّزة</div>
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
          <iframe id="webFrame" class="browser-frame" src="about:blank" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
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
            <div class="row">
              <input type="number" id="phF" placeholder="القوة F (N)">
              <input type="number" id="phA" placeholder="المساحة A (m²)">
            </div>
            <button type="button" class="btn accent" id="phCalcP">احسب الضغط</button>
            <div class="stat-card"><span>الضغط</span><b id="phOutP">-- Pa</b></div>
          </div>
          <div class="section-box">
            <b>الكثافة (ρ = m / V)</b>
            <div class="row">
              <input type="number" id="phM" placeholder="الكتلة m (kg)">
              <input type="number" id="phV" placeholder="الحجم V (m³)">
            </div>
            <button type="button" class="btn" id="phCalcD">احسب الكثافة</button>
            <div class="stat-card"><span>الكثافة</span><b id="phOutD">-- kg/m³</b></div>
          </div>
        </div>

        <div id="view-fractions" class="app-screen hidden">
          <div class="section-box">
            <b>الكسر الأول</b>
            <div class="row">
              <input type="number" id="frN1" placeholder="البسط 1">
              <input type="number" id="frD1" placeholder="المقام 1">
            </div>
            <b>الكسر الثاني</b>
            <div class="row">
              <input type="number" id="frN2" placeholder="البسط 2">
              <input type="number" id="frD2" placeholder="المقام 2">
            </div>
            <select id="frOp">
              <option value="add">جمع (+)</option>
              <option value="sub">طرح (-)</option>
              <option value="mul">ضرب (×)</option>
              <option value="div">قسمة (÷)</option>
              <option value="cmp">مقارنة (&gt; / &lt; / =)</option>
            </select>
            <button type="button" class="btn accent" id="frCalcBtn">احسب وبسّط</button>
            <div class="stat-card"><span>النتيجة</span><b id="frOut">--</b></div>
          </div>
        </div>

        <div id="view-notes" class="app-screen hidden">
          <textarea id="notesArea" placeholder="اكتب ملاحظاتك..."></textarea>
          <div class="row">
            <button type="button" class="btn accent" id="saveNotes">حفظ</button>
            <button type="button" class="btn" id="exportNotes">نسخ JSON</button>
            <button type="button" class="btn" id="clearNotes">مسح</button>
          </div>
          <p id="notesMsg" style="color:var(--muted);font-size:0.85rem;"></p>
        </div>

        <div id="view-todo" class="app-screen hidden">
          <div class="row">
            <input type="text" id="todoInput" placeholder="أضف مهمة...">
            <button type="button" class="btn accent" id="addTodo" style="flex:0 0 auto;">إضافة</button>
          </div>
          <div id="todoList" style="display:flex;flex-direction:column;gap:7px;"></div>
        </div>

        <div id="view-calc" class="app-screen hidden">
          <div id="calcDisp" style="background:#020617;border:1px solid var(--border);border-radius:15px;padding:14px;font-size:1.7rem;text-align:left;direction:ltr;font-variant-numeric:tabular-nums;">0</div>
          <div id="calcGrid" style="display:grid;grid-template-columns:repeat(4,1fr);gap:7px;"></div>
        </div>

        <div id="view-qr" class="app-screen hidden">
          <input type="text" id="qrText" placeholder="أدخل نصاً أو رابطاً...">
          <button type="button" class="btn accent" id="qrGen">توليد رمز</button>
          <canvas id="qrCanvas" width="190" height="190"></canvas>
          <div class="stat-card"><span>المحتوى</span><b id="qrLabel">--</b></div>
        </div>

        <div id="view-clip" class="app-screen hidden">
          <textarea id="clipArea" placeholder="الصق أو احفظ نصاً سريعاً..."></textarea>
          <div class="row">
            <button type="button" class="btn accent" id="clipSave">حفظ</button>
            <button type="button" class="btn" id="clipPaste">لصق من الجهاز</button>
          </div>
        </div>

        <div id="view-timer" class="app-screen hidden" style="text-align:center;">
          <div class="section-box">
            <b>مؤقت تصاعدي</b>
            <div style="font-size:2.6rem;font-weight:800;font-variant-numeric:tabular-nums;" id="timerDisp">00:00</div>
            <div class="row">
              <button type="button" class="btn accent" id="timerStart">ابدأ / إيقاف</button>
              <button type="button" class="btn" id="timerReset">تصفير</button>
            </div>
          </div>
          <div class="section-box">
            <b>عدّاد تنازلي</b>
            <div style="font-size:2.6rem;font-weight:800;font-variant-numeric:tabular-nums;" id="cdDisp">01:00</div>
            <div class="row">
              <button type="button" class="btn" data-cd="30">30s</button>
              <button type="button" class="btn" data-cd="60">1m</button>
              <button type="button" class="btn" data-cd="300">5m</button>
            </div>
            <div class="row">
              <button type="button" class="btn accent" id="cdToggle">ابدأ / إيقاف</button>
              <button type="button" class="btn" id="cdReset">تصفير</button>
            </div>
          </div>
        </div>

        <div id="view-touchtest" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>النقرات</span><b id="ttCount">0</b><span>أقصر زمن</span><b id="ttBest">-- ms</b></div>
          <button type="button" class="btn accent" id="ttZone" style="height:180px;font-size:1.25rem;">اضغط بأسرع ما يمكن</button>
          <button type="button" class="btn" id="ttReset">تصفير الاختبار</button>
        </div>

        <div id="view-sysmon" class="app-screen hidden">
          <div class="stat-card"><span>الاتصال</span><b id="sysNet">--</b></div>
          <div class="stat-card"><span>البطارية</span><b id="sysBat">--</b></div>
          <div class="stat-card"><span>تخزين HappyOS</span><b id="sysStore">--</b></div>
          <button type="button" class="btn accent" id="fpsBtn">قياس فريمات الواجهة (1s)</button>
          <div class="stat-card"><span>معدل الإطارات</span><b id="fpsOut">-- FPS</b></div>
        </div>

        <div id="view-settings" class="app-screen hidden">
          <label style="color:var(--muted);">اسم المستخدم</label>
          <input type="text" id="nameInput" placeholder="مرتضى">
          <label style="color:var(--muted);">ثيم النظام</label>
          <div class="row">
            <button type="button" class="btn" data-theme="theme-green">🟢</button>
            <button type="button" class="btn" data-theme="theme-cyan">🔵</button>
            <button type="button" class="btn" data-theme="theme-violet">🟣</button>
            <button type="button" class="btn" data-theme="theme-gold">🟡</button>
            <button type="button" class="btn" data-theme="theme-red">🔴</button>
          </div>
          <button type="button" class="btn accent" id="saveSettings" style="margin-top:8px;">حفظ</button>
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

      const titles = {
        browser: "المتصفح", ai: "Iraq AI", youtube: "يوتيوب", tiktok: "تيك توك", hub: "الألعاب",
        camera: "الكاميرا", flash: "الفلاش", physics: "مختبر الفيزياء", fractions: "حاسبة الكسور",
        notes: "المفكرة", todo: "المهام", calc: "الحاسبة", qr: "مولّد QR", clip: "الحافظة",
        timer: "المؤقت والعدّاد", touchtest: "فحص اللمس", sysmon: "مراقب النظام", settings: "الإعدادات"
      };

      let soundOn = localStorage.getItem("happy_sound") !== "off";
      let dndOn = localStorage.getItem("happy_dnd") === "on";
      let audioCtx = null;
      let toastTimer = null;

      function showToast(msg) {
        const el = byId("toast");
        el.textContent = msg;
        el.classList.remove("hidden");
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => el.classList.add("hidden"), 1800);
      }

      function beep(freq = 520, ms = 35) {
        if (!soundOn || dndOn) return;
        try {
          if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
          if (audioCtx.state === "suspended") audioCtx.resume();
          const osc = audioCtx.createOscillator(), gain = audioCtx.createGain();
          osc.frequency.value = freq; gain.gain.value = 0.04;
          osc.connect(gain); gain.connect(audioCtx.destination);
          osc.start(); osc.stop(audioCtx.currentTime + ms / 1000);
        } catch {}
      }

      byId("unlockBtn").addEventListener("click", () => { beep(660, 45); byId("lockScreen").classList.add("unlocked"); });
      byId("lockMini").addEventListener("click", () => { beep(380, 40); byId("lockScreen").classList.remove("unlocked"); });

      let lastHm = "", lastDt = "";
      function syncClock() {
        const now = new Date();
        const hm = now.toLocaleTimeString("ar-IQ", { hour: "2-digit", minute: "2-digit" });
        const dt = now.toLocaleDateString("ar-IQ", { weekday: "long", month: "short", day: "numeric" });
        if (hm !== lastHm) { lastHm = hm; byId("statusTime").textContent = hm; byId("widgetTime").textContent = hm; byId("lockTime").textContent = hm; }
        if (dt !== lastDt) { lastDt = dt; byId("widgetDate").textContent = dt; byId("lockDate").textContent = dt; }
      }
      syncClock();
      let clockTimer = setInterval(syncClock, 15000);

      function openExternalApp(appScheme, webUrl) {
        const started = Date.now();
        window.location.href = appScheme;
        setTimeout(() => { if (Date.now() - started < 1800) window.open(webUrl, "_blank", "noopener"); }, 900);
      }
      byId("openYtApp").addEventListener("click", () => openExternalApp("vnd.youtube://", "https://www.youtube.com"));
      byId("openTtApp").addEventListener("click", () => openExternalApp("snssdk1233://", "https://www.tiktok.com"));
      byId("copyAiUrl").addEventListener("click", async () => {
        try { await navigator.clipboard.writeText(AI_URL); showToast("تم نسخ رابط Iraq AI"); }
        catch { showToast("تعذر النسخ"); }
      });

      function loadUrl(u) {
        const clean = /^https?:\/\//i.test(u) ? u : "https://" + u;
        byId("urlInput").value = clean; byId("extLink").href = clean; byId("webFrame").src = clean;
      }
      byId("goUrl").addEventListener("click", () => loadUrl(byId("urlInput").value.trim() || GAMES_URL));
      document.querySelectorAll("[data-url]").forEach((b) => b.addEventListener("click", () => loadUrl(b.getAttribute("data-url"))));

      let camStream = null, facingMode = "environment";
      const videoEl = byId("camVideo");
      async function startCamera() {
        if (!navigator.mediaDevices?.getUserMedia) { byId("camStatus").textContent = "المتصفح لا يدعم الكاميرا المباشرة."; return; }
        stopCamera();
        try {
          camStream = await navigator.mediaDevices.getUserMedia({
            video: { facingMode, width: { ideal: 1920 }, height: { ideal: 1080 } },
            audio: false
          });
          videoEl.srcObject = camStream;
          byId("camStatus").textContent = facingMode === "environment" ? "الكاميرا الخلفية شغالة." : "الكاميرا الأمامية شغالة.";
        } catch { byId("camStatus").textContent = "تم رفض الإذن أو الكاميرا غير متاحة."; }
      }
      function stopCamera() { if (camStream) { camStream.getTracks().forEach((t) => t.stop()); camStream = null; } videoEl.srcObject = null; }
      byId("camStartBtn").addEventListener("click", startCamera);
      byId("camSwitchBtn").addEventListener("click", () => { facingMode = facingMode === "environment" ? "user" : "environment"; startCamera(); });
      byId("camSnapBtn").addEventListener("click", () => {
        if (!camStream) { showToast("شغّل الكاميرا أولاً"); return; }
        const c = document.createElement("canvas");
        c.width = videoEl.videoWidth || 1280; c.height = videoEl.videoHeight || 720;
        c.getContext("2d").drawImage(videoEl, 0, 0, c.width, c.height);
        const img = document.createElement("img"); img.src = c.toDataURL("image/jpeg", 0.85);
        byId("camShots").prepend(img); beep(900, 35); showToast("تم التقاط الصورة");
      });

      let torchTrack = null, flashOn = false;
      async function toggleFlash() {
        flashOn = !flashOn;
        let hardwareTorch = false;
        try {
          if (!torchTrack && navigator.mediaDevices?.getUserMedia) {
            const s = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "environment" } });
            torchTrack = s.getVideoTracks()[0];
          }
          if (torchTrack?.applyConstraints) { await torchTrack.applyConstraints({ advanced: [{ torch: flashOn }] }); hardwareTorch = true; }
        } catch { hardwareTorch = false; }
        if (!hardwareTorch) byId("torchOverlay").classList.toggle("hidden", !flashOn);
        byId("flashStatus").textContent = flashOn ? (hardwareTorch ? "شغال (فلاش الجهاز)" : "شغال (إضاءة شاشة)") : "مطفأ";
        byId("ccFlash").classList.toggle("active", flashOn);
        if (!flashOn && torchTrack) { torchTrack.stop(); torchTrack = null; }
      }
      byId("flashToggleBtn").addEventListener("click", toggleFlash);
      byId("torchOffBtn").addEventListener("click", () => { if (flashOn) toggleFlash(); });
      byId("ccFlash").addEventListener("click", toggleFlash);

      const ccBackdrop = byId("ccBackdrop");
      function syncCc() {
        byId("ccSound").classList.toggle("active", soundOn && !dndOn);
        byId("ccDnd").classList.toggle("active", dndOn);
        byId("ccFlash").classList.toggle("active", flashOn);
      }
      byId("ccToggle").addEventListener("click", () => { syncCc(); ccBackdrop.classList.toggle("hidden"); });
      byId("ccClose").addEventListener("click", () => ccBackdrop.classList.add("hidden"));
      byId("ccSound").addEventListener("click", () => { soundOn = !soundOn; localStorage.setItem("happy_sound", soundOn ? "on" : "off"); syncCc(); if (soundOn) beep(620, 35); });
      byId("ccDnd").addEventListener("click", () => { dndOn = !dndOn; localStorage.setItem("happy_dnd", dndOn ? "on" : "off"); syncCc(); showToast(dndOn ? "عدم الإزعاج مفعّل" : "عدم الإزعاج متوقف"); });
      document.querySelectorAll("[data-cc-open]").forEach((b) => b.addEventListener("click", () => { ccBackdrop.classList.add("hidden"); openView(b.getAttribute("data-cc-open")); }));
      byId("dimSlider").addEventListener("input", (e) => { const v = Number(e.target.value); document.documentElement.style.setProperty("--dim", String(v / 100)); byId("dimVal").textContent = v + "%"; });

      function openView(name) {
        beep(520, 25);
        document.querySelectorAll(".app-screen").forEach((el) => el.classList.add("hidden"));
        byId("view-" + name)?.classList.remove("hidden");
        byId("appContent").scrollTop = 0;
        byId("appTitle").textContent = titles[name] || "HappyOS";
        byId("appView").classList.remove("hidden");
        if (name === "sysmon") refreshSysMon();
      }
      function closeView() { stopCamera(); byId("appView").classList.add("hidden"); }
      document.querySelectorAll("[data-open]").forEach((btn) => btn.addEventListener("click", () => openView(btn.getAttribute("data-open"))));
      byId("closeApp").addEventListener("click", closeView);
      byId("bottomCloseBtn").addEventListener("click", closeView);

      const pagesEl = byId("pages"), dots = document.querySelectorAll(".dot");
      pagesEl.addEventListener("scroll", () => {
        const idx = Math.round(Math.abs(pagesEl.scrollLeft) / Math.max(pagesEl.clientWidth, 1));
        dots.forEach((d, i) => d.classList.toggle("active", i === idx));
      }, { passive: true });
      dots.forEach((d) => d.addEventListener("click", () => pagesEl.scrollTo({ left: Number(d.getAttribute("data-page")) * pagesEl.clientWidth, behavior: "smooth" })));

      byId("phCalcP").addEventListener("click", () => { const f = parseFloat(byId("phF").value), a = parseFloat(byId("phA").value); byId("phOutP").textContent = (!Number.isFinite(f) || !Number.isFinite(a) || a === 0) ? "أدخل قيماً صحيحة" : (f / a).toFixed(2) + " Pa"; });
      byId("phCalcD").addEventListener("click", () => { const m = parseFloat(byId("phM").value), v = parseFloat(byId("phV").value); byId("phOutD").textContent = (!Number.isFinite(m) || !Number.isFinite(v) || v === 0) ? "أدخل قيماً صحيحة" : (m / v).toFixed(2) + " kg/m³"; });

      function gcd(a, b) { a = Math.abs(a); b = Math.abs(b); while (b) { const t = b; b = a % b; a = t; } return a || 1; }
      byId("frCalcBtn").addEventListener("click", () => {
        const n1 = parseInt(byId("frN1").value, 10), d1 = parseInt(byId("frD1").value, 10), n2 = parseInt(byId("frN2").value, 10), d2 = parseInt(byId("frD2").value, 10), op = byId("frOp").value;
        if ([n1, d1, n2, d2].some((x) => !Number.isFinite(x)) || d1 === 0 || d2 === 0) { byId("frOut").textContent = "تأكد من البسط والمقام"; return; }
        if (op === "cmp") { const l = n1 * d2, r = n2 * d1; byId("frOut").textContent = l > r ? "الأول أكبر (>)" : l < r ? "الثاني أكبر (<)" : "متساويان (=)"; return; }
        let rn = 0, rd = 1;
        if (op === "add") { rn = n1 * d2 + n2 * d1; rd = d1 * d2; }
        if (op === "sub") { rn = n1 * d2 - n2 * d1; rd = d1 * d2; }
        if (op === "mul") { rn = n1 * n2; rd = d1 * d2; }
        if (op === "div") { if (n2 === 0) { byId("frOut").textContent = "قسمة على صفر"; return; } rn = n1 * d2; rd = d1 * n2; }
        const g = gcd(rn, rd); rn /= g; rd /= g; if (rd < 0) { rn = -rn; rd = -rd; }
        byId("frOut").textContent = rd === 1 ? String(rn) : `${rn}/${rd} (${(rn / rd).toFixed(3)})`;
      });

      const notesArea = byId("notesArea"); notesArea.value = localStorage.getItem("happy_phone_notes") || "";
      byId("saveNotes").addEventListener("click", () => { localStorage.setItem("happy_phone_notes", notesArea.value); byId("notesMsg").textContent = "تم الحفظ محلياً."; });
      byId("exportNotes").addEventListener("click", async () => { try { await navigator.clipboard.writeText(JSON.stringify({ owner: byId("ownerLabel").textContent, notes: notesArea.value }, null, 2)); byId("notesMsg").textContent = "تم نسخ JSON."; } catch { byId("notesMsg").textContent = "تعذر النسخ."; } });
      byId("clearNotes").addEventListener("click", () => { notesArea.value = ""; localStorage.removeItem("happy_phone_notes"); byId("notesMsg").textContent = "تم المسح."; });

      let todos = []; try { todos = JSON.parse(localStorage.getItem("happy_phone_todos") || "[]"); } catch {}
      function renderTodos() {
        const list = byId("todoList"), frag = document.createDocumentFragment();
        todos.forEach((t, i) => {
          const row = document.createElement("div"); row.className = "row";
          const item = document.createElement("button"); item.type = "button"; item.className = "btn"; item.style.textDecoration = t.done ? "line-through" : "none"; item.textContent = (t.done ? "✓ " : "○ ") + t.text;
          item.addEventListener("click", () => { todos[i].done = !todos[i].done; localStorage.setItem("happy_phone_todos", JSON.stringify(todos)); renderTodos(); });
          const del = document.createElement("button"); del.type = "button"; del.className = "btn"; del.style.flex = "0 0 auto"; del.textContent = "🗑️";
          del.addEventListener("click", () => { todos.splice(i, 1); localStorage.setItem("happy_phone_todos", JSON.stringify(todos)); renderTodos(); });
          row.append(item, del); frag.appendChild(row);
        });
        list.replaceChildren(frag);
      }
      byId("addTodo").addEventListener("click", () => { const v = (byId("todoInput").value || "").trim(); if (!v) return; todos.unshift({ text: v, done: false }); localStorage.setItem("happy_phone_todos", JSON.stringify(todos)); byId("todoInput").value = ""; renderTodos(); });
      renderTodos();

      let expr = ""; const calcFrag = document.createDocumentFragment();
      ["7","8","9","/","4","5","6","*","1","2","3","-","C","0","=","+"].forEach((k) => {
        const b = document.createElement("button"); b.type = "button"; b.className = "btn" + (k === "=" ? " accent" : ""); b.textContent = k;
        b.addEventListener("click", () => {
          if (k === "C") { expr = ""; byId("calcDisp").textContent = "0"; return; }
          if (k === "=") { try { if (!/^[0-9+\-*/().\s]+$/.test(expr)) return; expr = String(Function('"use strict";return (' + expr + ')')()); byId("calcDisp").textContent = expr; } catch { byId("calcDisp").textContent = "خطأ"; expr = ""; } return; }
          expr += k; byId("calcDisp").textContent = expr;
        });
        calcFrag.appendChild(b);
      });
      byId("calcGrid").replaceChildren(calcFrag);

      function drawQrMatrix(text) {
        const canvas = byId("qrCanvas"), ctx = canvas.getContext("2d");
        const dpr = Math.min(window.devicePixelRatio || 1, 3);
        const baseSize = 190;
        canvas.width = baseSize * dpr; canvas.height = baseSize * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        const size = 21, cell = Math.floor(baseSize / size);
        ctx.fillStyle = "#ffffff"; ctx.fillRect(0, 0, baseSize, baseSize); ctx.fillStyle = "#020617";
        let hash = 2166136261;
        for (let i = 0; i < text.length; i++) { hash ^= text.charCodeAt(i); hash = Math.imul(hash, 16777619); }
        const drawFinder = (r0, c0) => {
          for (let r = 0; r < 7; r++) for (let c = 0; c < 7; c++) {
            if (r === 0 || r === 6 || c === 0 || c === 6 || (r >= 2 && r <= 4 && c >= 2 && c <= 4)) ctx.fillRect((c0 + c) * cell, (r0 + r) * cell, cell, cell);
          }
        };
        drawFinder(0, 0); drawFinder(0, size - 7); drawFinder(size - 7, 0);
        for (let r = 0; r < size; r++) for (let c = 0; c < size; c++) {
          if ((r < 8 && c < 8) || (r < 8 && c >= size - 8) || (r >= size - 8 && c < 8)) continue;
          if (((hash >>> ((r * size + c) % 31)) ^ (r * 13 + c * 7)) & 1) ctx.fillRect(c * cell, r * cell, cell, cell);
        }
      }
      byId("qrGen").addEventListener("click", () => { const t = (byId("qrText").value || "").trim() || AI_URL; drawQrMatrix(t); byId("qrLabel").textContent = t.slice(0, 26); });
      drawQrMatrix(AI_URL); byId("qrLabel").textContent = AI_URL;

      byId("clipArea").value = localStorage.getItem("happy_clip") || "";
      byId("clipSave").addEventListener("click", () => { localStorage.setItem("happy_clip", byId("clipArea").value); showToast("تم الحفظ في الحافظة"); });
      byId("clipPaste").addEventListener("click", async () => { try { byId("clipArea").value = await navigator.clipboard.readText(); showToast("تم اللصق"); } catch { showToast("الصق يدوياً داخل المربع"); } });

      let sec = 0, tInt = null;
      byId("timerStart").addEventListener("click", () => { if (tInt) { clearInterval(tInt); tInt = null; return; } tInt = setInterval(() => { sec++; byId("timerDisp").textContent = String(Math.floor(sec / 60)).padStart(2, "0") + ":" + String(sec % 60).padStart(2, "0"); }, 1000); });
      byId("timerReset").addEventListener("click", () => { clearInterval(tInt); tInt = null; sec = 0; byId("timerDisp").textContent = "00:00"; });

      let cdSec = 60, cdInt = null;
      const drawCd = () => { byId("cdDisp").textContent = String(Math.floor(cdSec / 60)).padStart(2, "0") + ":" + String(cdSec % 60).padStart(2, "0"); };
      document.querySelectorAll("[data-cd]").forEach((b) => b.addEventListener("click", () => { clearInterval(cdInt); cdInt = null; cdSec = Number(b.getAttribute("data-cd")); drawCd(); }));
      byId("cdToggle").addEventListener("click", () => { if (cdInt) { clearInterval(cdInt); cdInt = null; return; } cdInt = setInterval(() => { cdSec--; drawCd(); if (cdSec <= 0) { clearInterval(cdInt); cdInt = null; beep(880, 260); showToast("انتهى العدّاد"); } }, 1000); });
      byId("cdReset").addEventListener("click", () => { clearInterval(cdInt); cdInt = null; cdSec = 60; drawCd(); });

      let ttCount = 0, ttLast = 0, ttBest = 0;
      byId("ttZone").addEventListener("pointerdown", () => {
        const now = performance.now();
        if (ttLast) { const diff = Math.round(now - ttLast); if (!ttBest || diff < ttBest) ttBest = diff; byId("ttBest").textContent = ttBest + " ms"; }
        ttLast = now; ttCount++; byId("ttCount").textContent = String(ttCount); beep(640, 18);
      });
      byId("ttReset").addEventListener("click", () => { ttCount = 0; ttLast = 0; ttBest = 0; byId("ttCount").textContent = "0"; byId("ttBest").textContent = "-- ms"; });

      function refreshSysMon() {
        byId("sysNet").textContent = navigator.onLine ? "متصل" : "أوفلاين";
        let bytes = 0; for (let i = 0; i < localStorage.length; i++) { const k = localStorage.key(i); bytes += (k.length + (localStorage.getItem(k) || "").length) * 2; }
        byId("sysStore").textContent = (bytes / 1024).toFixed(1) + " KB";
        if (navigator.getBattery) navigator.getBattery().then((b) => { byId("sysBat").textContent = Math.round(b.level * 100) + "%" + (b.charging ? " ⚡" : ""); }).catch(() => { byId("sysBat").textContent = "غير متاح"; });
        else byId("sysBat").textContent = "غير متاح";
      }
      byId("fpsBtn").addEventListener("click", () => {
        let frames = 0; const start = performance.now();
        const step = (now) => { frames++; if (now - start < 1000) requestAnimationFrame(step); else byId("fpsOut").textContent = frames + " FPS"; };
        requestAnimationFrame(step);
      });

      const allowedThemes = ["theme-green", "theme-red", "theme-gold", "theme-cyan", "theme-violet"];
      let themeChoice = localStorage.getItem("happy_phone_theme") || "theme-green";
      if (!allowedThemes.includes(themeChoice)) themeChoice = "theme-green";
      const applyTheme = (t) => { themeChoice = t; document.body.classList.remove(...allowedThemes); document.body.classList.add(t); localStorage.setItem("happy_phone_theme", t); };
      const savedName = localStorage.getItem("happy_phone_name") || "مرتضى";
      byId("nameInput").value = savedName; byId("ownerLabel").textContent = savedName; byId("lockGreeting").textContent = "أهلاً " + savedName;
      applyTheme(themeChoice); syncCc();
      document.querySelectorAll("[data-theme]").forEach((b) => b.addEventListener("click", () => applyTheme(b.getAttribute("data-theme"))));
      byId("saveSettings").addEventListener("click", () => { const n = (byId("nameInput").value || "").trim() || "مرتضى"; localStorage.setItem("happy_phone_name", n); byId("ownerLabel").textContent = n; byId("lockGreeting").textContent = "أهلاً " + n; beep(700, 40); showToast("تم حفظ الإعدادات"); });

      document.addEventListener("visibilitychange", () => {
        if (document.hidden) { stopCamera(); clearInterval(clockTimer); clockTimer = null; }
        else { syncClock(); syncCc(); if (!clockTimer) clockTimer = setInterval(syncClock, 15000); }
      });
    })();
  </script>
</body>
</html>
