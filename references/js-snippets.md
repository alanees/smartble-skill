# Tested JavaScript snippets (paste into `javascript_tool`)

All snippets assume the page is already loaded.

## 1. Teacher ID map (assignments list, `?per_page=100`)
```js
const m={}; document.querySelectorAll('[data-teacher-id][data-teacher-name]')
  .forEach(b=>m[b.dataset.teacherId]=b.dataset.teacherName); m
```

## 2. Select chips and assign (teacher-assignments/<id>/)
`spec` = list of `[gradeWord, [section numbers], siteSubject]`. Submits only if every chip was found and free.
```js
const spec=[["رابع",[1,2,3,4],"الرياضيات"],["خامس",[1],"نشاط"]];
const norm=s=>s.replace(/\s+/g,'').replace('حامس','خامس').replace('أول','اول');
const want=new Set(); spec.forEach(([g,n,s])=>n.forEach(x=>want.add(norm(g+x)+'|'+s)));
const total=want.size, bad=[]; let sel=0;
document.querySelectorAll('td.ta-classroom-col').forEach(td=>{const c=norm(td.textContent);
  td.parentElement.querySelectorAll('button.ta-course-btn').forEach(b=>{
    const k=c+'|'+b.childNodes[0].textContent.trim();
    if(want.has(k)){want.delete(k); if(b.classList.contains('is-free')){b.click();sel++} else bad.push(k+' '+b.className)}})});
const ok=bad.length===0&&want.size===0;
if(ok) setTimeout(()=>document.getElementById('btn-assign').click(),100);
({teacher:(document.body.innerText.match(/إسنادات المعلم — [^\n]*/)||[''])[0], total, sel, ok, bad, missing:[...want]})
```
After ~3 s check: `document.body.innerText.match(/تم الإسناد[^\n]*|الحصص المسندة:\s*\d+/g)`.

Batch pattern per teacher in `browser_batch`: `navigate` → `javascript_tool` (above) → `computer wait 3`.

## 2b. Diff current assignments vs a PDF spec (print-teacher-assignments page)
`P` maps the site's full teacher name → spec list `[grade, [sections], subject]` (same format as §2).
```js
const norm=s=>s.replace(/\s+/g,'').replace('حامس','خامس').replace('أول','اول');
const cur={}; [...document.querySelectorAll('tr')].forEach(tr=>{const c=tr.cells; if(!c||c.length<5) return;
  const n=c[1].innerText.trim(); if(n==='المعلم') return;
  cur[n]=(c[2].innerText.match(/\[[^\]]+\]/g)||[]).map(x=>{const [s,cl]=x.slice(1,-1).split(' - '); return norm(cl)+'|'+s.trim();}).sort();});
const P={/* 'teacher full name': [["رابع",[1,2],"الرياضيات"], ...] */};
const exp=s=>s.flatMap(([g,n,sub])=>n.map(x=>norm(g+x)+'|'+sub)).sort();
const owner={}; Object.entries(P).forEach(([t,s])=>exp(s).forEach(k=>(owner[k]=owner[k]||[]).push(t)));
const diff={}; for(const t of Object.keys(cur)){ if(!P[t]){ if(cur[t].length) diff[t]='NOT IN PDF'; continue; }
  const w=exp(P[t]), h=cur[t], add=w.filter(x=>!h.includes(x)), rem=h.filter(x=>!w.includes(x)); if(add.length||rem.length) diff[t]={add,rem}; }
({diff, dupInPdf:Object.entries(owner).filter(([k,v])=>v.length>1), notInPdf:[...new Set(Object.values(cur).flat())].filter(k=>!owner[k])})
```

## 2c. Grade rule check (e.g. نشاط teacher must teach another subject in the same grade)
```js
const grade=cl=>cl.replace(/\s+/g,'').replace('حامس','خامس').replace(/\d+$/,'');
const T={}; [...document.querySelectorAll('tr')].forEach(tr=>{const c=tr.cells; if(!c||c.length<5) return; const n=c[1].innerText.trim(); if(n==='المعلم') return;
  T[n]=(c[2].innerText.match(/\[[^\]]+\]/g)||[]).map(x=>{const [s,cl]=x.slice(1,-1).split(' - '); return {s:s.trim(), cl, g:grade(cl)};});});
Object.entries(T).flatMap(([t,v])=>{const g=new Set(v.filter(i=>i.s!=='نشاط').map(i=>i.g)); return v.filter(i=>i.s==='نشاط'&&!g.has(i.g)).map(i=>t+' → نشاط '+i.cl);})
```

