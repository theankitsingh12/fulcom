<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LEDGER — India Housing Market Trends</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,900&family=Inter:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.4/chart.umd.min.js"></script>
<style>
  :root{
    --bg:#10131a;
    --panel:#171b24;
    --panel-alt:#1c212b;
    --line:#2a2f3b;
    --gold:#c9a04a;
    --gold-dim:#8a7038;
    --sage:#7ea089;
    --rose:#b5716c;
    --ink:#eae7e0;
    --muted:#8b909c;
    --muted-dim:#565b66;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{background:var(--bg);}
  body{
    background:var(--bg);
    color:var(--ink);
    font-family:'Inter', sans-serif;
    -webkit-font-smoothing:antialiased;
    background-image:
      linear-gradient(var(--line) 1px, transparent 1px),
      linear-gradient(90deg, var(--line) 1px, transparent 1px);
    background-size:48px 48px;
    background-attachment:fixed;
  }
  ::selection{background:var(--gold); color:#10131a;}
  a{color:inherit;}
 
  .wrap{max-width:1180px; margin:0 auto; padding:0 28px;}
 
  /* ---- Nav / Ticker ---- */
  nav{
    border-bottom:1px solid var(--line);
    background:rgba(16,19,26,0.9);
    backdrop-filter:blur(6px);
    position:sticky; top:0; z-index:50;
  }
  .nav-inner{display:flex; align-items:center; justify-content:space-between; padding:16px 28px; max-width:1180px; margin:0 auto;}
  .brand{display:flex; align-items:baseline; gap:10px;}
  .brand-mark{font-family:'Fraunces', serif; font-weight:900; font-size:1.35rem; letter-spacing:0.02em;}
  .brand-mark span{color:var(--gold);}
  .brand-sub{font-family:'IBM Plex Mono', monospace; font-size:0.68rem; color:var(--muted); letter-spacing:0.12em; text-transform:uppercase;}
 
  .ticker-outer{overflow:hidden; border-top:1px solid var(--line); background:var(--panel);}
  .ticker-track{display:flex; width:max-content; animation:scroll 38s linear infinite; padding:8px 0;}
  .ticker-track:hover{animation-play-state:paused;}
  @keyframes scroll{ from{transform:translateX(0);} to{transform:translateX(-50%);} }
  .tick{
    font-family:'IBM Plex Mono', monospace; font-size:0.78rem; white-space:nowrap;
    padding:0 22px; border-right:1px solid var(--line); display:flex; gap:8px; align-items:center;
  }
  .tick b{color:var(--ink); font-weight:600;}
  .up{color:var(--sage);} .down{color:var(--rose);}
 
  /* ---- Hero ---- */
  .hero{padding:76px 0 56px; display:grid; grid-template-columns:1.1fr 0.9fr; gap:50px; align-items:center;}
  .eyebrow{font-family:'IBM Plex Mono', monospace; font-size:0.72rem; letter-spacing:0.16em; text-transform:uppercase; color:var(--gold); margin-bottom:18px; display:flex; align-items:center; gap:10px;}
  .eyebrow::before{content:''; width:22px; height:1px; background:var(--gold);}
  h1{font-family:'Fraunces', serif; font-weight:600; font-size:3.1rem; line-height:1.06; letter-spacing:-0.01em;}
  h1 em{font-style:italic; color:var(--gold); font-weight:500;}
  .hero p{margin-top:22px; color:var(--muted); font-size:1.02rem; line-height:1.65; max-width:480px;}
  .hero-stats{display:flex; gap:32px; margin-top:34px;}
  .hstat b{display:block; font-family:'IBM Plex Mono', monospace; font-size:1.5rem; color:var(--ink);}
  .hstat span{font-size:0.72rem; color:var(--muted); text-transform:uppercase; letter-spacing:0.08em;}
 
  .blueprint{position:relative; aspect-ratio:1/1; border:1px solid var(--line); background:var(--panel); overflow:hidden;}
  .blueprint svg{width:100%; height:100%; display:block;}
  .bp-tag{position:absolute; bottom:16px; left:16px; font-family:'IBM Plex Mono', monospace; font-size:0.68rem; color:var(--muted-dim); letter-spacing:0.05em;}
  .bp-tag b{color:var(--gold); font-weight:600;}
 
  /* ---- Section shell ---- */
  section{padding:44px 0; border-top:1px solid var(--line);}
  .sec-head{display:flex; justify-content:space-between; align-items:flex-end; margin-bottom:28px; flex-wrap:wrap; gap:16px;}
  .sec-head h2{font-family:'Fraunces', serif; font-weight:600; font-size:1.7rem;}
  .sec-num{font-family:'IBM Plex Mono', monospace; color:var(--muted-dim); font-size:0.78rem; letter-spacing:0.1em;}
  .sec-desc{color:var(--muted); font-size:0.92rem; max-width:520px;}
 
  /* ---- Controls ---- */
  .controls{display:flex; flex-wrap:wrap; gap:10px 12px; align-items:center; margin-bottom:26px;}
  .chip{
    font-family:'IBM Plex Mono', monospace; font-size:0.76rem; padding:8px 14px; border:1px solid var(--line);
    background:var(--panel); color:var(--muted); cursor:pointer; user-select:none; transition:all .15s ease;
    display:flex; align-items:center; gap:7px;
  }
  .chip:hover{border-color:var(--gold-dim);}
  .chip.active{background:var(--gold); color:#10131a; border-color:var(--gold); font-weight:600;}
  .chip .dot{width:7px; height:7px; border-radius:50%; background:currentColor;}
  .spacer{flex:1;}
  .btn{
    font-family:'IBM Plex Mono', monospace; font-size:0.76rem; padding:8px 16px; border:1px solid var(--gold-dim);
    background:transparent; color:var(--gold); cursor:pointer; letter-spacing:0.03em;
  }
  .btn:hover{background:var(--gold); color:#10131a;}
  input[type=file]{display:none;}
 
  /* ---- Panel / chart ---- */
  .panel{border:1px solid var(--line); background:var(--panel); padding:26px;}
  .chart-box{height:340px;}
 
  .grid-3{display:grid; grid-template-columns:1.2fr 0.8fr 1fr; gap:22px; margin-top:22px;}
  @media (max-width:900px){ .grid-3{grid-template-columns:1fr;} .hero{grid-template-columns:1fr;} h1{font-size:2.3rem;} }
 
  .yield-row{display:flex; align-items:center; gap:12px; padding:9px 0; border-bottom:1px solid var(--line); font-family:'IBM Plex Mono', monospace; font-size:0.8rem;}
  .yield-row:last-child{border-bottom:none;}
  .yield-city{width:92px; color:var(--muted); flex-shrink:0;}
  .yield-bar-track{flex:1; height:6px; background:var(--panel-alt); position:relative;}
  .yield-bar-fill{height:100%; background:var(--sage);}
  .yield-val{width:44px; text-align:right; color:var(--ink);}
 
  .gauge-wrap{display:flex; flex-direction:column; align-items:center; justify-content:center; height:100%;}
  .gauge-num{font-family:'Fraunces', serif; font-size:2.6rem; font-weight:600; color:var(--gold);}
  .gauge-label{font-family:'IBM Plex Mono', monospace; font-size:0.7rem; color:var(--muted); text-transform:uppercase; letter-spacing:0.1em; margin-top:6px; text-align:center;}
  .gauge-city{font-family:'IBM Plex Mono', monospace; font-size:0.72rem; color:var(--muted-dim); margin-top:18px;}
  .gauge-select{margin-top:10px; background:var(--panel-alt); border:1px solid var(--line); color:var(--ink); font-family:'IBM Plex Mono', monospace; font-size:0.76rem; padding:6px 10px;}
 
  table{width:100%; border-collapse:collapse; font-family:'IBM Plex Mono', monospace; font-size:0.78rem;}
  th{text-align:left; color:var(--muted); font-weight:500; padding:8px 6px; border-bottom:1px solid var(--line); font-size:0.68rem; text-transform:uppercase; letter-spacing:0.06em;}
  td{padding:8px 6px; border-bottom:1px solid var(--line);}
  tr:last-child td{border-bottom:none;}
  .heat{display:inline-block; padding:2px 8px; font-weight:600;}
 
  footer{padding:36px 0 60px; color:var(--muted-dim); font-size:0.78rem; font-family:'IBM Plex Mono', monospace; display:flex; justify-content:space-between; flex-wrap:wrap; gap:12px;}
</style>
</head>
<body>
 
<nav>
  <div class="nav-inner">
    <div class="brand">
      <div class="brand-mark">LEDGER<span>.</span></div>
      <div class="brand-sub">India Housing Index</div>
    </div>
    <div class="brand-sub" id="asOf">FY2026 · Annual Survey</div>
  </div>
  <div class="ticker-outer">
    <div class="ticker-track" id="tickerTrack"></div>
  </div>
</nav>
 
<div class="wrap">
  <div class="hero">
    <div>
      <div class="eyebrow">Residential Real Estate · 2015–2026</div>
      <h1>India's housing<br>market, <em>surveyed</em>.</h1>
      <p>Price per square foot, rental yield and affordability across eight metros — plotted from a decade of listings, registrations and rent rolls. Load your own city data as CSV, or read the survey as filed.</p>
      <div class="hero-stats">
        <div class="hstat"><b id="statAvg">—</b><span>Avg ₹/sqft, 2026</span></div>
        <div class="hstat"><b id="statGrowth">—</b><span>10-yr CAGR</span></div>
        <div class="hstat"><b id="statYield">—</b><span>Avg rental yield</span></div>
      </div>
    </div>
    <div class="blueprint">
      <svg viewBox="0 0 400 400" id="skylineSvg"></svg>
      <div class="bp-tag">FIG. 01 — <b>relative price index</b>, by skyline height</div>
    </div>
  </div>
</div>
 
<section>
  <div class="wrap">
    <div class="sec-head">
      <div>
        <div class="sec-num">01 / PRICE TREND</div>
        <h2>Price per square foot</h2>
      </div>
      <div class="sec-desc">Select cities to compare. Toggle any chip on or off — the trend line and every panel below update together.</div>
    </div>
 
    <div class="controls">
      <span id="cityChips"></span>
      <div class="spacer"></div>
      <button class="btn" id="btnUpload">↑ Upload CSV</button>
      <input type="file" id="fileInput" accept=".csv">
      <button class="btn" id="btnExport">↓ Export CSV</button>
    </div>
 
    <div class="panel">
      <div class="chart-box"><canvas id="priceChart"></canvas></div>
    </div>
 
    <div class="grid-3">
      <div class="panel">
        <div class="sec-num" style="margin-bottom:14px;">02 / RENTAL YIELD</div>
        <div id="yieldList"></div>
      </div>
      <div class="panel">
        <div class="sec-num" style="margin-bottom:4px;">03 / AFFORDABILITY</div>
        <div class="gauge-wrap">
          <div class="gauge-num" id="gaugeNum">—</div>
          <div class="gauge-label">Price-to-income ratio</div>
          <select class="gauge-select" id="gaugeCity"></select>
        </div>
      </div>
      <div class="panel">
        <div class="sec-num" style="margin-bottom:14px;">04 / YoY MOVEMENT</div>
        <table>
          <thead><tr><th>City</th><th>2025</th><th>2026</th><th>YoY</th></tr></thead>
          <tbody id="yoyBody"></tbody>
        </table>
      </div>
    </div>
  </div>
</section>
 
<footer>
  <div class="wrap" style="display:flex; justify-content:space-between; width:100%; flex-wrap:wrap; gap:12px;">
    <span>LEDGER — a self-contained survey, no server, no tracking.</span>
    <span>Figures are indicative estimates for illustration, not listing data.</span>
  </div>
</footer>
 
<script>
/* ---------------- Data ---------------- */
const YEARS = [2015,2016,2017,2018,2019,2020,2021,2022,2023,2024,2025,2026];
 
const CITIES = {
  "Mumbai":      { color:"#c9a04a", price:[16500,17400,18300,19100,19700,19000,19100,20400,22600,24800,26700,28200], yield:2.3, afford:11.2 },
  "Delhi NCR":   { color:"#7ea089", price:[8200,8700,9150,9600,10000,9700,9750,10600,12100,13600,14700,15500],       yield:2.6, afford:9.5  },
  "Bangalore":   { color:"#8fb4d9", price:[5800,6250,6750,7300,7850,7700,7900,8900,10200,11400,12100,12700],         yield:3.4, afford:8.0  },
  "Pune":        { color:"#b5716c", price:[5200,5600,6000,6450,6900,6800,6950,7700,8700,9200,9550,9900],             yield:3.6, afford:7.2  },
  "Hyderabad":   { color:"#c98fb0", price:[4200,4600,5050,5550,6100,6050,6250,7300,8300,8850,9100,9350],             yield:3.5, afford:6.8  },
  "Chennai":     { color:"#a8a26a", price:[5500,5850,6200,6600,6950,6800,6900,7550,8450,8950,9250,9550],             yield:3.2, afford:7.5  },
  "Kolkata":     { color:"#6ea0a3", price:[4800,5050,5300,5600,5900,5800,5850,6350,7100,7600,7950,8250],             yield:3.0, afford:6.5  },
  "Ahmedabad":   { color:"#d9955a", price:[3200,3450,3700,3980,4260,4180,4280,4750,5350,5750,6000,6250],             yield:3.8, afford:5.4  }
};
 
let activeCities = new Set(["Mumbai","Bangalore","Ahmedabad","Delhi NCR"]);
 
/* ---------------- Ticker ---------------- */
function buildTicker(){
  const track = document.getElementById('tickerTrack');
  const rows = [];
  Object.entries(CITIES).forEach(([name, d])=>{
    const last = d.price[d.price.length-1], prev = d.price[d.price.length-2];
    const chg = ((last-prev)/prev*100).toFixed(1);
    const dir = chg >= 0 ? 'up' : 'down';
    const arrow = chg >= 0 ? '▲' : '▼';
    rows.push(`<div class="tick"><b>${name}</b><span>₹${last.toLocaleString('en-IN')}/sqft</span><span class="${dir}">${arrow} ${Math.abs(chg)}%</span></div>`);
  });
  track.innerHTML = rows.join('') + rows.join(''); // duplicate for seamless loop
}
 
/* ---------------- Skyline SVG (signature element) ---------------- */
function buildSkyline(){
  const svg = document.getElementById('skylineSvg');
  const names = Object.keys(CITIES);
  const maxPrice = Math.max(...names.map(n=>CITIES[n].price[CITIES[n].price.length-1]));
  const baseY = 340, w = 400/names.length, gap = 10;
  let bars = '', dims = '', labels = '';
  names.forEach((name, i)=>{
    const d = CITIES[name];
    const last = d.price[d.price.length-1];
    const h = (last/maxPrice) * 260;
    const x = i*w + gap/2;
    const bw = w - gap;
    const y = baseY - h;
    const on = activeCities.has(name);
    bars += `<rect x="${x}" y="${y}" width="${bw}" height="${h}" fill="${d.color}" opacity="${on?0.9:0.22}" stroke="#10131a" stroke-width="1"/>`;
    dims += `<line x1="${x}" y1="${baseY+8}" x2="${x+bw}" y2="${baseY+8}" stroke="#565b66" stroke-width="0.6" stroke-dasharray="2,2"/>`;
    labels += `<text x="${x+bw/2}" y="${baseY+22}" font-size="7" fill="#8b909c" text-anchor="middle" font-family="IBM Plex Mono, monospace">${name.split(' ')[0].slice(0,4).toUpperCase()}</text>`;
  });
  // grid + baseline
  let grid = '';
  for(let gy=40; gy<baseY; gy+=40){
    grid += `<line x1="0" y1="${gy}" x2="400" y2="${gy}" stroke="#1e232e" stroke-width="1"/>`;
  }
  svg.innerHTML = `
    <rect x="0" y="0" width="400" height="400" fill="#171b24"/>
    ${grid}
    <line x1="0" y1="${baseY}" x2="400" y2="${baseY}" stroke="#c9a04a" stroke-width="1"/>
    ${bars}
    ${dims}
    ${labels}
    <text x="14" y="24" font-size="9" fill="#c9a04a" font-family="IBM Plex Mono, monospace" letter-spacing="1">₹/SQFT — 2026</text>
  `;
}
 
/* ---------------- Chips ---------------- */
function buildChips(){
  const wrap = document.getElementById('cityChips');
  wrap.innerHTML = Object.keys(CITIES).map(name=>{
    const d = CITIES[name];
    const on = activeCities.has(name);
    return `<span class="chip ${on?'active':''}" data-city="${name}" style="${on?`background:${d.color};border-color:${d.color};color:#10131a;`:''}">
      <span class="dot" style="background:${on?'#10131a':d.color}"></span>${name}
    </span>`;
  }).join('');
  wrap.querySelectorAll('.chip').forEach(chip=>{
    chip.addEventListener('click', ()=>{
      const c = chip.dataset.city;
      if(activeCities.has(c)){ if(activeCities.size>1) activeCities.delete(c); }
      else activeCities.add(c);
      buildChips(); updateChart(); buildSkyline(); updateStats();
    });
  });
}
 
/* ---------------- Price chart ---------------- */
let priceChart;
function updateChart(){
  const datasets = Object.keys(CITIES).filter(n=>activeCities.has(n)).map(name=>{
    const d = CITIES[name];
    return {
      label:name, data:d.price, borderColor:d.color, backgroundColor:d.color,
      tension:0.3, borderWidth:2.2, pointRadius:2, pointHoverRadius:5
    };
  });
  if(priceChart){ priceChart.data.datasets = datasets; priceChart.update(); return; }
  priceChart = new Chart(document.getElementById('priceChart'), {
    type:'line',
    data:{ labels:YEARS, datasets },
    options:{
      responsive:true, maintainAspectRatio:false,
      interaction:{mode:'index', intersect:false},
      plugins:{
        legend:{ labels:{ color:'#8b909c', font:{family:"'IBM Plex Mono', monospace", size:11} } },
        tooltip:{
          backgroundColor:'#171b24', borderColor:'#2a2f3b', borderWidth:1, titleColor:'#eae7e0', bodyColor:'#eae7e0',
          callbacks:{ label:(ctx)=> ` ${ctx.dataset.label}: ₹${ctx.parsed.y.toLocaleString('en-IN')}/sqft` }
        }
      },
      scales:{
        x:{ grid:{color:'#1e232e'}, ticks:{color:'#8b909c', font:{family:"'IBM Plex Mono', monospace", size:10}} },
        y:{ grid:{color:'#1e232e'}, ticks:{color:'#8b909c', font:{family:"'IBM Plex Mono', monospace", size:10}, callback:v=>'₹'+(v/1000)+'k'} }
      }
    }
  });
}
 
/* ---------------- Yield list ---------------- */
function buildYields(){
  const wrap = document.getElementById('yieldList');
  const maxY = Math.max(...Object.values(CITIES).map(d=>d.yield));
  wrap.innerHTML = Object.entries(CITIES).map(([name,d])=>`
    <div class="yield-row">
      <span class="yield-city">${name}</span>
      <span class="yield-bar-track"><span class="yield-bar-fill" style="width:${(d.yield/maxY*100).toFixed(0)}%; background:${d.color};"></span></span>
      <span class="yield-val">${d.yield}%</span>
    </div>`).join('');
}
 
/* ---------------- Affordability gauge ---------------- */
function buildGauge(){
  const sel = document.getElementById('gaugeCity');
  sel.innerHTML = Object.keys(CITIES).map(n=>`<option ${n==='Mumbai'?'selected':''}>${n}</option>`).join('');
  const set = ()=>{
    const c = sel.value;
    document.getElementById('gaugeNum').textContent = CITIES[c].afford + 'x';
    document.getElementById('gaugeNum').style.color = CITIES[c].color;
  };
  sel.addEventListener('change', set);
  set();
}
 
/* ---------------- YoY table ---------------- */
function buildYoY(){
  const body = document.getElementById('yoyBody');
  body.innerHTML = Object.entries(CITIES).map(([name,d])=>{
    const y25 = d.price[10], y26 = d.price[11];
    const chg = ((y26-y25)/y25*100).toFixed(1);
    const color = chg>=8 ? 'var(--sage)' : chg>=5 ? 'var(--gold)' : 'var(--rose)';
    return `<tr>
      <td>${name}</td>
      <td>₹${y25.toLocaleString('en-IN')}</td>
      <td>₹${y26.toLocaleString('en-IN')}</td>
      <td><span class="heat" style="color:${color};">+${chg}%</span></td>
    </tr>`;
  }).join('');
}
 
/* ---------------- Stats ---------------- */
function updateStats(){
  const active = Object.keys(CITIES).filter(n=>activeCities.has(n));
  const avgLast = active.reduce((s,n)=>s+CITIES[n].price[11],0)/active.length;
  const avgFirst = active.reduce((s,n)=>s+CITIES[n].price[0],0)/active.length;
  const cagr = (Math.pow(avgLast/avgFirst, 1/11)-1)*100;
  const avgYield = active.reduce((s,n)=>s+CITIES[n].yield,0)/active.length;
  document.getElementById('statAvg').textContent = '₹' + Math.round(avgLast).toLocaleString('en-IN');
  document.getElementById('statGrowth').textContent = cagr.toFixed(1) + '%';
  document.getElementById('statYield').textContent = avgYield.toFixed(1) + '%';
}
 
/* ---------------- CSV upload / export ---------------- */
document.getElementById('btnUpload').addEventListener('click', ()=> document.getElementById('fileInput').click());
document.getElementById('fileInput').addEventListener('change', (e)=>{
  const file = e.target.files[0];
  if(!file) return;
  const reader = new FileReader();
  reader.onload = (ev)=>{
    try{
      const lines = ev.target.result.trim().split('\n').map(l=>l.split(','));
      const header = lines[0].map(h=>h.trim());
      const yearIdx = header.slice(1).map(h=>parseInt(h.trim()));
      lines.slice(1).forEach(row=>{
        const city = row[0].trim();
        const vals = row.slice(1).map(v=>parseFloat(v));
        if(vals.length === YEARS.length){
          if(!CITIES[city]){
            const palette = ["#c9a04a","#7ea089","#8fb4d9","#b5716c","#c98fb0","#a8a26a","#6ea0a3","#d9955a"];
            CITIES[city] = { color: palette[Object.keys(CITIES).length % palette.length], price: vals, yield: 3.0, afford: 7.0 };
            activeCities.add(city);
          } else {
            CITIES[city].price = vals;
          }
        }
      });
      buildChips(); buildTicker(); buildSkyline(); updateChart(); buildYields(); buildGauge(); buildYoY(); updateStats();
    }catch(err){ alert('Could not parse that CSV. Expected header: City,2015,2016,...,2026'); }
  };
  reader.readAsText(file);
});
 
document.getElementById('btnExport').addEventListener('click', ()=>{
  let csv = 'City,' + YEARS.join(',') + ',RentalYield%,AffordabilityRatio\n';
  Object.entries(CITIES).forEach(([name,d])=>{
    csv += `${name},${d.price.join(',')},${d.yield},${d.afford}\n`;
  });
  const blob = new Blob([csv], {type:'text/csv'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = 'india-housing-trends.csv'; a.click();
  URL.revokeObjectURL(url);
});
 
/* ---------------- Init ---------------- */
buildTicker();
buildSkyline();
buildChips();
updateChart();
buildYields();
buildGauge();
buildYoY();
updateStats();
</script>
</body>
</html>
 
