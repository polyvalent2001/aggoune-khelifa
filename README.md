 Bonjour, futurs MNS 
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>AGGOUNE KHELIFA  BPJEPS AAN 2026   CFFMNS </title>
<style>
:root{--bg:#0e0a16;--card:#1b1429;--m:#a66cff;--j:#ffd23f;--r:#ff5470;--t:#f4efff;--s:#b9aed0}
*{box-sizing:border-box;margin:0;padding:0}
body{background:radial-gradient(circle at 50% -10%,#3a2160,var(--bg) 55%) fixed;color:var(--t);font:16px/1.55 system-ui,sans-serif;padding:16px;max-width:980px;margin:auto}
h1{font-size:1.7rem;text-align:center;text-shadow:0 2px 0 #7a46d1,0 4px 0 #4d2a8c,0 8px 16px #000}
h2{font-size:1.15rem;color:var(--j);margin-bottom:8px}
nav{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:16px 0}
button{font:600 .95rem system-ui;color:#fff;background:#6d3fc0;border:0;border-radius:12px;padding:10px 14px;box-shadow:0 5px 0 #3c2070;cursor:pointer}
button:active{transform:translateY(4px);box-shadow:0 1px 0 #3c2070}
button.on{background:var(--j);color:#231600;box-shadow:0 5px 0 #a37d00}
button:focus-visible,input:focus-visible,summary:focus-visible{outline:3px solid var(--j);outline-offset:2px}
section{display:none}section.on{display:block}
.box{background:var(--card);border:1px solid #3a2b58;border-radius:18px;padding:16px;margin-bottom:14px;box-shadow:0 10px 24px #0008}
canvas{width:100%;height:440px;touch-action:none;cursor:grab;display:block}
.row{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-top:10px}
.scene{perspective:1100px;height:260px;cursor:pointer}
.flip{position:relative;width:100%;height:100%;transform-style:preserve-3d;transition:transform .6s}
.flip.r{transform:rotateY(180deg)}
.face{position:absolute;inset:0;display:grid;place-items:center;text-align:center;padding:24px;border-radius:22px;backface-visibility:hidden;-webkit-backface-visibility:hidden;font-size:1.3rem;font-weight:700;background:linear-gradient(145deg,#4b2a85,#22163a);border:2px solid var(--m);box-shadow:0 14px 30px #0009}
.back{transform:rotateY(180deg);background:linear-gradient(145deg,#ffd23f,#e8a900);color:#231600;border-color:#fff2b0}
input[type=range]{width:100%;accent-color:var(--j)}
input[type=number]{width:110px;background:#0e0a16;color:#fff;border:1px solid var(--m);border-radius:8px;padding:8px;font-size:1rem}
label{display:inline-block;margin:4px 10px 4px 0}
.res{font-weight:700;font-size:1.1rem;margin-top:8px}.ok{color:#5ee6a0}.ko{color:var(--r)}
.flask{width:90px;height:120px;margin:10px auto;border:3px solid #fff6;border-top:0;border-radius:0 0 30px 30px;position:relative;overflow:hidden}
.flask i{position:absolute;inset:30% 0 0;transition:background .3s}
.opt{display:block;width:100%;text-align:left;margin:10px 0}
.opt.ok{background:#14805a;color:#fff}.opt.ko{background:#b3263f;color:#fff}
summary{cursor:pointer;font-weight:700;color:var(--j)}details{margin-bottom:10px}ul{padding-left:20px}
@media(max-width:600px){canvas{height:360px}}
@media(prefers-reduced-motion:reduce){.flip{transition:none}}
</style>
</head>
<body>
<h1>🏊AGGOUNE KHELIFA  BPJEPS AAN 2026   CFFMNS </h1>
<nav id="nav"></nav>

<section id="s0">
  <div class="box">
    <canvas id="cv" aria-label="Circuit hydraulique en 3D"></canvas>
    <p style="text-align:center;color:var(--s);font-size:.85rem">Glisse pour tourner · touche un élément pour l'expliquer</p>
    <div class="row">
      <button id="tour">💧 Suivre une goutte</button>
      <button id="prev">◀ Avant</button><button id="next">Après ▶</button>
      <button id="spin">⟳ Rotation</button>
    </div>
  </div>
  <div class="box" aria-live="polite"><h2 id="it"></h2><p id="ip"></p></div>
</section>

<section id="s1">
  <div class="scene" id="scene" tabindex="0" role="button" aria-label="Retourner la carte"><div class="flip" id="flip"><div class="face" id="fq"></div><div class="face back" id="fa"></div></div></div>
  <div class="row"><button id="again">❌ À revoir</button><button id="know">✅ Je sais</button></div>
  <p id="fc" style="text-align:center;margin-top:10px"></p>
</section>

<section id="s2">
  <div class="box"><h2>pH et efficacité du chlore (sans stabilisant, 25 °C)</h2>
    <label for="ph">pH : <b id="phv"></b></label><input type="range" id="ph" min="6.5" max="8.2" step="0.1" value="7.2">
    <label for="cl">Chlore libre (mg/L)</label><input type="number" id="cl" step="0.1" min="0" value="1.2">
    <div class="flask"><i id="liq"></i></div><p class="res" id="phr"></p><p style="color:var(--s);font-size:.85rem">Couleur du rouge de phénol : simulation indicative.</p>
  </div>
  <div class="box"><h2>DPD : chlore combiné</h2>
    <label>DPD1 <input type="number" id="d1" step="0.1" value="1.2"></label><label>DPD1 + DPD3 <input type="number" id="d3" step="0.1" value="1.8"></label><p class="res" id="dr"></p>
  </div>
  <div class="box"><h2>Temps de recyclage</h2>
    <label>Longueur (m) <input type="number" id="L" value="25"></label><label>Largeur (m) <input type="number" id="l" value="10"></label><label>Profondeur moyenne (m) <input type="number" id="h" step="0.1" value="2"></label><label>Débit (m³/h) <input type="number" id="q" value="100"></label>
    <p class="res" id="tr"></p><p style="color:var(--s);font-size:.85rem">Bassin rectangulaire classique, neuf ou rénové depuis 2022 : 1 h 30 jusqu'à 1,50 m, 4 h au-delà.</p>
  </div>
</section>

<section id="s3"><div class="box" id="quiz" aria-live="polite"></div></section>
<section id="s4" ></section>

<script>
const $=id=>document.getElementById(id);
/* Onglets */
['🧊 Circuit 3D','🃏 Cartes','🧪 Labo','🎯 Quiz','📘 Cours'].forEach((n,i)=>{const b=document.createElement('button');b.textContent=n;b.onclick=()=>show(i);$('nav').appendChild(b)});
function show(i){[...$('nav').children].forEach((b,k)=>b.classList.toggle('on',k===i));document.querySelectorAll('section').forEach((s,k)=>s.classList.toggle('on',k===i));if(i===0)resize()}

/* ---------- Circuit 3D ---------- */
const E=[ // nom, x, z, largeur, profondeur, hauteur, couleur, explication
['Bassin',-200,-90,150,100,30,'#2fa8e0',"Les baigneurs apportent sueur, urine, cheveux, cosmétiques. L'eau doit être désinfectée et recyclée en continu."],
['Goulotte',-60,-90,26,100,44,'#8fd8ff',"L'eau de surface, la plus chargée en impuretés, déborde dans la goulotte. Au moins 50 % du débit de recyclage est repris en surface."],
['Bac tampon',60,-90,80,70,55,'#4f7dff',"Réservoir qui limite les variations de niveau, récupère la surverse, protège les pompes et reçoit l'eau neuve (30 L minimum par baigneur et par jour)."],
['Préfiltre + pompe',200,-90,60,50,45,'#ff5470',"Le panier retient cheveux et débris. La pompe fait circuler l'eau : elle ne filtre pas."],
['Filtre',200,100,70,70,95,'#d9a84e',"Il retient les particules (sable, verre, diatomées). Encrassé, la perte de charge monte : on fait un contre-lavage."],
['Chauffage',70,100,70,50,45,'#ff8a3d',"L'échangeur thermique transmet la chaleur sans mélanger les deux fluides."],
['Désinfection + pH',-60,100,60,50,60,'#a66cff',"Des sondes mesurent, le régulateur commande les pompes doseuses. Le désinfectant est injecté après le filtre, jamais dans le bassin."],
['Refoulement',-200,100,70,26,30,'#ffd23f',"Les buses renvoient l'eau traitée dans le bassin, de façon homogène. Et le cycle recommence."]];
const cv=$('cv'),g=cv.getContext('2d');let yaw=-.5,pitch=.65,sel=0,auto=false,tour=null,W,H,hits=[],t=0;
function resize(){const d=devicePixelRatio||1;W=cv.clientWidth;H=cv.clientHeight;cv.width=W*d;cv.height=H*d;g.setTransform(d,0,0,d,0,0)}
function P(x,y,z){const c=Math.cos(yaw),s=Math.sin(yaw),X=x*c-z*s,Z=x*s+z*c,cp=Math.cos(pitch),sp=Math.sin(pitch),Y=y*cp+Z*sp,D=Z*cp-y*sp,f=900/(900+D),k=Math.min(W/540,1.35)*f;return[W/2+X*k,H/2-Y*k+15,D]}
const shade=(h,k)=>'#'+[1,3,5].map(i=>Math.min(255,parseInt(h.substr(i,2),16)*k|0).toString(16).padStart(2,'0')).join('');
function poly(p,fill,stroke){g.beginPath();p.forEach((q,i)=>i?g.lineTo(q[0],q[1]):g.moveTo(q[0],q[1]));g.closePath();g.fillStyle=fill;g.fill();g.strokeStyle=stroke;g.stroke()}
function draw(){
  g.clearRect(0,0,W,H);g.lineWidth=1;
  for(let i=-300;i<=300;i+=60){g.strokeStyle='#ffffff14';[[[i,0,-200],[i,0,200]],[[-300,0,i*.66],[300,0,i*.66]]].forEach(l=>{g.beginPath();g.moveTo(...P(...l[0]).slice(0,2));g.lineTo(...P(...l[1]).slice(0,2));g.stroke()})}
  /* tuyaux et gouttes */
  E.forEach((a,i)=>{const b=E[(i+1)%8],p=P(a[1],8,a[2]),q=P(b[1],8,b[2]);g.lineCap='round';g.strokeStyle='#54406f';g.lineWidth=10;g.beginPath();g.moveTo(p[0],p[1]);g.lineTo(q[0],q[1]);g.stroke();
    for(let k=0;k<4;k++){const u=(t+k/4)%1,r=P(a[1]+(b[1]-a[1])*u,8,a[2]+(b[2]-a[2])*u);g.fillStyle=i>=6?'#7fffd4':i>=4?'#aee9ff':'#c9b27a';g.beginPath();g.arc(r[0],r[1],4,0,7);g.fill()}});
  g.lineWidth=1;hits=[];
  E.map((e,i)=>[e,i,P(e[1],e[5]/2,e[2])[2]]).sort((a,b)=>b[2]-a[2]).forEach(([e,i])=>{
    const[,x,z,w,d,h,col]=e,v=[];for(const y of[0,h])for(const[dx,dz]of[[-1,-1],[1,-1],[1,1],[-1,1]])v.push(P(x+dx*w/2,y,z+dz*d/2));
    const F=[[0,1,5,4,.75],[1,2,6,5,.55],[2,3,7,6,.7],[3,0,4,7,.5],[4,5,6,7,1.1]];
    F.map(f=>[f,f.slice(0,4).reduce((s,k)=>s+v[k][2],0)]).sort((a,b)=>b[1]-a[1]).forEach(([f])=>poly(f.slice(0,4).map(k=>v[k]),shade(col,f[4]*(i===sel?1.15:.85)),i===sel?'#fff':'#0006'));
    hits.push({i,v});
  });
  E.forEach((e,i)=>{const p=P(e[1],e[5]+22,e[2]),s=(i+1)+'. '+e[0];g.font=(i===sel?'bold 13px':'11px')+' system-ui';const w=g.measureText(s).width+10,x=Math.max(2,Math.min(W-w-2,p[0]-w/2));g.fillStyle=i===sel?'#ffd23f':'#000b';g.fillRect(x,p[1]-10,w,18);g.fillStyle=i===sel?'#231600':'#fff';g.fillText(s,x+5,p[1]+3)});
}
function pick(i){sel=(i+8)%8;$('it').textContent=(sel+1)+'. '+E[sel][0];$('ip').textContent=E[sel][7]}
let drag=null;
cv.onpointerdown=e=>{drag={x:e.clientX,y:e.clientY,m:0};cv.setPointerCapture(e.pointerId)};
cv.onpointermove=e=>{if(!drag)return;const dx=e.clientX-drag.x,dy=e.clientY-drag.y;drag.m+=Math.abs(dx)+Math.abs(dy);yaw+=dx*.008;pitch=Math.max(.2,Math.min(1.3,pitch+dy*.006));drag.x=e.clientX;drag.y=e.clientY};
cv.onpointerup=e=>{if(drag&&drag.m<8){const r=cv.getBoundingClientRect(),x=e.clientX-r.left,y=e.clientY-r.top;for(let n=hits.length-1;n>=0;n--){const h=hits[n],xs=h.v.map(p=>p[0]),ys=h.v.map(p=>p[1]);if(x>=Math.min(...xs)&&x<=Math.max(...xs)&&y>=Math.min(...ys)&&y<=Math.max(...ys)){pick(h.i);break}}}drag=null};
cv.onpointercancel=()=>drag=null;
function stop(){clearInterval(tour);tour=null;$('tour').classList.remove('on')}
$('tour').onclick=()=>{if(tour)return stop();pick(0);$('tour').classList.add('on');tour=setInterval(()=>pick(sel+1),5000)};
$('next').onclick=()=>{stop();pick(sel+1)};$('prev').onclick=()=>{stop();pick(sel-1)};
$('spin').onclick=()=>{auto=!auto;$('spin').classList.toggle('on',auto)};
(function loop(){if($('s0').classList.contains('on')){t=(t+.005)%1;if(auto&&!drag)yaw+=.004;draw()}requestAnimationFrame(loop)})();
addEventListener('resize',resize);

/* ---------- Cartes ---------- */
const C=[["Que signifie pH ?","Potentiel hydrogène"],["Quel réactif mesure le pH ?","Le rouge de phénol"],["pH réglementaire (eau douce chlorée) ?","6,9 à 7,7"],["Que mesure le DPD1 ?","Le chlore libre"],["Que donne DPD1 + DPD3 ?","Le chlore total"],["Formule du chlore combiné ?","Total − Libre"],["Chlore combiné maximum ?","0,6 mg/L"],["Forme la plus désinfectante ?","HClO, l'acide hypochloreux"],["Chlore libre actif (sans stabilisant) ?","0,4 à 1,4 mg/L"],["Chlore disponible (avec stabilisant) ?","2 à 5 mg/L"],["Stabilisant maximum ?","75 mg/L"],["NCl₃ ?","Trichloramine : volatile et irritante"],["Que mesure le TAC ?","Bicarbonates et carbonates : le pouvoir tampon"],["Que mesure le TH ?","La dureté (calcium, magnésium)"],["Rôle du stabilisant ?","Protéger le chlore des UV"],["Turbidité en sortie de filtre ?","0,5 NFU maximum"],["Eau neuve par baigneur et par jour ?","30 L minimum"],["Recyclage d'un bassin de plus de 1,50 m ?","4 h maximum"],["Rôle du bac tampon ?","Limiter les variations de niveau, récupérer la surverse, protéger les pompes"],["Acide + produit chloré ?","DANGER : gaz toxique"]];
let deck=C.map((_,i)=>i),known=0;
function card(){const f=$('flip');f.style.transition='none';f.classList.remove('r');f.offsetWidth;f.style.transition='';
  if(!deck.length){$('fq').textContent='🏆 Bravo ! Touche pour recommencer';$('fa').textContent='On recommence';}else{$('fq').textContent=C[deck[0]][0];$('fa').textContent=C[deck[0]][1]}
  $('fc').textContent=known+' / '+C.length+' cartes maîtrisées'}
function turn(){if(!deck.length){deck=C.map((_,i)=>i);known=0;return card()}$('flip').classList.toggle('r')}
$('scene').onclick=turn;$('scene').onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();turn()}};
$('know').onclick=()=>{if(deck.length){deck.shift();known++;card()}};
$('again').onclick=()=>{if(deck.length){deck.push(deck.shift());card()}};

/* ---------- Labo ---------- */
const fr=(n,d=2)=>n.toFixed(d).replace('.',',');
function lab(){
  const ph=+$('ph').value,cl=+$('cl').value,f=1/(1+10**(ph-7.54)),a=cl*f;
  $('phv').textContent=fr(ph,1);
  const stops=[[6.5,48],[7,35],[7.4,12],[7.8,350],[8.2,320]];let hue=stops[0][1];for(let i=1;i<stops.length;i++){const[p0,h0]=stops[i-1],[p1,h1]=stops[i];if(ph>=p0&&ph<=p1){let d=((h1-h0+540)%360)-180;hue=h0+d*(ph-p0)/(p1-p0)}}
  $('liq').style.background=`hsl(${(hue+360)%360} 85% 52%)`;
  const okp=ph>=6.9&&ph<=7.7,oka=a>=.4&&a<=1.4;
  $('phr').innerHTML=`HClO : ${Math.round(f*100)} % · chlore actif : ${fr(a)} mg/L<br><span class="${okp?'ok':'ko'}">pH ${okp?'conforme':'non conforme'}</span> · <span class="${oka?'ok':'ko'}">chlore actif ${oka?'conforme':'non conforme'}</span>`;
  const d1=+$('d1').value,d3=+$('d3').value,c=Math.round((d3-d1)*100)/100;
  $('dr').innerHTML=c<0?'<span class="ko">Impossible : le total ne peut pas être inférieur au libre.</span>':`Chlore combiné : ${fr(c)} mg/L <span class="${c<=.6?'ok':'ko'}">${c<=.6?'conforme':'non conforme : agir'}</span>`;
  const V=$('L').value*$('l').value*$('h').value,q=+$('q').value,max=+$('h').value<=1.5?1.5:4,T=V/q;
  $('tr').innerHTML=V>0&&q>0?`Volume : ${fr(V,0)} m³ · T = ${fr(T)} h <span class="${T<=max?'ok':'ko'}">${T<=max?'conforme':'non conforme'} (max ${fr(max,1)} h)</span><br>Débit minimal : ${Math.ceil(V/max)} m³/h`:'Saisis des valeurs positives.';
}
document.querySelectorAll('#s2 input').forEach(i=>i.oninput=lab);

/* ---------- Quiz (la 1re réponse est la bonne, l'ordre est mélangé) ---------- */
const Q=[["Que mesure le DPD1 ?","Le chlore libre","Le chlore total","Le chlore combiné"],["Libre 1,1 et total 1,6 : combiné ?","0,5 mg/L","2,7 mg/L","1,6 mg/L"],["Quand le pH monte, le chlore…","désinfecte moins bien","désinfecte mieux","ne change pas"],["La trichloramine est…","NCl₃","NH₂Cl","NHCl₂"],["Un TAC trop bas provoque…","un pH instable","du tartre","une eau plus dure"],["Le TH mesure…","la dureté","le trouble","l'alcalinité"],["Le stabilisant protège le chlore…","des UV","du calcaire","des baigneurs"],["Stabilisant trop élevé : que faire ?","Vidange partielle et eau neuve","Lavage du filtre","Ajouter du TAC"],["Qui fait circuler l'eau ?","La pompe","Le filtre","Le bac tampon"],["Après la goulotte, l'eau va vers…","le bac tampon","les buses","le bassin"],["Où injecte-t-on le désinfectant ?","Après la filtration","Directement dans le bassin","Dans la goulotte"],["Filtre encrassé : la perte de charge…","augmente","diminue","disparaît"],["On ne voit plus le fond du bassin :","évacuer et alerter","attendre la fin de séance","ajouter des bouées"],["Volume 500 m³, débit 100 m³/h : T = ?","5 h","0,2 h","50 h"],["Pour baisser le pH, on utilise…","du bisulfate de sodium","du carbonate de sodium","de l'acide cyanurique"]];
let order,n,score;
const mix=a=>{a=[...a];for(let i=a.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[a[i],a[j]]=[a[j],a[i]]}return a};
let best=0;try{best=+localStorage.getItem('bpjeps3d')||0}catch(e){}
function start(){order=mix(Q);n=0;score=0;ask()}
function el(tag,txt,cls){const e=document.createElement(tag);e.textContent=txt;if(cls)e.className=cls;return e}
function ask(){const z=$('quiz');z.textContent='';
  if(n===order.length){if(score>best){best=score;try{localStorage.setItem('bpjeps3d',best)}catch(e){}}const b=el('button','Recommencer');b.onclick=start;z.append(el('h2',`Score : ${score} / ${order.length}`),el('p',`Meilleur score : ${best} / ${order.length}`),b);return}
  const[q,good,...bad]=order[n];z.append(el('p',`Question ${n+1} / ${order.length} · score ${score}`),el('h2',q));
  mix([good,...bad]).forEach(r=>{const b=el('button',r,'opt');b.onclick=()=>{const all=[...z.querySelectorAll('.opt')];all.forEach(x=>{x.disabled=true;if(x.textContent===good)x.classList.add('ok')});if(r===good)score++;else b.classList.add('ko');const s=el('button',r===good?'Bravo ! Suivant ▶':'Raté. Suivant ▶');s.onclick=()=>{n++;ask()};z.append(s)};z.append(b)})}

/* ---------- Cours ---------- */
const K=[["pH",["Acide < 7 < basique ; réactif : rouge de phénol","Légal : 6,9 à 7,7 (confort visé : 7,0 à 7,4)","Trop haut : chlore moins efficace, tartre. Trop bas : corrosion, irritations"]],["Chlore",["Libre = HClO + ClO⁻ ; actif = HClO","Combiné = total − libre (max 0,6 mg/L)","Sans stabilisant : actif 0,4 à 1,4 mg/L","Stabilisant ≥ 15 mg/L : disponible 2 à 5 mg/L"]],["Chloramines",["NH₂Cl, NHCl₂, NCl₃","NCl₃ passe dans l'air : yeux et voies respiratoires","Prévenir : douche, ventilation, eau neuve, filtration"]],["TAC, TH, stabilisant",["TAC : tampon, repère 8 à 12 °f","TH : dureté","Stabilisant : anti-UV, max 75 mg/L"]],["Hydraulique",["Bassin → goulotte → bac tampon → préfiltre et pompe → filtre → chauffage → désinfection et pH → buses","Cycle max : pataugeoire 15 min, ≤ 1,50 m 1 h 30, > 1,50 m 4 h, plongeon 8 h (bassins depuis 2022)","Eau neuve : 30 L par baigneur et par jour"]],["Sécurité",["Jamais acide + chlore","Jamais chlore stabilisé + hypochlorite de calcium","Gants, lunettes, FDS, ventilation"]]];
K.forEach(([titre,l],i)=>{const d=el('details','','box');d.open=!i;const u=document.createElement('ul');l.forEach(x=>u.append(el('li',x)));d.append(el('summary',titre),u);$('s4').append(d)});

show(0);pick(0);card();lab();start();
</script>
</body>
</html>
