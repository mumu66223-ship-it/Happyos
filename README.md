# Happyos
نظام هاتف بسيط من مطور واحد
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <meta name="apple-mobile-web-app-title" content="HappyOS">
  <title>HappyOS Phone</title>
  <style>
    :root {
      --bg1: #0b1220;
      --bg2: #064e3b;
      --accent: #22c55e;
      --glass: rgba(255, 255, 255, 0.12);
      --glass-strong: #0b1222;
      --border: rgba(255, 255, 255, 0.16);
      --text: #f8fafc;
      --muted: #cbd5e1;
    }
    body.theme-green {
      --bg2: #064e3b;
      --accent: #22c55e;
    }
    body.theme-red {
      --bg2: #7f1d1d;
      --accent: #f43f5e;
    }
    body.theme-gold {
      --bg2: #78350f;
      --accent: #facc15;
    }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, sans-serif;
      -webkit-tap-highlight-color: transparent;
      touch-action: manipulation;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }
    textarea, input {
      user-select: text;
      -webkit-user-select: text;
      touch-action: auto;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: radial-gradient(circle at 20% 15%, var(--bg2), var(--bg1) 70%);
      color: var(--text);
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 12px;
    }

    .phone {
      width: 100%;
      max-width: 420px;
      height: min(860px, 95vh);
      border-radius: 38px;
      border: 6px solid #334155;
      background: rgba(15, 23, 42, 0.65);
      backdrop-filter: blur(18px);
      box-shadow: 0 25px 70px rgba(0, 0, 0, 0.6);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      position: relative;
    }

    .status-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 20px 6px;
      font-size: 0.82rem;
      font-weight: 700;
      z-index: 5;
    }
    .notch { width: 112px; height: 22px; background: #020617; border-radius: 999px; }

    .home {
      flex: 1;
      padding: 14px 18px 10px;
      display: flex;
      flex-direction: column;
      gap: 16px;
      overflow-y: auto;
    }
    .widget {
      background: var(--glass);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 14px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .widget-time { font-size: 2rem; font-weight: 800; line-height: 1; font-variant-numeric: tabular-nums; }
    .widget-sub { font-size: 0.85rem; color: var(--muted); margin-top: 4px; }

    .pages {
      display: flex;
      overflow-x: auto;
      scroll-snap-type: x mandatory;
      scrollbar-width: none;
      gap: 12px;
      flex: 1;
    }
    .pages::-webkit-scrollbar { display: none; }
    .page {
      min-width: 100%;
      scroll-snap-align: start;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      grid-auto-rows: max-content;
      gap: 16px 10px;
      align-content: start;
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
      width: 60px;
      height: 60px;
      border-radius: 17px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 1.75rem;
      box-shadow: 0 8px 18px rgba(0, 0, 0, 0.32);
      border: 1px solid rgba(255,255,255,0.2);
    }
    .app-label { font-size: 0.75rem; font-weight: 600; text-shadow: 0 1px 4px rgba(0,0,0,0.7); }

    .dots { display: flex; justify-content: center; gap: 7px; padding-bottom: 6px; }
    .dot { width: 7px; height: 7px; border-radius: 999px; background: rgba(255,255,255,0.35); border: none; padding: 0; cursor: pointer; }
    .dot.active { width: 18px; background: var(--accent); }

    .dock {
      margin: 0 14px 14px;
      padding: 10px 12px;
      border-radius: 26px;
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid var(--border);
      backdrop-filter: blur(16px);
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }
    .dock .icon-box { width: 54px; height: 54px; border-radius: 15px; font-size: 1.55rem; }

    .app-view {
      position: absolute;
      inset: 0;
      background: var(--glass-strong);
      display: flex;
      flex-direction: column;
      z-index: 30;
    }
    .hidden { display: none !important; }

    .app-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 44px 16px 12px;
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
      padding: 16px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 12px;
      background: var(--glass-strong);
    }

    textarea, input {
      width: 100%;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: #020617;
      color: var(--text);
      padding: 12px;
      font-size: 0.95rem;
      outline: none;
    }
    textarea { min-height: 220px; resize: none; line-height: 1.6; }

    .btn {
      padding: 12px;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: var(--glass);
      color: var(--text);
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
      text-align: center;
    }
    .btn.accent { background: var(--accent); color: #07111a; border: none; }
    .btn.selected { outline: 2px solid var(--text); }
    .row { display: flex; gap: 8px; }
    .row > * { flex: 1; }

    .calc-disp {
      background: #020617;
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      font-size: 1.8rem;
      text-align: left;
      direction: ltr;
      font-variant-numeric: tabular-nums;
    }
    .calc-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }

    .game-hud {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 14px;
      font-weight: 700;
      font-size: 0.9rem;
    }
    canvas#flappyCanvas {
      width: 100%;
      height: 360px;
      border-radius: 18px;
      border: 1px solid var(--border);
      background: #0ea5e9;
      display: block;
      touch-action: none;
    }

    .home-bar {
      width: 128px;
      height: 5px;
      border-radius: 999px;
      background: rgba(255,255,255,0.65);
      margin: 8px auto 12px;
      cursor: pointer;
      flex-shrink: 0;
    }
  </style>
