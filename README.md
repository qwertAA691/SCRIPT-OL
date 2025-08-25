<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Secret Control</title>
  <style>
    :root{
      --bg:#05050a;
      --card:#12121a;
      --muted:#9aa0a6;
      --gold:#ffcc33;
      --gold2:#ff9f1a;
      --ok:#22c55e;
      --bad:#ef4444;
      --ring:rgba(255,204,51,.2);
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      color:#e7e7ea;
      background:
        radial-gradient(1200px 600px at 50% -10%, rgba(255,235,150,.06), transparent),
        linear-gradient(180deg, #0a0a12 0%, var(--bg) 100%);
    }
    .wrap{max-width:980px;margin:0 auto;padding:24px}
    .topbar{
      display:flex;align-items:center;justify-content:space-between;
      padding:14px 18px;margin:12px 0 22px;border-radius:16px;
      background:rgba(18,18,26,.8);border:1px solid rgba(255,255,255,.06);
      box-shadow:0 8px 30px rgba(0,0,0,.35);
      backdrop-filter: blur(6px);
    }
    .brand{display:flex;gap:10px;align-items:center;}
    .logo{
      width:28px;height:28px;border-radius:9px;
      background: linear-gradient(135deg, var(--gold), var(--gold2));
      box-shadow:0 0 0 3px rgba(255,204,51,.08), 0 8px 24px rgba(255,204,51,.15);
    }
    .brand span{letter-spacing:.5px;font-weight:600}
    .status-badge{
      padding:6px 10px;border-radius:999px;font-size:12px;
      border:1px solid rgba(255,255,255,.1);
      background:rgba(255,255,255,.03);
      display:flex;align-items:center;gap:8px;
    }
    .dot{width:8px;height:8px;border-radius:50%}
    .dot.ok{background:var(--ok);box-shadow:0 0 0 3px rgba(34,197,94,.18)}
    .dot.bad{background:var(--bad);box-shadow:0 0 0 3px rgba(239,68,68,.18)}
    nav{
      display:flex;gap:6px;flex-wrap:wrap
    }
    .tab{
      border:none;cursor:pointer;color:#eaeaf0;background:transparent;padding:8px 12px;border-radius:10px;
      transition:.2s;border:1px solid rgba(255,255,255,.06)
    }
    .tab:hover{background:rgba(255,255,255,.04)}
    .tab.active{background:rgba(255,204,51,.1);border-color:var(--ring)}
    .grid{display:grid;grid-template-columns:1fr;gap:16px}
    @media(min-width:900px){.grid{grid-template-columns:1fr 1fr}}
    .card{
      background:var(--card);border:1px solid rgba(255,255,255,.06);border-radius:18px;
      padding:18px 16px;box-shadow:0 8px 30px rgba(0,0,0,.35)
    }
    .card h2{margin:0 0 12px 0;font-size:16px;color:#f3f4f6;letter-spacing:.3px}
    label{display:block;margin:8px 0 6px;color:var(--muted);font-size:13px}
    input{
      width:100%;padding:11px 12px;border-radius:12px;border:1px solid rgba(255,255,255,.08);
      background:#0b0b12;color:#fff;outline:none;transition:.18s;
    }
    input:focus{border-color:var(--ring);box-shadow:0 0 0 4px rgba(255,204,51,.08)}
    .btn{
      width:100%;padding:12px 14px;border-radius:12px;border:none;cursor:pointer;
      background:linear-gradient(90deg, var(--gold), var(--gold2));color:#1a1a1a;font-weight:700;
      box-shadow:0 8px 24px rgba(255,204,51,.2);transition:.22s
    }
    .btn:hover{transform:translateY(-1px);box-shadow:0 10px 26px rgba(255,204,51,.28)}
    .btn.secondary{
      background:rgba(255,255,255,.06);color:#eaeaf0;border:1px solid rgba(255,255,255,.1);box-shadow:none
    }
    .btn-row{display:flex;gap:10px;flex-wrap:wrap}
    .hidden{display:none}
    .error{color:#ff6b6b;font-size:13px;margin-top:8px}
    .ok{color:#a7f3d0}
    .muted{color:var(--muted);font-size:13px}
    .pill{
      display:inline-flex;gap:8px;align-items:center;padding:8px 10px;border-radius:999px;
      background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.08);font-size:12px
    }
    .toast{
      position:fixed;right:20px;bottom:20px;min-width:260px;max-width:90vw;
      background:rgba(20,20,30,.95);border:1px solid rgba(255,255,255,.08);color:#e2e8f0;
      padding:12px 14px;border-radius:14px;box-shadow:0 10px 30px rgba(0,0,0,.4)
    }
    .list{list-style:none;margin:0;padding:0;display:grid;gap:10px}
    .list li{
      padding:10px 12px;border-radius:12px;background:#0c0c13;border:1px solid rgba(255,255,255,.06);
      display:flex;justify-content:space-between;align-items:center;gap:10px
    }
    .k-label{font-size:12px;color:var(--muted)}
  </style>
</head>
<body>
  <div class="wrap">
    <!-- TOP BAR -->
    <div class="topbar">
      <div class="brand">
        <div class="logo"></div>
        <span>SECRET CONTROL</span>
      </div>
      <div class="status-badge" id="globalStatus">
        <div class="dot bad" id="statusDot"></div>
        <span id="statusText">НЕ АКТИВНО</span>
      </div>
      <nav id="nav" class="hidden">
        <button class="tab active" data-page="dashboard">Обзор</button>
        <button class="tab" data-page="schedule">Период</button>
        <button class="tab" data-page="activate">Активация</button>
        <button class="tab" data-page="notifications">Уведомления</button>
        <button class="tab" data-page="help">Справка</button>
        <button class="tab" data-page="logout">Выход</button>
      </nav>
    </div>

    <!-- PAGES -->
    <!-- LOGIN -->
    <section id="page-login" class="card">
      <h2>Вход</h2>
      <label>Пароль доступа</label>
      <input type="password" id="loginPassword" placeholder="Введите пароль" />
      <div class="btn-row" style="margin-top:10px">
        <button class="btn" id="btnLogin">Войти</button>
      </div>
      <div id="loginErr" class="error"></div>
      <p class="muted" style="margin-top:10px">Доступ только для авторизованных пользователей.</p>
    </section>

    <!-- DASHBOARD -->
    <section id="page-dashboard" class="hidden">
      <div class="grid">
        <div class="card">
          <h2>Статус</h2>
          <div class="pill"><span id="dashActiveDot" class="dot bad"></span><span id="dashActiveText">Не активировано</span></div>
          <div style="margin-top:12px" class="muted">После успешной активации по ключу статус станет <b>АКТИВНО</b>.</div>
        </div>
        <div class="card">
          <h2>Текущее окно работы</h2>
          <div id="windowNow" class="pill"><span class="k-label">Сейчас:</span><b id="windowNowVal">—</b></div>
          <div style="margin-top:10px" class="pill"><span class="k-label">До старта:</span><span id="countdown">—</span></div>
        </div>
        <div class="card">
          <h2>Период</h2>
          <div class="list" id="periodList"></div>
          <div class="btn-row" style="margin-top:12px">
            <button class="btn secondary" data-goto="schedule">Изменить период</button>
            <button class="btn" data-goto="activate">Перейти к активации</button>
          </div>
        </div>
        <div class="card">
          <h2>Последние события</h2>
          <ul class="list" id="logList"></ul>
        </div>
      </div>
    </section>

    <!-- SCHEDULE -->
    <section id="page-schedule" class="hidden">
      <div class="card">
        <h2>Настройка периода работы</h2>
        <div class="grid">
          <div>
            <label>Начало: дата</label>
            <input type="date" id="startDate" />
            <label>Начало: время</label>
            <input type="time" id="startTime" />
          </div>
          <div>
            <label>Окончание: дата</label>
            <input type="date" id="endDate" />
            <label>Окончание: время</label>
            <input type="time" id="endTime" />
          </div>
        </div>
        <div id="schedErr" class="error"></div>
        <div class="btn-row" style="margin-top:12px">
          <button class="btn" id="btnSaveSchedule">Сохранить период</button>
          <button class="btn secondary" data-goto="dashboard">Назад</button>
        </div>
      </div>
      <div class="card">
        <h2>Что дальше?</h2>
        <p class="muted">После сохранения периода перейдите в раздел <b>Активация</b> и введите ключ, чтобы включить работу на заданный период.</p>
      </div>
    </section>

    <!-- ACTIVATE -->
    <section id="page-activate" class="hidden">
      <div class="card">
        <h2>Активация</h2>
        <label>Ключ активации</label>
        <input type="text" id="activationKey" placeholder="Вставьте ключ" />
        <div class="btn-row" style="margin-top:12px">
          <button class="btn" id="btnActivate">Активировать</button>
          <button class="btn secondary" data-goto="dashboard">Назад</button>
        </div>
        <div id="actErr" class="error"></div>
        <div id="actMsg" class="ok hidden" style="margin-top:10px">В скором времени скрипт запустится… Сайт обновится автоматически.</div>
      </div>
      <div class="card">
        <h2>Состояние</h2>
        <div class="pill"><span class="k-label">Статус:</span><b id="actState">Не активировано</b></div>
      </div>
    </section>

    <!-- NOTIFICATIONS -->
    <section id="page-notifications" class="hidden">
      <div class="card">
        <h2>Уведомления</h2>
        <ul class="list" id="notifList"></ul>
      </div>
      <div class="card">
        <h2>Действия</h2>
        <div class="btn-row">
          <button class="btn secondary" id="btnClearNotifs">Очистить уведомления</button>
          <button class="btn secondary" id="btnClearAll">Сбросить всё</button>
        </div>
      </div>
    </section>

    <!-- HELP -->
    <section id="page-help" class="hidden">
      <div class="card">
        <h2>Справка</h2>
        <ul class="list">
          <li><span>1) Войдите по паролю.</span><span class="k-label">@SNYPOOL</span></li>
          <li><span>2) Сохраните период работы.</span><span class="k-label">дата+время → дата+время</span></li>
          <li><span>3) Активируйте ключом.</span><span class="k-label">345678okjhgfre34567uikg5555</span></li>
          <li><span>После активации:</span><span class="k-label">статус станет АКТИВНО</span></li>
        </ul>
      </div>
    </section>
  </div>

  <!-- TOAST -->
  <div id="toast" class="toast hidden"></div>

  <script>
    // ====== CONSTANTS ======
    const PASSWORD = "@SNYPOOL";
    const ACTIVATION_KEY = "345678okjhgfre34567uikg5555";

    // ====== STATE HELPERS ======
    const LS = {
      AUTH: "auth",
      SCHEDULE: "schedule",
      ACTIVATED: "activated",
      LOGS: "logs",
      NOTIFS: "notifs",
    };

    const $ = (id) => document.getElementById(id);
    const fmt = (d) => d.toLocaleString("ru-RU", { year:"numeric", month:"2-digit", day:"2-digit", hour:"2-digit", minute:"2-digit" });

    function pushLog(text){
      const logs = JSON.parse(localStorage.getItem(LS.LOGS)||"[]");
      logs.unshift({ t: Date.now(), m: text });
      localStorage.setItem(LS.LOGS, JSON.stringify(logs.slice(0,50)));
    }
    function pushNotif(text){
      const ns = JSON.parse(localStorage.getItem(LS.NOTIFS)||"[]");
      ns.unshift({ t: Date.now(), m: text });
      localStorage.setItem(LS.NOTIFS, JSON.stringify(ns.slice(0,100)));
      showToast(text);
    }
    function showToast(text){
      const el = $("toast");
      el.textContent = text;
      el.classList.remove("hidden");
      setTimeout(()=>el.classList.add("hidden"), 2600);
    }

    // ====== NAV ======
    const pages = {
      login: $("page-login"),
      dashboard: $("page-dashboard"),
      schedule: $("page-schedule"),
      activate: $("page-activate"),
      notifications: $("page-notifications"),
      help: $("page-help"),
    };

    function showPage(name){
      // guard logout
      if(name==="logout"){ doLogout(); return; }

      Object.values(pages).forEach(p=>p.classList.add("hidden"));
      pages[name].classList.remove("hidden");

      // highlight tab
      document.querySelectorAll("nav .tab").forEach(b=>{
        b.classList.toggle("active", b.dataset.page===name);
      });

      // refresh dynamic blocks
      renderStatus();
      renderPeriod();
      renderLogs();
      renderNotifs();
      if(name==="dashboard"){ startCountdown(); }
    }

    // ====== AUTH ======
    $("btnLogin").addEventListener("click", ()=>{
      const val = $("loginPassword").value.trim();
      if(val===PASSWORD){
        localStorage.setItem(LS.AUTH,"1");
        $("loginErr").textContent="";
        pushLog("Успешный вход");
        pushNotif("Вход выполнен");
        document.getElementById("nav").classList.remove("hidden");
        showPage("dashboard");
      }else{
        $("loginErr").textContent="Неверный пароль";
      }
    });

    function doLogout(){
      localStorage.removeItem(LS.AUTH);
      document.getElementById("nav").classList.add("hidden");
      showPage("login");
    }

    // ====== SCHEDULE SAVE ======
    $("btnSaveSchedule").addEventListener("click", ()=>{
      const sD = $("startDate").value, sT = $("startTime").value;
      const eD = $("endDate").value, eT = $("endTime").value;

      if(!sD || !sT || !eD || !eT){
        $("schedErr").textContent = "Заполните все поля периода.";
        return;
      }
      const start = new Date(`${sD}T${sT}`);
      const end   = new Date(`${eD}T${eT}`);
      if(isNaN(start.getTime()) || isNaN(end.getTime())){
        $("schedErr").textContent = "Неверная дата/время.";
        return;
      }
      if(end <= start){
        $("schedErr").textContent = "Окончание должно быть позже начала.";
        return;
      }
      $("schedErr").textContent = "";
      localStorage.setItem(LS.SCHEDULE, JSON.stringify({start:start.toISOString(), end:end.toISOString()}));
      pushLog(`Сохранён период: ${fmt(start)} → ${fmt(end)}`);
      pushNotif("Период сохранён");
      renderPeriod();
    });

    function renderPeriod(){
      const box = $("periodList");
      if(!box) return;
      box.innerHTML = "";
      const raw = localStorage.getItem(LS.SCHEDULE);
      if(!raw){
        box.innerHTML = `<div class="muted">Период не задан</div>`;
        return;
      }
      const {start,end} = JSON.parse(raw);
      const s = new Date(start), e = new Date(end);
      const li = document.createElement("div");
      li.className="pill";
      li.innerHTML = `<span class="k-label">Начало</span><b>${fmt(s)}</b>`;
      const li2 = document.createElement("div");
      li2.className="pill";
      li2.style.marginTop="8px";
      li2.innerHTML = `<span class="k-label">Окончание</span><b>${fmt(e)}</b>`;
      box.appendChild(li); box.appendChild(li2);

      // prefill inputs
      $("startDate").value = s.toISOString().slice(0,10);
      $("startTime").value = s.toISOString().slice(11,16);
      $("endDate").value = e.toISOString().slice(0,10);
      $("endTime").value = e.toISOString().slice(11,16);
    }

    // ====== ACTIVATE ======
    $("btnActivate").addEventListener("click", ()=>{
      const key = $("activationKey").value.trim();
      if(!localStorage.getItem(LS.SCHEDULE)){
        $("actErr").textContent = "Сначала сохраните период работы.";
        return;
      }
      if(key!==ACTIVATION_KEY){
        $("actErr").textContent = "Неверный ключ.";
        return;
      }
      $("actErr").textContent = "";
      $("actMsg").classList.remove("hidden");
      localStorage.setItem(LS.ACTIVATED, JSON.stringify({ at: Date.now(), on:true }));
      pushLog("Активация выполнена");
      pushNotif("Система активирована");
      renderStatus();
      // автообновление для эффектa
      setTimeout(()=>location.reload(), 2600);
    });

    function renderStatus(){
      const act = JSON.parse(localStorage.getItem(LS.ACTIVATED)||"null");
      const active = !!(act && act.on);
      // global badge
      $("statusText").textContent = active ? "АКТИВИРОВАНО" : "НЕ АКТИВНО";
      $("statusDot").className = "dot " + (active?"ok":"bad");
      // dashboard widget
      $("dashActiveText").textContent = active ? "Активировано" : "Не активировано";
      $("dashActiveDot").className = "dot " + (active?"ok":"bad");
      // activate page state
      $("actState").textContent = active ? "АКТИВНО" : "НЕ АКТИВНО";
    }

    // ====== WINDOW/CLOCK ======
    let countdownTimer=null;
    function startCountdown(){
      if(countdownTimer) clearInterval(countdownTimer);
      updateWindowBlock();
      countdownTimer = setInterval(updateWindowBlock, 1000);
    }
    function inWindow(now, start, end){
      return now>=start && now<=end;
    }
    function updateWindowBlock(){
      const raw = localStorage.getItem(LS.SCHEDULE);
      if(!raw){ $("windowNowVal").textContent="—"; $("countdown").textContent="—"; return; }
      const {start,end} = JSON.parse(raw);
      const s = new Date(start), e = new Date(end), n = new Date();
      $("windowNowVal").textContent = inWindow(n,s,e) ? "ДА" : "НЕТ";
      if(n<s){
        const diff = s - n;
        $("countdown").textContent = humanize(diff);
      }else if(n>=s && n<=e){
        $("countdown").textContent = "окно активно";
      }else{
        $("countdown").textContent = "окно завершено";
      }
    }
    function humanize(ms){
      let sec=Math.floor(ms/1000), m=Math.floor(sec/60), h=Math.floor(m/60), d=Math.floor(h/24);
      sec%=60; m%=60; h%=24;
      const z=n=>String(n).padStart(2,"0");
      if(d>0) return `${d}д ${z(h)}:${z(m)}:${z(sec)}`;
      return `${z(h)}:${z(m)}:${z(sec)}`;
    }

    // ====== LOGS & NOTIFS ======
    function renderLogs(){
      const ul = $("logList"); if(!ul) return;
      ul.innerHTML="";
      const logs = JSON.parse(localStorage.getItem(LS.LOGS)||"[]");
      if(logs.length===0){ ul.innerHTML='<li><span class="muted">Пока пусто</span><span></span></li>'; return; }
      logs.slice(0,6).forEach(l=>{
        const li=document.createElement("li");
        li.innerHTML=`<span>${l.m}</span><span class="k-label">${new Date(l.t).toLocaleTimeString("ru-RU")}</span>`;
        ul.appendChild(li);
      });
    }
    function renderNotifs(){
      const ul = $("notifList"); if(!ul) return;
      ul.innerHTML="";
      const ns = JSON.parse(localStorage.getItem(LS.NOTIFS)||"[]");
      if(ns.length===0){ ul.innerHTML='<li><span class="muted">Нет уведомлений</span><span></span></li>'; return; }
      ns.slice(0,20).forEach(n=>{
        const li=document.createElement("li");
        li.innerHTML=`<span>${n.m}</span><span class="k-label">${new Date(n.t).toLocaleString("ru-RU")}</span>`;
        ul.appendChild(li);
      });
    }
    $("btnClearNotifs")?.addEventListener("click", ()=>{
      localStorage.removeItem(LS.NOTIFS);
      renderNotifs();
      showToast("Уведомления очищены");
    });
    $("btnClearAll")?.addEventListener("click", ()=>{
      localStorage.clear();
      showToast("Сброс выполнен");
      location.reload();
    });

    // ====== INIT ======
    window.addEventListener("DOMContentLoaded", ()=>{
      // tabs
      document.querySelectorAll("nav .tab").forEach(btn=>{
        btn.addEventListener("click", ()=>{
          showPage(btn.dataset.page);
        });
      });
      // internal goto buttons
      document.querySelectorAll("[data-goto]").forEach(b=>{
        b.addEventListener("click", ()=> showPage(b.dataset.goto));
      });

      // auth gate
      if(localStorage.getItem(LS.AUTH)==="1"){
        document.getElementById("nav").classList.remove("hidden");
        showPage("dashboard");
      }else{
        document.getElementById("nav").classList.add("hidden");
        showPage("login");
      }

      renderStatus();
      renderPeriod();
      renderLogs();
      renderNotifs();
    });
  </script>
</body>
</html>
