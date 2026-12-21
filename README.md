<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <meta name="apple-mobile-web-app-title" content="HappyOS v5">
  <link rel="manifest" href="./manifest.json?v=5">
  <link rel="icon" type="image/png" sizes="192x192" href="./icon.png?v=5">
  <link rel="apple-touch-icon" sizes="180x180" href="./icon.png?v=5">
  <title>HappyOS v5</title>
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
    }
    body.theme-green { --bg2: #064e3b; --accent: #22c55e; }
    body.theme-red   { --bg2: #7f1d1d; --accent: #f43f5e; }
    body.theme-gold  { --bg2: #78350f; --accent: #facc15; }
    body.theme-cyan  { --bg2: #0c4a6e; --accent: #38bdf8; }
    body.theme-violet{ --bg2: #4c1d95; --accent: #a78bfa; }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, sans-serif;
      -webkit-tap-highlight-color: transparent;
      touch-action: manipulation;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }
    textarea, input, select {
      user-select: text;
      -webkit-user-select: text;
      touch-action: auto;
    }
    body {
      margin: 0; min-height: 100vh;
      background: radial-gradient(circle at 20% 15%, var(--bg2), var(--bg1) 72%);
      color: var(--text); display: flex; justify-content: center; align-items: center; padding: 10px;
    }
    .phone {
      width: 100%; max-width: 430px; height: min(880px, 96vh);
      border-radius: 38px; border: 6px solid #334155;
      background: rgba(15, 23, 42, 0.94);
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.65);
      display: flex; flex-direction: column; overflow: hidden; position: relative;
      contain: layout style paint;
    }
    .lock-screen {
      position: absolute; inset: 0; z-index: 60;
      background: radial-gradient(circle at 50% 20%, var(--bg2), #020617 82%);
      display: flex; flex-direction: column; justify-content: space-between; align-items: center;
      padding: 64px 24px 36px; text-align: center; transition: opacity 0.2s ease, transform 0.2s ease;
    }
    .lock-screen.unlocked { opacity: 0; transform: translateY(-18px); pointer-events: none; }
    .lock-time { font-size: 4rem; font-weight: 800; line-height: 1; font-variant-numeric: tabular-nums; }
    .lock-date { font-size: 1rem; color: var(--muted); margin-top: 8px; }
    .unlock-btn {
      width: 100%; max-width: 260px; padding: 14px 20px; border-radius: 999px;
      border: 1px solid var(--border); background: rgba(255,255,255,0.18);
      color: var(--text); font-weight: 800; font-size: 1rem; cursor: pointer;
    }
    .status-bar {
      display: flex; justify-content: space-between; align-items: center;
      padding: 10px 20px 6px; font-size: 0.82rem; font-weight: 700; z-index: 5;
    }
    .notch { width: 114px; height: 22px; background: #020617; border-radius: 999px; }
    .home {
      flex: 1; padding: 12px 16px 8px; display: flex; flex-direction: column;
      gap: 12px; overflow-y: auto; -webkit-overflow-scrolling: touch;
    }
    .widget {
      background: var(--glass); border: 1px solid var(--border); border-radius: 22px;
      padding: 12px 16px; display: flex; justify-content: space-between; align-items: center;
    }
    .widget-time { font-size: 1.9rem; font-weight: 800; line-height: 1; font-variant-numeric: tabular-nums; }
    .widget-sub { font-size: 0.82rem; color: var(--muted); margin-top: 3px; }
    .pages { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none; gap: 12px; flex: 1; }
    .pages::-webkit-scrollbar { display: none; }
    .page {
      min-width: 100%; scroll-snap-align: start; display: grid;
      grid-template-columns: repeat(4, 1fr); grid-auto-rows: max-content;
      gap: 14px 8px; align-content: start; content-visibility: auto;
    }
    .app-icon-btn {
      background: none; border: none; color: var(--text);
      display: flex; flex-direction: column; align-items: center; gap: 5px; cursor: pointer; padding: 0;
    }
    .icon-box {
      width: 56px; height: 56px; border-radius: 16px; display: flex;
      justify-content: center; align-items: center; font-size: 1.6rem;
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.32); border: 1px solid rgba(255,255,255,0.2);
    }
    .app-label { font-size: 0.7rem; font-weight: 600; text-align: center; line-height: 1.15; }
    .dots { display: flex; justify-content: center; gap: 7px; padding-bottom: 4px; }
    .dot { width: 7px; height: 7px; border-radius: 999px; background: rgba(255,255,255,0.35); border: none; padding: 0; cursor: pointer; }
    .dot.active { width: 18px; background: var(--accent); }
    .dock {
      margin: 0 12px 12px; padding: 9px 10px; border-radius: 26px;
      background: rgba(30, 41, 59, 0.9); border: 1px solid var(--border);
      display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px;
    }
    .dock .icon-box { width: 52px; height: 52px; border-radius: 15px; font-size: 1.5rem; }
    .app-view { position: absolute; inset: 0; background: var(--glass-strong); display: flex; flex-direction: column; z-index: 30; contain: layout style; }
    .hidden { display: none !important; }
    .app-header {
      display: flex; justify-content: space-between; align-items: center;
      padding: 42px 16px 12px; background: #0f172a; border-bottom: 1px solid var(--border); font-weight: 800; flex-shrink: 0;
    }
    .close-btn { border: 1px solid var(--border); background: var(--glass); color: var(--text); border-radius: 999px; padding: 6px 14px; font-weight: 700; cursor: pointer; }
    .app-content { flex: 1; padding: 14px; overflow-y: auto; -webkit-overflow-scrolling: touch; display: flex; flex-direction: column; gap: 10px; background: var(--glass-strong); }
    textarea, input, select { width: 100%; border-radius: 13px; border: 1px solid var(--border); background: #020617; color: var(--text); padding: 11px; font-size: 0.92rem; outline: none; }
    textarea { min-height: 170px; resize: none; line-height: 1.6; }
    .btn { padding: 10px; border-radius: 13px; border: 1px solid var(--border); background: var(--glass); color: var(--text); font-weight: 700; cursor: pointer; text-decoration: none; text-align: center; font-size: 0.84rem; }
    .btn.accent { background: var(--accent); color: #07111a; border: none; }
    .btn.selected { outline: 2px solid var(--text); }
    .row { display: flex; gap: 7px; flex-wrap: wrap; }
    .row > * { flex: 1; min-width: 66px; }
    .game-tabs { display: grid; grid-template-columns: repeat(3, 1fr); gap: 5px; margin-bottom: 8px; }
    .game-tabs .btn { padding: 7px 4px; font-size: 0.76rem; }
    .game-hud { display: flex; justify-content: space-between; align-items: center; background: #0f172a; border: 1px solid var(--border); border-radius: 13px; padding: 9px 12px; font-weight: 700; font-size: 0.82rem; }
    canvas.game-canvas { width: 100%; height: 250px; border-radius: 16px; border: 1px solid var(--border); background: #020617; display: block; touch-action: none; }
    .tap-zone { width: 100%; height: 180px; border-radius: 20px; border: 2px dashed var(--accent); background: rgba(255,255,255,0.06); color: var(--text); font-size: 1.35rem; font-weight: 800; display: flex; flex-direction: column; justify-content: center; align-items: center; cursor: pointer; touch-action: none; }
    .tap-zone.ready { background: rgba(34,197,94,0.22); border-style: solid; }
    .tap-zone.wait { background: rgba(244,63,94,0.18); border-color: #f43f5e; }
    .xo-grid, .mem-grid, .g2048-grid { display: grid; gap: 7px; margin-top: 8px; }
    .xo-grid { grid-template-columns: repeat(3, 1fr); }
    .mem-grid, .g2048-grid { grid-template-columns: repeat(4, 1fr); }
    .xo-cell, .mem-card, .g2048-tile { aspect-ratio: 1; border-radius: 13px; border: 1px solid var(--border); background: #0f172a; color: var(--text); font-weight: 800; display: flex; align-items: center; justify-content: center; cursor: pointer; }
    .xo-cell { font-size: 1.8rem; }
    .mem-card { font-size: 1.4rem; }
    .mem-card.open { background: rgba(34,197,94,0.22); border-color: var(--accent); }
    .g2048-tile { font-size: 1.25rem; }
    .dpad { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; max-width: 200px; margin: 8px auto 0; }
    .calc-disp { background: #020617; border: 1px solid var(--border); border-radius: 15px; padding: 14px; font-size: 1.7rem; text-align: left; direction: ltr; font-variant-numeric: tabular-nums; }
    .calc-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 7px; }
    .todo-item { display: flex; gap: 7px; align-items: center; }
    .todo-item .todo-text { flex: 1; text-align: right; }
    .stat-card { background: #0f172a; border: 1px solid var(--border); border-radius: 14px; padding: 11px 13px; display: flex; justify-content: space-between; font-size: 0.88rem; }
    .browser-frame { width: 100%; height: 340px; border-radius: 16px; border: 1px solid var(--border); background: #020617; }
    .home-bar { width: 128px; height: 5px; border-radius: 999px; background: rgba(255,255,255,0.65); margin: 8px auto 10px; cursor: pointer; flex-shrink: 0; }
  </style>
</head>
<body class="theme-green">
  <div class="phone">
    <section class="lock-screen" id="lockScreen">
      <div>
        <div style="font-size:0.9rem;color:var(--muted);margin-bottom:10px;">🔒 HappyOS v5</div>
        <div class="lock-time" id="lockTime">--:--</div>
        <div class="lock-date" id="lockDate">...</div>
      </div>
      <div style="width:100%;display:flex;flex-direction:column;align-items:center;gap:10px;">
        <div style="font-size:0.85rem;color:var(--muted);" id="lockGreeting">أهلاً مرتضى</div>
        <button type="button" class="unlock-btn" id="unlockBtn">فتح القفل ↑</button>
      </div>
    </section>

    <div class="status-bar">
      <span id="statusTime">--:--</span>
      <div class="notch"></div>
      <span id="lockMini" style="cursor:pointer;">🔒 • 5G • 🔋</span>
    </div>

    <main class="home">
      <div class="widget">
        <div>
          <div class="widget-time" id="widgetTime">--:--</div>
          <div class="widget-sub" id="widgetDate">HappyOS v5</div>
        </div>
        <div style="text-align:left;">
          <div style="font-weight:800;" id="ownerLabel">مرتضى</div>
          <div class="widget-sub">25 تطبيق • 9 ألعاب</div>
        </div>
      </div>

      <div class="pages" id="pages">
        <!-- الصفحة 1 (12 تطبيق) -->
        <div class="page">
          <button type="button" class="app-icon-btn" data-open="browser"><div class="icon-box" style="background:linear-gradient(135deg,#0ea5e9,#2563eb);">🌐</div><span class="app-label">المتصفح</span></button>
          <button type="button" class="app-icon-btn" data-open="games"><div class="icon-box" style="background:linear-gradient(135deg,#6366f1,#4338ca);">🎮</div><span class="app-label">الألعاب</span></button>
          <button type="button" class="app-icon-btn" data-open="notes"><div class="icon-box" style="background:linear-gradient(135deg,#f59e0b,#d97706);">📝</div><span class="app-label">المفكرة</span></button>
          <button type="button" class="app-icon-btn" data-open="calc"><div class="icon-box" style="background:linear-gradient(135deg,#334155,#0f172a);">🧮</div><span class="app-label">الحاسبة</span></button>
          <button type="button" class="app-icon-btn" data-open="todo"><div class="icon-box" style="background:linear-gradient(135deg,#16a34a,#047857);">✅</div><span class="app-label">المهام</span></button>
          <button type="button" class="app-icon-btn" data-open="alarm"><div class="icon-box" style="background:linear-gradient(135deg,#7c3aed,#4c1d95);">⏰</div><span class="app-label">العدّاد</span></button>
          <button type="button" class="app-icon-btn" data-open="timer"><div class="icon-box" style="background:linear-gradient(135deg,#e11d48,#9f1239);">⏱️</div><span class="app-label">المؤقت</span></button>
          <button type="button" class="app-icon-btn" data-open="weather"><div class="icon-box" style="background:linear-gradient(135deg,#38bdf8,#0284c7);">🌤️</div><span class="app-label">الطقس</span></button>
          <button type="button" class="app-icon-btn" data-open="converter"><div class="icon-box" style="background:linear-gradient(135deg,#ec4899,#9d174d);">📐</div><span class="app-label">المحوّل</span></button>
          <button type="button" class="app-icon-btn" data-open="camera"><div class="icon-box" style="background:linear-gradient(135deg,#475569,#1e293b);">📷</div><span class="app-label">الكاميرا</span></button>
          <button type="button" class="app-icon-btn" data-open="music"><div class="icon-box" style="background:linear-gradient(135deg,#f43f5e,#be123c);">🎵</div><span class="app-label">الصوتيات</span></button>
          <button type="button" class="app-icon-btn" data-open="settings"><div class="icon-box" style="background:linear-gradient(135deg,#64748b,#334155);">⚙️</div><span class="app-label">الإعدادات</span></button>
        </div>

        <!-- الصفحة 2 (12 تطبيق) -->
        <div class="page">
          <button type="button" class="app-icon-btn" data-open="physics"><div class="icon-box" style="background:linear-gradient(135deg,#10b981,#065f46);">⚛️</div><span class="app-label">الفيزياء</span></button>
          <button type="button" class="app-icon-btn" data-open="flash"><div class="icon-box" style="background:linear-gradient(135deg,#eab308,#854d0e);">🔦</div><span class="app-label">المصباح</span></button>
          <button type="button" class="app-icon-btn" data-open="dice"><div class="icon-box" style="background:linear-gradient(135deg,#8b5cf6,#5b21b6);">🎲</div><span class="app-label">النرد</span></button>
          <button type="button" class="app-icon-btn" data-open="pass"><div class="icon-box" style="background:linear-gradient(135deg,#0d9488,#115e59);">🔐</div><span class="app-label">كلمات السر</span></button>
          <button type="button" class="app-icon-btn" data-open="calendar"><div class="icon-box" style="background:linear-gradient(135deg,#ef4444,#991b1b);">📅</div><span class="app-label">التقويم</span></button>
          <button type="button" class="app-icon-btn" data-open="contacts"><div class="icon-box" style="background:linear-gradient(135deg,#3b82f6,#1e40af);">👥</div><span class="app-label">جهات الاتصال</span></button>
          <button type="button" class="app-icon-btn" data-open="files"><div class="icon-box" style="background:linear-gradient(135deg,#f97316,#9a3412);">📁</div><span class="app-label">الملفات</span></button>
          <button type="button" class="app-icon-btn" data-open="qr"><div class="icon-box" style="background:linear-gradient(135deg,#14b8a6,#134e4a);">🧾</div><span class="app-label">مولّد QR</span></button>
          <button type="button" class="app-icon-btn" data-open="sysmon"><div class="icon-box" style="background:linear-gradient(135deg,#06b6d4,#164e63);">📊</div><span class="app-label">النظام</span></button>
          <button type="button" class="app-icon-btn" data-open="clip"><div class="icon-box" style="background:linear-gradient(135deg,#a855f7,#581c87);">📋</div><span class="app-label">الحافظة</span></button>
          <button type="button" class="app-icon-btn" data-open="store"><div class="icon-box" style="background:linear-gradient(135deg,#22c55e,#15803d);">🛒</div><span class="app-label">المتجر</span></button>
          <button type="button" class="app-icon-btn" data-open="info"><div class="icon-box" style="background:linear-gradient(135deg,#ca8a04,#713f12);">📱</div><span class="app-label">عن النظام</span></button>
        </div>

        <!-- الصفحة 3 (تطبيق إضافي + اختصارات = 25 تطبيق) -->
        <div class="page">
          <button type="button" class="app-icon-btn" data-open="hub"><div class="icon-box" style="background:linear-gradient(135deg,#ec4899,#831843);">🕹️</div><span class="app-label">مركز الألعاب</span></button>
        </div>
      </div>

      <div class="dots">
        <button type="button" class="dot active" data-page="0"></button>
        <button type="button" class="dot" data-page="1"></button>
        <button type="button" class="dot" data-page="2"></button>
      </div>
    </main>

    <nav class="dock">
      <button type="button" class="app-icon-btn" data-open="browser"><div class="icon-box" style="background:linear-gradient(135deg,#0ea5e9,#2563eb);">🌐</div></button>
      <button type="button" class="app-icon-btn" data-open="games"><div class="icon-box" style="background:linear-gradient(135deg,#6366f1,#4338ca);">🎮</div></button>
      <button type="button" class="app-icon-btn" data-open="physics"><div class="icon-box" style="background:linear-gradient(135deg,#10b981,#065f46);">⚛️</div></button>
      <button type="button" class="app-icon-btn" data-open="settings"><div class="icon-box" style="background:linear-gradient(135deg,#64748b,#334155);">⚙️</div></button>
    </nav>

    <section class="app-view hidden" id="appView">
      <div class="app-header">
        <span id="appTitle">تطبيق</span>
        <button type="button" class="close-btn" id="closeApp">إغلاق</button>
      </div>
      <div class="app-content" id="appContent">
        <!-- المتصفح -->
        <div id="view-browser" class="app-screen hidden">
          <div class="row">
            <input type="url" id="urlInput" value="https://mumu66223-ship-it.github.io/" placeholder="أدخل رابطاً...">
            <button type="button" class="btn accent" id="goUrl" style="flex:0 0 auto;">اذهب</button>
          </div>
          <div class="row">
            <button type="button" class="btn" data-url="https://mumu66223-ship-it.github.io/">مركز الألعاب</button>
            <button type="button" class="btn" data-url="https://ar.wikipedia.org">ويكيبيديا</button>
            <a class="btn" id="extLink" href="https://mumu66223-ship-it.github.io/" target="_blank" rel="noopener">فتح خارجي</a>
          </div>
          <iframe id="webFrame" class="browser-frame" src="about:blank" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>
        </div>

        <!-- الألعاب (9 ألعاب) -->
        <div id="view-games" class="app-screen hidden">
          <div class="game-tabs">
            <button type="button" class="btn accent" data-game="flappy">Flappy</button>
            <button type="button" class="btn" data-game="snake">Snake</button>
            <button type="button" class="btn" data-game="g2048">2048</button>
            <button type="button" class="btn" data-game="memory">Memory</button>
            <button type="button" class="btn" data-game="react">React</button>
            <button type="button" class="btn" data-game="tap">Tap</button>
            <button type="button" class="btn" data-game="xo">XO</button>
            <button type="button" class="btn" data-game="guess">تخمين</button>
            <button type="button" class="btn" data-game="pong">Pong</button>
          </div>

          <div id="game-flappy" class="game-panel">
            <div class="game-hud" style="margin-bottom:6px;"><span>🐦 Flappy</span><span>النقاط: <b id="fbScore">0</b></span><span>الأفضل: <b id="fbBest">0</b></span></div>
            <canvas id="flappyCanvas" class="game-canvas" width="360" height="250"></canvas>
            <button type="button" class="btn accent" id="fbStartBtn" style="width:100%;margin-top:6px;">ابدأ / طيّر</button>
          </div>

          <div id="game-snake" class="game-panel hidden">
            <div class="game-hud" style="margin-bottom:6px;"><span>🐍 Snake</span><span>النقاط: <b id="snScore">0</b></span><span>الأفضل: <b id="snBest">0</b></span></div>
            <canvas id="snakeCanvas" class="game-canvas" width="360" height="250"></canvas>
            <div class="dpad">
              <div></div><button type="button" class="btn" data-dir="up">▲</button><div></div>
              <button type="button" class="btn" data-dir="left">◀</button><button type="button" class="btn accent" id="snRestart">↻</button><button type="button" class="btn" data-dir="right">▶</button>
              <div></div><button type="button" class="btn" data-dir="down">▼</button><div></div>
            </div>
          </div>

          <div id="game-g2048" class="game-panel hidden">
            <div class="game-hud"><span>🔢 2048</span><span>النقاط: <b id="g2048Score">0</b></span><button type="button" class="btn" id="g2048Reset" style="padding:4px 10px;">جديد</button></div>
            <div class="g2048-grid" id="g2048Grid"></div>
            <div class="dpad">
              <div></div><button type="button" class="btn" data-m2048="up">▲</button><div></div>
              <button type="button" class="btn" data-m2048="left">◀</button><div></div><button type="button" class="btn" data-m2048="right">▶</button>
              <div></div><button type="button" class="btn" data-m2048="down">▼</button><div></div>
            </div>
          </div>

          <div id="game-memory" class="game-panel hidden">
            <div class="game-hud"><span>🃏 الذاكرة</span><span>المحاولات: <b id="memMoves">0</b></span><button type="button" class="btn" id="memReset" style="padding:4px 10px;">إعادة</button></div>
            <div class="mem-grid" id="memGrid"></div>
          </div>

          <div id="game-react" class="game-panel hidden">
            <div class="game-hud" style="margin-bottom:8px;"><span>⚡ رد الفعل</span><span>الأفضل: <b id="reactBest">--</b></span></div>
            <button type="button" class="tap-zone" id="reactBtn">اضغط للبدء</button>
          </div>

          <div id="game-tap" class="game-panel hidden">
            <div class="game-hud" style="margin-bottom:8px;"><span>الوقت: <b id="tapTime">10</b>s</span><span>النقرات: <b id="tapCount">0</b></span><span>الأفضل: <b id="tapBest">0</b></span></div>
            <button type="button" class="tap-zone" id="tapBtn"><span id="tapLabel">اضغط للبدء!</span></button>
            <button type="button" class="btn" id="tapReset" style="width:100%;margin-top:8px;">إعادة</button>
          </div>

          <div id="game-xo" class="game-panel hidden">
            <div class="game-hud"><span id="xoStatus">دور: X</span><button type="button" class="btn" id="xoReset" style="padding:4px 10px;">جولة جديدة</button></div>
            <div class="xo-grid" id="xoGrid"></div>
          </div>

          <div id="game-guess" class="game-panel hidden">
            <div class="game-hud"><span>🎯 خمن الرقم (1-50)</span><span>المحاولات: <b id="gsTries">0</b></span></div>
            <div class="row" style="margin-top:8px;">
              <input type="number" id="gsInput" min="1" max="50" placeholder="رقمك...">
              <button type="button" class="btn accent" id="gsBtn">تحقق</button>
            </div>
            <p id="gsMsg" style="color:var(--muted);"></p>
          </div>

          <div id="game-pong" class="game-panel hidden">
            <div class="game-hud" style="margin-bottom:6px;"><span>🏓 Pong</span><span>النقاط: <b id="pgScore">0</b></span><button type="button" class="btn" id="pgStart" style="padding:4px 10px;">ابدأ</button></div>
            <canvas id="pongCanvas" class="game-canvas" width="360" height="240"></canvas>
          </div>
        </div>

        <!-- المفكرة -->
        <div id="view-notes" class="app-screen hidden">
          <textarea id="notesArea" placeholder="اكتب ملاحظاتك..."></textarea>
          <div class="row">
            <button type="button" class="btn accent" id="saveNotes">حفظ</button>
            <button type="button" class="btn" id="copyNotes">نسخ</button>
            <button type="button" class="btn" id="clearNotes">مسح</button>
          </div>
          <p id="notesMsg" style="color:var(--muted);font-size:0.85rem;"></p>
        </div>

        <!-- الحاسبة -->
        <div id="view-calc" class="app-screen hidden">
          <div class="calc-disp" id="calcDisp">0</div>
          <div class="calc-grid" id="calcGrid"></div>
        </div>

        <!-- المهام -->
        <div id="view-todo" class="app-screen hidden">
          <div class="row">
            <input type="text" id="todoInput" placeholder="أضف مهمة...">
            <button type="button" class="btn accent" id="addTodo" style="flex:0 0 auto;">إضافة</button>
          </div>
          <div id="todoList" style="display:flex;flex-direction:column;gap:7px;"></div>
        </div>

        <!-- العدّاد -->
        <div id="view-alarm" class="app-screen hidden" style="text-align:center;">
          <div style="font-size:3rem;font-weight:800;font-variant-numeric:tabular-nums;" id="cdDisp">01:00</div>
          <div class="row">
            <button type="button" class="btn" data-cd="30">30s</button>
            <button type="button" class="btn" data-cd="60">1m</button>
            <button type="button" class="btn" data-cd="300">5m</button>
          </div>
          <div class="row">
            <button type="button" class="btn accent" id="cdToggle">ابدأ / إيقاف</button>
            <button type="button" class="btn" id="cdReset">تصفير</button>
          </div>
          <p id="cdMsg" style="color:var(--muted);"></p>
        </div>

        <!-- المؤقت -->
        <div id="view-timer" class="app-screen hidden" style="text-align:center;">
          <div style="font-size:3rem;font-weight:800;font-variant-numeric:tabular-nums;" id="timerDisp">00:00</div>
          <div class="row">
            <button type="button" class="btn accent" id="timerStart">ابدأ / إيقاف</button>
            <button type="button" class="btn" id="timerReset">تصفير</button>
          </div>
        </div>

        <!-- الطقس -->
        <div id="view-weather" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>بغداد</span><b>18°C • معتدل</b></div>
          <div class="stat-card"><span>أربيل</span><b>9°C • بارد</b></div>
          <div class="stat-card"><span>البصرة</span><b>22°C • مشمس</b></div>
        </div>

        <!-- المحوّل -->
        <div id="view-converter" class="app-screen hidden">
          <select id="convMode">
            <option value="cm_m">cm → m</option>
            <option value="m_cm">m → cm</option>
            <option value="kg_g">kg → g</option>
            <option value="c_f">°C → °F</option>
          </select>
          <input type="number" id="convInput" placeholder="القيمة...">
          <div class="stat-card"><span>النتيجة</span><b id="convOut">--</b></div>
        </div>

        <!-- الفيزياء (الفصل الثالث) -->
        <div id="view-physics" class="app-screen hidden">
          <input type="number" id="phF" placeholder="القوة F (نيوتن)">
          <input type="number" id="phA" placeholder="المساحة A (م²)">
          <button type="button" class="btn accent" id="phCalc">احسب الضغط P = F/A</button>
          <div class="stat-card"><span>الضغط</span><b id="phOut">-- Pa</b></div>
          <div class="stat-card"><span>الوزن الظاهري</span><b id="phWApp">-- N</b></div>
        </div>

        <!-- الكاميرا / المصباح / النرد / كلمات السر / التقويم / جهات الاتصال / الملفات / QR / الحافظة / المتجر -->
        <div id="view-camera" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>حالة العدسة</span><b id="camStatus">جاهزة (محاكاة)</b></div>
          <button type="button" class="btn accent" id="snapBtn">التقاط لقطة سريعة</button>
          <p id="camMsg" style="color:var(--muted);"></p>
        </div>
        <div id="view-music" class="app-screen hidden" style="text-align:center;">
          <div class="stat-card"><span>المسار</span><b>HappyOS Synth Beat</b></div>
          <button type="button" class="btn accent" id="playBeat">تشغيل نغمة</button>
        </div>
        <div id="view-flash" class="app-screen hidden" style="text-align:center;">
          <button type="button" class="btn accent" id="flashToggle">تشغيل / إطفاء المصباح</button>
        </div>
        <div id="view-dice" class="app-screen hidden" style="text-align:center;">
          <div style="font-size:3.5rem;" id="diceVal">🎲</div>
          <button type="button" class="btn accent" id="rollDice">ارمِ النرد</button>
        </div>
        <div id="view-pass" class="app-screen hidden">
          <div class="stat-card"><span>كلمة مرور قوية</span><b id="passVal">--------</b></div>
          <button type="button" class="btn accent" id="genPass">توليد كلمة سر</button>
        </div>
        <div id="view-calendar" class="app-screen hidden">
          <div class="stat-card"><span>التاريخ</span><b id="calToday">--</b></div>
          <p style="color:var(--muted);">ملاحظة: راجع ملخص الفصل الثالث قبل الامتحان.</p>
        </div>
        <div id="view-contacts" class="app-screen hidden">
          <div class="stat-card"><span>مرتضى</span><b>HappyOS Dev</b></div>
          <div class="stat-card"><span>فريق الدعم</span><b>مختبر النظام</b></div>
        </div>
        <div id="view-files" class="app-screen hidden">
          <div class="stat-card"><span>index.html</span><b>HappyOS v5</b></div>
          <div class="stat-card"><span>manifest.json</span><b>PWA v5</b></div>
        </div>
        <div id="view-qr" class="app-screen hidden">
          <input type="text" id="qrText" placeholder="نص أو رابط...">
          <button type="button" class="btn accent" id="qrGen">توليد رمز نصي</button>
          <div class="stat-card"><span>الرمز</span><b id="qrOut">--</b></div>
        </div>
        <div id="view-clip" class="app-screen hidden">
          <textarea id="clipArea" placeholder="الصق أو اكتب هنا..."></textarea>
          <button type="button" class="btn accent" id="clipSave">حفظ في الحافظة المحلية</button>
        </div>
        <div id="view-store" class="app-screen hidden">
          <div class="stat-card"><span>حزمة ألعاب v5</span><b>مثبتة</b></div>
          <div class="stat-card"><span>حزمة الثيمات</span><b>5 ثيمات</b></div>
        </div>
        <div id="view-hub" class="app-screen hidden" style="text-align:center;">
          <a class="btn accent" href="https://mumu66223-ship-it.github.io/" target="_blank" rel="noopener">فتح مركز الألعاب الخارجي</a>
        </div>

        <!-- النظام -->
        <div id="view-sysmon" class="app-screen hidden">
          <div class="stat-card"><span>الاتصال</span><b id="sysNet">--</b></div>
          <div class="stat-card"><span>الشاشة</span><b id="sysScr">--</b></div>
          <div class="stat-card"><span>تخزين HappyOS</span><b id="sysStore">--</b></div>
          <button type="button" class="btn accent" id="benchBtn">اختبار سرعة الواجهة</button>
          <p id="benchOut" style="color:var(--muted);"></p>
        </div>

        <!-- الإعدادات -->
        <div id="view-settings" class="app-screen hidden">
          <label style="color:var(--muted);">اسم المستخدم</label>
          <input type="text" id="nameInput" placeholder="مرتضى">
          <label style="color:var(--muted);">ثيم النظام</label>
          <div class="row">
            <button type="button" class="btn" data-theme="theme-green">🟢</button>
            <button type="button" class="btn" data-theme="theme-red">🔴</button>
            <button type="button" class="btn" data-theme="theme-gold">🟡</button>
            <button type="button" class="btn" data-theme="theme-cyan">🔵</button>
            <button type="button" class="btn" data-theme="theme-violet">🟣</button>
          </div>
          <div class="row">
            <button type="button" class="btn" id="soundToggle">🔊 الصوت: شغال</button>
            <button type="button" class="btn" id="wipeScores">تصفير الأرقام</button>
          </div>
          <button type="button" class="btn accent" id="saveSettings">حفظ</button>
        </div>

        <!-- عن النظام -->
        <div id="view-info" class="app-screen hidden">
          <h3 style="margin-top:0;">HappyOS Phone v5</h3>
          <p style="color:var(--muted);line-height:1.7;">25 تطبيقاً عبر 3 صفحات، متصفح داخلي، 9 ألعاب، حاسبة فيزياء الفصل الثالث، و5 ثيمات.</p>
        </div>
      </div>
      <div class="home-bar" id="homeBar"></div>
    </section>
  </div>

  <script>
    (function () {
      const byId = (id) => document.getElementById(id);
      const titles = {
        browser:"المتصفح", games:"الألعاب", notes:"المفكرة", calc:"الحاسبة", todo:"المهام", alarm:"العدّاد",
        timer:"المؤقت", weather:"الطقس", converter:"المحوّل", camera:"الكاميرا", music:"الصوتيات", settings:"الإعدادات",
        physics:"الفيزياء", flash:"المصباح", dice:"النرد", pass:"كلمات السر", calendar:"التقويم", contacts:"جهات الاتصال",
        files:"الملفات", qr:"مولّد QR", sysmon:"النظام", clip:"الحافظة", store:"المتجر", hub:"مركز الألعاب", info:"عن النظام"
      };

      let soundOn = localStorage.getItem("happy_sound") !== "off";
      let audioCtx = null;
      function beep(freq = 520, ms = 35) {
        if (!soundOn) return;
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
        if (dt !== lastDt) { lastDt = dt; byId("widgetDate").textContent = dt; byId("lockDate").textContent = dt; byId("calToday").textContent = dt; }
      }
      syncClock();
      let clockTimer = setInterval(syncClock, 15000);

      // المتصفح
      function loadUrl(u) {
        const clean = /^https?:\/\//i.test(u) ? u : "https://" + u;
        byId("urlInput").value = clean;
        byId("extLink").href = clean;
        byId("webFrame").src = clean;
      }
      byId("goUrl").addEventListener("click", () => loadUrl(byId("urlInput").value.trim() || "https://mumu66223-ship-it.github.io/"));
      document.querySelectorAll("[data-url]").forEach((b) => b.addEventListener("click", () => loadUrl(b.getAttribute("data-url"))));

      // Canvas DPI helper
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      function setupCanvas(id, w, h) {
        const c = byId(id), ctx = c.getContext("2d");
        c.width = w * dpr; c.height = h * dpr; ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        return { c, ctx, w, h };
      }

      // Flappy
      const fb = setupCanvas("flappyCanvas", 360, 250);
      let fbRaf = null, fbRunning = false, fbOver = false, birdY = 120, birdVy = 0, score = 0, pipes = [], frame = 0;
      let best = Number(localStorage.getItem("happy_fb_best") || 0);
      byId("fbBest").textContent = String(best);
      function resetFlappy() { birdY = 120; birdVy = 0; score = 0; pipes = []; frame = 0; fbOver = false; byId("fbScore").textContent = "0"; }
      function drawFlappy() {
        fb.ctx.fillStyle = "#0ea5e9"; fb.ctx.fillRect(0, 0, fb.w, fb.h);
        fb.ctx.fillStyle = "#16a34a";
        pipes.forEach((p) => { fb.ctx.fillRect(p.x, 0, 44, p.top); fb.ctx.fillRect(p.x, p.top + 90, 44, fb.h - p.top - 90); });
        fb.ctx.fillStyle = "#15803d"; fb.ctx.fillRect(0, fb.h - 20, fb.w, 20);
        fb.ctx.fillStyle = "#facc15"; fb.ctx.beginPath(); fb.ctx.arc(78, birdY, 12, 0, Math.PI * 2); fb.ctx.fill();
        fb.ctx.textAlign = "center"; fb.ctx.fillStyle = "#fff";
        if (!fbRunning && !fbOver) { fb.ctx.font = "bold 17px sans-serif"; fb.ctx.fillText("اضغط للطيران", fb.w / 2, fb.h / 2); }
        if (fbOver) { fb.ctx.fillStyle = "rgba(2,6,23,0.65)"; fb.ctx.fillRect(0, 0, fb.w, fb.h); fb.ctx.fillStyle = "#fff"; fb.ctx.font = "bold 19px sans-serif"; fb.ctx.fillText("انتهت • " + score, fb.w / 2, fb.h / 2); }
      }
      function loopFlappy() {
        if (!fbRunning) return;
        frame++; birdVy += 0.42; birdY += birdVy;
        if (frame % 95 === 0) pipes.push({ x: fb.w, top: 24 + Math.random() * 105, passed: false });
        for (let i = pipes.length - 1; i >= 0; i--) {
          const p = pipes[i]; p.x -= 2.3;
          if (!p.passed && p.x + 44 < 78) { p.passed = true; score++; beep(780, 25); byId("fbScore").textContent = String(score); if (score > best) { best = score; localStorage.setItem("happy_fb_best", String(best)); byId("fbBest").textContent = String(best); } }
          if (78 + 10 > p.x && 78 - 10 < p.x + 44 && (birdY - 10 < p.top || birdY + 10 > p.top + 90)) { fbRunning = false; fbOver = true; beep(180, 120); }
          if (p.x < -50) pipes.splice(i, 1);
        }
        if (birdY + 12 > fb.h - 20 || birdY < 12) { fbRunning = false; fbOver = true; beep(180, 120); }
        drawFlappy(); if (fbRunning) fbRaf = requestAnimationFrame(loopFlappy);
      }
      function flap(e) { if (e && e.cancelable) e.preventDefault(); beep(540, 22); if (!fbRunning) { resetFlappy(); fbRunning = true; birdVy = -7; cancelAnimationFrame(fbRaf); fbRaf = requestAnimationFrame(loopFlappy); return; } birdVy = -7; }
      fb.c.addEventListener("pointerdown", flap, { passive: false });
      byId("fbStartBtn").addEventListener("pointerdown", flap, { passive: false });
      function stopFlappy() { fbRunning = false; cancelAnimationFrame(fbRaf); }

      // Snake
      const sn = setupCanvas("snakeCanvas", 360, 250), cell = 15;
      let snTimer = null, snake = [], dir = { x: 1, y: 0 }, food = { x: 8, y: 8 }, snScore = 0;
      let snBest = Number(localStorage.getItem("happy_sn_best") || 0);
      byId("snBest").textContent = String(snBest);
      function spawnFood() { food = { x: Math.floor(Math.random() * (sn.w / cell)), y: Math.floor(Math.random() * (sn.h / cell)) }; }
      function drawSnake() {
        sn.ctx.fillStyle = "#020617"; sn.ctx.fillRect(0, 0, sn.w, sn.h);
        sn.ctx.fillStyle = "#f43f5e"; sn.ctx.fillRect(food.x * cell + 2, food.y * cell + 2, cell - 4, cell - 4);
        snake.forEach((s, i) => { sn.ctx.fillStyle = i === 0 ? "#4ade80" : "#16a34a"; sn.ctx.fillRect(s.x * cell + 1, s.y * cell + 1, cell - 2, cell - 2); });
      }
      function stopSnake() { clearInterval(snTimer); snTimer = null; }
      function startSnake() {
        stopSnake(); snake = [{ x: 6, y: 8 }, { x: 5, y: 8 }, { x: 4, y: 8 }]; dir = { x: 1, y: 0 }; snScore = 0; byId("snScore").textContent = "0"; spawnFood(); drawSnake();
        snTimer = setInterval(() => {
          const head = { x: snake[0].x + dir.x, y: snake[0].y + dir.y };
          if (head.x < 0 || head.y < 0 || head.x >= sn.w / cell || head.y >= sn.h / cell || snake.some((s) => s.x === head.x && s.y === head.y)) { stopSnake(); beep(180, 120); return; }
          snake.unshift(head);
          if (head.x === food.x && head.y === food.y) { snScore++; beep(820, 25); byId("snScore").textContent = String(snScore); if (snScore > snBest) { snBest = snScore; localStorage.setItem("happy_sn_best", String(snBest)); byId("snBest").textContent = String(snBest); } spawnFood(); }
          else snake.pop();
          drawSnake();
        }, 125);
      }
      function setDir(d) {
        if (d === "up" && dir.y !== 1) dir = { x: 0, y: -1 };
        if (d === "down" && dir.y !== -1) dir = { x: 0, y: 1 };
        if (d === "left" && dir.x !== 1) dir = { x: -1, y: 0 };
        if (d === "right" && dir.x !== -1) dir = { x: 1, y: 0 };
      }
      document.querySelectorAll("[data-dir]").forEach((b) => b.addEventListener("click", () => setDir(b.getAttribute("data-dir"))));
      byId("snRestart").addEventListener("click", startSnake);

      // 2048
      let gBoard = Array(16).fill(0), gScore = 0;
      function spawn2048() { const empty = gBoard.map((v, i) => v === 0 ? i : -1).filter((i) => i >= 0); if (empty.length) gBoard[empty[Math.floor(Math.random() * empty.length)]] = Math.random() < 0.9 ? 2 : 4; }
      function render2048() {
        const el = byId("g2048Grid"), frag = document.createDocumentFragment();
        gBoard.forEach((v) => { const d = document.createElement("div"); d.className = "g2048-tile"; d.textContent = v || ""; if (v >= 128) { d.style.background = "#16a34a"; d.style.color = "#07111a"; } else if (v >= 16) d.style.background = "#1d4ed8"; frag.appendChild(d); });
        el.replaceChildren(frag); byId("g2048Score").textContent = String(gScore);
      }
      function reset2048() { gBoard = Array(16).fill(0); gScore = 0; spawn2048(); spawn2048(); render2048(); }
      function slideRow(row) {
        const arr = row.filter(Boolean), out = [];
        for (let i = 0; i < arr.length; i++) { if (arr[i] === arr[i + 1]) { gScore += arr[i] * 2; out.push(arr[i] * 2); i++; } else out.push(arr[i]); }
        while (out.length < 4) out.push(0); return out;
      }
      function move2048(dirName) {
        const prev = gBoard.slice();
        for (let r = 0; r < 4; r++) {
          let line = [0,1,2,3].map((c) => dirName === "left" ? gBoard[r * 4 + c] : dirName === "right" ? gBoard[r * 4 + (3 - c)] : dirName === "up" ? gBoard[c * 4 + r] : gBoard[(3 - c) * 4 + r]);
          line = slideRow(line);
          [0,1,2,3].forEach((c) => { if (dirName === "left") gBoard[r * 4 + c] = line[c]; else if (dirName === "right") gBoard[r * 4 + (3 - c)] = line[c]; else if (dirName === "up") gBoard[c * 4 + r] = line[c]; else gBoard[(3 - c) * 4 + r] = line[c]; });
        }
        if (gBoard.some((v, i) => v !== prev[i])) { beep(640, 20); spawn2048(); render2048(); }
      }
      document.querySelectorAll("[data-m2048]").forEach((b) => b.addEventListener("click", () => move2048(b.getAttribute("data-m2048"))));
      byId("g2048Reset").addEventListener("click", reset2048);

      // Memory
      const emojis = ["🚀","⚡","🎮","🔥","💎","🎧","🌙","🏆"];
      let memCards = [], memOpen = [], memMatched = new Set(), memMoves = 0, memLock = false;
      function initMemory() { memCards = [...emojis, ...emojis].sort(() => Math.random() - 0.5); memOpen = []; memMatched.clear(); memMoves = 0; memLock = false; byId("memMoves").textContent = "0"; renderMemory(); }
      function renderMemory() {
        const grid = byId("memGrid"), frag = document.createDocumentFragment();
        memCards.forEach((em, i) => {
          const btn = document.createElement("button"); btn.type = "button";
          const show = memOpen.includes(i) || memMatched.has(i);
          btn.className = "mem-card" + (show ? " open" : ""); btn.textContent = show ? em : "？";
          btn.addEventListener("click", () => {
            if (memLock || show) return; beep(560, 20); memOpen.push(i); renderMemory();
            if (memOpen.length === 2) { memMoves++; byId("memMoves").textContent = String(memMoves); const [a, b] = memOpen; if (memCards[a] === memCards[b]) { memMatched.add(a); memMatched.add(b); memOpen = []; renderMemory(); } else { memLock = true; setTimeout(() => { memOpen = []; memLock = false; renderMemory(); }, 550); } }
          });
          frag.appendChild(btn);
        });
        grid.replaceChildren(frag);
      }
      byId("memReset").addEventListener("click", initMemory);

      // Reaction
      let reactState = "idle", reactStart = 0, reactTimer = null, reactBest = Number(localStorage.getItem("happy_react_best") || 0);
      byId("reactBest").textContent = reactBest ? reactBest + " ms" : "--";
      const reactBtn = byId("reactBtn");
      function resetReact() { clearTimeout(reactTimer); reactState = "idle"; reactBtn.className = "tap-zone"; reactBtn.textContent = "اضغط للبدء"; }
      reactBtn.addEventListener("click", () => {
        if (reactState === "idle" || reactState === "done") { reactState = "wait"; reactBtn.className = "tap-zone wait"; reactBtn.textContent = "انتظر الأخضر..."; reactTimer = setTimeout(() => { reactState = "ready"; reactBtn.className = "tap-zone ready"; reactBtn.textContent = "اضغط الآن!"; reactStart = performance.now(); }, 1000 + Math.random() * 2000); }
        else if (reactState === "wait") { clearTimeout(reactTimer); reactState = "done"; reactBtn.className = "tap-zone"; reactBtn.textContent = "استعجلت! أعد"; }
        else { const ms = Math.round(performance.now() - reactStart); reactState = "done"; reactBtn.className = "tap-zone"; reactBtn.textContent = ms + " ms • أعد"; beep(780, 40); if (!reactBest || ms < reactBest) { reactBest = ms; localStorage.setItem("happy_react_best", String(ms)); byId("reactBest").textContent = ms + " ms"; } }
      });

      // Tap + XO + Guess + Pong
      let tapCount = 0, tapTime = 10, tapTimer = null, tapActive = false, tapBest = Number(localStorage.getItem("happy_tap_best") || 0);
      byId("tapBest").textContent = String(tapBest);
      function resetTap() { clearInterval(tapTimer); tapTimer = null; tapActive = false; tapCount = 0; tapTime = 10; byId("tapCount").textContent = "0"; byId("tapTime").textContent = "10"; byId("tapLabel").textContent = "اضغط للبدء!"; }
      byId("tapBtn").addEventListener("pointerdown", (e) => {
        e.preventDefault(); if (!tapActive && tapTime === 0) return;
        if (!tapActive) { tapActive = true; byId("tapLabel").textContent = "انقر بسرعة!"; tapTimer = setInterval(() => { tapTime--; byId("tapTime").textContent = String(tapTime); if (tapTime <= 0) { clearInterval(tapTimer); tapActive = false; byId("tapLabel").textContent = "انتهى! (" + tapCount + ")"; if (tapCount > tapBest) { tapBest = tapCount; localStorage.setItem("happy_tap_best", String(tapBest)); byId("tapBest").textContent = String(tapBest); } } }, 1000); }
        tapCount++; beep(620, 18); byId("tapCount").textContent = String(tapCount);
      }, { passive: false });
      byId("tapReset").addEventListener("click", resetTap);

      let xoBoard = Array(9).fill(""), xoTurn = "X", xoOver = false;
      const winLines = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
      function checkXoWin(b) { for (const [a,c,d] of winLines) if (b[a] && b[a] === b[c] && b[a] === b[d]) return b[a]; return b.includes("") ? null : "draw"; }
      function renderXo() {
        const g = byId("xoGrid"), frag = document.createDocumentFragment();
        xoBoard.forEach((v, i) => { const btn = document.createElement("button"); btn.type = "button"; btn.className = "xo-cell"; btn.textContent = v; btn.addEventListener("click", () => { if (xoOver || xoBoard[i]) return; xoBoard[i] = xoTurn; beep(520, 22); const res = checkXoWin(xoBoard); if (res) { xoOver = true; byId("xoStatus").textContent = res === "draw" ? "تعادل!" : "الفائز: " + res; } else { xoTurn = xoTurn === "X" ? "O" : "X"; byId("xoStatus").textContent = "دور: " + xoTurn; } renderXo(); }); frag.appendChild(btn); });
        g.replaceChildren(frag);
      }
      byId("xoReset").addEventListener("click", () => { xoBoard = Array(9).fill(""); xoTurn = "X"; xoOver = false; byId("xoStatus").textContent = "دور: X"; renderXo(); });
      renderXo();

      let secret = 1 + Math.floor(Math.random() * 50), gsTries = 0;
      byId("gsBtn").addEventListener("click", () => {
        const n = Number(byId("gsInput").value); if (!n) return; gsTries++; byId("gsTries").textContent = String(gsTries);
        if (n === secret) { byId("gsMsg").textContent = "مضبوط! جولة جديدة."; secret = 1 + Math.floor(Math.random() * 50); gsTries = 0; beep(840, 60); }
        else byId("gsMsg").textContent = n < secret ? "أكبر ↑" : "أصغر ↓";
      });

      const pg = setupCanvas("pongCanvas", 360, 240);
      let pgRaf = null, pgRunning = false, bx = 180, by = 120, bvx = 3.2, bvy = 2.6, px = 140, pgScore = 0;
      function drawPong() {
        pg.ctx.fillStyle = "#020617"; pg.ctx.fillRect(0, 0, pg.w, pg.h);
        pg.ctx.fillStyle = "#22c55e"; pg.ctx.fillRect(px, pg.h - 18, 80, 10);
        pg.ctx.fillStyle = "#f8fafc"; pg.ctx.beginPath(); pg.ctx.arc(bx, by, 8, 0, Math.PI * 2); pg.ctx.fill();
      }
      function stopPong() { pgRunning = false; cancelAnimationFrame(pgRaf); }
      function loopPong() {
        if (!pgRunning) return;
        bx += bvx; by += bvy;
        if (bx < 8 || bx > pg.w - 8) bvx *= -1;
        if (by < 8) bvy *= -1;
        if (by > pg.h - 26 && bx > px && bx < px + 80) { bvy = -Math.abs(bvy); pgScore++; byId("pgScore").textContent = String(pgScore); beep(720, 20); }
        if (by > pg.h + 10) { stopPong(); beep(180, 120); return; }
        drawPong(); pgRaf = requestAnimationFrame(loopPong);
      }
      pg.c.addEventListener("pointermove", (e) => { const r = pg.c.getBoundingClientRect(); px = Math.max(0, Math.min(pg.w - 80, e.clientX - r.left - 40)); });
      byId("pgStart").addEventListener("click", () => { stopPong(); bx = 180; by = 120; bvx = 3.2; bvy = 2.6; pgScore = 0; byId("pgScore").textContent = "0"; pgRunning = true; pgRaf = requestAnimationFrame(loopPong); });
      drawPong();

      function stopAllGames() { stopFlappy(); stopSnake(); stopPong(); clearTimeout(reactTimer); }
      document.querySelectorAll("[data-game]").forEach((btn) => btn.addEventListener("click", () => {
        stopAllGames(); const g = btn.getAttribute("data-game");
        document.querySelectorAll("[data-game]").forEach((b) => b.classList.toggle("accent", b === btn));
        document.querySelectorAll(".game-panel").forEach((p) => p.classList.add("hidden"));
        byId("game-" + g).classList.remove("hidden");
        if (g === "flappy") { resetFlappy(); drawFlappy(); }
        if (g === "snake") startSnake();
        if (g === "g2048") reset2048();
        if (g === "memory") initMemory();
        if (g === "react") resetReact();
        if (g === "tap") resetTap();
      }));

      // أدوات إضافية
      let cdSec = 60, cdTimer = null;
      function drawCd() { byId("cdDisp").textContent = String(Math.floor(cdSec / 60)).padStart(2, "0") + ":" + String(cdSec % 60).padStart(2, "0"); }
      document.querySelectorAll("[data-cd]").forEach((b) => b.addEventListener("click", () => { clearInterval(cdTimer); cdTimer = null; cdSec = Number(b.getAttribute("data-cd")); drawCd(); }));
      byId("cdToggle").addEventListener("click", () => { if (cdTimer) { clearInterval(cdTimer); cdTimer = null; return; } if (cdSec <= 0) cdSec = 60; cdTimer = setInterval(() => { cdSec--; drawCd(); if (cdSec <= 0) { clearInterval(cdTimer); cdTimer = null; beep(880, 260); byId("cdMsg").textContent = "انتهى!"; } }, 1000); });
      byId("cdReset").addEventListener("click", () => { clearInterval(cdTimer); cdTimer = null; cdSec = 60; drawCd(); });

      function calcConv() {
        const v = parseFloat(byId("convInput").value); if (Number.isNaN(v)) { byId("convOut").textContent = "--"; return; }
        const m = byId("convMode").value;
        const r = m === "cm_m" ? v / 100 : m === "m_cm" ? v * 100 : m === "kg_g" ? v * 1000 : (v * 9) / 5 + 32;
        byId("convOut").textContent = String(Number(r.toFixed(4)));
      }
      byId("convInput").addEventListener("input", calcConv); byId("convMode").addEventListener("change", calcConv);

      byId("phCalc").addEventListener("click", () => {
        const f = parseFloat(byId("phF").value), a = parseFloat(byId("phA").value);
        if (!Number.isNaN(f) && !Number.isNaN(a) && a !== 0) { byId("phOut").textContent = (f / a).toFixed(2) + " Pa"; byId("phWApp").textContent = Math.max(0, f - 15).toFixed(1) + " N"; }
      });

      let flashOn = false;
      byId("flashToggle").addEventListener("click", () => { flashOn = !flashOn; byId("view-flash").style.background = flashOn ? "#f8fafc" : "var(--glass-strong)"; byId("view-flash").style.color = flashOn ? "#020617" : "var(--text)"; });
      byId("snapBtn").addEventListener("click", () => { beep(920, 40); byId("camMsg").textContent = "تم حفظ لقطة تجريبية."; });
      byId("playBeat").addEventListener("click", () => { beep(440, 90); setTimeout(() => beep(660, 120), 110); });
      byId("rollDice").addEventListener("click", () => { const n = 1 + Math.floor(Math.random() * 6); byId("diceVal").textContent = "🎲 " + n; beep(520, 35); });
      byId("genPass").addEventListener("click", () => { const chars = "ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnpqrstuvwxyz23456789@#$"; let p = ""; for (let i = 0; i < 12; i++) p += chars[Math.floor(Math.random() * chars.length)]; byId("passVal").textContent = p; });
      byId("qrGen").addEventListener("click", () => { const t = byId("qrText").value.trim() || "HappyOS"; byId("qrOut").textContent = "QR:" + btoa(unescape(encodeURIComponent(t))).slice(0, 16); });
      byId("clipArea").value = localStorage.getItem("happy_clip") || "";
      byId("clipSave").addEventListener("click", () => { localStorage.setItem("happy_clip", byId("clipArea").value); beep(600, 30); });

      function refreshSysMon() {
        byId("sysNet").textContent = navigator.onLine ? "متصل" : "أوفلاين";
        byId("sysScr").textContent = window.innerWidth + "×" + window.innerHeight + " (" + dpr + "x)";
        let bytes = 0; for (let i = 0; i < localStorage.length; i++) { const k = localStorage.key(i); bytes += (k.length + (localStorage.getItem(k) || "").length) * 2; }
        byId("sysStore").textContent = (bytes / 1024).toFixed(1) + " KB";
      }
      byId("benchBtn").addEventListener("click", () => { const t0 = performance.now(); let s = 0; for (let i = 0; i < 200000; i++) s += i % 7; byId("benchOut").textContent = (performance.now() - t0).toFixed(1) + " ms (" + s + ")"; });

      function openView(name) { beep(520, 25); stopAllGames(); document.querySelectorAll(".app-screen").forEach((el) => el.classList.add("hidden")); byId("view-" + name)?.classList.remove("hidden"); byId("appContent").scrollTop = 0; byId("appTitle").textContent = titles[name] || "HappyOS"; byId("appView").classList.remove("hidden"); if (name === "games") { resetFlappy(); drawFlappy(); } if (name === "sysmon") refreshSysMon(); if (name === "browser" && byId("webFrame").src === "about:blank") loadUrl(byId("urlInput").value); }
      function closeView() { stopAllGames(); byId("appView").classList.add("hidden"); }
      document.querySelectorAll("[data-open]").forEach((btn) => btn.addEventListener("click", () => openView(btn.getAttribute("data-open"))));
      byId("closeApp").addEventListener("click", closeView); byId("homeBar").addEventListener("click", closeView);
      document.addEventListener("visibilitychange", () => { if (document.hidden) { stopAllGames(); clearInterval(clockTimer); clockTimer = null; } else { syncClock(); if (!clockTimer) clockTimer = setInterval(syncClock, 15000); } });

      const pagesEl = byId("pages"), dots = document.querySelectorAll(".dot");
      let scrollRaf = null;
      pagesEl.addEventListener("scroll", () => { if (scrollRaf) return; scrollRaf = requestAnimationFrame(() => { const idx = Math.round(pagesEl.scrollLeft / Math.max(pagesEl.clientWidth, 1)); dots.forEach((d, i) => d.classList.toggle("active", i === idx)); scrollRaf = null; }); }, { passive: true });
      dots.forEach((d) => d.addEventListener("click", () => pagesEl.scrollTo({ left: Number(d.getAttribute("data-page")) * pagesEl.clientWidth, behavior: "smooth" })));

      const notesArea = byId("notesArea"); notesArea.value = localStorage.getItem("happy_phone_notes") || "";
      byId("saveNotes").addEventListener("click", () => { localStorage.setItem("happy_phone_notes", notesArea.value); byId("notesMsg").textContent = "تم الحفظ."; });
      byId("copyNotes").addEventListener("click", async () => { try { await navigator.clipboard.writeText(notesArea.value); byId("notesMsg").textContent = "تم النسخ."; } catch { byId("notesMsg").textContent = "تعذر النسخ."; } });
      byId("clearNotes").addEventListener("click", () => { notesArea.value = ""; localStorage.removeItem("happy_phone_notes"); byId("notesMsg").textContent = "تم المسح."; });

      let expr = ""; const calcFrag = document.createDocumentFragment();
      ["7","8","9","/","4","5","6","*","1","2","3","-","C","0","=","+"].forEach((k) => {
        const b = document.createElement("button"); b.type = "button"; b.className = "btn" + (k === "=" ? " accent" : ""); b.textContent = k;
        b.addEventListener("click", () => { beep(480, 18); if (k === "C") { expr = ""; byId("calcDisp").textContent = "0"; return; } if (k === "=") { try { if (!/^[0-9+\-*/().\s]+$/.test(expr)) return; const val = Function('"use strict";return (' + expr + ')')(); expr = String(Number.isFinite(val) ? val : 0); byId("calcDisp").textContent = expr; } catch { byId("calcDisp").textContent = "خطأ"; expr = ""; } return; } expr += k; byId("calcDisp").textContent = expr; });
        calcFrag.appendChild(b);
      });
      byId("calcGrid").replaceChildren(calcFrag);

      let todos = []; try { todos = JSON.parse(localStorage.getItem("happy_phone_todos") || "[]"); } catch { todos = []; }
      function renderTodos() {
        const list = byId("todoList"), frag = document.createDocumentFragment();
        todos.forEach((t, i) => {
          const row = document.createElement("div"); row.className = "todo-item";
          const item = document.createElement("button"); item.type = "button"; item.className = "btn todo-text"; item.style.textDecoration = t.done ? "line-through" : "none"; item.style.opacity = t.done ? "0.6" : "1"; item.textContent = (t.done ? "✓ " : "○ ") + t.text;
          item.addEventListener("click", () => { todos[i].done = !todos[i].done; localStorage.setItem("happy_phone_todos", JSON.stringify(todos)); renderTodos(); });
          const del = document.createElement("button"); del.type = "button"; del.className = "btn"; del.textContent = "🗑️";
          del.addEventListener("click", () => { todos.splice(i, 1); localStorage.setItem("happy_phone_todos", JSON.stringify(todos)); renderTodos(); });
          row.append(item, del); frag.appendChild(row);
        });
        list.replaceChildren(frag);
      }
      byId("addTodo").addEventListener("click", () => { const v = (byId("todoInput").value || "").trim(); if (!v) return; todos.unshift({ text: v, done: false }); localStorage.setItem("happy_phone_todos", JSON.stringify(todos)); byId("todoInput").value = ""; renderTodos(); });
      renderTodos();

      let sec = 0, interval = null;
      function drawTimer() { byId("timerDisp").textContent = String(Math.floor(sec / 60)).padStart(2, "0") + ":" + String(sec % 60).padStart(2, "0"); }
      byId("timerStart").addEventListener("click", () => { if (interval) { clearInterval(interval); interval = null; return; } interval = setInterval(() => { sec++; drawTimer(); }, 1000); });
      byId("timerReset").addEventListener("click", () => { clearInterval(interval); interval = null; sec = 0; drawTimer(); });

      const allowedThemes = ["theme-green", "theme-red", "theme-gold", "theme-cyan", "theme-violet"];
      const savedName = localStorage.getItem("happy_phone_name") || "مرتضى";
      let themeChoice = localStorage.getItem("happy_phone_theme") || "theme-green";
      if (!allowedThemes.includes(themeChoice)) themeChoice = "theme-green";
      function applyTheme(t) { document.body.classList.remove(...allowedThemes); document.body.classList.add(t); document.querySelectorAll("[data-theme]").forEach((btn) => btn.classList.toggle("selected", btn.getAttribute("data-theme") === t)); }
      function updateSoundBtn() { byId("soundToggle").textContent = soundOn ? "🔊 الصوت: شغال" : "🔇 الصوت: مكتوم"; }
      byId("nameInput").value = savedName; byId("ownerLabel").textContent = savedName; byId("lockGreeting").textContent = "أهلاً " + savedName;
      applyTheme(themeChoice); updateSoundBtn();
      byId("soundToggle").addEventListener("click", () => { soundOn = !soundOn; localStorage.setItem("happy_sound", soundOn ? "on" : "off"); updateSoundBtn(); if (soundOn) beep(600, 35); });
      byId("wipeScores").addEventListener("click", () => { ["happy_fb_best", "happy_sn_best", "happy_tap_best", "happy_react_best"].forEach((k) => localStorage.removeItem(k)); best = snBest = tapBest = reactBest = 0; byId("fbBest").textContent = byId("snBest").textContent = byId("tapBest").textContent = "0"; byId("reactBest").textContent = "--"; beep(300, 80); });
      document.querySelectorAll("[data-theme]").forEach((b) => b.addEventListener("click", () => { themeChoice = b.getAttribute("data-theme"); applyTheme(themeChoice); }));
      byId("saveSettings").addEventListener("click", () => { const n = (byId("nameInput").value || "").trim() || "مرتضى"; localStorage.setItem("happy_phone_name", n); localStorage.setItem("happy_phone_theme", themeChoice); byId("ownerLabel").textContent = n; byId("lockGreeting").textContent = "أهلاً " + n; applyTheme(themeChoice); beep(700, 40); });
    })();
  </script>
</body>
</html>