</head>
<body class="theme-green">
  <div class="phone">
    <div class="status-bar">
      <span id="statusTime">--:--</span>
      <div class="notch"></div>
      <span>5G • 🔋</span>
    </div>

    <main class="home">
      <div class="widget">
        <div>
          <div class="widget-time" id="widgetTime">--:--</div>
          <div class="widget-sub" id="widgetDate">HappyOS</div>
        </div>
        <div style="text-align:left;">
          <div style="font-weight:800;" id="ownerLabel">مرتضى</div>
          <div class="widget-sub">اسحب لصفحة 2</div>
        </div>
      </div>

      <div class="pages" id="pages">
        <div class="page">
          <button type="button" class="app-icon-btn" data-open="games">
            <div class="icon-box" style="background:linear-gradient(135deg,#0284c7,#1d4ed8);">🎮</div>
            <span class="app-label">الألعاب</span>
          </button>
          <button type="button" class="app-icon-btn" data-open="notes">
            <div class="icon-box" style="background:linear-gradient(135deg,#f59e0b,#d97706);">📝</div>
            <span class="app-label">المفكرة</span>
          </button>
          <button type="button" class="app-icon-btn" data-open="calc">
            <div class="icon-box" style="background:linear-gradient(135deg,#334155,#0f172a);">🧮</div>
            <span class="app-label">الحاسبة</span>
          </button>
          <button type="button" class="app-icon-btn" data-open="todo">
            <div class="icon-box" style="background:linear-gradient(135deg,#16a34a,#047857);">✅</div>
            <span class="app-label">المهام</span>
          </button>
          <button type="button" class="app-icon-btn" data-open="settings">
            <div class="icon-box" style="background:linear-gradient(135deg,#64748b,#475569);">⚙️</div>
            <span class="app-label">الإعدادات</span>
          </button>
        </div>

        <div class="page">
          <button type="button" class="app-icon-btn" data-open="timer">
            <div class="icon-box" style="background:linear-gradient(135deg,#e11d48,#9f1239);">⏱️</div>
            <span class="app-label">المؤقت</span>
          </button>
          <button type="button" class="app-icon-btn" data-open="info">
            <div class="icon-box" style="background:linear-gradient(135deg,#ca8a04,#854d0e);">📱</div>
            <span class="app-label">عن النظام</span>
          </button>
        </div>
      </div>

      <div class="dots">
        <button type="button" class="dot active" data-page="0"></button>
        <button type="button" class="dot" data-page="1"></button>
      </div>
    </main>

    <nav class="dock">
      <button type="button" class="app-icon-btn" data-open="games">
        <div class="icon-box" style="background:linear-gradient(135deg,#0284c7,#1d4ed8);">🎮</div>
      </button>
      <button type="button" class="app-icon-btn" data-open="notes">
        <div class="icon-box" style="background:linear-gradient(135deg,#f59e0b,#d97706);">📝</div>
      </button>
      <button type="button" class="app-icon-btn" data-open="todo">
        <div class="icon-box" style="background:linear-gradient(135deg,#16a34a,#047857);">✅</div>
      </button>
      <button type="button" class="app-icon-btn" data-open="settings">
        <div class="icon-box" style="background:linear-gradient(135deg,#64748b,#475569);">⚙️</div>
      </button>
    </nav>

    <section class="app-view hidden" id="appView">
      <div class="app-header">
        <span id="appTitle">تطبيق</span>
        <button type="button" class="close-btn" id="closeApp">إغلاق</button>
      </div>
      <div class="app-content" id="appContent">
        <div id="view-games" class="app-screen hidden">
          <div class="game-hud">
            <span>🐦 Flappy Bird</span>
            <span>النقاط: <b id="fbScore">0</b></span>
            <span>الأفضل: <b id="fbBest">0</b></span>
          </div>
          <canvas id="flappyCanvas" width="360" height="360"></canvas>
          <div class="row">
            <button type="button" class="btn accent" id="fbStartBtn">ابدأ / طيّر</button>
            <a class="btn" href="https://mumu66223-ship-it.github.io/" target="_blank" rel="noopener">مركز الألعاب</a>
          </div>
        </div>

        <div id="view-notes" class="app-screen hidden">
          <textarea id="notesArea" placeholder="اكتب ملاحظاتك هنا..."></textarea>
          <div class="row" style="margin-top:10px;">
            <button type="button" class="btn accent" id="saveNotes">حفظ</button>
            <button type="button" class="btn" id="clearNotes">مسح</button>
          </div>
          <p id="notesMsg" style="color:var(--muted);font-size:0.85rem;"></p>
        </div>

        <div id="view-calc" class="app-screen hidden">
          <div class="calc-disp" id="calcDisp">0</div>
          <div class="calc-grid" id="calcGrid"></div>
        </div>

        <div id="view-todo" class="app-screen hidden">
          <div class="row">
            <input type="text" id="todoInput" placeholder="أضف مهمة جديدة...">
            <button type="button" class="btn accent" id="addTodo" style="flex:0 0 auto;padding:0 18px;">إضافة</button>
          </div>
          <div id="todoList" style="margin-top:12px;display:flex;flex-direction:column;gap:8px;"></div>
        </div>

        <div id="view-timer" class="app-screen hidden" style="text-align:center;">
          <div style="font-size:3rem;font-weight:800;font-variant-numeric:tabular-nums;margin:20px 0;" id="timerDisp">00:00</div>
          <div class="row">
            <button type="button" class="btn accent" id="timerStart">ابدأ / إيقاف</button>
            <button type="button" class="btn" id="timerReset">تصفير</button>
          </div>
        </div>

        <div id="view-settings" class="app-screen hidden">
          <label style="display:block;margin-bottom:6px;color:var(--muted);">اسم المستخدم</label>
          <input type="text" id="nameInput" placeholder="مرتضى">
          <label style="display:block;margin:14px 0 6px;color:var(--muted);">ثيم النظام</label>
          <div class="row">
            <button type="button" class="btn" data-theme="theme-green" style="border-color:#22c55e;">🟢 أخضر</button>
            <button type="button" class="btn" data-theme="theme-red" style="border-color:#f43f5e;">🔴 أحمر</button>
            <button type="button" class="btn" data-theme="theme-gold" style="border-color:#facc15;">🟡 ذهبي</button>
          </div>
          <button type="button" class="btn accent" id="saveSettings" style="margin-top:14px;width:100%;">حفظ</button>
        </div>

        <div id="view-info" class="app-screen hidden">
          <h3 style="margin-top:0;">HappyOS Phone</h3>
          <p style="color:var(--muted);line-height:1.7;">ثيمات النظام: أخضر، أحمر، وذهبي. كل تطبيق معزول بالكامل مع لعبة Flappy Bird.</p>
        </div>
      </div>
      <div class="home-bar" id="homeBar"></div>
    </section>
  </div>

  <script>
    (function () {
      const byId = (id) => document.getElementById(id);
      const titles = {
        games: "الألعاب",
        notes: "المفكرة",
        calc: "الحاسبة",
        todo: "المهام",
        timer: "المؤقت",
        settings: "الإعدادات",
        info: "عن النظام"
      };

      // منع Double-Tap Zoom على سفاري
      let lastTouchEnd = 0;
      document.addEventListener("touchend", (e) => {
        if (e.target.closest("textarea, input")) return;
        const now = Date.now();
        if (now - lastTouchEnd <= 300) {
          e.preventDefault();
        }
        lastTouchEnd = now;
      }, { passive: false });

      document.addEventListener("dblclick", (e) => {
        if (e.target.closest("textarea, input")) return;
        e.preventDefault();
      }, { passive: false });

      // Flappy Bird
      const canvas = byId("flappyCanvas");
      const ctx = canvas.getContext("2d");
      let fbRaf = null, fbRunning = false, fbOver = false;
      let birdY = 170, birdVy = 0, score = 0;
      let best = Number(localStorage.getItem("happy_fb_best") || 0);
      let pipes = [], frame = 0;
      byId("fbBest").textContent = best;

      function resetFlappy() {
        birdY = 170; birdVy = 0; score = 0; pipes = []; frame = 0; fbOver = false;
        byId("fbScore").textContent = "0";
      }

      function drawFlappy() {
        ctx.fillStyle = "#0ea5e9";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.fillStyle = "#16a34a";
        pipes.forEach((p) => {
          ctx.fillRect(p.x, 0, 44, p.top);
          ctx.fillRect(p.x, p.top + 105, 44, canvas.height - p.top - 105);
        });

        ctx.fillStyle = "#15803d";
        ctx.fillRect(0, canvas.height - 24, canvas.width, 24);

        ctx.fillStyle = "#facc15";
        ctx.beginPath();
        ctx.arc(78, birdY, 14, 0, Math.PI * 2);
        ctx.fill();

        if (!fbRunning && !fbOver) {
          ctx.fillStyle = "#ffffff";
          ctx.font = "bold 18px sans-serif";
          ctx.textAlign = "center";
          ctx.fillText("اضغط للطيران", canvas.width / 2, canvas.height / 2);
        }
        if (fbOver) {
          ctx.fillStyle = "rgba(2,6,23,0.65)";
          ctx.fillRect(0, 0, canvas.width, canvas.height);
          ctx.fillStyle = "#ffffff";
          ctx.font = "bold 22px sans-serif";
          ctx.textAlign = "center";
          ctx.fillText("انتهت الجولة • " + score, canvas.width / 2, canvas.height / 2 - 8);
          ctx.font = "14px sans-serif";
          ctx.fillText("اضغط لإعادة اللعب", canvas.width / 2, canvas.height / 2 + 22);
        }
      }

      function loopFlappy() {
        if (!fbRunning) return;
        frame++;
        birdVy += 0.42;
        birdY += birdVy;

        if (frame % 95 === 0) {
          const top = 36 + Math.random() * 155;
          pipes.push({ x: canvas.width, top, passed: false });
        }

        for (let i = pipes.length - 1; i >= 0; i--) {
          const p = pipes[i];
          p.x -= 2.3;
          if (!p.passed && p.x + 44 < 78) {
            p.passed = true;
            score++;
            byId("fbScore").textContent = String(score);
            if (score > best) {
              best = score;
              localStorage.setItem("happy_fb_best", String(best));
              byId("fbBest").textContent = String(best);
            }
          }
          const hitX = 78 + 12 > p.x && 78 - 12 < p.x + 44;
          const hitY = birdY - 12 < p.top || birdY + 12 > p.top + 105;
          if (hitX && hitY) { fbRunning = false; fbOver = true; }
          if (p.x < -50) pipes.splice(i, 1);
        }

        if (birdY + 14 > canvas.height - 24 || birdY < 14) {
          fbRunning = false;
          fbOver = true;
        }

        drawFlappy();
        if (fbRunning) {
          fbRaf = requestAnimationFrame(loopFlappy);
        } else {
          drawFlappy();
        }
      }

      function flap(e) {
        if (e && e.cancelable) e.preventDefault();
        if (!fbRunning) {
          resetFlappy();
          fbRunning = true;
          birdVy = -7.2;
          cancelAnimationFrame(fbRaf);
          fbRaf = requestAnimationFrame(loopFlappy);
          return;
        }
        birdVy = -7.2;
      }

      canvas.addEventListener("pointerdown", flap, { passive: false });
      byId("fbStartBtn").addEventListener("pointerdown", flap, { passive: false });
      window.addEventListener("keydown", (e) => {
        if (e.code === "Space" && !byId("view-games").classList.contains("hidden")) {
          e.preventDefault();
          flap();
        }
      });

      function stopFlappy() {
        fbRunning = false;
        cancelAnimationFrame(fbRaf);
      }

      function openView(name) {
        stopFlappy();
        document.querySelectorAll(".app-screen").forEach((el) => el.classList.add("hidden"));
        const target = byId("view-" + name);
        if (target) target.classList.remove("hidden");
        byId("appContent").scrollTop = 0;
        byId("appTitle").textContent = titles[name] || "HappyOS";
        byId("appView").classList.remove("hidden");
        if (name === "games") {
          resetFlappy();
          drawFlappy();
        }
      }

      function closeView() {
        stopFlappy();
        byId("appView").classList.add("hidden");
      }

      document.querySelectorAll("[data-open]").forEach((btn) => {
        btn.addEventListener("click", () => openView(btn.getAttribute("data-open")));
      });
      byId("closeApp").addEventListener("click", closeView);
      byId("homeBar").addEventListener("click", closeView);

      const pagesEl = byId("pages");
      const dots = document.querySelectorAll(".dot");
      pagesEl.addEventListener("scroll", () => {
        const idx = Math.round(pagesEl.scrollLeft / pagesEl.clientWidth);
        dots.forEach((d, i) => d.classList.toggle("active", i === idx));
      });
      dots.forEach((d) => {
        d.addEventListener("click", () => {
          const i = Number(d.getAttribute("data-page"));
          pagesEl.scrollTo({ left: i * pagesEl.clientWidth, behavior: "smooth" });
        });
      });

      function syncClock() {
        const now = new Date();
        const hm = now.toLocaleTimeString("ar-IQ", { hour: "2-digit", minute: "2-digit" });
        byId("statusTime").textContent = hm;
        byId("widgetTime").textContent = hm;
        byId("widgetDate").textContent = now.toLocaleDateString("ar-IQ", { weekday: "long", month: "short", day: "numeric" });
      }
      syncClock();
      setInterval(syncClock, 15000);

      const notesArea = byId("notesArea");
      notesArea.value = localStorage.getItem("happy_phone_notes") || "";
      byId("saveNotes").addEventListener("click", () => {
        localStorage.setItem("happy_phone_notes", notesArea.value);
        byId("notesMsg").textContent = "تم الحفظ.";
      });
      byId("clearNotes").addEventListener("click", () => {
        notesArea.value = "";
        localStorage.removeItem("happy_phone_notes");
        byId("notesMsg").textContent = "تم المسح.";
      });

      let expr = "";
      const keys = ["7","8","9","/","4","5","6","*","1","2","3","-","C","0","=","+"];
      keys.forEach((k) => {
        const b = document.createElement("button");
        b.type = "button";
        b.className = "btn" + (k === "=" ? " accent" : "");
        b.textContent = k;
        b.addEventListener("click", () => {
          if (k === "C") { expr = ""; byId("calcDisp").textContent = "0"; return; }
          if (k === "=") {
            try {
              if (!/^[0-9+\-*/().\s]+$/.test(expr)) return;
              const val = Function('"use strict";return (' + expr + ')')();
              expr = String(Number.isFinite(val) ? val : 0);
              byId("calcDisp").textContent = expr;
            } catch { byId("calcDisp").textContent = "خطأ"; expr = ""; }
            return;
          }
          expr += k;
          byId("calcDisp").textContent = expr;
        });
        byId("calcGrid").appendChild(b);
      });

      let todos = JSON.parse(localStorage.getItem("happy_phone_todos") || "[]");
      function renderTodos() {
        const list = byId("todoList");
        list.innerHTML = "";
        todos.forEach((t, i) => {
          const item = document.createElement("button");
          item.type = "button";
          item.className = "btn";
          item.style.textAlign = "right";
          item.style.textDecoration = t.done ? "line-through" : "none";
          item.style.opacity = t.done ? "0.6" : "1";
          item.textContent = (t.done ? "✓ " : "○ ") + t.text;
          item.addEventListener("click", () => {
            todos[i].done = !todos[i].done;
            localStorage.setItem("happy_phone_todos", JSON.stringify(todos));
            renderTodos();
          });
          list.appendChild(item);
        });
      }
      byId("addTodo").addEventListener("click", () => {
        const v = (byId("todoInput").value || "").trim();
        if (!v) return;
        todos.unshift({ text: v, done: false });
        localStorage.setItem("happy_phone_todos", JSON.stringify(todos));
        byId("todoInput").value = "";
        renderTodos();
      });
      renderTodos();

      let sec = 0, interval = null;
      function drawTimer() {
        const m = String(Math.floor(sec / 60)).padStart(2, "0");
        const s = String(sec % 60).padStart(2, "0");
        byId("timerDisp").textContent = m + ":" + s;
      }
      byId("timerStart").addEventListener("click", () => {
        if (interval) { clearInterval(interval); interval = null; return; }
        interval = setInterval(() => { sec++; drawTimer(); }, 1000);
      });
      byId("timerReset").addEventListener("click", () => {
        clearInterval(interval); interval = null; sec = 0; drawTimer();
      });

      const allowedThemes = ["theme-green", "theme-red", "theme-gold"];
      const savedName = localStorage.getItem("happy_phone_name") || "مرتضى";
      let themeChoice = localStorage.getItem("happy_phone_theme") || "theme-green";
      if (!allowedThemes.includes(themeChoice)) themeChoice = "theme-green";

      function applyTheme(t) {
        document.body.classList.remove(...allowedThemes);
        document.body.classList.add(t);
        document.querySelectorAll("[data-theme]").forEach((btn) => {
          btn.classList.toggle("selected", btn.getAttribute("data-theme") === t);
        });
      }

      byId("nameInput").value = savedName;
      byId("ownerLabel").textContent = savedName;
      applyTheme(themeChoice);

      document.querySelectorAll("[data-theme]").forEach((b) => {
        b.addEventListener("click", () => {
          themeChoice = b.getAttribute("data-theme");
          applyTheme(themeChoice);
        });
      });

      byId("saveSettings").addEventListener("click", () => {
        const n = (byId("nameInput").value || "").trim() || "مرتضى";
        localStorage.setItem("happy_phone_name", n);
        localStorage.setItem("happy_phone_theme", themeChoice);
        byId("ownerLabel").textContent = n;
        applyTheme(themeChoice);
      });
    })();
  </script>
</body>
</html>
<link rel="icon" type="image/png" sizes="192x192" href="./icon.png?v=2">
<link rel="apple-touch-icon" sizes="180x180" href="./icon.png?v=2">