## 2d. Remove chips from one teacher (teacher-assignments/<id>/)
`K` = `class|subject` keys (class without spaces). Guards: teacher name and table name in the page. Batch per teacher: `navigate` → this → `wait 3`.
```js
const N='TEACHER NAME PART', TABLE='CURRENT TABLE NAME', K=['سادس1|البدنية','سادس2|البدنية'];
const T=document.body.innerText.replace(/[ \t]+/g,' ');
if(!T.includes('إسنادات المعلم — '+N)||!T.includes(TABLE)) 'WRONG PAGE'; else {
 const norm=s=>s.replace(/\s+/g,'').replace('حامس','خامس').replace('أول','اول'); const want=new Set(K), bad=[]; let sel=0;
 document.querySelectorAll('td.ta-classroom-col').forEach(td=>{const c=norm(td.textContent); td.parentElement.querySelectorAll('button.ta-course-btn').forEach(b=>{
   const k=c+'|'+b.childNodes[0].textContent.trim(); if(want.has(k)){want.delete(k); if(b.classList.contains('is-self')){b.click();sel++} else bad.push(k)}})});
 if(bad.length||want.size) JSON.stringify({bad,missing:[...want]}); else {
   document.querySelector('#ta-bulk-delete').click(); await new Promise(r=>setTimeout(r,700));
   setTimeout(()=>document.querySelector('#unassignConfirmBtn').click(),50); 'removed '+sel }}
```
For adds use §2 with the same guards. After every add read `/تم الإسناد[^\n]*|يوجد تعارضات[^\n]*|الحصص المسندة:\s*\d+/g` — a conflict message means nothing was assigned.

## 3. Completeness check (any teacher-assignments page)
```js
const all=[...document.querySelectorAll('button.ta-course-btn')];
({total:all.length, free:all.filter(b=>b.classList.contains('is-free'))
  .map(b=>b.closest('tr').querySelector('td').textContent.trim()+' | '+b.childNodes[0].textContent.trim())})
```

## 4. Timetable audit (table-preview)
Adjust `CLASS_RE` and add the school's closed-period rules.
```js
const CLASS_RE=/^(اول|ثاني|ثالث|رابع|خامس|حامس|سادس)/;
const rows=[...document.querySelectorAll('tr')].filter(tr=>CLASS_RE.test(tr.cells[0]?.innerText.trim()||''));
const days=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس']; const NCLS=rows.length/5;
const G={},T={},LD={}; let empty=0;
rows.forEach((tr,ri)=>{const d=days[Math.floor(ri/NCLS)]; const cls=tr.cells[0].innerText.trim().replace(/\s+/g,'');
  [...tr.cells].slice(1).forEach((c,i)=>{const l=c.innerText.split('\n').map(s=>s.trim()).filter(Boolean);
    if(!l.length||l[0]==='—'){empty++;return;}
    G[d+'|'+cls+'|'+(i+1)]={subj:l[0],tch:l[1]}; T[l[1]+'|'+d+'|'+(i+1)]=cls; LD[l[1]+'|'+d]=(LD[l[1]+'|'+d]||0)+1;})});
window.__G=G; window.__T=T; window.__LD=LD;
const load=t=>days.map(d=>LD[t+'|'+d]||0).join('/');
const heavy=[...new Set(Object.keys(LD).map(k=>k.split('|')[0]))].filter(t=>days.some(d=>(LD[t+'|'+d]||0)>=6)).map(t=>t+' '+load(t));
({empty, heavy})
```

