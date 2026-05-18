<!DOCTYPE html>
<html lang="tg">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Субҳи Зиёӣ — Будильник</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Mono:wght@400;500&family=Noto+Sans:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --night: #0a0d14; --horizon: #ff6b35; --sun: #ffd166; --sky: #4cc9f0;
  --text: #f0f4ff; --muted: #6b7a99; --card: rgba(255,255,255,0.05); --border: rgba(255,255,255,0.08);
}
* { margin:0; padding:0; box-sizing:border-box; }
body { background: var(--night); color: var(--text); font-family: 'Noto Sans', sans-serif; min-height: 100vh; overflow-x: hidden; }
.sky-bg { position: fixed; inset: 0; z-index: 0; background: linear-gradient(180deg, #0a0d14 0%, #141929 50%, #1e2d4a 100%); transition: background 2s ease; }
.sky-bg.dawn { background: linear-gradient(180deg, #0a0614 0%, #2d1040 30%, #8b3a62 60%, #ff6b35 85%, #ffd166 100%); }
.sky-bg.morning { background: linear-gradient(180deg, #1a3a6b 0%, #2563a8 40%, #4cc9f0 80%, #ffd166 100%); }
.stars { position: fixed; inset: 0; z-index: 0; pointer-events: none; }
.star { position: absolute; background: white; border-radius: 50%; animation: twinkle var(--d) ease-in-out infinite; opacity: 0; }
@keyframes twinkle { 0%,100%{opacity:0} 50%{opacity:var(--op)} }
.horizon-glow { position: fixed; bottom: 0; left: 0; right: 0; height: 200px; z-index: 0; background: radial-gradient(ellipse 80% 100% at 50% 100%, rgba(255,107,53,0.15) 0%, transparent 70%); pointer-events: none; opacity: 0; transition: opacity 2s ease; }
.alarm-ringing .horizon-glow { opacity: 1; }
.wrapper { position: relative; z-index: 1; max-width: 480px; margin: 0 auto; padding: 0 20px 80px; }
header { text-align: center; padding: 52px 0 32px; animation: fadeDown 0.8s ease both; }
.app-title { font-family: 'DM Serif Display', serif; font-size: clamp(1.8rem, 7vw, 2.8rem); background: linear-gradient(135deg, var(--sun) 0%, var(--horizon) 60%, #ff3d9a 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; margin-bottom: 6px; }
.app-sub { font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 0.2em; color: var(--muted); text-transform: uppercase; }
.clock-display { text-align: center; margin-bottom: 28px; animation: fadeUp 0.8s 0.1s ease both; opacity: 0; animation-fill-mode: forwards; }
.live-time { font-family: 'DM Mono', monospace; font-size: clamp(3.5rem, 15vw, 5.5rem); font-weight: 500; color: var(--text); line-height: 1; text-shadow: 0 0 60px rgba(255,209,102,0.2); }
.live-date { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--muted); letter-spacing: 0.12em; margin-top: 6px; text-transform: uppercase; }
.alarm-card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 24px; backdrop-filter: blur(12px); margin-bottom: 14px; animation: fadeUp 0.8s 0.2s ease both; opacity: 0; animation-fill-mode: forwards; }
.card-label { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 0.2em; color: var(--muted); text-transform: uppercase; margin-bottom: 16px; display: flex; align-items: center; gap: 8px; }
.card-label::after { content:''; flex:1; height:1px; background: var(--border); }
.time-picker { display: flex; align-items: center; justify-content: center; gap: 8px; margin-bottom: 18px; }
.time-input { background: rgba(255,255,255,0.06); border: 1px solid var(--border); border-radius: 8px; color: var(--text); font-family: 'DM Mono', monospace; font-size: 2.2rem; font-weight: 500; text-align: center; width: 80px; padding: 12px 8px; outline: none; transition: border-color 0.2s; -moz-appearance: textfield; }
.time-input:focus { border-color: var(--sun); background: rgba(255,209,102,0.08); }
.time-input::-webkit-inner-spin-button, .time-input::-webkit-outer-spin-button { display: none; }
.time-sep { font-family: 'DM Mono', monospace; font-size: 2rem; color: var(--muted); animation: blink2 1s ease infinite; }
@keyframes blink2 { 0%,100%{opacity:1} 50%{opacity:0.3} }
.city-row { margin-bottom: 18px; }
.city-input { width: 100%; background: rgba(255,255,255,0.06); border: 1px solid var(--border); border-radius: 8px; color: var(--text); font-family: 'DM Mono', monospace; font-size: 13px; padding: 11px 14px; outline: none; transition: border-color 0.2s; }
.city-input::placeholder { color: var(--muted); }
.city-input:focus { border-color: var(--sky); }
.set-btn { width: 100%; background: linear-gradient(135deg, var(--horizon), var(--sun)); border: none; border-radius: 8px; color: var(--night); font-family: 'DM Mono', monospace; font-size: 12px; font-weight: 500; letter-spacing: 0.15em; text-transform: uppercase; padding: 14px; cursor: pointer; transition: opacity 0.2s, transform 0.2s; }
.set-btn:hover { opacity: 0.9; transform: translateY(-1px); }
.preview-btn { width: 100%; margin-top: 10px; background: transparent; border: 1px solid rgba(255,255,255,0.1); border-radius: 8px; color: var(--muted); font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 0.15em; text-transform: uppercase; padding: 10px; cursor: pointer; transition: all 0.2s; }
.preview-btn:hover { border-color: rgba(255,255,255,0.3); color: var(--text); }
.alarm-active { display: none; background: var(--card); border: 1px solid rgba(255,107,53,0.3); border-radius: 12px; padding: 16px 20px; margin-bottom: 14px; align-items: center; justify-content: space-between; }
.alarm-active.show { display: flex; }
.alarm-time-show { display: flex; align-items: center; gap: 10px; }
.alarm-dot { width: 8px; height: 8px; border-radius: 50%; background: #4ade80; box-shadow: 0 0 8px #4ade80; animation: pulse 2s ease infinite; }
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.4} }
.alarm-time-text { font-family: 'DM Mono', monospace; font-size: 1.4rem; font-weight: 500; }
.alarm-city-text { font-size: 11px; color: var(--muted); margin-top: 2px; }
.cancel-btn { background: rgba(255,255,255,0.06); border: 1px solid var(--border); border-radius: 6px; color: var(--muted); font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 0.1em; padding: 7px 12px; cursor: pointer; transition: all 0.2s; text-transform: uppercase; }
.cancel-btn:hover { border-color: var(--horizon); color: var(--horizon); }
.briefing-panel { display: none; }
.briefing-panel.show { display: block; animation: fadeUp 0.6s ease both; }
.briefing-header { text-align: center; padding: 20px 0 22px; }
.briefing-title { font-family: 'DM Serif Display', serif; font-size: 1.8rem; color: var(--sun); margin-bottom: 4px; }
.briefing-subtitle { font-size: 12px; color: var(--muted); font-family: 'DM Mono', monospace; }
.briefing-card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; overflow: hidden; margin-bottom: 12px; }
.bc-header { display: flex; align-items: center; gap: 10px; padding: 13px 18px; border-bottom: 1px solid var(--border); background: rgba(255,255,255,0.03); }
.bc-icon { font-size: 17px; }
.bc-title { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 0.15em; text-transform: uppercase; color: var(--muted); }
.bc-body { padding: 16px 18px; font-size: 14px; line-height: 1.8; }
.weather-mini { display: flex; align-items: center; gap: 16px; flex-wrap: wrap; }
.weather-temp { font-family: 'DM Serif Display', serif; font-size: 2.8rem; color: var(--sun); line-height: 1; }
.weather-info { flex: 1; }
.weather-desc { font-size: 14px; font-weight: 500; margin-bottom: 3px; }
.weather-detail { font-size: 12px; color: var(--muted); font-family: 'DM Mono', monospace; }
.history-fact { font-size: 14px; line-height: 1.8; }
.history-year { font-family: 'DM Mono', monospace; font-size: 1.1rem; color: var(--horizon); font-weight: 500; display: block; margin-bottom: 5px; }
.news-item { padding: 10px 0; border-bottom: 1px solid var(--border); display: flex; gap: 10px; }
.news-item:last-child { border-bottom: none; padding-bottom: 0; }
.news-num { font-family: 'DM Mono', monospace; font-size: 10px; color: var(--horizon); margin-top: 3px; flex-shrink: 0; }
.news-text { font-size: 13px; line-height: 1.6; }
.news-src { font-size: 10px; color: var(--muted); font-family: 'DM Mono', monospace; margin-top: 2px; }
.ld-wrap { display: flex; gap: 5px; align-items: center; color: var(--muted); font-size: 13px; font-style: italic; }
.ld { width: 6px; height: 6px; border-radius: 50%; background: var(--horizon); animation: bounce 1.2s ease infinite; }
.ld:nth-child(2){animation-delay:0.2s} .ld:nth-child(3){animation-delay:0.4s}
@keyframes bounce { 0%,100%{transform:translateY(0);opacity:0.4} 50%{transform:translateY(-5px);opacity:1} }
.speak-btn { width: 100%; margin-top: 8px; background: linear-gradient(135deg, rgba(76,201,240,0.12), rgba(255,107,53,0.12)); border: 1px solid rgba(76,201,240,0.25); border-radius: 8px; color: var(--sky); font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 0.12em; text-transform: uppercase; padding: 13px; cursor: pointer; transition: all 0.2s; }
.speak-btn.speaking { color: var(--sun); border-color: rgba(255,209,102,0.4); animation: spk 1s ease infinite; }
@keyframes spk { 0%,100%{opacity:1} 50%{opacity:0.6} }
.dismiss-btn { width: 100%; margin-top: 8px; background: transparent; border: 1px solid var(--border); border-radius: 8px; color: var(--muted); font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 0.12em; text-transform: uppercase; padding: 11px; cursor: pointer; transition: all 0.2s; }
.dismiss-btn:hover { border-color: var(--muted); color: var(--text); }
footer { text-align: center; margin-top: 40px; font-family: 'DM Mono', monospace; font-size: 10px; color: var(--muted); letter-spacing: 0.1em; }
footer span { color: var(--horizon); }
@keyframes fadeDown { from{opacity:0;transform:translateY(-16px)} to{opacity:1;transform:translateY(0)} }
@keyframes fadeUp { from{opacity:0;transform:translateY(16px)} to{opacity:1;transform:translateY(0)} }
</style>
</head>
<body>
<div class="sky-bg" id="skyBg"></div>
<div class="stars" id="stars"></div>
<div class="horizon-glow"></div>
<div class="wrapper">
  <header>
    <div class="app-title">Субҳи Зиёӣ</div>
    <div class="app-sub">Будильник · Обу Ҳаво · Хабар · Таърих</div>
  </header>
  <div class="clock-display">
    <div class="live-time" id="liveClock">00:00</div>
    <div class="live-date" id="liveDate">—</div>
  </div>
  <div class="alarm-card" id="alarmSetter">
    <div class="card-label">Вақти будильник</div>
    <div class="time-picker">
      <input type="number" class="time-input" id="alarmHour" placeholder="07" min="0" max="23">
      <span class="time-sep">:</span>
      <input type="number" class="time-input" id="alarmMin" placeholder="00" min="0" max="59">
    </div>
    <div class="city-row">
      <input type="text" class="city-input" id="cityInput" placeholder="Шаҳр (Dushanbe, Moscow...)" value="Dushanbe">
    </div>
    <button class="set-btn" onclick="setAlarm()">⏰ Будильник гузор</button>
    <button class="preview-btn" onclick="preview()">👁 Ҳозир санҷ (пешнамоиш)</button>
  </div>
  <div class="alarm-active" id="alarmActive">
    <div class="alarm-time-show">
      <div class="alarm-dot"></div>
      <div>
        <div class="alarm-time-text" id="activeAlarmTime">07:00</div>
        <div class="alarm-city-text" id="activeAlarmCity">Dushanbe</div>
      </div>
    </div>
    <button class="cancel-btn" onclick="cancelAlarm()">Бекор кун</button>
  </div>
  <div class="briefing-panel" id="briefingPanel">
    <div class="briefing-header">
      <div class="briefing-title">Субҳ муборак! 🌅</div>
      <div class="briefing-subtitle" id="briefingSubtitle"></div>
    </div>
    <div class="briefing-card">
      <div class="bc-header"><span class="bc-icon">🌤️</span><span class="bc-title">Обу Ҳаво</span></div>
      <div class="bc-body" id="weatherBody"></div>
    </div>
    <div class="briefing-card">
      <div class="bc-header"><span class="bc-icon">📅</span><span class="bc-title">Таърихи Рӯз</span></div>
      <div class="bc-body" id="historyBody"></div>
    </div>
    <div class="briefing-card">
      <div class="bc-header"><span class="bc-icon">📰</span><span class="bc-title">Хабарҳои Муҳим</span></div>
      <div class="bc-body" id="newsBody"></div>
    </div>
    <button class="speak-btn" id="speakBtn" onclick="speakAll()">🔊 Ҳама чизро баланд хон</button>
    <button class="dismiss-btn" onclick="dismissAlarm()">✕ Пӯшидан</button>
  </div>
  <footer>Built by <span>SLS_si.tj</span> · Душанбе 🇹🇯</footer>
</div>
<script>
// Stars
const starsEl = document.getElementById('stars');
for(let i=0;i<100;i++){const s=document.createElement('div');s.className='star';const sz=Math.random()*2.2+0.5;s.style.cssText=`left:${Math.random()*100}%;top:${Math.random()*70}%;width:${sz}px;height:${sz}px;--d:${2+Math.random()*4}s;--op:${0.4+Math.random()*0.5};animation-delay:${Math.random()*5}s`;starsEl.appendChild(s);}

const DAYS=['Якшанбе','Душанбе','Сешанбе','Чоршанбе','Панҷшанбе','Ҷумъа','Шанбе'];
const MONTHS=['Январ','Феврал','Март','Апрел','Май','Июн','Июл','Август','Сентябр','Октябр','Ноябр','Декабр'];

// Clock
function updateClock(){
  const n=new Date();
  const h=String(n.getHours()).padStart(2,'0');
  const m=String(n.getMinutes()).padStart(2,'0');
  const s=n.getSeconds();
  document.getElementById('liveClock').textContent=`${h}:${m}`;
  document.getElementById('liveDate').textContent=`${DAYS[n.getDay()]}, ${n.getDate()} ${MONTHS[n.getMonth()]} ${n.getFullYear()}`;
  const hr=n.getHours();
  const sky=document.getElementById('skyBg');
  sky.className=hr>=5&&hr<7?'sky-bg dawn':hr>=7&&hr<20?'sky-bg morning':'sky-bg';
  if(alarmSet&&!alarmFired&&h===aH&&m===aM&&s===0) triggerAlarm();
}
setInterval(updateClock,1000); updateClock();

// Alarm state
let alarmSet=false,alarmFired=false,aH='',aM='',aCity='Dushanbe';

document.getElementById('alarmHour').addEventListener('blur',function(){if(this.value!=='')this.value=String(parseInt(this.value)).padStart(2,'0');});
document.getElementById('alarmMin').addEventListener('blur',function(){if(this.value!=='')this.value=String(parseInt(this.value)).padStart(2,'0');});

function setAlarm(){
  const h=document.getElementById('alarmHour').value.trim();
  const m=document.getElementById('alarmMin').value.trim();
  const city=document.getElementById('cityInput').value.trim()||'Dushanbe';
  if(!h||!m){alert('Вақтро нависед!');return;}
  const hi=parseInt(h),mi=parseInt(m);
  if(hi<0||hi>23||mi<0||mi>59){alert('Вақти нодуруст!');return;}
  aH=String(hi).padStart(2,'0'); aM=String(mi).padStart(2,'0'); aCity=city;
  alarmSet=true; alarmFired=false;
  document.getElementById('activeAlarmTime').textContent=`${aH}:${aM}`;
  document.getElementById('activeAlarmCity').textContent=city;
  document.getElementById('alarmActive').classList.add('show');
  document.getElementById('alarmSetter').style.display='none';
}

function preview(){aCity=document.getElementById('cityInput').value.trim()||'Dushanbe'; triggerAlarm();}

function cancelAlarm(){
  alarmSet=false; alarmFired=false;
  document.getElementById('alarmActive').classList.remove('show');
  document.getElementById('alarmSetter').style.display='block';
  document.getElementById('briefingPanel').classList.remove('show');
  if(window.speechSynthesis)window.speechSynthesis.cancel();
}

function loading(){return `<div class="ld-wrap"><div class="ld"></div><div class="ld"></div><div class="ld"></div>&nbsp;Тайёр мешавад...</div>`;}

async function triggerAlarm(){
  alarmFired=true;
  document.body.classList.add('alarm-ringing');
  try{
    const ctx=new(window.AudioContext||window.webkitAudioContext)();
    for(let i=0;i<5;i++){const o=ctx.createOscillator(),g=ctx.createGain();o.connect(g);g.connect(ctx.destination);o.frequency.value=880;o.type='sine';g.gain.setValueAtTime(0.3,ctx.currentTime+i*0.5);g.gain.exponentialRampToValueAtTime(0.001,ctx.currentTime+i*0.5+0.4);o.start(ctx.currentTime+i*0.5);o.stop(ctx.currentTime+i*0.5+0.4);}
  }catch(e){}
  document.getElementById('briefingPanel').classList.add('show');
  const n=new Date();
  document.getElementById('briefingSubtitle').textContent=`${DAYS[n.getDay()]}, ${n.getDate()} ${MONTHS[n.getMonth()]} ${n.getFullYear()}`;
  document.getElementById('weatherBody').innerHTML=loading();
  document.getElementById('historyBody').innerHTML=loading();
  document.getElementById('newsBody').innerHTML=loading();
  await Promise.all([loadWeather(),loadHistory(),loadNews()]);
  setTimeout(()=>speakAll(),800);
}

function dismissAlarm(){
  document.body.classList.remove('alarm-ringing');
  document.getElementById('briefingPanel').classList.remove('show');
  document.getElementById('alarmActive').classList.remove('show');
  document.getElementById('alarmSetter').style.display='block';
  alarmSet=false; alarmFired=false;
  if(window.speechSynthesis)window.speechSynthesis.cancel();
}

// Weather
const WC={0:'☀️ Офтобӣ',1:'🌤️ Қисман абрӣ',2:'⛅ Абрӣ',3:'☁️ Пӯшида',45:'🌫️ Туман',48:'🌫️ Туман',51:'🌦️ Борони сабук',61:'🌧️ Борон',71:'❄️ Барф',80:'🌦️ Борони пароканда',95:'⛈️ Тӯфон'};
async function loadWeather(){
  try{
    const g=await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(aCity)}&count=1&language=ru`);
    const gd=await g.json();
    if(!gd.results?.[0]){document.getElementById('weatherBody').innerHTML=`<p style="color:var(--muted)">Шаҳр ёфт нашуд.</p>`;return;}
    const{latitude,longitude,name,country}=gd.results[0];
    const w=await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,weathercode,windspeed_10m,relative_humidity_2m,apparent_temperature&wind_speed_unit=ms&forecast_days=1`);
    const wd=await w.json(); const c=wd.current;
    const code=c.weathercode;
    const desc=WC[code]||WC[Math.floor(code/10)*10]||'🌡️';
    document.getElementById('weatherBody').innerHTML=`<div class="weather-mini"><div class="weather-temp">${Math.round(c.temperature_2m)}°</div><div class="weather-info"><div class="weather-desc">${desc}</div><div class="weather-detail">${name}, ${country}</div><div class="weather-detail">🌡 Ҳис мешавад ${Math.round(c.apparent_temperature)}° · 💨 ${c.windspeed_10m} м/с · 💧 ${c.relative_humidity_2m}%</div></div></div>`;
  }catch(e){document.getElementById('weatherBody').innerHTML=`<p style="color:var(--muted)">Обу ҳаво дастрас нест.</p>`;}
}

// History DB
const HD={
  '1-1':{y:'1801',t:'Паёмномаи муттаҳидшавии Гурҷистон ба Россия имзо шуд.'},
  '2-12':{y:'1809',t:'Чарлз Дарвин — падари назарияи эволюция — таваллуд шуд.'},
  '3-21':{y:'1999',t:'Аввалин парвози бидуни тавқиф дар атрофи ҷаҳон анҷом дода шуд.'},
  '4-12':{y:'1961',t:'Юрий Гагарин — аввалин инсон дар кайҳон — парвоз кард!'},
  '4-22':{y:'1970',t:'Рӯзи аввалини Замин ҷашн гирифта шуд.'},
  '5-5':{y:'1821',t:'Наполеон Бонапарт — фармондеҳи бузурги Фаронса — вафот кард.'},
  '5-9':{y:'1945',t:'Рӯзи Ғалаба — Германия таслим шуд ва Ҷанги Дуюм ба охир расид!'},
  '5-17':{y:'1954',t:'Суди Олии ИМА ҷудосозии нажодиро дар мактабҳо ғайриқонунӣ эълон кард.'},
  '6-6':{y:'1944',t:'Иттифоқчиён дар Нормандия фаромадан карданд — бузургтарин амалиёти ҷангӣ.'},
  '7-4':{y:'1776',t:'ИМА Эъломияи истиқлолияти худро имзо кард.'},
  '7-20':{y:'1969',t:'Нил Армстронг аввалин қадамро дар Моҳ гузошт!'},
  '8-6':{y:'1945',t:'Бомбаи атомӣ дар Хиросима партофта шуд.'},
  '8-9':{y:'1991',t:'Тоҷикистон истиқлолияти худро эълон кард! 🇹🇯'},
  '9-1':{y:'1939',t:'Германия ба Лаҳистон ҳамла кард — Ҷанги Дуюм оғоз шуд.'},
  '10-4':{y:'1957',t:'Шӯравӣ Спутник-1 — аввалин моҳвораи сунъиро — ба кайҳон партофт.'},
  '11-9':{y:'1989',t:'Девори Берлин фурӯ рехт — Аврупо дубора муттаҳид шуд!'},
  '12-10':{y:'1948',t:'СММ Эъломияи Умумии Ҳуқуқи Башарро қабул кард.'},
};
const MF=['Январ — моҳи аввал ва оғози ниятҳои нав.','Феврал — кӯтоҳтарин моҳи сол.','Март — баҳор оғоз мешавад!','Апрел — моҳи борон ва гулҳо.','Май — моҳи Ғалаба ва баҳори пурра.','Июн — дарозтарин рӯзи сол дар 21-ум.','Июл — гармтарин моҳ. Номаш аз Юлий Цезар.','Август — моҳи охири тобистон.','Сентябр — оғози мактаб ва тирамоҳ.','Октябр — баргҳо тилло мешаванд.','Ноябр — зимистон наздик мешавад.','Декабр — Соли нав дар роҳ аст!'];
function loadHistory(){
  const n=new Date(); const key=`${n.getMonth()+1}-${n.getDate()}`;
  const item=HD[key];
  document.getElementById('historyBody').innerHTML=item
    ?`<div class="history-fact"><span class="history-year">Соли ${item.y}</span>${item.t}</div>`
    :`<div class="history-fact"><span class="history-year">Имрӯз дар таърих</span>${MF[n.getMonth()]}</div>`;
}

// News via RSS
async function loadNews(){
  const feeds=[
    {url:'https://feeds.bbcmediaaction.org/BBCMediaActionInsights',name:'BBC'},
    {url:'https://rss.dw.com/rdf/rss-ru-all',name:'DW'},
    {url:'https://www.aljazeera.com/xml/rss/all.xml',name:'Al Jazeera'}
  ];
  for(const feed of feeds){
    try{
      const r=await fetch(`https://api.allorigins.win/get?url=${encodeURIComponent(feed.url)}`);
      const d=await r.json();
      const xml=new DOMParser().parseFromString(d.contents,'text/xml');
      const items=xml.querySelectorAll('item');
      if(!items.length) continue;
      document.getElementById('newsBody').innerHTML=Array.from(items).slice(0,4).map((item,i)=>`
        <div class="news-item">
          <span class="news-num">${i+1}.</span>
          <div><div class="news-text">${item.querySelector('title')?.textContent||''}</div>
          <div class="news-src">${feed.name}</div></div>
        </div>`).join('');
      return;
    }catch(e){continue;}
  }
  document.getElementById('newsBody').innerHTML=`<div class="news-item"><span class="news-num">!</span><div class="news-text" style="color:var(--muted)">Интернетро тафтиш кунед.</div></div>`;
}

// Speak
function speakAll(){
  if(!window.speechSynthesis)return;
  window.speechSynthesis.cancel();
  const btn=document.getElementById('speakBtn');
  btn.classList.add('speaking'); btn.textContent='🔊 Мехонад...';
  const n=new Date();
  let text=`Субҳ муборак! Имрӯз ${DAYS[n.getDay()]}, ${n.getDate()} ${MONTHS[n.getMonth()]}. `;
  text+=`Обу ҳаво: ${document.getElementById('weatherBody').innerText.replace(/\n+/g,' ')}. `;
  text+=`Таърихи рӯз: ${document.getElementById('historyBody').innerText}. `;
  text+=`Хабарҳо: ${document.getElementById('newsBody').innerText}`;
  const u=new SpeechSynthesisUtterance(text);
  u.lang='ru-RU'; u.rate=0.9; u.pitch=1;
  u.onend=u.onerror=()=>{btn.classList.remove('speaking');btn.textContent='🔊 Ҳама чизро баланд хон';};
  window.speechSynthesis.speak(u);
}
</script>
</body>
</html>
