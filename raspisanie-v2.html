<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>55-11 · Расписание</title>
<style>
:root{
  --bg:#0b0e1a; --card:#161b30; --card2:#1d2440; --text:#eef1ff; --muted:#8b93b8;
  --acc1:#7c5cff; --acc2:#38bdf8; --ok:#34d399; --red:#f87171; --border:#262e52;
}
body.light{
  --bg:#f2f4fb; --card:#ffffff; --card2:#eef1fa; --text:#1a2140; --muted:#6a7194;
  --border:#dfe4f5;
}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%}
body{background:var(--bg);color:var(--text);font-family:-apple-system,'Segoe UI',system-ui,sans-serif;transition:background .3s}
.wrap{max-width:680px;margin:0 auto;padding:16px 14px 40px}

.hero{border-radius:18px;padding:18px 18px 16px;margin-bottom:14px;
  background:linear-gradient(120deg,#7c5cff 0%,#4f46e5 45%,#38bdf8 100%);
  color:#fff;position:relative;overflow:hidden}
.hero::after{content:"";position:absolute;width:220px;height:220px;border-radius:50%;
  background:rgba(255,255,255,.12);top:-90px;right:-60px}
.hero h1{font-size:22px;font-weight:800;letter-spacing:.3px}
.hero .sub{font-size:12.5px;opacity:.85;margin-top:3px}
.hero .date{font-size:12.5px;opacity:.9;margin-top:8px}
.hero .clockline{display:flex;gap:10px;align-items:center;margin-top:6px;flex-wrap:wrap;position:relative;z-index:1}
.hero .clock{font-size:26px;font-weight:800;font-variant-numeric:tabular-nums;letter-spacing:1px}
.hero .bell{font-size:12.5px;font-weight:600;background:rgba(255,255,255,.16);
  border:1px solid rgba(255,255,255,.3);padding:5px 11px;border-radius:9px;
  font-variant-numeric:tabular-nums}
.hero .today-btn{margin-top:12px;background:rgba(255,255,255,.18);border:1px solid rgba(255,255,255,.35);
  color:#fff;border-radius:10px;padding:8px 14px;font-size:13px;font-weight:600;cursor:pointer}
.hero .today-btn:hover{background:rgba(255,255,255,.28)}

.bar{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-bottom:12px}
.seg{display:flex;background:var(--card);border:1px solid var(--border);border-radius:11px;overflow:hidden}
.seg button{padding:8px 14px;font-size:13px;font-weight:600;color:var(--muted);background:transparent;border:0;cursor:pointer}
.seg button.on{background:linear-gradient(135deg,var(--acc1),var(--acc2));color:#fff}
.nav{display:flex;gap:4px;background:var(--card);border:1px solid var(--border);border-radius:11px;padding:4px;align-items:center}
.nav button{background:transparent;border:0;color:var(--text);cursor:pointer;padding:5px 9px;border-radius:8px;font-size:15px}
.nav button:hover{background:var(--card2)}
.nav .lbl{font-size:13px;font-weight:600;padding:0 4px;min-width:120px;text-align:center}
.sp{flex:1}
.sub-filter{display:flex;gap:6px}
.sub-filter button{background:var(--card);border:1px solid var(--border);color:var(--muted);
  border-radius:9px;padding:7px 11px;font-size:12px;font-weight:600;cursor:pointer}
.sub-filter button.on{background:var(--acc1);border-color:var(--acc1);color:#fff}
.theme-btn{background:var(--card);border:1px solid var(--border);color:var(--muted);
  border-radius:11px;padding:8px 12px;font-size:15px;cursor:pointer}

.day-card{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:14px;margin-bottom:12px}
.day-head{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:10px}
.day-head .t{font-size:16px;font-weight:700}
.day-head .t span{color:var(--muted);font-weight:500;font-size:13px;margin-left:6px}
.free{text-align:center;padding:26px 0;color:var(--muted);font-size:14px}
.free .big{font-size:34px;margin-bottom:6px}

.les{display:flex;gap:12px;align-items:stretch;background:var(--card2);
  border-radius:13px;padding:11px 12px;margin-bottom:9px;position:relative;overflow:hidden}
.les.current{border:1px solid var(--acc2);box-shadow:0 0 0 1px var(--acc2) inset}
.les.past{opacity:.45}
.les .num{width:36px;border-radius:10px;flex-shrink:0;display:flex;flex-direction:column;
  align-items:center;justify-content:center;color:#fff;font-weight:800;
  background:linear-gradient(135deg,var(--acc1),var(--acc2))}
.les .num small{font-size:9px;font-weight:500;opacity:.85}
.les .mid{flex:1;min-width:0}
.les .subj{font-size:14.5px;font-weight:700;line-height:1.25}
.les .meta{font-size:12px;color:var(--muted);margin-top:3px}
.les .right{flex-shrink:0;text-align:right;display:flex;flex-direction:column;justify-content:center;min-width:84px}
.les .time{font-size:12.5px;font-weight:700;font-variant-numeric:tabular-nums}
.les .time.future{color:var(--acc2)}
.les .time.now{color:var(--red)}
.les .time.done{color:var(--muted)}
.les .timer{font-size:10.5px;color:var(--muted);margin-top:2px;font-variant-numeric:tabular-nums}
.badge{display:inline-block;background:#2d3a66;color:#c7d2fe;border-radius:5px;
  padding:1px 6px;font-size:10px;font-weight:700;margin-left:6px;vertical-align:2px}
body.light .badge{background:#e4e8ff;color:#4a55a8}
.prog{height:4px;border-radius:3px;background:var(--border);margin-top:8px;overflow:hidden}
.prog i{display:block;height:100%;border-radius:3px;background:linear-gradient(90deg,var(--acc1),var(--acc2))}

.week-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
@media(max-width:520px){.week-grid{grid-template-columns:1fr 1fr}}
.mini{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:11px;cursor:pointer;transition:transform .12s}
.mini:hover{transform:translateY(-2px)}
.mini.today{border-color:var(--acc2)}
.mini .dh{font-size:13px;font-weight:700;margin-bottom:7px;display:flex;justify-content:space-between}
.mini .cnt{font-size:11px;color:var(--muted);font-weight:500}
.mini .row{font-size:11.5px;color:var(--muted);margin:3px 0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.mini .row b{color:var(--text);font-weight:600}
.mini .free-t{color:var(--muted);font-size:12px;font-style:italic}

.notes{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:14px;margin-bottom:12px}
.notes .nh{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px}
.notes .nh .t{font-size:14px;font-weight:700}
.notes .nh button{background:var(--card2);border:1px solid var(--border);color:var(--muted);
  border-radius:8px;padding:5px 10px;font-size:11px;font-weight:600;cursor:pointer}
.notes textarea{width:100%;min-height:90px;background:var(--card2);border:1px solid var(--border);
  border-radius:10px;color:var(--text);font-family:inherit;font-size:13px;padding:9px;resize:vertical;outline:none}
.notes textarea:focus{border-color:var(--acc2)}
.notes .hint{font-size:10.5px;color:var(--muted);margin-top:6px}

.footer{text-align:center;color:var(--muted);font-size:11.5px;margin-top:18px}
.error{color:var(--red);background:var(--card);border:1px solid var(--border);border-radius:12px;padding:14px;font-size:13px}
.skel{height:70px;border-radius:13px;background:linear-gradient(90deg,var(--card) 25%,var(--card2) 50%,var(--card) 75%);
  background-size:200% 100%;animation:sh 1.2s infinite;margin-bottom:9px}
@keyframes sh{to{background-position:-200% 0}}
</style>
</head>
<body>
<div class="wrap">

  <div class="hero">
    <h1>Группа 55-11</h1>
    <div class="sub">Портал Петровского колледжа · расписание и замены</div>
    <div class="date" id="heroDate">—</div>
    <div class="clockline">
      <span class="clock" id="clock">--:--:--</span>
      <span class="bell" id="bell">🔔 …</span>
    </div>
    <button class="today-btn" onclick="goToday()">⚡ Сегодня</button>
  </div>

  <div class="bar">
    <div class="seg">
      <button id="segDay" class="on" onclick="setView('day')">День</button>
      <button id="segWeek" onclick="setView('week')">Неделя</button>
    </div>
    <div class="nav">
      <button onclick="shift(-1)">‹</button>
      <span class="lbl" id="navLbl"></span>
      <button onclick="shift(1)">›</button>
    </div>
    <div class="sub-filter">
      <button id="sfAll" class="on" onclick="setSub('all')">Вся группа</button>
      <button id="sf1" onclick="setSub('1')">П.1</button>
      <button id="sf2" onclick="setSub('2')">П.2</button>
    </div>
    <div class="sp"></div>
    <button class="theme-btn" onclick="toggleTheme()" title="Тема">🌙</button>
    <button class="theme-btn" onclick="load(true)" title="Обновить">🔄</button>
  </div>

  <div id="content"><div class="skel"></div><div class="skel"></div><div class="skel"></div></div>

  <div class="notes" id="notesCard">
    <div class="nh"><div class="t">📝 Заметки на день</div><button onclick="clearNotes()">Очистить</button></div>
    <textarea id="notesBox" placeholder="Пиши сюда: дз, что не забыть, кто дежурит…"></textarea>
    <div class="hint">Сохраняется автоматически в этом браузере · своя на каждый день</div>
  </div>

  <div class="footer">Обновлено <span id="updAt">—</span> · данные портала, кэш 10 мин</div>
</div>

<script>
var SCRIPT_URL = "https://script.google.com/macros/s/AKfycbwihtY7D1po7RuDAtGezFRF23L074fy2u-AlaxXhr1X4D1rj6kvZ8Bq-rWnP7_RtG1y/exec";
var KEY = "vovapidr";

var BELLS = [
  ["09:00","10:30"],["10:50","12:20"],["13:05","14:35"],
  ["14:50","16:20"],["16:35","18:05"],["18:15","19:45"]
];
var MONTHS = {"января":0,"февраля":1,"марта":2,"апреля":3,"мая":4,"июня":5,"июля":6,"августа":7,"сентября":8,"октября":9,"ноября":10,"декабря":11};
var MON_GEN = ["января","февраля","марта","апреля","мая","июня","июля","августа","сентября","октября","ноября","декабря"];
var WD_FULL = {1:"понедельник",2:"вторник",3:"среда",4:"четверг",5:"пятница",6:"суббота",7:"воскресенье"};
var WD_SHORT = {1:"Пн",2:"Вт",3:"Ср",4:"Чт",5:"Пт",6:"Сб",7:"Вс"};

var curDate = isoToday(), view = "day", subFilter = "all", cache = {};
var lastNoteDate = "";

function isoToday(){ return new Date().toLocaleDateString("sv-SE"); }
function iso(d){ return d.toISOString().slice(0,10); }
function addDays(s,n){ var d = new Date(s+"T00:00:00Z"); d.setUTCDate(d.getUTCDate()+n); return iso(d); }
function wd(s){ var g = new Date(s+"T00:00:00Z").getUTCDay(); return g === 0 ? 7 : g; }
function fmtRu(s){
  var d = new Date(s+"T00:00:00Z");
  return WD_FULL[wd(s)] + ", " + d.getUTCDate() + " " + MON_GEN[d.getUTCMonth()];
}
function fmtShort(s){ var d = new Date(s+"T00:00:00Z"); return WD_SHORT[wd(s)] + " " + d.getUTCDate(); }
function monday(s){ return addDays(s, -(wd(s)-1)); }
function toMin(t){ return (+t.slice(0,2))*60 + (+t.slice(3,5)); }
function nowMin(){ var d = new Date(); return d.getHours()*60 + d.getMinutes(); }
function nowSec(){ var d = new Date(); return d.getHours()*3600 + d.getMinutes()*60 + d.getSeconds(); }
function pad(n){ return (n<10?"0":"")+n; }
function plural(n){
  var a = Math.abs(n)%100, b = a%10;
  if (a>10 && a<20) return "минут";
  if (b>1 && b<5) return "минуты";
  if (b===1) return "минута";
  return "минут";
}
function fmtMMSS(sec){
  if (!isFinite(sec) || sec < 0) return "0:00";
  var m = Math.floor(sec/60), s = Math.round(sec%60);
  if (s === 60){ m++; s = 0; }
  return m + ":" + (s<10?"0":"") + s;
}

function setView(v){ view = v; document.getElementById("segDay").classList.toggle("on", v==="day"); document.getElementById("segWeek").classList.toggle("on", v==="week"); render(); }
function setSub(v){ subFilter = v; ["sfAll","sf1","sf2"].forEach(function(id){document.getElementById(id).classList.remove("on");}); document.getElementById("sf"+(v==="all"?"All":v)).classList.add("on"); render(); }
function toggleTheme(){
  document.body.classList.toggle("light");
  var l = document.body.classList.contains("light");
  document.querySelector(".theme-btn").textContent = l ? "☀️" : "🌙";
  localStorage.setItem("theme", l ? "light" : "dark");
}
(function(){ if (localStorage.getItem("theme")==="light"){ document.body.classList.add("light"); document.querySelector(".theme-btn").textContent="☀️"; } })();

function goToday(){ curDate = isoToday(); view = "day"; document.getElementById("segDay").classList.add("on"); document.getElementById("segWeek").classList.remove("on"); render(); }
function shift(n){ curDate = addDays(curDate, n); render(); }

function load(force){
  if (!force) document.getElementById("content").innerHTML = '<div class="skel"></div><div class="skel"></div><div class="skel"></div>';
  var dates = view === "day" ? [curDate] : weekDates();
  var jobs = dates.map(function(d){
    if (cache[d] && !force) return Promise.resolve(cache[d]);
    return fetch(SCRIPT_URL + "?action=schedule&date=" + d + "&key=" + KEY + (force ? "&nocache=1" : ""))
      .then(function(r){ return r.json(); })
      .then(function(j){
        if (!j.ok) throw new Error(j.error || "сервер ответил ошибкой");
        cache[d] = j.getSchedule;
        return j.getSchedule;
      });
  });
  Promise.all(jobs).then(function(list){
    var days = list.map(function(s){ return pickDay(s); }).filter(Boolean);
    document.getElementById("content").innerHTML = view === "day" ? dayHtml(days[0], curDate) : weekHtml(weekDates(), list);
    document.getElementById("updAt").textContent = new Date().toLocaleTimeString("ru-RU",{hour:"2-digit",minute:"2-digit"});
    updateHero(); // расписание доехало — пересчитать звонок
  }).catch(function(e){
    document.getElementById("content").innerHTML = '<div class="error">⚠️ Не удалось получить расписание: ' + (e.message||e) + '<br><br>Проверь ссылку SCRIPT_URL и интернет, затем нажми 🔄</div>';
  });
}

function weekDates(){ var m = monday(curDate), out = []; for (var i=0;i<6;i++) out.push(addDays(m,i)); return out; }
function pickDay(sched){
  if (!sched) return null;
  var m = curDate.match(/^(\d{4})-(\d{2})-(\d{2})$/);
  if (m){
    var dd = +m[3], mo = +m[2]-1;
    for (var i=0;i<sched.days.length;i++){
      var t = sched.days[i].title.match(/\s(\d{1,2})\s+([а-яё]+)/i);
      if (t && +t[1]===dd && MONTHS[t[2].toLowerCase()]===mo) return sched.days[i];
    }
  }
  return sched.days[0] || null;
}
function bySub(l){
  if (subFilter === "all") return true;
  return !l.subgroup || l.subgroup === subFilter;
}
function lessonsFor(dateStr){
  if (!cache[dateStr]) return null;
  var d = pickDay(cache[dateStr]);
  return d ? d.lessons.filter(bySub) : [];
}
function bellRange(num){
  var n = Math.min(num, BELLS.length) - 1;
  if (n < 0) return null;
  return [toMin(BELLS[n][0]), toMin(BELLS[n][1]), BELLS[n][0], BELLS[n][1]];
}

// ===== Шапка: часы и звонок =====
function updateHero(){
  var d = new Date();
  document.getElementById("clock").textContent = pad(d.getHours())+":"+pad(d.getMinutes())+":"+pad(d.getSeconds());
  document.getElementById("heroDate").textContent = "Сегодня: " + WD_FULL[wd(isoToday())] + ", " + d.getDate() + " " + MON_GEN[d.getMonth()];

  var el = document.getElementById("bell");
  var ls = lessonsFor(isoToday());
  if (ls === null){ el.textContent = "🔔 ждём расписание…"; return; }
  if (wd(isoToday()) === 7){ el.textContent = "😴 воскресенье — выходной"; return; }
  if (!ls.length){ el.textContent = "🎉 сегодня пар нет"; return; }

  var ns = nowSec();
  // идёт ли сейчас пара
  for (var i=0;i<ls.length;i++){
    var r = bellRange(ls[i].num);
    if (!r) continue;
    if (ns >= r[0]*60 && ns < r[1]*60){
      el.textContent = "🔔 до конца пары: " + fmtMMSS(r[1]*60 - ns);
      return;
    }
  }
  // ближайшая будущая
  var best = null;
  for (var j=0;j<ls.length;j++){
    var r2 = bellRange(ls[j].num);
    if (!r2) continue;
    if (r2[0]*60 > ns && (best === null || r2[0]*60 < best)) best = r2[0]*60;
  }
  if (best !== null){ el.textContent = "🔔 до начала пары: " + fmtMMSS(best - ns); return; }
  el.textContent = "🎉 пары на сегодня закончились";
}

// ===== День =====
function dayHtml(day, dateStr){
  var isToday = dateStr === isoToday();
  var head = '<div class="day-head"><div class="t">' +
    (isToday ? "Сегодня" : dateStr === addDays(isoToday(),1) ? "Завтра" : "") +
    '<span>' + fmtRu(dateStr) + '</span></div>' +
    '<div style="font-size:11px;color:var(--muted)">группа 55-11</div></div>';

  if (!day || !day.lessons.length)
    return '<div class="day-card">' + head + '<div class="free"><div class="big">🎉</div>Пар нет — отдыхай</div></div>';

  var out = "";
  day.lessons.filter(bySub).forEach(function(l){
    var r = bellRange(l.num);
    var state = "future", timer = "", prog = "";
    if (r){
      var ns = nowSec();
      if (ns >= r[1]*60) state = "past";
      else if (ns >= r[0]*60){
        state = "current";
        timer = "осталось " + fmtMMSS(r[1]*60 - ns);
        prog = '<div class="prog"><i style="width:'+Math.min(100,Math.round((ns - r[0]*60)/(r[1]*60 - r[0]*60)*100))+'%"></i></div>';
      } else if ((r[0]*60 - ns) <= 3600){
        timer = "через " + fmtMMSS(r[0]*60 - ns);
      }
    }
    var badge = l.subgroup ? '<span class="badge">п.'+l.subgroup+'</span>' : "";
    out += '<div class="les '+(state==="current"?"current":state==="past"?"past":"")+'" data-num="'+l.num+'" data-today="'+(isToday?"1":"0")+'" data-state="'+state+'">' +
      '<div class="num"><span>'+(l.num<=9?l.num:9)+'</span>'+(l.num<=BELLS.length?'<small>пара</small>':"")+'</div>' +
      '<div class="mid"><div class="subj">'+esc(l.subject)+badge+'</div>' +
      '<div class="meta">'+esc(l.teacher||"—")+(l.room?" · 📍 "+esc(l.room):"")+'</div>'+prog+'</div>' +
      '<div class="right"><div class="time '+(state==="current"?"now":state==="past"?"done":"future")+'">'+(r?r[2]+"–"+r[3]:"")+'</div>' +
      (timer?'<div class="timer">'+timer+'</div>':"")+'</div></div>';
  });
  return '<div class="day-card">' + head + out + '</div>';
}

// ===== Неделя =====
function weekHtml(dates, scheds){
  var m = monday(curDate);
  var head = '<div class="day-head"><div class="t">Неделя<span>' + fmtShort(m) + ' – ' + fmtShort(dates[5]) + '</span></div>' +
    '<div style="font-size:11px;color:var(--muted)">нажми на день</div></div>';
  var grid = "";
  dates.forEach(function(ds, i){
    var day = scheds[i] ? pickDay(scheds[i]) : null;
    var lessons = (day && day.lessons.filter(bySub)) || [];
    var cls = ds===isoToday() ? " today" : "";
    grid += '<div class="mini'+cls+'" onclick="openDay(\''+ds+'\')">' +
      '<div class="dh"><span>'+fmtShort(ds)+(ds===isoToday()?" 🔹":"")+'</span><span class="cnt">'+(lessons.length?lessons.length+" пар":"—")+'</span></div>';
    if (!lessons.length) grid += '<div class="free-t">пар нет</div>';
    else lessons.slice(0,5).forEach(function(l){
      var r = bellRange(l.num);
      grid += '<div class="row"><b>'+(r?r[2]:"?")+'</b> '+esc(l.subject)+(l.room?" · "+esc(l.room):"")+'</div>';
    });
    if (lessons.length>5) grid += '<div class="row">… и ещё '+(lessons.length-5)+'</div>';
    grid += '</div>';
  });
  return '<div class="day-card">' + head + '</div><div class="week-grid">' + grid + '</div>';
}
function openDay(ds){ curDate = ds; view = "day"; document.getElementById("segDay").classList.add("on"); document.getElementById("segWeek").classList.remove("on"); render(); }

// ===== Заметки =====
function notesKey(){ return "notes_" + curDate; }
function refreshNotes(){
  if (lastNoteDate === curDate) return;
  lastNoteDate = curDate;
  document.getElementById("notesBox").value = localStorage.getItem(notesKey()) || "";
}
function clearNotes(){
  if (!confirm("Стереть заметки на " + fmtShort(curDate) + "?")) return;
  localStorage.removeItem(notesKey());
  lastNoteDate = "";
  refreshNotes();
}
document.getElementById("notesBox").addEventListener("input", function(){
  localStorage.setItem(notesKey(), this.value);
});

// ===== Тик каждую секунду =====
function esc(s){ return String(s||"").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;"); }

function tick(){
  updateHero();
  // обновляем таймеры пар на открытой карточке (только если это сегодня)
  if (view === "day" && curDate === isoToday()){
    var needFull = false, ns = nowSec();
    document.querySelectorAll('.les[data-today="1"]').forEach(function(el){
      var r = bellRange(+el.dataset.num);
      if (!r) return;
      var state = ns >= r[1]*60 ? "past" : (ns >= r[0]*60 ? "current" : "future");
      if (state !== el.dataset.state){ needFull = true; return; }
      if (state === "current"){
        var t = el.querySelector(".timer");
        if (t) t.textContent = "осталось " + fmtMMSS(r[1]*60 - ns);
        var p = el.querySelector(".prog i");
        if (p) p.style.width = Math.min(100, Math.round((ns - r[0]*60)/(r[1]*60 - r[0]*60)*100)) + "%";
      }
    });
    if (needFull) render(true);
  }
}
setInterval(tick, 1000);

function render(soft){
  document.getElementById("navLbl").textContent = view==="day" ? fmtShort(curDate) :
    "Неделя " + fmtShort(monday(curDate)) + " – " + fmtShort(addDays(monday(curDate),5));
  refreshNotes();
  load(soft === true);
}

render();
</script>
</body>
</html>