## 4b. Full post-generation audit (table-preview; fetches every teacher's assignments)
Finds dropped lessons, same-subject repeats, day loads and closure violations. Fill `ids` from §1, `DOUBLES` from تخصيص المواد (subjects with `even_classes`>0), and `closedRule` from §7b. Expected filled count = Σ class slots (e.g. 10×34 + 5×35 = 515).
```js
const ids=[/* teacher ids from §1 */]; const DOUBLES=['رياضيات','الرياضيات'];
const closedRule=(t,d,p)=>false; // e.g. (['TEACHER A','TEACHER B'].includes(t)&&p==='7')||(t==='TEACHER C'&&['الأربعاء','الخميس'].includes(d))
const P=async u=>new DOMParser().parseFromString(await fetch(u).then(r=>r.text()),'text/html');
const A={}; for(const id of ids){const d=await P('/pro/pro_dashboard/teacher-assignments/'+id+'/'); const name=(d.body.textContent.match(/إسنادات المعلم — ([^\n]*)/)?.[1]||id).trim();
 d.querySelectorAll('td.ta-classroom-col').forEach(td=>{const c=td.textContent.trim().replace(/\s+/g,' ');
  td.parentElement.querySelectorAll('button.ta-course-btn.is-self').forEach(b=>{A[c+'|'+b.childNodes[0].textContent.trim()]={t:name,n:+((b.textContent.match(/\((\d+)\)/)||[])[1]||0)};});});}
const days=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس'];
const rows=[...document.querySelectorAll('tr')].filter(tr=>tr.cells.length>3&&/^(اول|ثاني|ثالث|رابع|خامس|سادس)/.test(tr.cells[0].innerText.trim())); const N=rows.length/5;
const G={}, empty=[]; rows.forEach((tr,ri)=>{const d=days[Math.floor(ri/N)]; const cls=tr.cells[0].innerText.trim().replace(/\s+/g,' ');
 [...tr.cells].slice(1).forEach((c,i)=>{ if(c.classList.contains('is-placeholder')) return;
  const l=c.innerText.split('\n').map(s=>s.trim()).filter(s=>s&&!/^\d+:\d+/.test(s));
  if(!l.length||l[0]==='—'){empty.push(d+' ح'+(i+1)+' '+cls);return;} G[d+'|'+cls+'|'+(i+1)]={s:l[0],t:l[1]||''};});});
window.__A=A; window.__G=G;
const cnt={}; Object.entries(G).forEach(([k,v])=>{const kk=k.split('|')[1]+'|'+v.s; cnt[kk]=(cnt[kk]||0)+1;});
const dropped=Object.entries(A).filter(([k,v])=>(cnt[k]||0)!==v.n).map(([k,v])=>k+' '+v.t+' need '+v.n+' got '+(cnt[k]||0));
const C={}; Object.entries(G).forEach(([k,v])=>{const [d,cls,p]=k.split('|'); (C[cls+'|'+d+'|'+v.s]=C[cls+'|'+d+'|'+v.s]||[]).push(+p);});
const repeats=Object.entries(C).filter(([k,ps])=>ps.length>1&&!(DOUBLES.includes(k.split('|')[2])&&ps.length===2&&Math.abs(ps[1]-ps[0])===1)).map(([k,ps])=>k+' ح'+ps.join('+'));
const LD={}; Object.entries(G).forEach(([k,v])=>{const d=k.split('|')[0]; if(!v.t) return; (LD[v.t]=LD[v.t]||{})[d]=(LD[v.t][d]||0)+1;});
const loads=Object.entries(LD).map(([t,o])=>{const a=days.map(d=>o[d]||0); return t+' '+a.join('/')+(Math.max(...a)>=6?' ⚠6':'');});
const closedHits=Object.entries(G).filter(([k,v])=>{const [d,,p]=k.split('|'); return closedRule(v.t,d,p);}).map(([k,v])=>k+' '+v.s+' '+v.t);
({filled:Object.keys(G).length, emptyN:empty.length, dropped, repeatsN:repeats.length, repeats:repeats.slice(0,40), closedHits, loads})
```
Teacher names in `A` are full names; in `G` they are nicknames — compare loads by nickname, dropped lessons by class×subject.

## 4c. Capacity check: assignment periods per class vs slots (read-only, before generating)
Run on any teacher-assignments page (every class/subject chip is listed there, whoever owns it), then compare with each class's slots (workdays settings; or count non-`is-placeholder` cells per class on table-preview).
```js
const tot={}, free=[]; document.querySelectorAll('td.ta-classroom-col').forEach(td=>{const c=td.textContent.trim().replace(/\s+/g,' ');
 td.parentElement.querySelectorAll('button.ta-course-btn').forEach(b=>{tot[c]=(tot[c]||0)+(+((b.textContent.match(/\((\d+)\)/)||[])[1]||0)); if(b.classList.contains('is-free')) free.push(c+'|'+b.childNodes[0].textContent.trim());});});
({tot, free})
```
Slots per class from table-preview: `rows.forEach((tr,ri)=>slots[cls]+=[...tr.cells].slice(1).filter(c=>!c.classList.contains('is-placeholder')).length)`. Any class with `tot > slots` will lose (tot − slots) lessons silently; `tot < slots` leaves free periods (fine if they land at the end of a day).

