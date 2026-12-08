<<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>IPC Cleaning Supervision</title>
<style>
:root{--n:#0a3281;--d:#0e1f45;--o:#e8a21a;--r:#c62828;--g:#1b7f50;--bg:#eef2fa;--c:#fff;--l:#dbe4f6;--m:#5b6785;--ib:#bac7e2;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0b1220;--c:#152038;--d:#e8eefc;--l:#26365c;--m:#9aa8c7;--n:#4f86f7;--ib:#33456e;--g:#35b377;--r:#ef5350}}
:root[data-theme=dark]{--bg:#0b1220;--c:#152038;--d:#e8eefc;--l:#26365c;--m:#9aa8c7;--n:#4f86f7;--ib:#33456e;--g:#35b377;--r:#ef5350}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;font:15px/1.45 system-ui,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--d);padding-bottom:calc(84px + env(safe-area-inset-bottom,0px))}
header{background:linear-gradient(135deg,#0a3281,#0e1f45 70%,#17408f);color:#fff;padding:18px 16px;display:flex;gap:14px;align-items:center;justify-content:center}
.hi{display:flex;gap:14px;align-items:center;width:100%;max-width:1100px}
.lg{width:64px;height:64px;border-radius:12px;background:#fff;padding:3px;flex:none;box-shadow:0 2px 10px #0006}
header small{opacity:.85;display:block}header h1{margin:2px 0;font-size:23px}
main{padding:14px;max-width:1100px;margin:auto}
h2{font-size:17px;margin:20px 4px 8px}
.c{background:var(--c);border-radius:16px;padding:14px;margin:8px 0;box-shadow:0 2px 8px #0e1f4518}
.g,.g3,.dg{display:grid;gap:10px}.g{grid-template-columns:repeat(auto-fit,minmax(150px,1fr))}.dg{grid-template-columns:repeat(auto-fill,minmax(210px,1fr))}.g3{grid-template-columns:repeat(auto-fill,minmax(300px,1fr))}
.s{background:var(--c);border-radius:16px;padding:14px;color:var(--m);font-size:13px;box-shadow:0 2px 8px #0e1f4518;border-top:4px solid var(--o)}
.s b{display:block;font-size:28px;color:var(--d)}
.dep{border:0;border-left:6px solid var(--l);text-align:left;font:inherit;color:inherit;margin:0;font-weight:600;cursor:pointer}
.dep small{display:block;font-weight:400;color:var(--m)}
input,select,textarea{width:100%;font:inherit;padding:11px;border:1px solid var(--ib);border-radius:10px;background:var(--c);color:var(--d);margin:4px 0 8px}
textarea{min-height:70px}label{font-weight:700;font-size:13px;color:var(--m)}
.btn{width:100%;border:0;border-radius:12px;padding:13px;font:inherit;font-weight:700;background:var(--n);color:#fff;margin:5px 0;cursor:pointer}
.btn.o{background:var(--o);color:#161616}.btn.w{background:var(--c);color:var(--n);border:1px solid var(--n)}.btn.x{background:var(--c);color:var(--r);border:1px solid var(--r)}
.yn,.row{display:flex;gap:7px;flex-wrap:wrap}.row>*{flex:1;min-width:0}
.yn{margin-top:8px}.yn button{flex:1;padding:10px 6px;border-radius:10px;border:1px solid var(--ib);background:var(--c);font:inherit;font-weight:700;color:var(--d);cursor:pointer}
.yn .Yes.on{background:var(--g);color:#fff}.yn .No.on{background:var(--r);color:#fff}.yn .NA.on{background:var(--m);color:#fff}.yn .Late.on{background:#a97800;color:#fff}
.bar{height:9px;background:var(--l);border-radius:6px;overflow:hidden;margin:4px 0 8px}.bar i{display:block;height:100%}
.tag{float:right;color:#fff;border-radius:12px;padding:2px 9px;font-size:12px;font-weight:700;margin-left:6px}
.t{display:flex;gap:10px;align-items:flex-start;padding:8px 0;border-bottom:1px solid var(--l)}.t input{width:22px;height:22px;margin:0;flex:none}.t span{flex:1}
.t.ok span{text-decoration:line-through;color:var(--m)}
.del{border:0;background:none;color:var(--r);font-size:16px;cursor:pointer}
details summary{font-weight:700;color:var(--n);cursor:pointer}
pre{white-space:pre-wrap;word-break:break-word;font:12px/1.5 ui-monospace,monospace;margin:0}
.wk{display:flex;gap:8px;align-items:center;justify-content:space-between}.wk .btn{width:auto;padding:9px 14px}
nav{position:fixed;bottom:0;left:0;right:0;display:flex;overflow-x:auto;background:var(--c);border-top:1px solid var(--l);padding-bottom:env(safe-area-inset-bottom,0px);box-shadow:0 -2px 10px #0e1f4518}
nav button{flex:1 0 auto;min-width:72px;border:0;background:none;font:inherit;font-size:12px;color:var(--m);padding:8px 6px;cursor:pointer}
nav button span{display:block;font-size:20px}nav button.on{color:var(--n);font-weight:800;box-shadow:inset 0 3px var(--o)}
#toast{position:fixed;left:50%;transform:translateX(-50%);bottom:96px;background:#0e1f45;color:#fff;padding:10px 16px;border-radius:20px;display:none;width:max-content;max-width:90%;z-index:9}
#cf{position:fixed;inset:0;background:#0009;display:none;align-items:center;justify-content:center;z-index:10;padding:20px}#cf div{background:var(--c);border-radius:16px;padding:18px;max-width:380px;width:100%}
@media print{header,nav,.np,#toast{display:none!important}}
</style></head><body>
<header><div class=hi><img class=lg alt="Bushulo MNCH logo" src="logo.png"><div><small id=fac></small><h1 id=ttl></h1><small id=sub></small></div></div></header>
<main id=app></main><nav id=nav></nav><div id=toast></div>
<div id=cf><div><p id=cm></p><div class=row><button class="btn w" onclick="$('cf').style.display='none'">Cancel</button><button class=btn onclick="$('cf').style.display='none';S.cf()">Confirm</button></div></div></div>
<script>
const $=i=>document.getElementById(i);
const p=n=>String(n).padStart(2,'0'),iso=d=>d.getFullYear()+'-'+p(d.getMonth()+1)+'-'+p(d.getDate()),today=()=>iso(new Date());
const addD=(s,n)=>{const d=new Date(s+'T00:00:00');d.setDate(d.getDate()+n);return iso(d)};
const mon=s=>addD(s,-((new Date(s+'T00:00:00').getDay()+6)%7));
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,6);
const avg=a=>a.length?a.reduce((x,y)=>x+y,0)/a.length:null,pc=v=>v==null?'–':Math.round(v*20)+'%';
const col=v=>v==null?'#8a94a8':v>=4?'var(--g)':v>=3?'#a97800':'var(--r)';
const G=['Floor clean','Surfaces and furniture wiped','Dustbins emptied and cleaned','Waste segregated correctly','Soap and water or hand rub available','Cleaning materials available','Cleaner using proper PPE'];
const TOIL=['Toilet and floor clean','No bad odour','Handwashing water and soap available','Dustbin emptied','Cleaner using proper PPE'];
const SPECIAL={'Toilets and bathrooms':TOIL,'Cafeteria-side toilet':TOIL,
'Wards: bed making':['Beds made properly','Clean linen used','Dirty linen removed safely'],
'Linen area':['Clean and dirty linen separated','Linen handled safely','Area clean','Cleaner using proper PPE'],
'Incinerator area':['Area clean','No scattered waste or sharps','Waste stored safely','Cleaner using proper PPE'],
'Corridor: Block 1':['Floor clean and dry','Walls and handrails clean','Dustbins emptied','Cleaner using proper PPE'],
'Corridor: Block 2':['Floor clean and dry','Walls and handrails clean','Dustbins emptied','Cleaner using proper PPE']};
const DEPS=['Emergency Department','Adult OPD','Card room','Labor and Delivery','Post-natal','NICU','Pediatric Ward','Gynecology Ward','Wards: bed making','Laboratory','Pharmacy','TMD','Linen area','Waiting areas','Offices','Corridor: Block 1','Corridor: Block 2','Toilets and bathrooms','Cafeteria-side toilet','Incinerator area'];
const SCH=[['08:00','Receive handover from night duty cleaner'],['08:15','Supervise bed making in wards'],['08:45','Move to linen area and note problems'],['09:00','Linen handling; Card room, Adult OPD, cafeteria toilet, offices, TMD, incinerator, lab'],['10:00','Corridors: Block 2, Post-natal, Block 1'],['10:30','Tea break'],['11:00','Confirm cleaners are back; general cleaning and dustbins'],['11:30','Follow-up rounds'],['13:00','Lunch'],['14:00','Confirm staff availability; check Adult OPD lunchtime cleaning'],['14:30','Office work and next week plan'],['15:30','Prepare for final round'],['16:00','Final check of all work areas']];
const MOM=['Before touching a patient','Before a clean or aseptic procedure','After body fluid exposure','After touching a patient','After touching patient surroundings'],CAT=['Nurse','Doctor','Cleaner','Lab staff','Other'];
const SITE=['None suspected','Surgical site infection','Urinary tract (CAUTI)','Bloodstream (CLABSI)','Pneumonia (VAP)','Neonatal sepsis','Other'];
const HQ=['Fever above 38 °C or new signs of infection','Symptoms started 48 hours or more after admission','Surgery in the last 30 days','Invasive device in place (catheter, line, ventilator)','Device in place for more than 2 days','Culture or lab test sent','Antibiotics started for the new infection','Isolation precautions applied','Hand hygiene observed during care'];
const ST=['Present','Late','Absent','Leave'],STC={Present:'Yes',Late:'Late',Absent:'No',Leave:'NA'};
const KEY='ipc2';let db={};
try{db=JSON.parse(localStorage.getItem(KEY))||{}}catch{}
function init(){db.fac=db.fac||'Bushulo MNCH Specialty Center';db.au=(db.au||[]).filter(x=>!x.d);db.ac=(db.ac||[]).filter(x=>!x.d);db.list=db.list||[...DEPS];db.tick=db.tick||{};db.draft=db.draft||{};db.aud=db.aud||'';db.wk=db.wk||{};db.lv=db.lv||{ann:16,sick:30,list:[]};db.hh=db.hh||[];db.hai=db.hai||[];db.cl=db.cl||[];db.att=db.att||{};db.seen=db.seen||{}}
init();
let warned=0;const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(db))}catch{if(!warned++)alertT('Storage is unavailable. Records will be lost on closing.')}};
let tt;function alertT(m){const e=$('toast');e.textContent=m;e.style.display='block';clearTimeout(tt);tt=setTimeout(()=>e.style.display='none',3000)}
const newI=()=>({date:today(),ward:db.list[0],code:'',age:'Adult',sex:'Female',site:SITE[1],dev:'None',adm:'',on:'',a:{},out:'Under treatment',note:''});
const S={tab:'home',dep:null,date:today(),per:1,end:today(),wk:today(),ad:today(),h:{date:today(),dep:db.list[0],cat:CAT[0],mo:0},i:newI(),cf:null};
const slot=()=>new Date().getHours()<12?'am':'pm';
const items=d=>SPECIAL[d]||G;
const rec=(d,dt)=>db.au.filter(a=>a.dep===d&&a.date===dt&&a.lvl==='Daily').sort((a,b)=>b.ts-a.ts)[0];
const late=x=>x.st!=='Verified'&&x.st!=='Completed'&&x.dl&&x.dl<today();
const opts=(a,v)=>a.map(x=>`<option ${x===v?'selected':''}>${esc(x)}</option>`).join('');
const okc=l=>l.filter(x=>x.r!=='Missed').length,rt=l=>l.length?Math.round(okc(l)/l.length*100)+'%':'–';
function confirmx(m,f){S.cf=f;$('cm').textContent=m;$('cf').style.display='flex'}
const attl=(d,k,v)=>db.cl.filter(c=>((db.att[d]||{})[c]||{})[k]===v);
const here=(d,k)=>attl(d,k,'Present').length+attl(d,k,'Late').length;
function home(){const t=today(),r=db.list.map(d=>rec(d,t)).filter(Boolean),open=db.ac.filter(x=>x.st!=='Verified'),tk=db.tick[t]||[],f=addD(t,-29),h=db.hh.filter(x=>x.date>=f),sl=slot();
return `<div class=c style="border-left:6px solid var(--o)"><b>${sl==='am'?'Morning':'Afternoon'} report is ready</b><button class="btn o" onclick="S.end=today();S.per='${sl}';go('report')">Open and copy report</button></div>
<div class=g><div class=s>Cleaners present<b>${here(t,sl)}/${db.cl.length}</b></div><div class=s>Audited today<b>${r.length}/${db.list.length}</b></div><div class=s>Today’s score<b style="color:${col(avg(r.map(a=>a.sc)))}">${pc(avg(r.map(a=>a.sc)))}</b></div><div class=s>Open gaps<b>${open.length}</b></div><div class=s>Overdue<b style="color:var(--r)">${db.ac.filter(late).length}</b></div><div class=s>Hand hygiene (30 days)<b>${rt(h)}</b></div><div class=s>HAI cases (30 days)<b>${db.hai.filter(x=>x.date>=f).length}</b></div></div>
<button class="btn o" onclick="go('audit')">Start department audit</button>
<h2>Today’s schedule (${tk.length}/${SCH.length})</h2><div class=c>${SCH.map((s,i)=>`<label class="t ${tk.includes(i)?'ok':''}"><input type=checkbox ${tk.includes(i)?'checked':''} onchange="tick(${i})"><span><b>${s[0]}</b> ${s[1]}</span></label>`).join('')}</div>`}
function tick(i){const t=today(),a=db.tick[t]||[];db.tick[t]=a.includes(i)?a.filter(x=>x!==i):[...a,i];save();draw()}
const dkey=()=>S.date+'|'+S.dep;
function draft(){const r=rec(S.dep,S.date);return db.draft[dkey()]||(r?{a:{...r.a},cl:r.cl||'',note:r.note,resp:r.resp,dl:r.dl,act:r.act,aud:r.aud}:{a:{},cl:'',note:'',resp:'',dl:addD(S.date,1),act:'',aud:db.aud})}
function set(k,v){const d=draft();d[k]=v;db.draft[dkey()]=d;save()}
function audit(){if(!S.dep)return `<label>Audit date</label><input type=date value="${S.date}" max="${today()}" onchange="S.date=this.value||today();draw()"><div class=dg>${db.list.map((d,i)=>{const r=rec(d,S.date);return `<button class="c dep" style="border-color:${r?col(r.sc):'var(--l)'}" onclick="openD(${i})">${esc(d)}<small>${r?'✔ '+pc(r.sc):db.draft[S.date+'|'+d]?'Draft':'Not audited'}</small></button>`}).join('')}</div>`;
const d=draft(),it=items(S.dep),n=it.filter(q=>d.a[q]).length;
return `<button class="btn w" onclick="S.dep=null;draw()">← All departments</button><h2>${esc(S.dep)} • ${S.date}</h2><div class=row><div><label>Supervisor</label><input value="${esc(d.aud)}" oninput="set('aud',this.value)" placeholder="Your name"></div><div><label>Cleaner on duty</label><input list=cln value="${esc(d.cl)}" oninput="set('cl',this.value)" placeholder="Cleaner name"><datalist id=cln>${db.cl.map(c=>`<option value="${esc(c)}">`).join('')}</datalist></div></div>
<b>${n}/${it.length} answered</b><div class=bar><i style="width:${n/it.length*100}%;background:var(--o)"></i></div>
<div class=g3>${it.map((q,i)=>`<div class=c>${esc(q)}<div class=yn>${['Yes','No','N/A'].map(v=>`<button class="${v.replace('/','')} ${d.a[q]===v?'on':''}" onclick="ans(${i},'${v}')">${v}</button>`).join('')}</div></div>`).join('')}</div>
<label>Problems observed</label><textarea oninput="set('note',this.value)">${esc(d.note)}</textarea><label>Action to be taken</label><textarea oninput="set('act',this.value)">${esc(d.act)}</textarea><div class=row><div><label>Responsible person</label><input value="${esc(d.resp)}" oninput="set('resp',this.value)"></div><div><label>Follow-up date</label><input type=date value="${d.dl||''}" onchange="set('dl',this.value)"></div></div><button class="btn o" onclick="saveAud()">Save audit</button><small>Do not enter patient names.</small>`}
function openD(i){S.dep=db.list[i];draw();scrollTo(0,0)}
function ans(i,v){const d=draft(),q=items(S.dep)[i];d.a[q]=v;set('a',d.a);draw()}
function saveAud(){const d=draft(),it=items(S.dep),left=it.filter(q=>!d.a[q]).length;if(!d.aud.trim())return alertT('Enter the supervisor name');if(left)return alertT(left+' item(s) not answered');
const y=it.filter(q=>d.a[q]==='Yes').length,no=it.filter(q=>d.a[q]==='No');if(!(y+no.length))return alertT('All items are N/A. Answer at least one Yes or No');
const old=rec(S.dep,S.date),id=old?old.id:uid(),sc=y/(y+no.length)*5;
const r={id,ts:Date.now(),lvl:'Daily',dep:S.dep,date:S.date,aud:d.aud.trim(),cl:d.cl,a:d.a,sc,auto:sc,posN:y,gapN:no.length,gaps:no,note:d.note,act:d.act,resp:d.resp,dl:d.dl,pos:old?old.pos||'':'',st:'Open'};
db.au=db.au.filter(a=>a.id!==id).concat(r);
db.ac=db.ac.filter(x=>x.src!==id||x.st!=='Not Started'||no.includes(x.prob));
no.forEach(q=>{let x=db.ac.find(c=>c.src===id&&c.prob===q);if(!x){x={id:uid(),src:id,prob:q,dep:S.dep,date:S.date,st:'Not Started'};db.ac.push(x)}else if(x.st!=='Not Started')x.st='In Progress';x.act=d.act||'Correct and re-check';x.resp=d.resp;x.dl=d.dl;x.pr=/soap|water|sharps|handwashing/i.test(q)?'Critical':'Medium'});
db.aud=r.aud;delete db.draft[dkey()];S.dep=null;save();draw();scrollTo(0,0);alertT('Saved: '+r.dep+' '+pc(sc))}
function attv(){const d=S.ad,A=db.att[d]||{},n=db.cl.length;
return `<label>Date</label><input type=date value="${d}" max="${today()}" onchange="S.ad=this.value||today();draw()">
<div class=g><div class=s>Morning present<b>${here(d,'am')}/${n}</b></div><div class=s>Afternoon present<b>${here(d,'pm')}/${n}</b></div><div class=s>Absent (morning)<b style="color:var(--r)">${attl(d,'am','Absent').length}</b></div></div>
<details class=c ${n?'':'open'}><summary>Cleaners (${n})</summary><label>Paste names, one per line</label><textarea id=cn placeholder="Name 1&#10;Name 2&#10;Name 3"></textarea><button class=btn onclick="addCl()">Add names</button>${db.cl.map((c,i)=>`<div class="t row"><span>${esc(c)}</span><button class="btn x" style="flex:0 0 90px;padding:6px" onclick="delCl(${i})">Remove</button></div>`).join('')}</details>
<div class=row><button class="btn w" onclick="allP('am')">All present: morning</button><button class="btn w" onclick="allP('pm')">All present: afternoon</button></div>
<div class=g3>${db.cl.map((c,i)=>`<div class=c><b>${esc(c)}</b>${['am','pm'].map(k=>`<div><small>${k==='am'?'Morning':'Afternoon'}</small><div class=yn>${ST.map(v=>`<button class="${STC[v]} ${(A[c]||{})[k]===v?'on':''}" onclick="mark(${i},'${k}','${v}')">${v}</button>`).join('')}</div></div>`).join('')}</div>`).join('')||'<div class=c>Add the cleaner names above to start.</div>'}</div>`}
function mark(i,k,v){const c=db.cl[i],A=(db.att[S.ad]=db.att[S.ad]||{}),o=(A[c]=A[c]||{});o[k]=o[k]===v?'':v;save();draw()}
function allP(k){const A=(db.att[S.ad]=db.att[S.ad]||{});db.cl.forEach(c=>{(A[c]=A[c]||{})[k]='Present'});save();draw()}
function addCl(){const a=$('cn').value.split('\n').map(s=>s.trim()).filter((s,i,r)=>s&&!db.cl.includes(s)&&r.indexOf(s)===i);if(!a.length)return alertT('Enter new names');db.cl.push(...a);save();draw();alertT(a.length+' cleaner(s) added')}
function delCl(i){confirmx('Remove '+db.cl[i]+'? Past attendance stays.',()=>{db.cl.splice(i,1);save();draw()})}
function work(){const m=mon(S.wk),w=db.wk[m]||{},D=['Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
return `<div class="wk c"><button class="btn w" onclick="S.wk=addD('${m}',-7);draw()">← Prev</button><b>Week of ${m}</b><button class="btn w" onclick="S.wk=addD('${m}',7);draw()">Next →</button></div>
<div class=row><button class=btn onclick="loadSch('${m}')">Load default daily schedule</button><button class="btn w" onclick="copyWk('${m}')">Copy last week</button></div>
<div class=g3>${D.map((n,i)=>{const l=w[i]||[];return `<div class=c><b>${n}</b> <small>${addD(m,i)} • ${l.filter(t=>t.x).length}/${l.length} done</small>${l.map((t,j)=>`<label class="t ${t.x?'ok':''}"><input type=checkbox ${t.x?'checked':''} onchange="wt('${m}',${i},${j})"><span><b>${esc(t.h)}</b> ${esc(t.t)}</span><button class=del onclick="event.preventDefault();wd('${m}',${i},${j})">✕</button></label>`).join('')}<div class=row style="margin-top:8px"><input type=time id=wh${i} style="flex:0 0 105px"><input id=wt${i} placeholder="Task"><button class=btn style="flex:0 0 46px" onclick="wa('${m}',${i})">+</button></div></div>`}).join('')}</div>`}
const wdays=m=>(db.wk[m]=db.wk[m]||{});
function wa(m,i){const h=$('wh'+i).value,t=$('wt'+i).value.trim();if(!t)return alertT('Enter a task');const w=wdays(m);(w[i]=w[i]||[]).push({h,t,x:0});w[i].sort((a,b)=>a.h<b.h?-1:1);save();draw()}
function wt(m,i,j){const t=wdays(m)[i][j];t.x=t.x?0:1;save();draw()}
function wd(m,i,j){wdays(m)[i].splice(j,1);save();draw()}
function loadSch(m){const w=wdays(m);for(let i=0;i<5;i++)w[i]=SCH.map(s=>({h:s[0],t:s[1],x:0}));save();draw()}
function copyWk(m){const o=db.wk[addD(m,-7)];if(!o)return alertT('No schedule last week');const w=wdays(m);Object.keys(o).forEach(k=>w[k]=o[k].map(t=>({h:t.h,t:t.t,x:0})));save();draw()}
const lvd=(f,t)=>{let n=0;for(let d=f;d<=t;d=addD(d,1))if(new Date(d+'T00:00:00').getDay()!==0)n++;return n};
function leave(){const L=db.lv,u=k=>L.list.filter(x=>x.k===k).reduce((a,x)=>a+x.n,0),cd=(k,nm,tot)=>`<div class=s>${nm}<b>${tot-u(k)} days left</b>Used ${u(k)} of ${tot}<div class=bar><i style="width:${Math.min(100,u(k)/(tot||1)*100)}%;background:${u(k)>tot?'var(--r)':'var(--o)'}"></i></div></div>`;
return `<div class=g>${cd('Annual','Annual leave',L.ann)}${cd('Sick','Sick leave',L.sick)}</div>
<h2>Record leave</h2><div class=c><div class=row><div><label>Type</label><select id=lk><option>Annual</option><option>Sick</option></select></div><div><label>From</label><input type=date id=lf value="${today()}"></div><div><label>To</label><input type=date id=lt value="${today()}"></div></div><label>Note</label><input id=ln placeholder="Optional"><button class="btn o" onclick="addL()">Add leave (Sundays not counted)</button></div>
<details class=c><summary>Yearly entitlement</summary><div class=row><div><label>Annual days</label><input type=number min=0 value="${L.ann}" onchange="db.lv.ann=+this.value||0;save();draw()"></div><div><label>Sick days</label><input type=number min=0 value="${L.sick}" onchange="db.lv.sick=+this.value||0;save();draw()"></div></div></details>
<h2>History</h2>${L.list.slice().sort((a,b)=>a.f<b.f?1:-1).map(x=>`<div class=c><span class=tag style="background:${x.k==='Sick'?'var(--r)':'var(--g)'}">${x.k}</span><b>${x.n} day(s)</b><br><small>${x.f} to ${x.t} ${esc(x.note)}</small> <button class=del onclick="delL('${x.id}')">Remove</button></div>`).join('')||'<div class=c>No leave recorded.</div>'}`}
function addL(){const f=$('lf').value,t=$('lt').value;if(!f||!t||t<f)return alertT('Check the dates');db.lv.list.push({id:uid(),k:$('lk').value,f,t,n:lvd(f,t),note:$('ln').value.trim()});save();draw();alertT('Leave added')}
function delL(id){db.lv.list=db.lv.list.filter(x=>x.id!==id);save();draw()}
function hhv(){const f=addD(today(),-29),a=db.hh.filter(x=>x.date>=f),H=S.h,bar=(n,l)=>`<div>${esc(n)} <b>${rt(l)}</b> <small>(${l.length})</small><div class=bar><i style="width:${l.length?okc(l)/l.length*100:0}%;background:${l.length&&okc(l)/l.length>=.8?'var(--g)':'var(--r)'}"></i></div></div>`;
return `<div class=g><div class=s>Compliance (30 days)<b style="color:${a.length&&okc(a)/a.length>=.8?'var(--g)':'var(--r)'}">${rt(a)}</b>Target 80%</div><div class=s>Observations<b>${a.length}</b></div><div class=s>Missed<b>${a.filter(x=>x.r==='Missed').length}</b></div></div>
<h2>Record an observation</h2><div class=c><div class=row><div><label>Date</label><input type=date value="${H.date}" max="${today()}" onchange="S.h.date=this.value||today()"></div><div><label>Department</label><select onchange="S.h.dep=this.value">${opts(db.list,H.dep)}</select></div></div><div class=row><div><label>Staff category</label><select onchange="S.h.cat=this.value">${opts(CAT,H.cat)}</select></div><div><label>WHO moment</label><select onchange="S.h.mo=+this.value">${MOM.map((m,i)=>`<option value=${i} ${i===H.mo?'selected':''}>${i+1}. ${m}</option>`).join('')}</select></div></div><div class=row><button class=btn onclick="hhAdd('Rub')">Hand rub</button><button class=btn onclick="hhAdd('Wash')">Hand wash</button><button class="btn x" onclick="hhAdd('Missed')">Missed</button></div></div>
<div class=g3><div class=c><b>By WHO moment</b>${MOM.map((m,i)=>bar((i+1)+'. '+m,a.filter(x=>x.mo===i))).join('')}</div><div class=c><b>By staff category</b>${CAT.map(k=>bar(k,a.filter(x=>x.cat===k))).join('')}</div><div class=c><b>By department</b>${[...new Set(a.map(x=>x.dep))].map(k=>bar(k,a.filter(x=>x.dep===k))).join('')||'No data yet.'}</div></div>
<h2>Recent</h2>${db.hh.slice(-8).reverse().map(x=>`<div class=c><b>${x.r}</b> • ${esc(x.cat)} • ${esc(x.dep)}<br><small>${x.date} • ${MOM[x.mo]}</small><button class=del style="float:right" onclick="hhDel('${x.id}')">✕</button></div>`).join('')}`}
function hhAdd(r){db.hh.push({id:uid(),...S.h,r});save();draw();alertT(r+' recorded')}
function hhDel(id){db.hh=db.hh.filter(x=>x.id!==id);save();draw()}
const si=(k,v)=>{S.i[k]=v};
function hai(){const I=S.i,f=addD(today(),-29),a=db.hai.filter(x=>x.date>=f),inp=(l,k,t='text',ph='')=>`<div><label>${l}</label><input type=${t} value="${esc(I[k])}" placeholder="${ph}" onchange="si('${k}',this.value)"></div>`,sel=(l,k,o)=>`<div><label>${l}</label><select onchange="si('${k}',this.value)">${opts(o,I[k])}</select></div>`;
return `<div class=g><div class=s>Cases (30 days)<b>${a.length}</b></div><div class=s>Probable HAI<b style="color:var(--r)">${a.filter(x=>x.pr).length}</b></div><div class=s>Device-related<b>${a.filter(x=>x.dev!=='None').length}</b></div></div>
<h2>New case form</h2><div class=c><small>Use a patient code or MRN only. Never enter patient names.</small><div class=row>${inp('Date reported','date','date')}${sel('Ward','ward',db.list)}${inp('Patient code','code','text','e.g. P-0231')}</div><div class=row>${sel('Age group','age',['Neonate','Child','Adult','Elderly'])}${sel('Sex','sex',['Female','Male'])}${sel('Suspected infection','site',SITE)}${sel('Device','dev',['None','Urinary catheter','Central line','Ventilator','IV cannula'])}</div><div class=row>${inp('Admission date','adm','date')}${inp('Symptom onset date','on','date')}${sel('Outcome','out',['Under treatment','Recovered','Referred','Died'])}</div></div>
<div class=g3>${HQ.map((q,i)=>`<div class=c>${esc(q)}<div class=yn>${['Yes','No'].map(v=>`<button class="${v} ${I.a[i]===v?'on':''}" onclick="S.i.a[${i}]='${v}';draw()">${v}</button>`).join('')}</div></div>`).join('')}</div>
<label>Notes</label><textarea onchange="si('note',this.value)">${esc(I.note)}</textarea><button class="btn o" onclick="saveH()">Save case</button>
<h2>Cases</h2>${db.hai.slice().reverse().map(x=>`<div class=c><span class=tag style="background:${x.pr?'var(--r)':'#b35c00'}">${x.pr?'Probable HAI':'Suspected'}</span><b>${esc(x.site)}</b> • ${esc(x.ward)}<br><small>${x.date} • ${esc(x.code)} • ${esc(x.age)} • Device: ${esc(x.dev)} • ${esc(x.out)}</small><button class=del style="float:right" onclick="delH('${x.id}')">✕</button></div>`).join('')||'<div class=c>No cases recorded.</div>'}`}
function saveH(){const I=S.i;if(!I.code.trim())return alertT('Enter a patient code');if(I.site==='None suspected')return alertT('Choose the suspected infection');if(HQ.some((q,i)=>!I.a[i]))return alertT('Answer all questions');
db.hai.push({...I,id:uid(),code:I.code.trim(),pr:I.a[0]==='Yes'&&I.a[1]==='Yes'});save();S.i=newI();draw();scrollTo(0,0);alertT('Case saved')}
function delH(id){confirmx('Remove this case?',()=>{db.hai=db.hai.filter(x=>x.id!==id);save();draw()})}
function gaps(){const open=db.ac.filter(x=>x.st!=='Verified').sort((a,b)=>late(b)-late(a)||(b.pr==='Critical')-(a.pr==='Critical')),done=db.ac.filter(x=>x.st==='Verified');
const card=x=>`<div class=c>${x.pr==='Critical'?'<span class=tag style="background:var(--r)">Critical</span>':''}${late(x)?'<span class=tag style="background:#b35c00">Overdue</span>':''}<b>${esc(x.prob)}</b><br>${esc(x.dep)}<br><small>Found ${x.date} • Due ${x.dl||'–'} • ${esc(x.resp||'No responsible person')}<br>Action: ${esc(x.act)}</small><label><br>Status</label><select onchange="setSt('${x.id}',this.value)">${opts(['Not Started','In Progress','Completed','Verified'],x.st)}</select></div>`;
return `<div class=g3>${open.map(card).join('')||'<div class=c>No open gaps. Items answered “No” in an audit appear here.</div>'}</div>`+(done.length?`<details class=c><summary>Verified (${done.length})</summary>${done.map(card).join('')}</details>`:'')}
function setSt(id,v){const x=db.ac.find(a=>a.id===id);x.st=v;x.vd=v==='Verified'?today():'';save();draw()}
function text(){const f=addD(S.end,1-S.per),a=db.au.filter(x=>x.date>=f&&x.date<=S.end&&x.sc!=null),ids=a.map(x=>x.id),g=db.ac.filter(x=>x.st!=='Verified'||ids.includes(x.src));
let t=db.fac+'\nIPC CLEANING SUPERVISION REPORT\n'+(S.per==1?'Date: '+S.end:'Period: '+f+' to '+S.end)+'\n\nOverall score: '+pc(avg(a.map(x=>x.sc)))+'\nAudits done: '+a.length+'\n\nDEPARTMENT SCORES';
const names=[...new Set(a.map(x=>x.dep))];names.forEach(n=>{const l=a.filter(x=>x.dep===n);t+='\n• '+n+': '+pc(avg(l.map(x=>x.sc)))});if(!names.length)t+='\nNo audits in this period.';
t+='\n\nFINDINGS';let any=0;a.sort((x,y)=>x.date<y.date?-1:1).forEach(x=>{if(!x.gaps.length&&!x.note)return;any=1;t+='\n'+x.date+' '+x.dep+(x.cl?' (cleaner: '+x.cl+')':'');x.gaps.forEach(q=>t+='\n  - Gap: '+q);if(x.note)t+='\n  - Observed: '+x.note;if(x.act)t+='\n  - Action: '+x.act});if(!any)t+='\nNone recorded.';
const hl=db.hh.filter(x=>x.date>=f&&x.date<=S.end),hc=db.hai.filter(x=>x.date>=f&&x.date<=S.end);
t+='\n\nHAND HYGIENE: '+(hl.length?rt(hl)+' ('+hl.length+' observations)':'No observations')+'\nHAI CASES: '+hc.length+' ('+hc.filter(x=>x.pr).length+' probable)';
t+='\n\nOPEN GAPS (all dates)';const op=g.filter(x=>x.st!=='Verified');op.forEach(x=>t+='\n• '+x.dep+': '+x.prob+' ['+x.st+', due '+(x.dl||'–')+']');if(!op.length)t+='\nNone.';
if(S.per==1){const m=db.list.filter(n=>!names.includes(n));t+='\n\nNOT AUDITED: '+(m.join(', ')||'None')}
return t+'\n\nPrepared by: '+(db.aud||'________')+'\nSignature: ________'}
function plan(d){const l=(db.wk[mon(d)]||{})[(new Date(d+'T00:00:00').getDay()+6)%7];if(l&&l.length)return l;const k=db.tick[d]||[];return SCH.map((s,i)=>({h:s[0],t:s[1],x:k.includes(i)?1:0}))}
function attTxt(d,k){const n=db.cl.length;if(!n)return 'No cleaners registered.';const un=db.cl.filter(c=>!((db.att[d]||{})[c]||{})[k]);let t='Present: '+here(d,k)+'/'+n;
[['Late','Late'],['Absent','Absent'],['Leave','On leave']].forEach(([v,l])=>{const a=attl(d,k,v);if(a.length)t+='\n'+l+': '+a.join(', ')});if(un.length)t+='\nNot marked: '+un.join(', ');return t}
const openG=()=>db.ac.filter(x=>x.st!=='Verified').map(x=>'• '+x.dep+': '+x.prob+(late(x)?' [OVERDUE]':'')).join('\n');
function amText(){const d=S.end;return db.fac+'\nMORNING REPORT\nDate: '+d+'\n\nCLEANER ATTENDANCE (morning)\n'+attTxt(d,'am')+'\n\nPLAN FOR TODAY\n'+plan(d).map(x=>'• '+x.h+' '+x.t).join('\n')+'\n\nOPEN GAPS TO FOLLOW UP\n'+(openG()||'None')+'\n\nPrepared by: '+(db.aud||'________')}
function pmText(){const d=S.end,a=db.au.filter(x=>x.date===d&&x.sc!=null),pl=plan(d),hl=db.hh.filter(x=>x.date===d),hc=db.hai.filter(x=>x.date===d),nm=db.list.filter(n=>!a.some(x=>x.dep===n));
return db.fac+'\nAFTERNOON REPORT\nDate: '+d+'\n\nCLEANER ATTENDANCE (afternoon)\n'+attTxt(d,'pm')+'\n\nAUDITS TODAY: '+a.length+'/'+db.list.length+'   Overall: '+pc(avg(a.map(x=>x.sc)))+'\n'+(a.map(x=>'• '+x.dep+': '+pc(x.sc)+(x.gaps.length?' (gaps: '+x.gaps.join('; ')+')':'')).join('\n')||'No audits today.')+'\n\nNOT AUDITED: '+(nm.join(', ')||'None')+'\n\nSCHEDULE: '+pl.filter(x=>x.x).length+'/'+pl.length+' tasks done\nHAND HYGIENE: '+(hl.length?rt(hl)+' ('+hl.length+' observations)':'No observations')+'\nHAI CASES: '+hc.length+'\n\nOPEN GAPS:\n'+(openG()||'None')+'\n\nPrepared by: '+(db.aud||'________')+'\nSignature: ________'}
const txt=()=>S.per==='am'?amText():S.per==='pm'?pmText():text();
function report(){return `<div class=np><div class=row>${[['am','Morning'],['pm','Afternoon'],[1,'Daily'],[7,'Weekly'],[30,'Monthly']].map(([n,l])=>`<button class="btn ${S.per==n?'':'w'}" onclick="S.per='${n}';draw()">${l}</button>`).join('')}</div><label>Report date</label><input type=date value="${S.end}" onchange="S.end=this.value||today();draw()"></div><div class=c><pre id=rt>${esc(txt())}</pre></div><button class="btn o np" onclick="copy($('rt').textContent)">Copy report</button>`}
async function copy(t){try{await navigator.clipboard.writeText(t);alertT('Copied. Paste it in Telegram or Word.')}catch{alertT('Press and hold the text to copy')}}
function setup(){return `<div class=c><label>Facility name</label><input value="${esc(db.fac)}" onchange="db.fac=this.value.trim()||db.fac;save();draw()"><label>Supervisor name</label><input value="${esc(db.aud)}" onchange="db.aud=this.value.trim();save()"></div>
<details class=c><summary>Departments (${db.list.length})</summary><input id=nd placeholder="New department"><button class=btn onclick="addDep()">Add</button>${db.list.map((d,i)=>`<div class="t row"><span>${esc(d)}</span><button class="btn x" style="flex:0 0 90px;padding:6px" onclick="delDep(${i})">Remove</button></div>`).join('')}</details>
<details class=c><summary>Backup and restore</summary><button class=btn onclick="$('bk').value=JSON.stringify(db);copy($('bk').value)">Copy backup</button><textarea id=bk placeholder="Paste a backup here to restore"></textarea><button class="btn x" onclick="restore()">Restore</button></details>
<small>Records stay on this device only. Back up every week.</small>`}
function addDep(){const n=$('nd').value.trim();if(!n||db.list.includes(n))return alertT('Enter a new name');db.list.push(n);save();draw()}
function delDep(i){confirmx('Remove '+db.list[i]+'? Saved records stay.',()=>{db.list.splice(i,1);save();draw()})}
function restore(){let o;try{o=JSON.parse($('bk').value)}catch{return alertT('Invalid backup text')}if(!o||!Array.isArray(o.au)||!Array.isArray(o.ac))return alertT('This is not a backup of this app');confirmx('Replace all current records?',()=>{db=o;init();save();draw();alertT('Restored')})}
const T={home:['🏠','Home','Today at a glance'],audit:['✅','Audit','Daily cleaner supervision'],att:['🧑‍🤝‍🧑','Attendance','Cleaner attendance'],work:['🗓️','Workplace','Weekly schedule dashboard'],leave:['🌴','Leave','Annual and sick leave'],hh:['🧼','Hand Hygiene','WHO 5 moments compliance'],hai:['🦠','HAI','Hospital-acquired infection data'],gaps:['⚠️','Gaps','Follow-up of problems'],report:['📄','Report','Morning, afternoon and periodic reports'],setup:['⚙️','Settings','Facility and departments']};
const PG={home,audit,att:attv,work,leave,hh:hhv,hai,gaps,report,setup};
function draw(){const y=scrollY;$('fac').textContent=db.fac;$('ttl').textContent=S.tab==='home'?'IPC Cleaning Supervision':T[S.tab][1];$('sub').textContent=T[S.tab][2]+' • '+new Date().toDateString();
$('app').innerHTML=PG[S.tab]();$('nav').innerHTML=Object.entries(T).map(([k,v])=>`<button class="${k===S.tab?'on':''}" onclick="go('${k}')"><span>${v[0]}</span>${v[1]}</button>`).join('');scrollTo(0,y)}
function go(t){if(t===S.tab&&t==='audit')S.dep=null;if(t==='audit'&&S.tab!=='audit')S.date=today();if(t==='report'&&S.tab!=='report')S.end=today();if(t==='att'&&S.tab!=='att')S.ad=today();S.tab=t;draw();scrollTo(0,0)}
{const k=today()+slot();if(!db.seen[k]){db.seen[k]=1;save();S.tab='report';S.per=slot();setTimeout(()=>alertT((slot()==='am'?'Morning':'Afternoon')+' report is ready to copy'),400)}}
draw();
</script></body></html>