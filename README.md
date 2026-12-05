# workout
<!doctype html>
<html lang="en" style="--header-height: 0.0px; --footer-height: 0.0px; --bottom-padding: 0.0px;"><meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no"><style>html{width:100%;max-width:100%;overflow-x:clip;-webkit-text-size-adjust:100%;background:transparent}body{width:100%;max-width:100%;margin:0;padding:0;overflow-x:clip;background:transparent}*,*::before,*::after{box-sizing:border-box}img,video,canvas,svg,iframe,embed,object{max-width:100%}img,video,canvas{height:auto}pre,table{display:block;max-width:100%;overflow-x:auto;-webkit-overflow-scrolling:touch}</style><head><style>html img,html video,html canvas{height:revert-layer}</style>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="light dark">
<meta name="theme-color" content="#16130e">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Workouts">
<link rel="icon" href="data:,">
<title>Workout Tracker</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@500;600;700&amp;family=Barlow:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
<style>
:root{
  --bg:#f4f1ea; --surface:#fffdf8; --surface2:#ece7db; --ink:#1c1913; --muted:#6f695c;
  --line:#ddd5c3; --accent:#e4571d; --accent-ink:#fff; --good:#2e7d46; --good-bg:#e2f0e5;
  --chip:#ece7db; --chip-on:#1c1913; --chip-on-ink:#fffdf8; --shadow:0 1px 3px rgba(28,25,19,.12);
  --radius:14px;
}
@media (prefers-color-scheme: dark){
  :root{
    --bg:#14120e; --surface:#1f1c16; --surface2:#2a261e; --ink:#f2eee3; --muted:#a89f8d;
    --line:#3a352a; --accent:#ff6b2c; --accent-ink:#1c1206; --good:#5bc47e; --good-bg:#1d2f22;
    --chip:#2a261e; --chip-on:#f2eee3; --chip-on-ink:#14120e; --shadow:0 1px 3px rgba(0,0,0,.5);
  }
}
*{box-sizing:border-box}
html{-webkit-text-size-adjust:100%}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Barlow",system-ui,sans-serif;font-size:16px;line-height:1.45}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer}
.wrap{max-width:760px;margin:0 auto;padding:16px 14px 56px}
h1{font-family:"Barlow Condensed",sans-serif;font-size:34px;font-weight:700;letter-spacing:.02em;margin:6px 0 2px;text-transform:uppercase}
.sub{color:var(--muted);margin:0 0 14px;font-size:15px}
.weekbar{display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin-bottom:10px}
.weekbar .wlabel{font-family:"Barlow Condensed",sans-serif;font-size:21px;font-weight:600;letter-spacing:.03em}
.btn{border:1.5px solid var(--line);background:var(--surface);border-radius:10px;padding:10px 14px;min-height:44px;font-weight:600;font-size:15px}
.btn:active{transform:translateY(1px)}
.btn.primary{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.btn.small{min-height:40px;padding:7px 12px;font-size:14px}
.btn.danger{color:#c0392b}
.progress{height:10px;background:var(--surface2);border-radius:99px;overflow:hidden;margin:6px 0 4px}
.progress>div{height:100%;background:var(--accent);border-radius:99px;transition:width .3s}
.ptext{font-size:14px;color:var(--muted);margin:0 0 14px}
.days{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;margin-bottom:16px}
.daytab{border:1.5px solid var(--line);background:var(--surface);border-radius:12px;padding:9px 2px 7px;min-height:58px;text-align:center}
.daytab .dow{font-family:"Barlow Condensed",sans-serif;font-weight:600;font-size:16px;letter-spacing:.05em;display:block}
.daytab .cnt{font-size:12px;color:var(--muted);display:block}
.daytab.on{border-color:var(--ink);background:var(--ink);color:var(--bg)}
.daytab.on .cnt{color:var(--bg);opacity:.75}
.daytab.today .dow{color:var(--accent)}
.daytab.on.today .dow{color:var(--accent)}
.daytab.rest{opacity:.55}
h2.dayhead{font-family:"Barlow Condensed",sans-serif;font-size:26px;font-weight:600;margin:4px 0 10px;letter-spacing:.02em}
.card{background:var(--surface);border:1.5px solid var(--line);border-radius:var(--radius);padding:14px;margin-bottom:12px;box-shadow:var(--shadow)}
.card.done{border-color:var(--good)}
.cardtop{display:flex;gap:12px;align-items:flex-start}
.check{flex:0 0 auto;width:46px;height:46px;border-radius:50%;border:2.5px solid var(--muted);background:transparent;font-size:24px;line-height:1;display:flex;align-items:center;justify-content:center;color:transparent;padding:0}
.card.done .check{background:var(--good);border-color:var(--good);color:#fff}
.cardmain{flex:1;min-width:0}
.exname{font-weight:700;font-size:18px;margin:2px 0 0}
.card.done .exname{text-decoration:line-through;text-decoration-thickness:2px;text-decoration-color:var(--good)}
.meta{color:var(--muted);font-size:14px;margin-top:1px}
.tag{display:inline-block;background:var(--surface2);border-radius:99px;padding:1px 9px;font-size:12px;font-weight:600;margin-left:6px;vertical-align:2px;color:var(--muted)}
.iconbtns{display:flex;gap:4px}
.iconbtn{border:none;background:transparent;min-width:40px;min-height:40px;font-size:17px;border-radius:8px;color:var(--muted);padding:6px}
.dlabel{font-weight:700;font-size:14px;margin:14px 0 6px;display:flex;justify-content:space-between;align-items:baseline}
.dlabel .hint{font-weight:500;color:var(--muted);font-size:12.5px}
.drow{display:flex;gap:4px}
.dbtn{flex:1;min-height:42px;border:1.5px solid var(--line);background:var(--surface);border-radius:9px;font-weight:700;font-size:15px;padding:4px 0}
.dbtn.on{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.dscale{display:flex;justify-content:space-between;font-size:12px;color:var(--muted);margin-top:3px}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px}
.field label{display:block;font-size:13px;font-weight:600;color:var(--muted);margin-bottom:4px}
.field input,.field textarea{width:100%;border:1.5px solid var(--line);background:var(--surface);border-radius:9px;padding:10px;min-height:44px}
.field.full{grid-column:1/-1}
.empty{border:1.5px dashed var(--line);border-radius:var(--radius);padding:22px 16px;text-align:center;color:var(--muted);margin-bottom:12px}
.restbox{background:var(--surface);border:1.5px solid var(--line);border-radius:var(--radius);padding:26px 16px;text-align:center}
.restbox .big{font-family:"Barlow Condensed",sans-serif;font-size:26px;font-weight:600}
.addbox{background:var(--surface);border:1.5px solid var(--line);border-radius:var(--radius);padding:14px;box-shadow:var(--shadow)}
.addbox h3{font-family:"Barlow Condensed",sans-serif;font-size:21px;margin:0 0 10px;letter-spacing:.03em}
.picker{position:relative}
.pickbtn{width:100%;text-align:left;border:1.5px solid var(--line);background:var(--surface);border-radius:9px;padding:11px 12px;min-height:48px;font-weight:600;display:flex;justify-content:space-between;align-items:center;gap:8px}
.pickbtn .ph{color:var(--muted);font-weight:500}
.pickpanel{position:absolute;left:0;right:0;top:calc(100% + 6px);z-index:40;background:var(--surface);border:1.5px solid var(--ink);border-radius:12px;box-shadow:0 12px 32px rgba(0,0,0,.28);padding:10px;display:none}
.pickpanel.open{display:block}
.pickpanel input[type=search]{width:100%;border:1.5px solid var(--line);border-radius:9px;padding:10px;min-height:44px;background:var(--surface)}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin:10px 0}
.chip{border:1.5px solid var(--line);background:var(--chip);border-radius:99px;padding:7px 11px;min-height:38px;font-size:13.5px;font-weight:600}
.chip.on{background:var(--chip-on);color:var(--chip-on-ink);border-color:var(--chip-on)}
.picklist{max-height:330px;overflow-y:auto;-webkit-overflow-scrolling:touch;border-top:1px solid var(--line)}
.ghead{font-family:"Barlow Condensed",sans-serif;font-weight:700;font-size:14px;letter-spacing:.08em;text-transform:uppercase;color:var(--accent);padding:10px 6px 3px;position:sticky;top:0;background:var(--surface)}
.pickitem{display:flex;justify-content:space-between;align-items:center;gap:8px;width:100%;text-align:left;border:none;background:transparent;padding:11px 6px;min-height:46px;border-bottom:1px solid var(--line);font-weight:600;font-size:15.5px}
.pickitem .sug{color:var(--muted);font-weight:500;font-size:13px;white-space:nowrap}
.pickitem:active{background:var(--surface2)}
.picknone{padding:14px 6px;color:var(--muted)}
.formgrid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;margin-top:12px}
.formgrid .field.full{grid-column:1/-1}
.rowbtns{display:flex;gap:8px;margin-top:14px;flex-wrap:wrap}
.rowbtns .btn{flex:1}
section.guide{margin-top:30px;background:var(--surface);border:1.5px solid var(--line);border-radius:var(--radius);padding:16px}
section.guide h3{font-family:"Barlow Condensed",sans-serif;font-size:22px;margin:0 0 8px;letter-spacing:.02em}
section.guide h4{margin:16px 0 4px;font-size:16px}
section.guide p,section.guide li{font-size:15px}
section.guide ol{margin:4px 0 8px;padding-left:22px}
section.guide li{margin-bottom:5px}
.note{background:var(--surface2);border-radius:10px;padding:10px 12px;font-size:14px}
.dlstatus{font-size:14px;font-weight:600;margin:10px 0 0;min-height:20px}
.dlstatus:empty{margin:0;min-height:0}
.dlbox{margin-top:12px;border:1.5px solid var(--accent);border-radius:10px;padding:12px;background:var(--surface)}
.dlbox p{margin:0 0 8px;font-size:14.5px}
.dlbox textarea{width:100%;min-height:130px;border:1.5px solid var(--line);border-radius:9px;background:var(--surface);color:var(--ink);padding:10px;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:11px;line-height:1.4;resize:vertical}
.dlbox .rowbtns{margin-top:10px}
.filein{display:none}
.foot{color:var(--muted);font-size:13px;text-align:center;margin-top:26px}
@media (max-width:560px){
  .formgrid{grid-template-columns:1fr 1fr 1fr}
  .days{gap:4px}
  .daytab .dow{font-size:14px}
  h1{font-size:29px}
}
@media (prefers-reduced-motion: reduce){*{transition:none!important}}
</style>
</head>
<body>
<div class="wrap">
  <h1>Workout Tracker</h1>
  <p class="sub">Monday–Saturday training · Sunday rest. Tap the circle to check off an exercise, then log your weight and how hard it felt.</p>

  <div class="weekbar">
    <button class="btn" id="prevWeek" aria-label="Previous week">‹ Prev</button>
    <span class="wlabel" id="weekLabel">Nov 30 – Dec 6</span>
    <button class="btn" id="nextWeek" aria-label="Next week">Next ›</button>
    <button class="btn small" id="thisWeek">This week</button>
  </div>
  <div class="progress"><div id="progBar" style="width:0%"></div></div>
  <p class="ptext" id="progText">No exercises planned this week yet — add your first one below.</p>

  <div class="days" id="dayTabs" role="tablist"><button class="daytab" data-day="0" role="tab"><span class="dow">MON</span><span class="cnt">30 · —</span></button><button class="daytab" data-day="1" role="tab"><span class="dow">TUE</span><span class="cnt">1 · —</span></button><button class="daytab" data-day="2" role="tab"><span class="dow">WED</span><span class="cnt">2 · —</span></button><button class="daytab" data-day="3" role="tab"><span class="dow">THU</span><span class="cnt">3 · —</span></button><button class="daytab" data-day="4" role="tab"><span class="dow">FRI</span><span class="cnt">4 · —</span></button><button class="daytab on today" data-day="5" role="tab"><span class="dow">SAT</span><span class="cnt">5 · —</span></button><button class="daytab rest" data-day="6" role="tab"><span class="dow">SUN</span><span class="cnt">6 · Rest</span></button></div>

  <h2 class="dayhead" id="dayHead">Saturday · Dec 5</h2>
  <div id="dayBody"><div class="empty">No exercises for Saturday yet.<br>Pick one from the list below to get started.</div><div class="addbox"><h3>Add exercise</h3><div class="picker" data-picker="add"><button type="button" class="pickbtn"><span class="ph">Select an exercise…</span><span>▾</span></button><div class="pickpanel"><input type="search" placeholder="Search exercises…" autocomplete="off"><div class="chips"><button class="chip on" data-group="All">All · 93</button><button class="chip" data-group="Chest">Chest · 12</button><button class="chip" data-group="Back">Back · 12</button><button class="chip" data-group="Shoulders">Shoulders · 10</button><button class="chip" data-group="Arms">Arms · 15</button><button class="chip" data-group="Legs">Legs · 18</button><button class="chip" data-group="Core">Core · 10</button><button class="chip" data-group="Cardio">Cardio · 10</button><button class="chip" data-group="Full Body">Full Body · 6</button></div><div class="picklist"></div></div></div><div class="formgrid"><div class="field"><label>Sets</label><input id="fSets" type="number" min="1" max="20" value="3" inputmode="numeric"></div><div class="field"><label>Reps</label><input id="fReps" value="10"></div><div class="field"><label>Planned weight</label><input id="fWeight" placeholder="e.g. 135 lb"></div></div><div class="rowbtns"><button class="btn primary" id="addBtn">+ Add to Saturday</button></div></div></div>

  <section class="guide">
    <h3>Put this on your home screen</h3>
    <p>This page is a single self-contained file. Host it free, then add it to your home screen and it opens full-screen like its own app. Your workouts save in the browser on that phone.</p>
    <h4>1 · Get the file online (GitHub Pages)</h4>
    <ol>
      <li>Tap <strong>Download this file</strong> below and save it as <strong>index.html</strong>. If nothing downloads (some in-app browsers block it), a box appears with the file ready to copy instead.</li>
      <li>On github.com, create a new public repository (for example <em>workout-tracker</em>).</li>
      <li>Upload <strong>index.html</strong> to the repository.</li>
      <li>In the repo, open <strong>Settings → Pages</strong>, set the source to the <strong>main</strong> branch, and save. GitHub gives you a link like <em>yourname.github.io/workout-tracker</em>.</li>
    </ol>
    <h4>2 · Add it to your iPhone home screen</h4>
    <ol>
      <li>Open that link in <strong>Safari</strong>.</li>
      <li>Tap the <strong>Share</strong> button, then <strong>Add to Home Screen</strong>.</li>
      <li>Name it “Workouts” and tap <strong>Add</strong>. It now has its own icon and opens full-screen.</li>
    </ol>
    <p class="note">On Android, open the link in Chrome, tap the ⋮ menu, then <strong>Add to Home screen</strong> / <strong>Install app</strong>.</p>
    <h4>Back up your data</h4>
    <p>Your log lives in this browser on this phone — it doesn't sync anywhere. Use <strong>Export data</strong> now and then to keep a backup file, and <strong>Import data</strong> to restore it (for example on a new phone, after opening the home-screen app there).</p>
    <div class="rowbtns">
      <button class="btn primary" id="dlFile">⬇ Download this file</button>
      <button class="btn" id="expData">Export data</button>
      <button class="btn" id="impBtn">Import data</button>
      <input type="file" class="filein" id="impFile" accept="application/json,.json">
    </div>
    <p class="dlstatus" id="dlStatus" role="status" aria-live="polite"></p>
    <div class="dlbox" id="dlBox" hidden="">
      <p><strong>Browser blocked the automatic download?</strong> No problem — the file is ready below. Tap <strong>Copy the file</strong>, then on GitHub choose <strong>Add file → Create new file</strong>, name it <strong>index.html</strong>, and paste. Or tap <strong>Open the file</strong> and use your browser's Share menu to save it.</p>
      <textarea id="dlText" readonly="" aria-label="File contents — tap Copy the file, or select all and copy"></textarea>
      <div class="rowbtns">
        <button class="btn primary" id="dlCopy">Copy the file</button>
        <button class="btn" id="dlOpen">Open the file</button>
        <button class="btn" id="dlHide">Hide</button>
      </div>
    </div>
  </section>

  <p class="foot">Standalone version — separate from your Muse Workout Tracker. Data is stored only in this browser.</p>
</div>

<script>
"use strict";
/* ---------- Exercise catalog (93) ---------- */
var CATALOG = [
 // Chest (12)
 ["Bench Press","Chest",4,8],["Incline Bench Press","Chest",4,8],["Dumbbell Bench Press","Chest",3,10],
 ["Incline Dumbbell Press","Chest",3,10],["Push-Up","Chest",3,15],["Chest Fly","Chest",3,12],
 ["Cable Fly","Chest",3,12],["Dips (Chest)","Chest",3,10],["Machine Chest Press","Chest",3,10],
 ["Landmine Press","Chest",3,10],["Floor Press","Chest",3,8],["Decline Bench Press","Chest",3,8],
 // Back (12)
 ["Deadlift","Back",4,5],["Barbell Row","Back",4,8],["Pull-Up","Back",3,8],
 ["Lat Pulldown","Back",3,10],["Seated Cable Row","Back",3,10],["Dumbbell Row","Back",3,10],
 ["T-Bar Row","Back",3,10],["Face Pull","Back",3,15],["Straight-Arm Pulldown","Back",3,12],
 ["Good Morning","Back",3,10],["Hyperextension","Back",3,12],["Rack Pull","Back",3,6],
 // Shoulders (10)
 ["Overhead Press","Shoulders",4,8],["Dumbbell Shoulder Press","Shoulders",3,10],["Lateral Raise","Shoulders",3,15],
 ["Front Raise","Shoulders",3,12],["Rear Delt Fly","Shoulders",3,15],["Arnold Press","Shoulders",3,10],
 ["Upright Row","Shoulders",3,12],["Shrug","Shoulders",3,15],["Machine Shoulder Press","Shoulders",3,10],
 ["Pike Push-Up","Shoulders",3,12],
 // Arms (15)
 ["Barbell Curl","Arms",3,10],["Dumbbell Curl","Arms",3,12],["Hammer Curl","Arms",3,12],
 ["Preacher Curl","Arms",3,10],["Cable Curl","Arms",3,12],["Incline Dumbbell Curl","Arms",3,10],
 ["Concentration Curl","Arms",3,12],["Triceps Pushdown","Arms",3,12],["Skull Crusher","Arms",3,10],
 ["Overhead Triceps Extension","Arms",3,12],["Close-Grip Bench Press","Arms",3,8],["Bench Dip","Arms",3,12],
 ["Kickback","Arms",3,12],["Wrist Curl","Arms",3,15],["Zottman Curl","Arms",3,10],
 // Legs (18)
 ["Squat","Legs",4,6],["Leg Press","Legs",3,10],["Romanian Deadlift","Legs",3,8],
 ["Lunges","Legs",3,10],["Walking Lunges","Legs",3,12],["Bulgarian Split Squat","Legs",3,10],
 ["Leg Extension","Legs",3,12],["Leg Curl","Legs",3,12],["Calf Raise","Legs",3,15],
 ["Seated Calf Raise","Legs",3,15],["Hip Thrust","Legs",3,10],["Glute Bridge","Legs",3,12],
 ["Goblet Squat","Legs",3,12],["Hack Squat","Legs",3,10],["Step-Up","Legs",3,10],
 ["Sumo Deadlift","Legs",3,6],["Box Squat","Legs",3,6],["Wall Sit","Legs",3,"45 sec"],
 // Core (10)
 ["Plank","Core",3,"60 sec"],["Crunch","Core",3,15],["Cable Crunch","Core",3,15],
 ["Hanging Leg Raise","Core",3,12],["Russian Twist","Core",3,20],["Dead Bug","Core",3,12],
 ["Bicycle Crunch","Core",3,20],["Ab Rollout","Core",3,10],["Side Plank","Core",3,"45 sec"],
 ["Mountain Climbers","Core",3,30],
 // Cardio (10)
 ["Treadmill Run","Cardio",1,"20 min"],["Stationary Bike","Cardio",1,"20 min"],["Rowing Machine","Cardio",1,"15 min"],
 ["Elliptical","Cardio",1,"20 min"],["Stair Climber","Cardio",1,"15 min"],["Jump Rope","Cardio",5,"1 min"],
 ["Burpees","Cardio",3,12],["Battle Ropes","Cardio",5,"30 sec"],["Swimming","Cardio",1,"30 min"],
 ["Cycling (Outdoor)","Cardio",1,"30 min"],
 // Full Body (6)
 ["Clean and Press","Full Body",4,6],["Kettlebell Swing","Full Body",3,15],["Thruster","Full Body",3,10],
 ["Snatch","Full Body",3,5],["Turkish Get-Up","Full Body",3,5],["Farmer's Carry","Full Body",3,"40 m"]
];
var GROUPS = ["All","Chest","Back","Shoulders","Arms","Legs","Core","Cardio","Full Body"];
var DAYS = ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"];
var DOW = ["MON","TUE","WED","THU","FRI","SAT","SUN"];

/* ---------- State ---------- */
var KEY = "workout-tracker-standalone-v1";
var state = load();
function blank(){ return { plan:{0:[],1:[],2:[],3:[],4:[],5:[]}, logs:{} }; }
function load(){
  try{ var raw = localStorage.getItem(KEY); if(raw){ var s = JSON.parse(raw); if(s && s.plan && s.logs) return s; } }catch(e){}
  return blank();
}
function save(){ try{ localStorage.setItem(KEY, JSON.stringify(state)); }catch(e){} }
function uid(){ return "x" + Date.now().toString(36) + Math.random().toString(36).slice(2,7); }

function mondayOf(d){
  var x = new Date(d.getFullYear(), d.getMonth(), d.getDate());
  var day = (x.getDay() + 6) % 7; // Mon=0
  x.setDate(x.getDate() - day);
  return x;
}
function iso(d){ return d.getFullYear() + "-" + String(d.getMonth()+1).padStart(2,"0") + "-" + String(d.getDate()).padStart(2,"0"); }
function fmt(d){ return d.toLocaleDateString(undefined,{month:"short", day:"numeric"}); }

var weekStart = mondayOf(new Date());
var todayIdx = (new Date().getDay() + 6) % 7;
var selDay = todayIdx;
var editingId = null;

function weekKey(){ return iso(weekStart); }
function logFor(exId){
  var wk = state.logs[weekKey()];
  if(!wk) return { done:false, weight:"", difficulty:0, note:"" };
  return wk[exId] || { done:false, weight:"", difficulty:0, note:"" };
}
function setLog(exId, patch){
  var k = weekKey();
  if(!state.logs[k]) state.logs[k] = {};
  var cur = state.logs[k][exId] || { done:false, weight:"", difficulty:0, note:"" };
  for(var p in patch) cur[p] = patch[p];
  state.logs[k][exId] = cur;
  save();
}

/* ---------- Rendering ---------- */
var $ = function(id){ return document.getElementById(id); };

function render(){
  var end = new Date(weekStart); end.setDate(end.getDate()+6);
  $("weekLabel").textContent = fmt(weekStart) + " – " + fmt(end);
  // progress
  var total = 0, done = 0;
  for(var d = 0; d < 6; d++){
    state.plan[d].forEach(function(ex){ total++; if(logFor(ex.id).done) done++; });
  }
  var pct = total ? Math.round(done/total*100) : 0;
  $("progBar").style.width = pct + "%";
  $("progText").textContent = total ? (done + " of " + total + " exercises done this week · " + pct + "%") : "No exercises planned this week yet — add your first one below.";
  // day tabs
  var tabs = "";
  for(var i = 0; i < 7; i++){
    var dt = new Date(weekStart); dt.setDate(dt.getDate()+i);
    var cnt;
    if(i === 6){ cnt = "Rest"; }
    else{
      var list = state.plan[i], dn = 0;
      list.forEach(function(ex){ if(logFor(ex.id).done) dn++; });
      cnt = list.length ? (dn + "/" + list.length) : "—";
    }
    tabs += '<button class="daytab' + (i===selDay ? " on" : "") + (i===todayIdx && weekKey()===iso(mondayOf(new Date())) ? " today" : "") + (i===6 ? " rest" : "") + '" data-day="' + i + '" role="tab"><span class="dow">' + DOW[i] + '</span><span class="cnt">' + dt.getDate() + " · " + cnt + "</span></button>";
  }
  $("dayTabs").innerHTML = tabs;
  var dayDate = new Date(weekStart); dayDate.setDate(dayDate.getDate()+selDay);
  $("dayHead").textContent = DAYS[selDay] + " · " + fmt(dayDate);
  renderDay();
}

function renderDay(){
  var body = $("dayBody");
  if(selDay === 6){
    body.innerHTML = '<div class="restbox"><div class="big">Rest day</div><p style="color:var(--muted);margin:6px 0 0">Sunday is your day off. Recovery is part of the plan.</p></div>';
    return;
  }
  var list = state.plan[selDay];
  var html = "";
  if(!list.length){
    html += '<div class="empty">No exercises for ' + DAYS[selDay] + ' yet.<br>Pick one from the list below to get started.</div>';
  }
  list.forEach(function(ex){
    var lg = logFor(ex.id);
    if(editingId === ex.id){ html += editCard(ex); return; }
    html += '<div class="card' + (lg.done ? " done" : "") + '">'
      + '<div class="cardtop">'
      + '<button class="check" data-act="toggle" data-id="' + ex.id + '" aria-label="Mark ' + esc(ex.name) + ' complete">' + (lg.done ? "✓" : "") + "</button>"
      + '<div class="cardmain"><p class="exname">' + esc(ex.name) + '<span class="tag">' + esc(ex.group || "Custom") + "</span></p>"
      + '<p class="meta">' + esc(String(ex.sets)) + " sets × " + esc(String(ex.reps)) + " reps" + (ex.weight ? " · planned " + esc(ex.weight) : "") + "</p></div>"
      + '<div class="iconbtns"><button class="iconbtn" data-act="edit" data-id="' + ex.id + '" aria-label="Edit exercise">✎</button>'
      + '<button class="iconbtn" data-act="del" data-id="' + ex.id + '" aria-label="Delete exercise">🗑</button></div>'
      + "</div>"
      + '<p class="dlabel">How hard did it feel? <span class="hint">' + (lg.difficulty ? "Rated " + lg.difficulty + "/10" : "Tap to rate") + "</span></p>"
      + '<div class="drow">' + dButtons(ex.id, lg.difficulty) + "</div>"
      + '<div class="dscale"><span>1 · Easy</span><span>10 · Hardest</span></div>'
      + '<div class="grid2">'
      + '<div class="field"><label>Weight used</label><input data-log="weight" data-id="' + ex.id + '" value="' + esc(lg.weight) + '" placeholder="' + esc(ex.weight || "e.g. 135 lb") + '" inputmode="decimal"></div>'
      + '<div class="field"><label>Note</label><input data-log="note" data-id="' + ex.id + '" value="' + esc(lg.note) + '" placeholder="Optional note"></div>'
      + "</div></div>";
  });
  html += addForm();
  body.innerHTML = html;
  wirePicker(body.querySelector('[data-picker="add"]'), null);
  if(editingId){
    var ep = body.querySelector('[data-picker="edit"]');
    var exEdit = list.filter(function(e){ return e.id === editingId; })[0];
    if(ep && exEdit) wirePicker(ep, exEdit);
  }
}

function dButtons(id, val){
  var s = "";
  for(var n = 1; n <= 10; n++){
    s += '<button class="dbtn' + (val === n ? " on" : "") + '" data-diff="' + n + '" data-id="' + id + '">' + n + "</button>";
  }
  return s;
}

function pickerHTML(prefix, currentName){
  var chips = GROUPS.map(function(g){
    var c = g === "All" ? CATALOG.length : CATALOG.filter(function(e){ return e[1] === g; }).length;
    return '<button class="chip' + (g === "All" ? " on" : "") + '" data-group="' + g + '">' + g + " · " + c + "</button>";
  }).join("");
  return '<div class="picker" data-picker="' + prefix + '">'
    + '<button type="button" class="pickbtn"><span class="' + (currentName ? "" : "ph") + '">' + (currentName ? esc(currentName) : "Select an exercise…") + '</span><span>▾</span></button>'
    + '<div class="pickpanel">'
    + '<input type="search" placeholder="Search exercises…" autocomplete="off">'
    + '<div class="chips">' + chips + "</div>"
    + '<div class="picklist"></div>'
    + "</div></div>";
}

function addForm(){
  return '<div class="addbox"><h3>Add exercise</h3>'
    + pickerHTML("add", "")
    + '<div class="formgrid">'
    + '<div class="field"><label>Sets</label><input id="fSets" type="number" min="1" max="20" value="3" inputmode="numeric"></div>'
    + '<div class="field"><label>Reps</label><input id="fReps" value="10"></div>'
    + '<div class="field"><label>Planned weight</label><input id="fWeight" placeholder="e.g. 135 lb"></div>'
    + "</div>"
    + '<div class="rowbtns"><button class="btn primary" id="addBtn">+ Add to ' + DAYS[selDay] + "</button></div>"
    + "</div>";
}

function editCard(ex){
  return '<div class="card"><p class="dlabel" style="margin-top:0">Edit exercise</p>'
    + pickerHTML("edit", ex.name)
    + '<div class="formgrid">'
    + '<div class="field"><label>Sets</label><input id="eSets" type="number" min="1" max="20" value="' + esc(String(ex.sets)) + '" inputmode="numeric"></div>'
    + '<div class="field"><label>Reps</label><input id="eReps" value="' + esc(String(ex.reps)) + '"></div>'
    + '<div class="field"><label>Planned weight</label><input id="eWeight" value="' + esc(ex.weight || "") + '" placeholder="e.g. 135 lb"></div>'
    + '<div class="field full"><label>Or type a custom name</label><input id="eCustom" value="' + esc(ex.name) + '" placeholder="Exercise name"></div>'
    + "</div>"
    + '<div class="rowbtns"><button class="btn primary" data-act="saveEdit" data-id="' + ex.id + '">Save</button>'
    + '<button class="btn" data-act="cancelEdit">Cancel</button></div></div>';
}

function esc(s){
  return String(s == null ? "" : s).replace(/[&<>"']/g, function(c){
    return {"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c];
  });
}

/* ---------- Picker logic: opens fresh on All, grouped, searchable ---------- */
function wirePicker(root, exObj){
  if(!root) return;
  var btn = root.querySelector(".pickbtn");
  var panel = root.querySelector(".pickpanel");
  var search = panel.querySelector('input[type="search"]');
  var listEl = panel.querySelector(".picklist");
  var label = btn.querySelector("span");
  var filter = "All";
  var chosen = exObj ? { name: exObj.name, group: exObj.group } : null;
  root._getChosen = function(){
    var custom = document.getElementById("eCustom");
    if(root.getAttribute("data-picker") === "edit" && custom && custom.value.trim()){
      return { name: custom.value.trim(), group: (chosen && chosen.name === custom.value.trim()) ? chosen.group : "Custom" };
    }
    return chosen;
  };
  root._setChosen = function(c){ chosen = c; };

  function drawList(){
    var q = search.value.trim().toLowerCase();
    var items = CATALOG.filter(function(e){
      if(filter !== "All" && e[1] !== filter) return false;
      if(q && e[0].toLowerCase().indexOf(q) === -1) return false;
      return true;
    });
    if(!items.length){
      listEl.innerHTML = '<div class="picknone">No matches. Close this list and type it as a custom name instead.</div>';
      return;
    }
    var html = "", lastGroup = null;
    items.forEach(function(e){
      if(e[1] !== lastGroup){ html += '<div class="ghead">' + e[1] + "</div>"; lastGroup = e[1]; }
      html += '<button type="button" class="pickitem" data-name="' + esc(e[0]) + '" data-group="' + e[1] + '" data-sets="' + e[2] + '" data-reps="' + esc(String(e[3])) + '"><span>' + esc(e[0]) + '</span><span class="sug">' + e[2] + " × " + esc(String(e[3])) + "</span></button>";
    });
    listEl.innerHTML = html;
  }
  btn.addEventListener("click", function(){
    var willOpen = !panel.classList.contains("open");
    document.querySelectorAll(".pickpanel.open").forEach(function(p){ p.classList.remove("open"); });
    if(willOpen){
      filter = "All"; search.value = "";
      panel.querySelectorAll(".chip").forEach(function(c){ c.classList.toggle("on", c.getAttribute("data-group") === "All"); });
      drawList();
      panel.classList.add("open");
      setTimeout(function(){ search.focus(); }, 30);
    }
  });
  search.addEventListener("input", drawList);
  panel.querySelectorAll(".chip").forEach(function(c){
    c.addEventListener("click", function(){
      filter = c.getAttribute("data-group");
      panel.querySelectorAll(".chip").forEach(function(x){ x.classList.toggle("on", x === c); });
      drawList();
    });
  });
  listEl.addEventListener("click", function(ev){
    var it = ev.target.closest(".pickitem");
    if(!it) return;
    chosen = { name: it.getAttribute("data-name"), group: it.getAttribute("data-group") };
    label.textContent = chosen.name;
    label.classList.remove("ph");
    var mode = root.getAttribute("data-picker");
    if(mode === "add"){
      $("fSets").value = it.getAttribute("data-sets");
      $("fReps").value = it.getAttribute("data-reps");
    } else {
      $("eSets").value = it.getAttribute("data-sets");
      $("eReps").value = it.getAttribute("data-reps");
      var cu = $("eCustom"); if(cu) cu.value = chosen.name;
    }
    panel.classList.remove("open");
  });
}
document.addEventListener("click", function(ev){
  if(!ev.target.closest(".picker")){
    document.querySelectorAll(".pickpanel.open").forEach(function(p){ p.classList.remove("open"); });
  }
});

/* ---------- Events ---------- */
$("dayTabs").addEventListener("click", function(ev){
  var t = ev.target.closest("[data-day]");
  if(!t) return;
  selDay = parseInt(t.getAttribute("data-day"), 10);
  editingId = null;
  render();
});
$("prevWeek").addEventListener("click", function(){ weekStart.setDate(weekStart.getDate()-7); editingId = null; render(); });
$("nextWeek").addEventListener("click", function(){ weekStart.setDate(weekStart.getDate()+7); editingId = null; render(); });
$("thisWeek").addEventListener("click", function(){ weekStart = mondayOf(new Date()); selDay = todayIdx; editingId = null; render(); });

$("dayBody").addEventListener("click", function(ev){
  var diffBtn = ev.target.closest("[data-diff]");
  if(diffBtn){
    var id = diffBtn.getAttribute("data-id"), n = parseInt(diffBtn.getAttribute("data-diff"), 10);
    var cur = logFor(id).difficulty;
    setLog(id, { difficulty: cur === n ? 0 : n });
    render();
    return;
  }
  var addBtn = ev.target.closest("#addBtn");
  if(addBtn){
    var picker = document.querySelector('[data-picker="add"]');
    var chosen = picker && picker._getChosen ? picker._getChosen() : null;
    if(!chosen || !chosen.name){ alertMsg("Pick an exercise from the dropdown first."); return; }
    state.plan[selDay].push({
      id: uid(), name: chosen.name, group: chosen.group,
      sets: $("fSets").value || "3", reps: $("fReps").value || "10", weight: $("fWeight").value.trim()
    });
    save(); render();
    return;
  }
  var b = ev.target.closest("[data-act]");
  if(!b) return;
  var act = b.getAttribute("data-act"), eid = b.getAttribute("data-id");
  if(act === "toggle"){
    var lg = logFor(eid);
    setLog(eid, { done: !lg.done });
    render();
  } else if(act === "edit"){
    editingId = eid; render();
  } else if(act === "del"){
    state.plan[selDay] = state.plan[selDay].filter(function(e){ return e.id !== eid; });
    if(editingId === eid) editingId = null;
    save(); render();
  } else if(act === "cancelEdit"){
    editingId = null; render();
  } else if(act === "saveEdit"){
    var ex = state.plan[selDay].filter(function(e){ return e.id === eid; })[0];
    if(!ex) return;
    var pk = document.querySelector('[data-picker="edit"]');
    var ch = pk && pk._getChosen ? pk._getChosen() : null;
    if(ch && ch.name) { ex.name = ch.name; ex.group = ch.group; }
    ex.sets = $("eSets").value || ex.sets;
    ex.reps = $("eReps").value || ex.reps;
    ex.weight = $("eWeight").value.trim();
    editingId = null;
    save(); render();
  }
});
$("dayBody").addEventListener("change", function(ev){
  var inp = ev.target.closest("[data-log]");
  if(!inp) return;
  var patch = {};
  patch[inp.getAttribute("data-log")] = inp.value;
  setLog(inp.getAttribute("data-id"), patch);
  render();
});

function alertMsg(m){
  var el = $("progText");
  el.textContent = m;
  el.style.color = "var(--accent)";
  setTimeout(function(){ el.style.color = ""; render(); }, 2200);
}

/* ---------- Download / export / import ---------- */
var lastDlText = "", lastDlType = "text/html";
$("dlFile").addEventListener("click", function(){
  var html = fileHTML();
  lastDlText = html; lastDlType = "text/html";
  dl(new Blob([html], { type: "text/html" }), "index.html");
  dlStatus("Preparing index.html — if no download starts in a few seconds, use the copy box below.");
  $("dlText").value = html;
  $("dlBox").hidden = false;
});
$("expData").addEventListener("click", function(){
  var json = JSON.stringify(state, null, 2);
  lastDlText = json; lastDlType = "application/json";
  dl(new Blob([json], { type: "application/json" }), "workout-data-backup.json");
  dlStatus("Preparing workout-data-backup.json — if no download starts, copy it from the box below.");
  $("dlText").value = json;
  $("dlBox").hidden = false;
});
$("dlCopy").addEventListener("click", function(){
  copyText($("dlText").value, $("dlCopy"));
});
$("dlOpen").addEventListener("click", function(){
  var w = window.open("", "_blank");
  if(!w){ dlStatus("Your browser blocked the pop-up — use Copy the file instead."); return; }
  w.document.open();
  w.document.write(lastDlType === "text/html" ? lastDlText : "<pre>" + esc(lastDlText) + "</pre>");
  w.document.close();
  dlStatus("File opened in a new tab — use the browser's Share or Save menu to keep it.");
});
$("dlHide").addEventListener("click", function(){ $("dlBox").hidden = true; });

function fileHTML(){
  var clone = document.documentElement.cloneNode(true);
  var box = clone.querySelector("#dlBox");
  if(box) box.setAttribute("hidden", "");
  var st = clone.querySelector("#dlStatus");
  if(st) st.textContent = "";
  var ta = clone.querySelector("#dlText");
  if(ta) ta.textContent = "";
  clone.querySelectorAll(".pickpanel.open").forEach(function(p){ p.classList.remove("open"); });
  return "<!doctype html>\n" + clone.outerHTML;
}
function dlStatus(msg){ $("dlStatus").textContent = msg; }
function copyText(text, btn){
  function done(){
    dlStatus("Copied — now paste it into a new file named index.html.");
    if(btn){
      var old = btn.textContent;
      btn.textContent = "✓ Copied";
      setTimeout(function(){ btn.textContent = old; }, 2000);
    }
  }
  if(navigator.clipboard && navigator.clipboard.writeText){
    navigator.clipboard.writeText(text).then(done, function(){ fallbackCopy(text, done); });
  } else {
    fallbackCopy(text, done);
  }
}
function fallbackCopy(text, done){
  var ta = document.createElement("textarea");
  ta.value = text;
  ta.style.position = "fixed";
  ta.style.opacity = "0";
  document.body.appendChild(ta);
  ta.focus();
  ta.select();
  try{ document.execCommand("copy"); }catch(e){}
  ta.remove();
  done();
}
$("impBtn").addEventListener("click", function(){ $("impFile").click(); });
$("impFile").addEventListener("change", function(){
  var f = this.files && this.files[0];
  if(!f) return;
  var r = new FileReader();
  r.onload = function(){
    try{
      var s = JSON.parse(r.result);
      if(!s || !s.plan || !s.logs) throw new Error("bad");
      state = s; save(); editingId = null; render();
    }catch(e){ alertMsg("That file doesn't look like a workout backup."); }
  };
  r.readAsText(f);
  this.value = "";
});
function dl(blob, name){
  var a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = name;
  document.body.appendChild(a);
  a.click();
  setTimeout(function(){ URL.revokeObjectURL(a.href); a.remove(); }, 5000);
}

render();
</script>


</body></html>