## 5. Swap search (run after the audit; same class, heavy day → light day)
```js
const G=__G,T=__T,LD=__LD; const days=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس'];
const nP=d=>['الأربعاء','الخميس'].includes(d)?6:7;               // periods per day — adjust
const closed=(t,d,p)=>false;                                   // fill from teacher-customize pages
const fixedAct=(cls,s)=>s==='نشاط'&&/^(اول|ثاني|ثالث)/.test(cls); // pinned subjects — adjust
const isDouble=(d,cls,p)=>{const x=G[d+'|'+cls+'|'+p];return [p-1,p+1].some(q=>{const y=G[d+'|'+cls+'|'+q];return y&&y.subj===x.subj&&y.tch===x.tch});};
const load=t=>days.map(d=>LD[t+'|'+d]||0);
const cnt=(d,cls,s,ex)=>Object.keys(G).filter(k=>k.startsWith(d+'|'+cls+'|')&&k!==ex&&G[k].subj===s).length;
const weekly=(cls,s)=>Object.keys(G).filter(k=>k.split('|')[1]===cls&&G[k].subj===s).length;
const dupBad=(d,cls,s,ex)=>cnt(d,cls,s,ex)+1>Math.ceil(weekly(cls,s)/5);
function search(A,src){const out=[],L=load(A),si=days.indexOf(src);
 for(const [k,v] of Object.entries(G)){const [d,cls,p]=k.split('|');
  if(d!==src||v.tch!==A||fixedAct(cls,v.subj)||isDouble(d,cls,+p)) continue;
  days.forEach((td,ti)=>{ if(td===src||L[ti]>=5) return;
   for(let q=1;q<=nP(td);q++){const tk=td+'|'+cls+'|'+q,b=G[tk];
    if(!b||!b.tch||b.tch===A||b.subj===v.subj||fixedAct(cls,b.subj)||isDouble(td,cls,q)) continue;
    if(T[A+'|'+td+'|'+q]||closed(A,td,q)||T[b.tch+'|'+src+'|'+p]||closed(b.tch,src,+p)) continue;
    const issues=[]; if(dupBad(td,cls,v.subj,tk)) issues.push('dup '+v.subj); if(dupBad(src,cls,b.subj,k)) issues.push('dup '+b.subj);
    const bl=load(b.tch), nb=bl.map((x,i)=>i===si?x+1:i===ti?x-1:x);
    if(nb[si]>5) issues.push(b.tch+' '+nb[si]+'@'+src); if(nb[ti]<4&&bl[ti]>=4) issues.push(b.tch+' low@'+td);
    out.push({swap:src+' ح'+p+' '+cls+' '+v.subj+' ⇄ '+td+' ح'+q+' '+b.subj+'/'+b.tch,
      newA:L.map((x,i)=>i===si?x-1:i===ti?x+1:x).join('/'), newB:nb.join('/'), issues:issues.join(', ')});}});}
 return out.sort((a,b)=>a.issues.length-b.issues.length);}
search('TEACHER SHORT NAME','الاثنين').slice(0,8)
```
To consider splitting a double, drop the `isDouble` filter on the source lesson and report the split as a cost.

