# special-octo-journey
<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Wordstack</title>
<meta name="claude:search" content="A vocabulary study app with decks, spaced-repetition flashcards, a translator, quizzes and word games. Words appear on ruled index cards, in light or dark mode.">
<link href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible:wght@400;700&family=Literata:wght@500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#e9edf5;--card:#fff;--ink:#17213a;--mut:#56617c;--line:#cbd3e4;--blue:#2b4acb;--on:#fff;--mark:#ffdc55;--good:#13794a;--bad:#b3263e;color-scheme:light;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#121829;--card:#1c2439;--ink:#edf0f8;--mut:#a5afc8;--line:#35405d;--blue:#93a8ff;--on:#121829;--mark:#7a6415;--good:#5fd39b;--bad:#ff8a9c;color-scheme:dark}}
:root[data-theme=dark]{--bg:#121829;--card:#1c2439;--ink:#edf0f8;--mut:#a5afc8;--line:#35405d;--blue:#93a8ff;--on:#121829;--mark:#7a6415;--good:#5fd39b;--bad:#ff8a9c;color-scheme:dark}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "Atkinson Hyperlegible",system-ui,sans-serif}
main{max-width:720px;margin:auto;padding:16px}
h1,h2,.word{font-family:Literata,Georgia,serif;margin:0}h1{font-size:1.6rem}h2{font-size:1.2rem;margin:8px 0}
.row{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin:8px 0}.grow{flex:1}
button,input,select,textarea{font:inherit;color:inherit;background:var(--card);border:1px solid var(--line);border-radius:8px;padding:8px 12px;max-width:100%}
button{cursor:pointer}button:focus-visible,.flip:focus-visible{outline:3px solid var(--blue)}button:disabled{opacity:.5}
.pri,[aria-selected=true]{background:var(--blue);color:var(--on);border-color:var(--blue)}textarea{width:100%;min-height:110px}
nav{display:flex;gap:4px;overflow-x:auto;margin:12px 0}nav button{flex:1}
.stats{display:flex;flex-wrap:wrap;gap:4px 20px;color:var(--mut)}.stats b{color:var(--ink);font-size:1.25rem}
.panel{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:16px;margin:10px 0;overflow-wrap:anywhere}
.word{font-size:2rem}.mut{color:var(--mut)}.word,h2,p,.grow,summary,.opts button{unicode-bidi:plaintext}mark{background:var(--mark);color:inherit}
.scene{perspective:1200px;margin:10px 0}.flip{display:grid;transform-style:preserve-3d;transition:transform .5s;cursor:pointer}.flip.on{transform:rotateY(180deg)}
.face{grid-area:1/1;backface-visibility:hidden;-webkit-backface-visibility:hidden;min-height:340px;margin:0;border-top:6px solid var(--bad);background:repeating-linear-gradient(var(--card) 0 31px,var(--line) 31px 32px)}
.front{display:grid;place-content:center;text-align:center}.back{transform:rotateY(180deg)}
.opts{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:8px}
.ok{border-color:var(--good);color:var(--good);font-weight:700}.no{border-color:var(--bad);color:var(--bad)}
.wait{animation:p 1s infinite alternate}@keyframes p{to{opacity:.3}}
@media(prefers-reduced-motion:reduce){.flip{transition:none}.wait{animation:none}}
body{background-image:radial-gradient(circle at 10% 5%,#ff7ab833 0 140px,transparent 141px),radial-gradient(circle at 95% 30%,#2fd0b533 0 180px,transparent 181px),radial-gradient(var(--line) 1.5px,transparent 1.5px);background-size:auto,auto,24px 24px}
.hero{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;margin:14px 0}.hero span{font:700 1.15rem Literata,serif;padding:6px 14px;border-radius:16px 16px 16px 2px;background:#ffdc55;color:#17213a;transform:rotate(-4deg);box-shadow:3px 3px 0 #17213a33}.hero span:nth-child(even){background:#ff9ecb;transform:rotate(3deg)}.hero span:nth-child(3n){background:#8ee8d6}
h1{font-size:2.3rem;color:var(--blue);text-shadow:3px 3px 0 var(--mark)}
.stats span{flex:1;min-width:110px;background:var(--card);border-radius:14px;padding:8px 12px;border-bottom:5px solid #ff6faf}.stats span:nth-child(2){border-color:#ffb020}.stats span:nth-child(3){border-color:#19b89c}.stats span:nth-child(4){border-color:#7b61ff}
button{border-radius:999px;font-weight:700}button:hover:not(:disabled){border-color:var(--blue)}
.panel{border-width:2px;border-radius:20px;box-shadow:5px 5px 0 #7b61ff33}.face{border-top:12px solid #ff6faf}.front .word{font-size:3rem}
.burst{position:fixed;top:45%;left:50%;font-size:2rem;pointer-events:none;animation:fly .9s ease-out forwards}@keyframes fly{to{transform:translate(var(--x),var(--y)) rotate(200deg);opacity:0}}
</style></head><body><main>
<div class="row"><h1 class="grow">Wordstack</h1><select id="deckSel" aria-label="Deck"></select><button id="theme">Light / dark</button></div>
<div class="hero" aria-hidden="true"><span>Ciao!</span><span>Hello!</span><span>¡Hola!</span><span>Salut!</span><span>こんにちは</span><span>مرحبا</span></div>
<div class="row">Learn <select id="nl" aria-label="Language to learn"></select> from <select id="nf" aria-label="Your language"></select><select id="lv" aria-label="Level"><option value="Beginner">🌱 Beginner</option><option value="Intermediate">🌿 Intermediate</option><option value="Advanced">🌳 Advanced</option></select><button class="pri" id="mkd">Create starter deck</button></div>
<div class="stats" id="stats"></div>
<nav role="tablist" id="nav"></nav>
<div id="view"></div>
<p id="msg" role="status" class="mut"></p>
</main>
<script>
const $=s=>document.querySelector(s), esc=s=>String(s??'').replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const shuffle=a=>a.map(v=>[Math.random(),v]).sort((x,y)=>x[0]-y[0]).map(v=>v[1]);
const uid=()=>Math.random().toString(36).slice(2,9), norm=s=>String(s).trim().toLowerCase().normalize('NFD').replace(/[\u0300-\u036f\u064b-\u065f\u0591-\u05c7]/g,'');
const LANG=Object.fromEntries('Afrikaans:af,Albanian:sq,Amharic:am,Arabic:ar,Armenian:hy,Azerbaijani:az,Basque:eu,Belarusian:be,Bengali:bn,Bosnian:bs,Bulgarian:bg,Burmese:my,Cantonese:zh-HK,Catalan:ca,Chinese (Mandarin):zh-CN,Croatian:hr,Czech:cs,Danish:da,Dutch:nl,English:en-US,Estonian:et,Filipino:fil,Finnish:fi,French:fr-FR,Galician:gl,Georgian:ka,German:de-DE,Greek:el,Gujarati:gu,Hausa:ha,Hawaiian:haw,Hebrew:he,Hindi:hi,Hungarian:hu,Icelandic:is,Igbo:ig,Indonesian:id,Irish:ga,Italian:it-IT,Japanese:ja,Javanese:jv,Kannada:kn,Kazakh:kk,Khmer:km,Korean:ko,Kurdish:ku,Kyrgyz:ky,Lao:lo,Latin:la,Latvian:lv,Lithuanian:lt,Macedonian:mk,Malay:ms,Malayalam:ml,Maltese:mt,Maori:mi,Marathi:mr,Mongolian:mn,Nepali:ne,Norwegian:nb,Pashto:ps,Persian:fa,Polish:pl,Portuguese:pt-BR,Punjabi:pa,Romanian:ro,Russian:ru,Serbian:sr,Sinhala:si,Slovak:sk,Slovenian:sl,Somali:so,Spanish:es-ES,Swahili:sw,Swedish:sv,Tajik:tg,Tamil:ta,Telugu:te,Thai:th,Turkish:tr,Ukrainian:uk,Urdu:ur,Uzbek:uz,Vietnamese:vi,Welsh:cy,Xhosa:xh,Yiddish:yi,Yoruba:yo,Zulu:zu'.split(',').map(x=>x.split(':')));
const opt=s=>Object.keys(LANG).map(l=>`<option ${l===s?'selected':''}>${l}</option>`).join('');

/* Data */
const mk=(w,ipa,tr,pos,def,syn,ant,s,t,s2,t2)=>({id:uid(),w,ipa,tr,pos,def,syn:syn?[syn]:[],ant:ant?[ant]:[],ex:[{s,t},...(s2?[{s:s2,t:t2}]:[])],ivl:0,due:0});
const starter=()=>({id:uid(),name:'Spanish starter',src:'Spanish',tgt:'English',words:[
mk('rápido','/ˈrapiðo/','fast','adjective','Moving or happening at high speed','veloz','lento','El tren es muy rápido.','The train is very fast.','Fue un viaje rápido.','It was a quick trip.'),
mk('feliz','/feˈliθ/','happy','adjective','Feeling joy or contentment','contento','triste','Hoy estoy muy feliz.','I am very happy today.','Tuvo una infancia feliz.','She had a happy childhood.'),
mk('grande','/ˈɡɾande/','big','adjective','Of large size','enorme','pequeño','Viven en una casa grande.','They live in a big house.'),
mk('empezar','/empeˈθaɾ/','to begin','verb','To start doing something','comenzar','terminar','Vamos a empezar la clase.','Let’s begin the class.'),
mk('difícil','/diˈfiθil/','difficult','adjective','Needing much effort','complicado','fácil','El examen fue difícil.','The exam was difficult.'),
mk('bonito','/boˈnito/','pretty','adjective','Pleasant to look at','lindo','feo','Qué jardín tan bonito.','What a pretty garden.'),
mk('ayudar','/aʝuˈðaɾ/','to help','verb','To give assistance','auxiliar','estorbar','¿Me puedes ayudar?','Can you help me?'),
mk('caro','/ˈkaɾo/','expensive','adjective','Costing a lot','costoso','barato','Este reloj es muy caro.','This watch is very expensive.')]});
let S,canSave=true;
try{S=JSON.parse(localStorage.getItem('wordstack'))}catch(e){}
if(!S||!S.decks){const d=starter();S={decks:[d],cur:d.id,streak:0,last:'',right:0,total:0,theme:''}}
const save=()=>{try{localStorage.setItem('wordstack',JSON.stringify(S))}catch(e){if(canSave){canSave=false;say('Progress can’t be saved in this browser.')}}};
const deck=()=>S.decks.find(d=>d.id===S.cur)||S.decks[0];
const day=(n=0)=>new Date(Date.now()-n*864e5).toDateString();
const say=t=>$('#msg').textContent=t;
function touch(){if(S.last!==day()){S.streak=S.last===day(1)?S.streak+1:1;S.last=day()}}
function score(ok){touch();S.total++;if(ok){S.right++;party()}save();header()}
function party(){if(matchMedia('(prefers-reduced-motion:reduce)').matches)return;for(const c of '🎉⭐✨🎈💫🌟'){const s=document.createElement('span');s.className='burst';s.textContent=c;s.style.setProperty('--x',(Math.random()*300-150)+'px');s.style.setProperty('--y',(Math.random()*300-200)+'px');document.body.append(s);setTimeout(()=>s.remove(),900)}}

/* Public AI Lookup */
const API_URL='/api/lookup';
async function ask(words,src,tgt){
  const res=await fetch(API_URL,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({words,src,tgt})});
  if(!res.ok){const errText=await res.text().catch(()=>'');throw new Error(errText||`Lookup failed (${res.status}). Try again.`)}
  const r=await res.json();
  if(!Array.isArray(r))throw new Error('The answer was unreadable. Try again.');
  const str=v=>typeof v==='string'?v:'';
  return r.map((x,i)=>({w:str(x.w)||words[i],ipa:str(x.ipa),tr:str(x.tr),pos:str(x.pos),def:str(x.def),syn:[].concat(x.syn||[]).map(String),ant:[].concat(x.ant||[]).map(String),ex:[].concat(x.ex||[]).map(e=>({s:str(e?.s),t:str(e?.t)}))}))
}

/* Shared card */
const speakBtn=t=>`<button data-say="${esc(t)}" aria-label="Play pronunciation">🔊</button>`;
document.addEventListener('click',e=>{const b=e.target.closest('[data-say]');if(!b)return;e.stopPropagation();if(!window.speechSynthesis)return say('Audio isn’t supported in this browser.');const u=new SpeechSynthesisUtterance(b.dataset.say);u.lang=LANG[deck().src]||'';speechSynthesis.cancel();speechSynthesis.speak(u)},true);
const info=w=>`<div class="row"><span class="word">${esc(w.w)}</span>${speakBtn(w.w)}</div><div class="mut">${esc(w.ipa)} <i>${esc(w.pos)}</i></div><p><b>${esc(w.tr||'No translation yet')}</b><br>${esc(w.def)}</p>${w.syn?.length?`<div>Synonyms: ${esc(w.syn.join(', '))}</div>`:''}${w.ant?.length?`<div>Antonyms: ${esc(w.ant.join(', '))}</div>`:''}${(w.ex||[]).map(x=>`<div class="row">${speakBtn(x.s)}<span class="grow">${esc(x.s)}</span></div><details><summary class="mut">Show translation</summary>${esc(x.t)}</details>`).join('')}`;

/* Views */
let tab='Cards',timer,keyFn=null;
const V=h=>$('#view').innerHTML=h;
const empty=t=>V(`<div class="panel"><p>${t}</p><button class="pri" onclick="go('Decks')">Add words</button></div>`);
function header(){const d=deck(),w=d.words,acc=S.total?Math.round(100*S.right/S.total)+'%':'–';
 $('#deckSel').innerHTML=S.decks.map(x=>`<option value="${x.id}" ${x.id===d.id?'selected':''}>${esc(x.name)}</option>`).join('');
 $('#stats').innerHTML=[[w.filter(x=>x.ivl>=7).length,'mastered'],[w.filter(x=>x.due<=Date.now()).length,'due'],[S.last===day()||S.last===day(1)?S.streak:0,'day streak'],[acc,'accuracy']].map(([a,b])=>`<span><b>${a}</b> ${b}</span>`).join('')}
function go(t){clearInterval(timer);keyFn=null;tab=t;say('');$('#nav').innerHTML=['Cards','Lookup','Quiz','Games','Decks'].map(n=>`<button role="tab" aria-selected="${n===t}" onclick="go('${n}')">${{Cards:'🃏',Lookup:'🔎',Quiz:'❓',Games:'🎮',Decks:'📚'}[n]} ${n}</button>`).join('');header();({Cards,Lookup,Quiz,Games,Decks})[t]()}

function Cards(){const d=deck(),due=d.words.filter(w=>w.due<=Date.now()).sort((a,b)=>a.due-b.due),w=due[0];
 if(!d.words.length)return empty('This deck has no words yet.');
 if(!w){keyFn=null;return V(`<div class="panel"><h2>All caught up</h2><p>No cards are due. Try a quiz or a game.</p></div>`)}
 V(`<div class="scene"><div class="flip" tabindex="0" id="fc"><div class="panel face front"><div class="word">${esc(w.w)}</div><p class="mut">${esc(w.ipa)}</p><div>${speakBtn(w.w)}</div><p class="mut">Tap or press Space to flip</p></div><div class="panel face back" inert>${info(w)}</div></div></div><div class="opts">${['Again','Hard','Good','Easy'].map((n,i)=>`<button data-r="${i}" disabled>${i+1} ${n}</button>`).join('')}</div>`);
 const fc=$('#fc'),flip=()=>{const on=fc.classList.toggle('on');fc.children[0].inert=on;fc.children[1].inert=!on;document.querySelectorAll('[data-r]').forEach(b=>b.disabled=!on)};
 const rate=r=>{if(!fc.classList.contains('on'))return;const i=w.ivl;w.ivl=[0,Math.max(1,i*1.2),i?i*2.5:2,i?i*3.5:7][r];w.due=Date.now()+(r?w.ivl*864e5:6e4);touch();save();header();Cards()};
 fc.onclick=e=>{if(!e.target.closest('button,summary'))flip()};
 document.querySelectorAll('[data-r]').forEach(b=>b.onclick=()=>rate(+b.dataset.r));
 keyFn=e=>{if(e.code==='Space'&&!e.target.closest('button,summary')){e.preventDefault();flip()}else if(e.key>='1'&&e.key<='4')rate(e.key-1)}}

function Lookup(){const d=deck();
 V(`<form class="row" id="f"><input class="grow" id="q" required placeholder="Word or phrase in ${esc(d.src)} or ${esc(d.tgt)}"><button class="pri">Translate</button></form><div id="res"><p class="mut">Get a translation, synonyms, antonyms and examples.</p></div>`);
 $('#f').onsubmit=async e=>{e.preventDefault();const out=$('#res'),btn=$('#f button');btn.disabled=true;out.innerHTML='<p class="panel wait">Looking up…</p>';
  try{const[w]=await ask([$('#q').value.trim()],d.src,d.tgt);out.innerHTML=`<div class="panel">${info(w)}<div class="row"><button class="pri" id="sv">Save to Deck</button></div></div>`;
   out.querySelector('#sv').onclick=ev=>{if(d.words.some(x=>norm(x.w)===norm(w.w)))return say('That word is already in this deck.');d.words.push({...w,id:uid(),ivl:0,due:0});save();header();ev.target.textContent='Saved';ev.target.disabled=true}}
  catch(err){out.innerHTML=`<p class="no">${esc(err.message||'Lookup failed. Try again.')}</p>`}btn.disabled=false}}

/* Quiz */
const blank=w=>{for(const x of w.ex||[]){const i=x.s.toLowerCase().indexOf(w.w.toLowerCase());if(i>=0)return{s:x.s.slice(0,i)+'_____'+x.s.slice(i+w.w.length),t:x.t}}};
function Quiz(){V(`<div class="panel"><h2>Choose a quiz</h2><div class="opts"><button onclick="run('mc')">Multiple choice</button><button onclick="run('fill')">Fill in the blank</button><button onclick="run('syn')">Synonym and antonym match</button></div></div>`)}
function run(type){const all=deck().words;
 const pool=shuffle(all.filter(w=>type==='mc'?w.tr:type==='fill'?blank(w):w.syn?.length||w.ant?.length)).slice(0,8);
 if(!pool.length||(type!=='fill'&&all.length<4))return empty('This quiz needs at least 4 words with the right details.');
 let n=0,right=0;
 const next=()=>{const w=pool[n];if(!w)return V(`<div class="panel"><h2>You scored ${right} of ${pool.length}</h2><p>${right===pool.length?'Every answer correct.':'Review the missed words in Cards.'}</p><button class="pri" onclick="go('Quiz')">New quiz</button></div>`);
  let q,a,o;
  if(type==='mc'){q=`What does <mark>${esc(w.w)}</mark> mean?`;a=w.tr;o=all.map(x=>x.tr)}
  else if(type==='fill'){const b=blank(w);q=`${esc(b.s)}<br><span class="mut">${esc(b.t)}</span>`;a=w.w}
  else{const k=w.ant?.length&&(Math.random()<.5||!w.syn?.length)?'ant':'syn';a=w[k][0];q=`Pick ${k==='syn'?'a synonym':'an antonym'} of <mark>${esc(w.w)}</mark>`;o=all.flatMap(x=>[x.w,...(x.syn||[]),...(x.ant||[])]).filter(x=>x!==w.w&&!w.syn.includes(x)&&!w.ant.includes(x))}
  if(o)o=shuffle([a,...shuffle([...new Set(o)].filter(x=>x&&x!==a)).slice(0,3)]);
  V(`<div class="panel"><div class="mut">Question ${n+1} of ${pool.length}</div><h2>${q}</h2>${o?`<div class="opts">${o.map(x=>`<button data-o="${esc(x)}">${esc(x)}</button>`).join('')}</div>`:'<form class="row" id="f"><input id="ans" class="grow" autocomplete="off" required aria-label="Missing word"><button class="pri">Check</button></form>'}<div id="fb" aria-live="polite"></div></div>`);
  const done=ok=>{if(ok)right++;score(ok);document.querySelectorAll('#view .panel button,#ans').forEach(b=>{b.disabled=true;if(b.dataset.o===a)b.className='ok'});$('#fb').innerHTML=`<p class="${ok?'ok':'no'}">${ok?'Correct':'Not quite. The answer is '+esc(a)}</p><p><b>${esc(w.w)}</b>: ${esc(w.tr)}. ${esc(w.def)}</p><button class="pri" id="nx">Next</button>`;$('#nx').onclick=()=>{n++;next()};$('#nx').focus()};
  if(o)document.querySelectorAll('[data-o]').forEach(b=>b.onclick=()=>{if(b.dataset.o!==a)b.className='no';done(b.dataset.o===a)});
  else $('#f').onsubmit=e=>{e.preventDefault();done(norm($('#ans').value)===norm(a))}};
 next()}

/* Games */
function Games(){V(`<div class="panel"><h2>Speed match</h2><p>Pair each word with its synonym or antonym against the clock.</p><button class="pri" onclick="match()">Start matching</button></div><div class="panel"><h2>Cloze sprint</h2><p>Unscramble the word that completes each sentence. You have 60 seconds.</p><button class="pri" onclick="sprint()">Start sprint</button></div>`)}
function match(){const p=shuffle(deck().words.map(w=>{const s=w.syn?.[0],an=w.ant?.[0],useA=an&&(!s||Math.random()<.5),m=useA?an:s||w.tr;return m&&{id:w.id,a:w.w,b:m,k:useA?'opposite':s?'similar':'meaning'}}).filter(Boolean)).slice(0,6);
 if(p.length<3)return empty('Speed match needs at least 3 words with synonyms or translations.');
 const tiles=shuffle(p.flatMap(x=>[{id:x.id,t:x.a},{id:x.id,t:x.b+' ('+x.k+')'}]));let sel,found=0,pen=0;const t0=Date.now(),secs=()=>Math.round((Date.now()-t0)/1000)+pen;
 V(`<p id="clock">0 s</p><div class="opts">${tiles.map((x,i)=>`<button data-i="${i}">${esc(x.t)}</button>`).join('')}</div>`);
 timer=setInterval(()=>$('#clock').textContent=secs()+' s',500);
 document.querySelectorAll('[data-i]').forEach(b=>b.onclick=()=>{if(!sel){sel=b;b.className='pri';return}if(sel===b){sel=null;b.className='';return}
  const ok=tiles[sel.dataset.i].id===tiles[b.dataset.i].id;
  if(ok){[sel,b].forEach(x=>{x.disabled=true;x.className='ok'});say('Matched');if(++found===p.length){clearInterval(timer);touch();save();header();say(`Finished in ${secs()} seconds, including ${pen} penalty seconds.`)}}
  else{sel.className='';pen+=3;say('Not a pair. 3 seconds added.')}sel=null})}
function sprint(){const list=deck().words.filter(blank);if(!list.length)return empty('Cloze sprint needs words with example sentences.');
 let q=shuffle(list),pts=0,left=60,w;
 V(`<div class="panel"><p><b id="left">60</b> seconds, <b id="pts">0</b> solved</p><h2 id="s"></h2><p class="mut" id="h"></p><form class="row" id="f"><input id="ans" class="grow" autocomplete="off" aria-label="Missing word"><button class="pri">Check</button><button type="button" id="skip">Skip</button></form></div>`);
 const next=()=>{if(!q.length)q=shuffle(list);w=q.pop();const b=blank(w),l=window.Intl?.Segmenter?[...new Intl.Segmenter().segment(w.w)].map(g=>g.segment):[...w.w];let x=shuffle(l).join('');if(x===w.w)x=l.reverse().join('');$('#s').textContent=b.s;$('#h').textContent=`Letters: ${x}. ${b.t}`;$('#ans').value='';$('#ans').focus()};
 $('#f').onsubmit=e=>{e.preventDefault();const ok=norm($('#ans').value)===norm(w.w);score(ok);if(ok){pts++;$('#pts').textContent=pts;say('Correct');next()}else say('Try again, or skip.')};
 $('#skip').onclick=()=>{say('It was '+w.w);next()};
 timer=setInterval(()=>{$('#left').textContent=--left;if(!left){clearInterval(timer);V(`<div class="panel"><h2>Time. You solved ${pts}.</h2><button class="pri" onclick="sprint()">Play again</button></div>`)}},1000);next()}

/* Decks */
function rows(t){return t.split(/\r?\n/).filter(l=>l.trim()).map(l=>{const sep=l.includes('\t')?'\t':l.includes(';')?';':',';return l.split(new RegExp(sep+'(?=(?:[^"]*"[^"]*")*[^"]*$)')).map(c=>c.trim().replace(/^"|"$/g,'').replace(/""/g,'"'))}).filter((r,i)=>r[0]&&!(i===0&&/^word$/i.test(r[0])))}
function Decks(){const d=deck();
 V(`<div class="panel"><h2>Add words</h2><div class="row"><input id="name" class="grow" placeholder="New deck name (blank adds to ${esc(d.name)})"></div><div class="row">Learning <select id="src">${opt(d.src)}</select> translate to <select id="tgt">${opt(d.tgt)}</select></div><textarea id="txt" placeholder="One per line:\nperro\ngato, cat, noun"></textarea><div class="row"><input type="file" id="file" accept=".csv,.txt,.tsv"></div><p class="mut">Columns: word, translation, part of speech, definition. Languages apply to new decks.</p><button class="pri" id="add">Add words</button> <button id="fill">Fill in missing details</button></div><h2>${esc(d.name)} (${d.words.length})</h2>${d.words.map(w=>`<details class="panel"><summary><b>${esc(w.w)}</b> ${esc(w.tr)}</summary>${info(w)}<button data-del="${w.id}">Remove word</button></details>`).join('')||'<p class="mut">No words yet. Paste a list above.</p>'}<div class="row"><button id="deld">Delete this deck</button><button id="st">Add starter deck</button></div>`);
 $('#file').onchange=async e=>{const f=e.target.files[0];if(f)$('#txt').value=await f.text()};
 $('#add').onclick=()=>{const r=rows($('#txt').value),name=$('#name').value.trim();if(!r.length&&!name)return say('Paste at least one word.');let t=d;if(name){t={id:uid(),name,src:$('#src').value,tgt:$('#tgt').value,words:[]};S.decks.push(t);S.cur=t.id}
  let c=0;r.forEach(([w,tr='',pos='',def=''])=>{if(!t.words.some(x=>norm(x.w)===norm(w))){t.words.push({id:uid(),w,tr,pos,def,ipa:'',syn:[],ant:[],ex:[],ivl:0,due:0});c++}});save();go('Decks');say(`Added ${c} words.`)};
 $('#fill').onclick=async e=>{const todo=d.words.filter(w=>!w.ex?.length);if(!todo.length)return say('Every word already has details.');const btn=e.target;btn.disabled=true;
  try{for(let i=0;i<todo.length;i+=8){say(`Filling in ${i+1} of ${todo.length}…`);const part=todo.slice(i,i+8),r=await ask(part.map(w=>w.w),d.src,d.tgt);part.forEach((w,j)=>{const x=r[j];if(x)Object.assign(w,x,{w:w.w,tr:w.tr||x.tr})});save()}if(tab==='Decks'&&deck()===d){go('Decks');say('Details added.')}}
  catch(err){say(err.message||'Couldn’t fill in details. Try again.');btn.disabled=false}};
 document.querySelectorAll('[data-del]').forEach(b=>b.onclick=()=>{d.words=d.words.filter(w=>w.id!==b.dataset.del);save();go('Decks')});
 let sure=false;$('#deld').onclick=e=>{if(!sure){sure=true;e.target.textContent='Click again to delete';return}S.decks=S.decks.filter(x=>x.id!==d.id);if(!S.decks.length)S.decks=[starter()];S.cur=S.decks[0].id;save();go('Decks')};
 $('#st').onclick=()=>{const n=starter();S.decks.push(n);S.cur=n.id;save();go('Decks')}}

$('#deckSel').onchange=e=>{S.cur=e.target.value;save();go(tab)};
document.addEventListener('keydown',e=>{if(keyFn&&!e.ctrlKey&&!e.metaKey&&!e.altKey&&!e.target.closest('input,textarea,select'))keyFn(e)});
if(S.theme)document.documentElement.dataset.theme=S.theme;
$('#theme').onclick=()=>{const dark=S.theme?S.theme==='dark':matchMedia('(prefers-color-scheme:dark)').matches;S.theme=document.documentElement.dataset.theme=dark?'light':'dark';save()};
$('#nl').innerHTML=opt('French');$('#nf').innerHTML=opt('Italian');
const SEEDS={Beginner:['fast','happy','big','to begin','difficult','pretty','to help','expensive'],Intermediate:['to achieve','reliable','to improve','crowded','to borrow','generous','to decide','ancient'],Advanced:['meticulous','ephemeral','to mitigate','ubiquitous','candid','to thwart','frugal','resilient']};
$('#mkd').onclick=async e=>{const src=$('#nl').value,tgt=$('#nf').value,b=e.target;if(src===tgt)return say('Choose two different languages.');b.disabled=true;b.textContent='Creating…';
 try{const r=await ask(SEEDS[$('#lv').value],src,tgt);const d={id:uid(),name:src+' · '+$('#lv').value,src,tgt,words:r.map(w=>({...w,id:uid(),ivl:0,due:0}))};S.decks.push(d);S.cur=d.id;save();go('Cards');say(src+' deck created.')}
 catch(err){say(err.message||'Couldn’t create the deck. Try again.')}b.disabled=false;b.textContent='Create starter deck'};
go('Cards');
</script></body></html>
