# ddalhaboby.github.io
Dodoz Fifa 2026
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <meta name="theme-color" content="#0d5f91" />
  <title>FIFA World Cup 2026 - Live Group Standings</title>
  <style>
    :root{
      --blue:#0d5f91; --red:#c8102e; --green:#0f7b4f; --ink:#17212b; --muted:#6b7280;
      --bg:#f4f7fb; --card:#ffffff; --line:#d9e2ec; --gold:#f8c146;
    }
    *{box-sizing:border-box;margin:0;padding:0;font-family:Arial,Helvetica,sans-serif}
    body{background:var(--bg);color:var(--ink);padding:20px}
    .hero{background:linear-gradient(135deg,#0d5f91,#0a3557);color:#fff;border-radius:18px;padding:24px;margin-bottom:18px;box-shadow:0 8px 25px rgba(0,0,0,.16)}
    .hero h1{font-size:28px;margin-bottom:6px}.hero p{opacity:.9;margin-bottom:14px}
    .summary{display:flex;gap:12px;flex-wrap:wrap}.chip{background:rgba(255,255,255,.14);border:1px solid rgba(255,255,255,.25);padding:8px 12px;border-radius:999px;font-weight:700;font-size:13px}
    .toolbar{display:flex;gap:10px;flex-wrap:wrap;align-items:center;background:#fff;border:1px solid var(--line);border-radius:14px;padding:12px;margin-bottom:18px;position:sticky;top:0;z-index:5;box-shadow:0 3px 14px rgba(0,0,0,.07)}
    button,select{border:1px solid var(--line);border-radius:10px;padding:10px 12px;background:#fff;cursor:pointer;font-weight:700}
    button.primary{background:var(--blue);color:white;border-color:var(--blue)} button.danger{background:#fff2f2;color:#a40017;border-color:#ffc2ca}
    .grid{display:grid;grid-template-columns:repeat(3,minmax(280px,1fr));gap:16px}.group-card{background:var(--card);border:1px solid var(--line);border-radius:16px;overflow:hidden;box-shadow:0 6px 18px rgba(0,0,0,.08)}
    .group-head{padding:12px 14px;color:#fff;background:var(--blue);display:flex;justify-content:space-between;align-items:center}.group-head h2{font-size:18px}.group-head span{font-size:12px;opacity:.9}
    .standings{width:100%;border-collapse:collapse;font-size:13px}.standings th{background:#eef6fb;color:#354150;text-align:center;padding:8px;border-bottom:1px solid var(--line)}.standings th:first-child{text-align:left}.standings td{padding:8px;border-bottom:1px solid #edf1f5;text-align:center}.standings td:first-child{text-align:left;font-weight:700}.rank{width:26px;display:inline-block;color:#fff;background:#78909c;border-radius:8px;text-align:center;padding:2px 0;margin-right:6px;font-size:11px}.rank.top{background:var(--green)}
    .matches{padding:12px}.match{border:1px solid #e2e8f0;background:#fbfdff;border-radius:12px;padding:10px;margin-bottom:10px}.meta{display:flex;justify-content:space-between;color:var(--muted);font-size:11px;margin-bottom:8px}.teams{display:grid;grid-template-columns:1fr 48px 20px 48px 1fr;gap:6px;align-items:center}.team{text-align:center;font-weight:700;font-size:12px}.team.left{text-align:right}.team.right{text-align:left}.score{width:48px;padding:7px;border:1px solid #cbd5e1;border-radius:8px;text-align:center;font-size:16px;font-weight:800}.dash{text-align:center;color:#64748b}.winner{color:var(--green)}.loser{color:#8a1f2d}.draw{color:#845d00}
    .note{margin:18px 0;color:#475569;font-size:13px;line-height:1.5;background:#fff;border:1px solid var(--line);padding:12px;border-radius:12px}.footer{text-align:center;color:#64748b;font-size:12px;margin:20px 0 5px}
    @media(max-width:1050px){.grid{grid-template-columns:repeat(2,minmax(280px,1fr))}}@media(max-width:700px){body{padding:12px}.grid{grid-template-columns:1fr}.hero h1{font-size:22px}.teams{grid-template-columns:1fr 42px 16px 42px 1fr}.score{width:42px}}
    @media print{.toolbar{display:none}body{background:#fff}.group-card{break-inside:avoid;box-shadow:none}.grid{grid-template-columns:repeat(2,1fr)}}

    /* Mobile-first usability upgrades */
    html{scroll-behavior:smooth}
    .share{background:#25D366;color:#fff;border-color:#25D366}
    .toolbar button,.toolbar select{min-height:44px;touch-action:manipulation}
    .score{min-height:44px;-webkit-appearance:none;appearance:textfield}
    .score::-webkit-outer-spin-button,.score::-webkit-inner-spin-button{-webkit-appearance:none;margin:0}
    .mobile-hint{display:none;margin:10px 0 0;font-size:12px;color:rgba(255,255,255,.9)}
    @media(max-width:700px){
      body{padding:8px;background:#eef5fb}
      .hero{padding:18px 14px;border-radius:14px;margin-bottom:10px}
      .hero p{font-size:14px;line-height:1.45}.summary{gap:6px}.chip{font-size:11px;padding:7px 9px}.mobile-hint{display:block}
      .toolbar{position:sticky;top:0;display:grid;grid-template-columns:1fr 1fr;gap:8px;padding:8px;border-radius:12px;margin-bottom:10px}
      .toolbar button,.toolbar select{width:100%;font-size:12px;padding:10px 8px}
      .grid{gap:12px}.group-card{border-radius:14px}.group-head{padding:12px}.group-head h2{font-size:18px}
      .standings{font-size:12px;display:block;overflow-x:auto;white-space:nowrap}.standings th,.standings td{padding:7px 6px}.rank{margin-right:4px}
      .matches{padding:10px}.match{padding:10px;border-radius:12px}
      .meta{font-size:12px;margin-bottom:10px}
      .teams{grid-template-columns:1fr 50px 18px 50px 1fr;gap:5px}
      .team{font-size:12px;line-height:1.2}.score{width:50px;font-size:18px;border:2px solid #cbd5e1;background:#fff}
      .note{font-size:12px;margin:10px 0}.footer{padding-bottom:20px}
    }
    @media(max-width:390px){.teams{grid-template-columns:1fr 44px 14px 44px 1fr}.score{width:44px}.team{font-size:11px}.toolbar{grid-template-columns:1fr}}

  </style>
</head>
<body>
  <section class="hero">
    <h1>🏆 FIFA World Cup 2026 - Group Stage Live Standings</h1>
    <p>Enter match results and the group tables update automatically. Win = 3 points, Draw = 1 point, Loss = 0 points.</p>
    <div class="summary"><div class="chip">48 Teams</div><div class="chip">12 Groups</div><div class="chip">Group Stage UAE Time</div><div class="chip">Auto Ranking</div></div>
    <div class="mobile-hint">Mobile friendly: tap any score box to edit. Standings update automatically.</div>
  </section>
  <div class="toolbar">
    <button class="primary" onclick="calculateAll()">Recalculate Standings</button>
    <button class="share" onclick="sharePage()">Share on WhatsApp</button>
    <button onclick="saveScores()">Save Scores</button>
    <button onclick="loadScores()">Load Saved Scores</button>
    <button class="danger" onclick="resetScores()">Reset All Scores</button>
    <select id="jump" onchange="document.getElementById(this.value).scrollIntoView({behavior:'smooth'})"><option value="group-A">Jump to group</option></select>
    <button onclick="window.print()">Print / Save PDF</button>
  </div>
  <main class="grid" id="app"></main>
  <div class="note"><strong>Tiebreakers used in this demo:</strong> points, goal difference, goals scored, then alphabetical order. Official FIFA tie-breakers may include additional criteria.</div>
  <div class="footer">Built as an interactive HTML prototype for live group-stage standings.</div>
<script>
const groups = {
  A:['Mexico','South Africa','South Korea','Czechia'],
  B:['Canada','Bosnia & Herz.','Qatar','Switzerland'],
  C:['Brazil','Morocco','Haiti','Scotland'],
  D:['USA','Paraguay','Australia','Türkiye'],
  E:['Germany','Curaçao','Ivory Coast','Ecuador'],
  F:['Netherlands','Japan','Sweden','Tunisia'],
  G:['Belgium','Egypt','Iran','New Zealand'],
  H:['Spain','Cape Verde','Saudi Arabia','Uruguay'],
  I:['France','Senegal','Iraq','Norway'],
  J:['Argentina','Algeria','Austria','Jordan'],
  K:['Portugal','DR Congo','Uzbekistan','Colombia'],
  L:['England','Croatia','Ghana','Panama']
};
const matches = [
 {g:'A',d:'Thu 12 Jun',t:'23:00 UAE',a:'Mexico',b:'South Africa',sa:2,sb:0}, {g:'A',d:'Thu 12 Jun',t:'06:00 UAE (+1)',a:'South Korea',b:'Czechia'},
 {g:'B',d:'Fri 13 Jun',t:'23:00 UAE',a:'Canada',b:'Bosnia & Herz.'}, {g:'D',d:'Fri 13 Jun',t:'05:00 UAE (+1)',a:'USA',b:'Paraguay'},
 {g:'B',d:'Sat 14 Jun',t:'23:00 UAE',a:'Qatar',b:'Switzerland'}, {g:'C',d:'Sat 14 Jun',t:'02:00 UAE (+1)',a:'Brazil',b:'Morocco'}, {g:'C',d:'Sat 14 Jun',t:'05:00 UAE (+1)',a:'Haiti',b:'Scotland'}, {g:'D',d:'Sat 14 Jun',t:'08:00 UAE (+1)',a:'Australia',b:'Türkiye'},
 {g:'E',d:'Sun 15 Jun',t:'21:00 UAE',a:'Germany',b:'Curaçao'}, {g:'F',d:'Sun 15 Jun',t:'00:00 UAE (+1)',a:'Netherlands',b:'Japan'}, {g:'E',d:'Sun 15 Jun',t:'03:00 UAE (+1)',a:'Ivory Coast',b:'Ecuador'}, {g:'F',d:'Sun 15 Jun',t:'06:00 UAE (+1)',a:'Sweden',b:'Tunisia'},
 {g:'H',d:'Mon 16 Jun',t:'20:00 UAE',a:'Spain',b:'Cape Verde'}, {g:'G',d:'Mon 16 Jun',t:'23:00 UAE',a:'Belgium',b:'Egypt'}, {g:'H',d:'Mon 16 Jun',t:'02:00 UAE (+1)',a:'Saudi Arabia',b:'Uruguay'}, {g:'G',d:'Mon 16 Jun',t:'05:00 UAE (+1)',a:'Iran',b:'New Zealand'},
 {g:'I',d:'Tue 17 Jun',t:'23:00 UAE',a:'France',b:'Senegal'}, {g:'I',d:'Tue 17 Jun',t:'02:00 UAE (+1)',a:'Iraq',b:'Norway'}, {g:'J',d:'Tue 17 Jun',t:'05:00 UAE (+1)',a:'Argentina',b:'Algeria'}, {g:'J',d:'Tue 17 Jun',t:'08:00 UAE (+1)',a:'Austria',b:'Jordan'},
 {g:'K',d:'Wed 18 Jun',t:'21:00 UAE',a:'Portugal',b:'DR Congo'}, {g:'L',d:'Wed 18 Jun',t:'00:00 UAE (+1)',a:'England',b:'Croatia'}, {g:'L',d:'Wed 18 Jun',t:'03:00 UAE (+1)',a:'Ghana',b:'Panama'}, {g:'K',d:'Wed 18 Jun',t:'06:00 UAE (+1)',a:'Uzbekistan',b:'Colombia'},
 {g:'A',d:'Thu 19 Jun',t:'20:00 UAE',a:'Czechia',b:'South Africa'}, {g:'B',d:'Thu 19 Jun',t:'23:00 UAE',a:'Switzerland',b:'Bosnia & Herz.'}, {g:'B',d:'Thu 19 Jun',t:'02:00 UAE (+1)',a:'Canada',b:'Qatar'}, {g:'A',d:'Thu 19 Jun',t:'05:00 UAE (+1)',a:'Mexico',b:'South Korea'},
 {g:'C',d:'Fri 20 Jun',t:'23:00 UAE',a:'Scotland',b:'Morocco'}, {g:'D',d:'Fri 20 Jun',t:'23:00 UAE',a:'USA',b:'Australia'}, {g:'C',d:'Fri 20 Jun',t:'04:30 UAE (+1)',a:'Brazil',b:'Haiti'}, {g:'D',d:'Fri 20 Jun',t:'07:00 UAE (+1)',a:'Türkiye',b:'Paraguay'},
 {g:'F',d:'Sat 21 Jun',t:'21:00 UAE',a:'Netherlands',b:'Sweden'}, {g:'E',d:'Sat 21 Jun',t:'00:00 UAE (+1)',a:'Germany',b:'Ivory Coast'}, {g:'E',d:'Sat 21 Jun',t:'07:00 UAE (+1)',a:'Ecuador',b:'Curaçao'}, {g:'F',d:'Sat 21 Jun',t:'08:00 UAE (+1)',a:'Tunisia',b:'Japan'},
 {g:'H',d:'Sun 22 Jun',t:'20:00 UAE',a:'Spain',b:'Saudi Arabia'}, {g:'G',d:'Sun 22 Jun',t:'23:00 UAE',a:'Belgium',b:'Iran'}, {g:'H',d:'Sun 22 Jun',t:'02:00 UAE (+1)',a:'Uruguay',b:'Cape Verde'}, {g:'G',d:'Sun 22 Jun',t:'05:00 UAE (+1)',a:'New Zealand',b:'Egypt'},
 {g:'J',d:'Mon 23 Jun',t:'21:00 UAE',a:'Argentina',b:'Austria'}, {g:'I',d:'Mon 23 Jun',t:'01:00 UAE (+1)',a:'France',b:'Iraq'}, {g:'I',d:'Mon 23 Jun',t:'04:00 UAE (+1)',a:'Norway',b:'Senegal'}, {g:'J',d:'Mon 23 Jun',t:'07:00 UAE (+1)',a:'Jordan',b:'Algeria'},
 {g:'K',d:'Tue 24 Jun',t:'21:00 UAE',a:'Portugal',b:'Uzbekistan'}, {g:'L',d:'Tue 24 Jun',t:'00:00 UAE (+1)',a:'England',b:'Ghana'}, {g:'L',d:'Tue 24 Jun',t:'03:00 UAE (+1)',a:'Panama',b:'Croatia'}, {g:'K',d:'Tue 24 Jun',t:'06:00 UAE (+1)',a:'Colombia',b:'DR Congo'},
 {g:'B',d:'Wed 25 Jun',t:'23:00 UAE',a:'Switzerland',b:'Canada'}, {g:'B',d:'Wed 25 Jun',t:'23:00 UAE',a:'Bosnia & Herz.',b:'Qatar'}, {g:'C',d:'Wed 25 Jun',t:'02:00 UAE (+1)',a:'Scotland',b:'Brazil'}, {g:'C',d:'Wed 25 Jun',t:'02:00 UAE (+1)',a:'Morocco',b:'Haiti'}, {g:'A',d:'Wed 25 Jun',t:'05:00 UAE (+1)',a:'Czechia',b:'Mexico'}, {g:'A',d:'Wed 25 Jun',t:'05:00 UAE (+1)',a:'South Africa',b:'South Korea'},
 {g:'E',d:'Thu 26 Jun',t:'00:00 UAE',a:'Ecuador',b:'Germany'}, {g:'E',d:'Thu 26 Jun',t:'00:00 UAE',a:'Curaçao',b:'Ivory Coast'}, {g:'F',d:'Thu 26 Jun',t:'03:00 UAE (+1)',a:'Japan',b:'Sweden'}, {g:'F',d:'Thu 26 Jun',t:'03:00 UAE (+1)',a:'Tunisia',b:'Netherlands'}, {g:'D',d:'Thu 26 Jun',t:'06:00 UAE (+1)',a:'Türkiye',b:'USA'}, {g:'D',d:'Thu 26 Jun',t:'06:00 UAE (+1)',a:'Paraguay',b:'Australia'},
 {g:'I',d:'Fri 27 Jun',t:'23:00 UAE',a:'Norway',b:'France'}, {g:'I',d:'Fri 27 Jun',t:'23:00 UAE',a:'Senegal',b:'Iraq'}, {g:'H',d:'Fri 27 Jun',t:'04:00 UAE (+1)',a:'Cape Verde',b:'Saudi Arabia'}, {g:'H',d:'Fri 27 Jun',t:'04:00 UAE (+1)',a:'Uruguay',b:'Spain'}, {g:'G',d:'Fri 27 Jun',t:'07:00 UAE (+1)',a:'Egypt',b:'Iran'}, {g:'G',d:'Fri 27 Jun',t:'07:00 UAE (+1)',a:'New Zealand',b:'Belgium'},
 {g:'L',d:'Sat 28 Jun',t:'01:00 UAE',a:'Panama',b:'England'}, {g:'L',d:'Sat 28 Jun',t:'01:00 UAE',a:'Croatia',b:'Ghana'}, {g:'K',d:'Sat 28 Jun',t:'03:30 UAE (+1)',a:'Colombia',b:'Portugal'}, {g:'K',d:'Sat 28 Jun',t:'03:30 UAE (+1)',a:'DR Congo',b:'Uzbekistan'}, {g:'J',d:'Sat 28 Jun',t:'06:00 UAE (+1)',a:'Algeria',b:'Austria'}, {g:'J',d:'Sat 28 Jun',t:'06:00 UAE (+1)',a:'Jordan',b:'Argentina'}
];
const colors={A:'#135d7a',B:'#0f7b4f',C:'#7b3294',D:'#c0392b',E:'#1b5e7a',F:'#00897b',G:'#6d3d12',H:'#17212b',I:'#8e1b1b',J:'#0d5f7a',K:'#006b4f',L:'#5b1a68'};
function render(){
  const app=document.getElementById('app'); app.innerHTML='';
  const jump=document.getElementById('jump'); jump.innerHTML='<option value="group-A">Jump to group</option>';
  Object.keys(groups).forEach(g=>{
    jump.innerHTML += `<option value="group-${g}">Group ${g}</option>`;
    const card=document.createElement('section'); card.className='group-card'; card.id=`group-${g}`;
    card.innerHTML=`<div class="group-head" style="background:${colors[g]}"><h2>Group ${g}</h2><span>${groups[g].length} Teams</span></div>
    <table class="standings"><thead><tr><th>Team</th><th>P</th><th>W</th><th>D</th><th>L</th><th>GF</th><th>GA</th><th>GD</th><th>Pts</th></tr></thead><tbody id="table-${g}"></tbody></table>
    <div class="matches">${matches.filter(m=>m.g===g).map((m,i)=>matchHTML(m,i)).join('')}</div>`;
    app.appendChild(card);
  });
  calculateAll();
}
function idFor(m,i,side){return `${m.g}-${i}-${side}`.replace(/[^a-zA-Z0-9-]/g,'')}
function matchHTML(m,i){
  return `<div class="match" data-group="${m.g}" data-a="${m.a}" data-b="${m.b}">
    <div class="meta"><span>${m.d}</span><span>${m.t}</span></div>
    <div class="teams"><div class="team left">${m.a}</div><input class="score" type="number" inputmode="numeric" pattern="[0-9]*" min="0" id="${idFor(m,i,'a')}" value="${m.sa ?? ''}" oninput="calculateAll()"><div class="dash">-</div><input class="score" type="number" inputmode="numeric" pattern="[0-9]*" min="0" id="${idFor(m,i,'b')}" value="${m.sb ?? ''}" oninput="calculateAll()"><div class="team right">${m.b}</div></div>
  </div>`;
}
function emptyStats(team){return {team,P:0,W:0,D:0,L:0,GF:0,GA:0,GD:0,Pts:0}}
function calculateAll(){
  Object.keys(groups).forEach(g=>{
    const stats={}; groups[g].forEach(t=>stats[t]=emptyStats(t));
    matches.filter(m=>m.g===g).forEach((m,i)=>{
      const aVal=document.getElementById(idFor(m,i,'a')).value; const bVal=document.getElementById(idFor(m,i,'b')).value;
      if(aVal==='' || bVal==='') return;
      const sa=parseInt(aVal,10), sb=parseInt(bVal,10); if(isNaN(sa)||isNaN(sb)) return;
      const A=stats[m.a], B=stats[m.b]; A.P++; B.P++; A.GF+=sa; A.GA+=sb; B.GF+=sb; B.GA+=sa;
      if(sa>sb){A.W++;B.L++;A.Pts+=3}else if(sa<sb){B.W++;A.L++;B.Pts+=3}else{A.D++;B.D++;A.Pts++;B.Pts++}
    });
    const rows=Object.values(stats).map(s=>({...s,GD:s.GF-s.GA})).sort((x,y)=> y.Pts-x.Pts || y.GD-x.GD || y.GF-x.GF || x.team.localeCompare(y.team));
    document.getElementById(`table-${g}`).innerHTML=rows.map((s,idx)=>`<tr><td><span class="rank ${idx<2?'top':''}">${idx+1}</span>${s.team}</td><td>${s.P}</td><td>${s.W}</td><td>${s.D}</td><td>${s.L}</td><td>${s.GF}</td><td>${s.GA}</td><td>${s.GD}</td><td><strong>${s.Pts}</strong></td></tr>`).join('');
  });
}
function saveScores(){
  const data={}; document.querySelectorAll('.score').forEach(inp=>data[inp.id]=inp.value); localStorage.setItem('wc2026scores',JSON.stringify(data)); alert('Scores saved in this browser.');
}
function loadScores(){
  const data=JSON.parse(localStorage.getItem('wc2026scores')||'{}'); Object.entries(data).forEach(([id,val])=>{const el=document.getElementById(id); if(el) el.value=val}); calculateAll();
}

function sharePage(){
  const url = window.location.href;
  const text = 'FIFA World Cup 2026 live group standings - enter scores and auto-rank teams: ' + url;
  if (navigator.share) {
    navigator.share({title:'World Cup 2026 Live Standings', text, url}).catch(()=>{});
  } else {
    window.open('https://wa.me/?text=' + encodeURIComponent(text), '_blank');
  }
}
function resetScores(){ if(!confirm('Clear all entered scores?')) return; document.querySelectorAll('.score').forEach(inp=>inp.value=''); calculateAll(); }
render();
</script>
</body>
</html>