## 6. Manual-edit cell coordinates (edit page)
```js
const td=[...document.querySelectorAll('td[data-cell-day]')].find(td=>td.dataset.cellDay==='الاثنين'&&td.dataset.cellClass==='1'&&td.dataset.cellClassroom.replace(/\s+/g,'')==='ثالث2');
td.scrollIntoView({block:'center'}); await new Promise(r=>setTimeout(r,500));
const b=td.querySelector('.swap-button').getBoundingClientRect(); const f=1475/innerWidth; // 1475 = screenshot frame width
({visibleDays:[...new Set([...document.querySelectorAll('td[data-cell-day]')].filter(t=>t.offsetParent).map(t=>t.dataset.cellDay))], x:(b.x+b.width/2)*f, y:(b.y+b.height/2)*f})
```
After selecting a source, the target cell shows an orange ⇄ icon in its header. Locate it without a screenshot: list the cell's visible buttons and click the one with class `swap-final-button`:
```js
window.__btns=async(day,cls,p)=>{const td=[...document.querySelectorAll('td[data-cell-day]')].find(td=>td.dataset.cellDay===day&&td.dataset.cellClass===String(p)&&td.dataset.cellClassroom.replace(/\s+/g,'')===cls);
 td.scrollIntoView({block:'center'}); await new Promise(r=>setTimeout(r,400)); const f=FRAME_WIDTH/innerWidth;
 return {txt:td.querySelector('select').selectedOptions[0].text.trim(), btns:[...td.querySelectorAll('button')].filter(b=>b.offsetParent).map(b=>{const r=b.getBoundingClientRect(); return b.className.match(/swap-\w+-?\w*/)?.[0]+'@'+Math.round((r.x+r.width/2)*f)+','+Math.round((r.y+r.height/2)*f)})};};
```
Preview check before confirming (the preview is not a `.modal.show`):
```js
const el=[...document.querySelectorAll('div,section')].filter(e=>/تبديل الحصص/.test(e.innerText)&&/جداول المعلمين/.test(e.innerText)&&e.offsetParent).sort((a,b)=>a.innerText.length-b.innerText.length)[0];
const t=el.innerText, i=t.indexOf('تحذيرات'); const btn=[...el.querySelectorAll('button')].find(b=>/تأكيد التبديل/.test(b.textContent)); const r=btn.getBoundingClientRect(), f=FRAME_WIDTH/innerWidth;
({warn:i>=0?t.slice(i,t.indexOf('جداول المعلمين')).replace(/\s+/g,' '):'none', confirm:Math.round((r.x+r.width/2)*f)+','+Math.round((r.y+r.height/2)*f)})
```

## 6b. Same-day swaps that make a repeated subject adjacent (edit page, after §7c)
For each class-day where subject `S` appears twice apart, try moving one copy next to the other by swapping with the lesson there. Same day, so nobody's day load changes.
```js
const S='الرياضيات'; const G=__G,LOCK=__LOCK,CL=__CL,busy=__busy,OFF=__OFF;  // from §7c + §7b, busy = {teacherId|day|period: class}
const days=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس']; const classes=[...new Set(Object.keys(G).map(k=>k.split('|')[1]))]; const out=[];
for(const c of classes) for(const d of days){ const ps=[1,2,3,4,5,6,7].filter(p=>G[d+'|'+c+'|'+p]?.subj===S); if(ps.length<2||(ps.length===2&&ps[1]-ps[0]===1)) continue;
 const M=G[d+'|'+c+'|'+ps[0]].t; const ok=[], bad=[];
 const tryMove=(from,anchor)=>{ for(const q of [anchor-1,anchor+1]){ const tk=d+'|'+c+'|'+q; if(q<1||q===from||OFF.has(tk)||!(tk in G)) continue; const X=G[tk];
   if(LOCK[tk]||LOCK[d+'|'+c+'|'+from]||X?.subj===S) continue; const iss=[];
   const bm=busy[M+'|'+d+'|'+q]; if(bm&&bm!==c) iss.push('S teacher busy'); if(CL[M]?.includes(d.slice(0,3)+q)) iss.push('S teacher closed');
   if(X){ const bx=busy[X.t+'|'+d+'|'+from]; if(bx&&bx!==c) iss.push(X.tch+' busy'); if(CL[X.t]?.includes(d.slice(0,3)+from)) iss.push(X.tch+' closed');
     if([q-1,q+1].some(r=>G[d+'|'+c+'|'+r]?.subj===X.subj)) iss.push('splits '+X.subj+' double'); }
   (iss.length?bad:ok).push(from+'→'+q+' '+(X?X.subj+'/'+X.tch:'empty')+(iss.length?' ['+iss+']':'')); } };
 tryMove(ps[1],ps[0]); tryMove(ps[0],ps[1]); out.push(c+' '+d+' ح'+ps.join('+')+' | OK: '+(ok.join(' ; ')||'—')); }
out
```
Cross-day variant: move one copy to a day where `S` appears once, next to it (check that the swapped lesson's subject isn't already on the source day). It changes two teachers' day loads, so report them.

## 6c. Day-balance review (edit page, after §7c and §7b)
```js
const busy=__busy, NAME=__NAME; const days=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس'];
const load=id=>days.map(d=>Object.keys(busy).filter(k=>k.startsWith(id+'|'+d+'|')).length);
Object.entries(NAME).map(([id,n])=>{const a=load(id); return {n, tot:a.reduce((x,y)=>x+y,0), a:a.join('/'), spread:Math.max(...a)-Math.min(...a)};}).sort((x,y)=>y.spread-x.spread)
```
For spread ≥ 2 run §5, using teacher ids instead of nicknames. Keep a candidate only if the other teacher's day stays ≤ 5 and her spread doesn't grow.

## 6d. Consecutive-run audit + feasibility per teacher (edit page)
```js
const days=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس']; const NAME={}, busy={}, cls={}, nash={}, exists={};
document.querySelectorAll('td[data-cell-day]').forEach(td=>{ if(td.dataset.isOffCell==='true') return; const d=td.dataset.cellDay, p=+td.dataset.cellClass, c=td.dataset.cellClassroom.replace(/\s+/g,'');
  exists[d+'|'+c+'|'+p]=1; const o=td.querySelector('select').selectedOptions[0]; const txt=(o?.text||'').trim(); if(!txt||/^-+$/.test(txt)) return;
  const [tch,subj]=txt.split(' - ').map(x=>x.trim()); if(subj==='نشاط') nash[d+'|'+c+'|'+p]=1; NAME[o.id]=tch; busy[o.id+'|'+d+'|'+p]=1; (cls[o.id]=cls[o.id]||new Set()).add(c);});
const run=(id,d)=>{let r=0,b=0,n=0; for(let p=1;p<=7;p++){ if(busy[id+'|'+d+'|'+p]){r++;n++;b=Math.max(b,r);} else r=0;} return [n,b];};
// free slots for a teacher = periods where at least one of her classes is not in pinned نشاط
const slots=(id,d)=>[1,2,3,4,5,6,7].filter(p=>[...cls[id]].some(c=>exists[d+'|'+c+'|'+p]&&!nash[d+'|'+c+'|'+p])).length;
Object.entries(NAME).map(([id,n])=>{const nr=days.map(d=>run(id,d)); const cap=days.reduce((a,d)=>{const s=slots(id,d); return a+s-Math.floor(s/4);},0);
  return {n, load:nr.reduce((a,x)=>a+x[0],0), cap3:cap, perDay:nr.map(x=>x[0]+'/'+x[1]).join(' ')};}).filter(o=>/\/[3-9]/.test(o.perDay)).sort((a,b)=>b.load-a.load)
```
`perDay` = lessons/longest run. `load > cap3` means "no run over 3" is impossible for that teacher at her current load.

## 6e. Chain-breaking swap search (edit page, after §7c + §7b)
For each teacher-day with ≤4 lessons and a run ≥3, try swapping one of her lessons with another lesson of the same class: first the same day, then other days. Keep a candidate only if her run drops below 3, the other teacher gets no run of 3 or more, no double is split, no lock or closure is hit, and nobody goes above 5 a day. The usual outcome is none. Each break just moves the run of 3 to the other teacher (a 2-run becomes a 3-run), so report "no improving swap" with one example of why.

## 7. Teacher availability grid (teacher-customize)
```js
const t=[...document.querySelectorAll('table')].find(t=>/الأحد/.test(t.innerText));
[...t.querySelectorAll('tr')].filter(r=>/الأحد|الاثنين|الثلاثاء|الأربعاء|الخميس/.test(r.innerText))
 .map(r=>r.cells[0].innerText.trim()+': '+[...r.querySelectorAll('input')].map(i=>i.checked?'✓':'✗').join(' '))
```
Toggle with `input.click()`, then real-click `احفظ أوقات العمل المتاحة`, reload, re-run.

## 7b. Read every teacher's closed periods without opening pages (any page)
Uses the `checked` attribute in the server HTML (unchecked = closed). `ids` = teacher id map from §1.
```js
const days=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس']; const CL={};
for(const [id,n] of Object.entries(ids)){ const h=await fetch('/pro/pro_dashboard/teacher-customize/'+id+'/').then(r=>r.text());
  const d=new DOMParser().parseFromString(h,'text/html'); const tb=[...d.querySelectorAll('table')].find(x=>/الأحد/.test(x.textContent)); if(!tb) continue;
  [...tb.querySelectorAll('tr')].forEach(r=>{const day=r.cells[0]?.textContent.trim(); if(!days.includes(day)) return;
    [...r.querySelectorAll('input[type=checkbox]')].forEach((cb,i)=>{ if(!cb.hasAttribute('checked')) CL[n+'|'+day+'|'+(i+1)]=1; });}); }
CL
```
The same fetch pattern reads `input[name=nickname]` / `input[name=max_classes]` for all teachers.

## 7c. Edit-page grid keyed by teacher id (handles duplicate nicknames)
```js
const G={}, LOCK={}, OFF=new Set();
document.querySelectorAll('td[data-cell-day]').forEach(td=>{const k=td.dataset.cellDay+'|'+td.dataset.cellClassroom.replace(/\s+/g,'')+'|'+td.dataset.cellClass;
  if(td.dataset.isOffCell==='true') OFF.add(k); const o=td.querySelector('select').selectedOptions[0]; const txt=(o?.text||'').trim();
  if(!txt||/^-+$/.test(txt)){G[k]=null;return;} const [tch,subj]=txt.split(' - ').map(x=>x.trim()); G[k]={t:o.id,tch,subj};
  const l=td.querySelector('.btn-lock-cell'); LOCK[k]=!!(l&&!l.classList.contains('hidden'));});
const NAME={}, busy={}; Object.entries(G).forEach(([k,v])=>{if(!v) return; const [d,c,p]=k.split('|'); NAME[v.t]=v.tch; busy[v.t+'|'+d+'|'+p]=c;});
Object.assign(window,{__G:G,__LOCK:LOCK,__OFF:OFF,__NAME:NAME,__busy:busy});
```
For §6b/§6c also store closures by id: run §7b over `Object.keys(NAME)` and keep `CL[id]=['الأ3',…]` (day's first 3 letters + period) in `window.__CL`.

## 7d. Substitution schedule audit (edit-wc-table)
```js
const tb=[...document.querySelectorAll('table')].find(t=>/الأحد/.test(t.innerText)); const days=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس']; const grid={}, cnt={};
[...tb.querySelectorAll('tr')].forEach(r=>{const d=r.cells[0]?.innerText.trim(); if(!days.includes(d)) return;
  grid[d]=[...r.cells].slice(1).map((c,i)=>{const n=[...c.querySelectorAll('.teacher-nickname')].map(e=>e.textContent.trim()); n.forEach(x=>cnt[x]=(cnt[x]||0)+1); return 'ح'+(i+1)+': '+(n.join(' + ')||'—');});});
({grid, cnt})
```
## 7e. Substitution check against the timetable (edit-wc-table; fetches table-preview)
```js
const days=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس']; const EXCLUDED=[/* nicknames, e.g. 'س١' */];
const tb=[...document.querySelectorAll('table')].find(t=>/الأحد/.test(t.innerText)); const W={}, cnt={};
[...tb.querySelectorAll('tr')].forEach(r=>{const d=r.cells[0]?.innerText.trim(); if(!days.includes(d)) return;
 [...r.cells].slice(1).forEach((c,i)=>{const n=[...c.querySelectorAll('.teacher-nickname')].map(e=>e.textContent.trim()); W[d+'|'+(i+1)]=n; n.forEach(x=>cnt[x]=(cnt[x]||0)+1);});});
const doc=new DOMParser().parseFromString(await fetch('/pro/pro_smart_table/table-preview/').then(r=>r.text()),'text/html');
const rows=[...doc.querySelectorAll('tr')].filter(tr=>tr.cells.length>3&&/^(اول|ثاني|ثالث|رابع|خامس|حامس|سادس)/.test(tr.cells[0].textContent.trim())); const N=rows.length/5, busy=new Set();
rows.forEach((tr,ri)=>{const d=days[Math.floor(ri/N)]; [...tr.cells].slice(1).forEach((c,i)=>{const l=c.textContent.split('\n').map(s=>s.trim()).filter(s=>s&&s!=='—'&&!/^[—\s]*\d+:\d+/.test(s)); if(l.length>=2) busy.add(l[1]+'|'+d+'|'+(i+1));});});
({slots:Object.keys(W).length, total:Object.values(cnt).reduce((a,b)=>a+b,0),
  short:Object.entries(W).filter(([k,n])=>n.length<2).map(([k,n])=>k+':'+n.length),
  teachingWhileSub:Object.entries(W).flatMap(([k,ns])=>ns.filter(n=>busy.has(n+'|'+k)).map(n=>k+' '+n)),
  excludedHit:Object.keys(cnt).filter(n=>EXCLUDED.some(e=>n.startsWith(e))), cnt})
```
Nicknames must be unique for this check (§3 of SKILL.md). Slots set to 0 in step 4 (last period, نشاط) show up in `short` by design.

To set wizard step-3 quotas: `const set=Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set; set.call(input,'0'); input.dispatchEvent(new Event('input',{bubbles:true})); input.dispatchEvent(new Event('change',{bubbles:true}));`

## 8. Quality summary (table-quality)
```js
await new Promise(r=>setTimeout(r,4000));
[...document.querySelectorAll('*')].filter(e=>/عنصر بحاجة إلى مراجعة/.test(e.textContent)&&e.children.length<=2&&e.textContent.length<60).forEach(e=>e.click());
await new Promise(r=>setTimeout(r,1500));
const t=document.body.innerText.replace(/\n{2,}/g,'\n');
({score:t.slice(t.indexOf('درجة الجودة')-6,t.indexOf('درجة الجودة')+20), weak:t.match(/الأضعف[^\n]*/)?.[0]})
```
Then slice sections like `توزيع متوازن على أيام الأسبوع\nتبقى` for named teachers.

## 9. Solver constraint states (solver-priorities)
```js
const out=[]; document.querySelectorAll('input[type=checkbox]').forEach(cb=>{let p=cb;
 for(let i=0;i<8;i++){p=p.parentElement; if(!p) break; const t=p.innerText||'';
  if(/منخفض/.test(t)){const first=t.split('\n').map(s=>s.trim()).filter(Boolean)[0];
   if(!out.some(o=>o.startsWith(first))) out.push(first+': '+(cb.checked?'ON':'OFF')); break;}}}); out
```
The selected level is the level button with a non-transparent background colour.

## 9b. Set constraint levels (solver-priorities), then real-click `احفظ`
```js
if(!/ACCOUNT NAME/.test(document.body.innerText)) throw 'wrong account';
const want={'المادة مرة واحدة في اليوم':'عالي','توزيع متوازن على أيام الأسبوع':'عالي','عدالة الحصص الأخيرة':'منخفض','توازن نصفَي اليوم':'منخفض'};
const card=name=>{for(const cb of document.querySelectorAll('input[type=checkbox]')){let p=cb; for(let i=0;i<8;i++){p=p.parentElement; if(!p) break;
  if(/منخفض/.test(p.innerText||'')){ if(p.innerText.split('\n').map(s=>s.trim()).filter(Boolean)[0]===name) return p; break; }}} return null;};
const done=[]; for(const [n,l] of Object.entries(want)){const c=card(n); if(!c){done.push(n+' NOT FOUND');continue;}
  [...c.querySelectorAll('button')].find(b=>b.innerText.trim()===l).click(); done.push(n+' → '+l); await new Promise(r=>setTimeout(r,400));} done
```
Cards re-order after each change (raised → top), which is why each card is looked up fresh. Then real-click `احفظ` in the sticky bar (top-left), reload, verify with §9.

## 10. Make a subject a double in تخصيص المواد (courses page), then ref-click `#bulkApplyBtn`
Example: every class with رياضيات 6 singles → 4 singles + 1 double (weekly total stays 6).
```js
if(!/CURRENT TABLE NAME/.test(document.body.innerText)) 'WRONG TABLE'; else {
const set=Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set; const fire=i=>{i.dispatchEvent(new Event('input',{bubbles:true}));i.dispatchEvent(new Event('change',{bubbles:true}));};
const rows=[...document.querySelectorAll('tr[data-course-id]')].filter(tr=>tr.cells[0].innerText.trim()==='الرياضيات'&&tr.dataset.origOdd==='6'&&tr.dataset.origEven==='0');
rows.forEach(tr=>{const o=tr.querySelector('input[name=odd_classes]'), e=tr.querySelector('input[name=even_classes]'); set.call(o,'4'); fire(o); set.call(e,'1'); fire(e);});
({changed:rows.length, totals:rows.map(tr=>tr.querySelector('.total-weekly-classes').innerText.trim()), bar:document.getElementById('bulkApplyBtn').closest('div').innerText.replace(/\s+/g,' ')}) }
```
Then `find` «تطبيق التغييرات» → ref click → modal → ref click `نعم، تحديث`. Reload and count `data-orig-odd`/`data-orig-even`. Lessons already placed stay where they are until you repair or regenerate (§4 of SKILL.md).
