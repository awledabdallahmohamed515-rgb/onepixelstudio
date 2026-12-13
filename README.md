[One Pixel.html](https://github.com/user-attachments/files/36295180/One.Pixel.html)
<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>One Pixel</title>
<meta name="claude:search" content="Website for One Pixel, an indie game studio. Features the studio's first game, The Last Origami, an action game about a small hero in a red scarf in a world folded from paper, with an animated pixel-grid hero section, studio principles and a contact section. Arabic and English, light and dark themes. Also called a game studio landing page or portfolio.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&family=Pixelify+Sans:wght@500;700&display=swap">
<style>
/* Layout: a pixel grid hero that grows from one red pixel, then a featured game, studio notes and contact. */
:root{
  --bg:#efe9ee; --surface:#f8f4f6; --fg:#1b1226; --muted:#5a4e67; --line:#cfc3d3; --accent:#c23a52; --on-accent:#ffffff; --violet:#3a2a55;
  --display:'Pixelify Sans','IBM Plex Sans Arabic',system-ui,sans-serif;
  --body:'Inter','IBM Plex Sans Arabic',system-ui,sans-serif;
}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){--bg:#140d1f;--surface:#1d1330;--fg:#efe7f0;--muted:#aa9db9;--line:#3a2c52;--accent:#ff5a74;--on-accent:#1b1226;--violet:#b9a6e6;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#140d1f;--surface:#1d1330;--fg:#efe7f0;--muted:#aa9db9;--line:#3a2c52;--accent:#ff5a74;--on-accent:#1b1226;--violet:#b9a6e6;color-scheme:dark}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--fg);font:400 1rem/1.65 var(--body);-webkit-font-smoothing:antialiased}
.wrap{max-width:1120px;margin-inline:auto;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
h1,h2,h3{font-family:var(--display);font-weight:700;line-height:1.1;margin:0;text-wrap:balance}
p{margin:0;max-width:62ch}
a{color:inherit}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.eyebrow{font:600 .75rem/1 var(--body);letter-spacing:.14em;text-transform:uppercase;color:var(--muted)}
[dir=rtl] .eyebrow{letter-spacing:0}

/* header */
header{display:flex;align-items:center;justify-content:space-between;gap:16px;padding-block:18px;position:relative;z-index:2}
.brand{display:flex;align-items:center;gap:10px;font:700 1.25rem/1 var(--display);text-decoration:none}
.px{width:12px;height:12px;background:var(--accent);display:inline-block;flex:none}
nav{display:flex;align-items:center;gap:6px;flex-wrap:wrap}
nav a{padding:8px 12px;text-decoration:none;font-weight:500;font-size:.95rem}
nav a:hover{color:var(--accent)}
.ctl{font:600 .8rem/1 var(--body);background:transparent;color:var(--fg);border:1px solid var(--line);padding:8px 10px;cursor:pointer;min-width:40px}
.ctl:hover{border-color:var(--accent);color:var(--accent)}

/* hero */
.hero{position:relative;overflow:hidden;border-bottom:1px solid var(--line)}
#grid{position:absolute;inset:0;width:100%;height:100%;display:block}
.hero-in{position:relative;padding-block:clamp(56px,11vw,128px) clamp(56px,9vw,104px);display:flex;flex-direction:column;gap:24px;align-items:flex-start;pointer-events:none}
.hero-in a,.hero-in button{pointer-events:auto}
.hero h1{font-size:clamp(2.6rem,9vw,6rem);max-width:12ch}
.hero .sub{font-size:clamp(1.05rem,2.2vw,1.3rem);color:var(--muted);max-width:44ch}
.cta{display:flex;gap:12px;flex-wrap:wrap}
.btn{display:inline-block;padding:13px 22px;font:600 .95rem/1 var(--body);text-decoration:none;border:1px solid var(--fg);background:transparent;color:var(--fg);cursor:pointer}
.btn.primary{background:var(--accent);border-color:var(--accent);color:var(--on-accent)}
.btn:hover{transform:translateY(-2px)}
.btn{transition:transform .15s}

/* game */
section{padding-block:clamp(56px,8vw,96px)}
.sec-h{display:flex;flex-direction:column;gap:12px;margin-bottom:36px}
.sec-h h2{font-size:clamp(1.9rem,4.6vw,3rem)}
.game{display:grid;grid-template-columns:minmax(0,5fr) minmax(0,6fr);gap:clamp(24px,5vw,56px);align-items:start}
.stage{background:var(--surface);border:1px solid var(--line);padding:20px;display:flex;flex-direction:column;gap:18px;min-width:0}
.hero-sprite{display:flex;justify-content:center;align-items:flex-end;min-height:150px;background-image:linear-gradient(var(--line) 1px,transparent 1px),linear-gradient(90deg,var(--line) 1px,transparent 1px);background-size:16px 16px;background-position:center bottom;padding:18px 0 0;border-bottom:2px solid var(--fg)}
.hero-sprite img{width:150px;height:auto;display:block;animation:bob 2.4s steps(4) infinite}
@keyframes bob{50%{transform:translateY(-6px)}}
.game-body{display:flex;flex-direction:column;gap:22px;min-width:0}
.game-body h3{font-size:clamp(1.7rem,3.6vw,2.4rem)}
.status{display:inline-flex;align-items:center;gap:8px;font:600 .8rem/1 var(--body);padding:7px 10px;border:1px solid var(--line);width:fit-content}
.status .px{width:8px;height:8px}
dl{display:grid;grid-template-columns:auto 1fr;gap:8px 20px;margin:0;font-size:.95rem}
dt{color:var(--muted)} dd{margin:0;font-weight:500}

/* studio */
.studio{background:var(--surface);border-block:1px solid var(--line)}
.studio-grid{display:grid;grid-template-columns:minmax(0,5fr) minmax(0,7fr);gap:clamp(24px,6vw,72px)}
.studio-grid>p{font-size:1.15rem;color:var(--muted)}
.studio-grid>p b{color:var(--fg);font-weight:600}
.pr{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:clamp(20px,4vw,40px);margin-top:48px}
.pr div{display:flex;flex-direction:column;gap:10px;border-top:2px solid var(--fg);padding-top:16px;min-width:0}
.pr h3{font-size:1.3rem}
.pr p{color:var(--muted);font-size:.97rem}

/* contact */
.contact{display:flex;flex-direction:column;gap:20px;align-items:flex-start}
.contact h2{font-size:clamp(1.9rem,4.6vw,3rem)}
.mail{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.mail code{font:600 1.1rem/1 var(--body);padding:13px 16px;border:1px dashed var(--fg);user-select:all;overflow-wrap:anywhere}
footer{border-top:1px solid var(--line);padding-block:28px;color:var(--muted);font-size:.9rem;display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}

@media (max-width:820px){
  .game,.studio-grid{grid-template-columns:minmax(0,1fr)}
  .pr{grid-template-columns:minmax(0,1fr)}
  nav a{padding:8px}
}
@media (max-width:480px){nav a{display:none}}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}.hero-sprite img{animation:none}.btn{transition:none}}
</style>

<div class="hero" id="top">
  <canvas id="grid" aria-hidden="true"></canvas>
  <div class="wrap">
    <header>
      <a class="brand" href="#top" aria-label="One Pixel" lang="en" dir="ltr"><span class="px"></span>One Pixel</a>
      <nav>
        <a href="#games" data-t="nav_games"></a>
        <a href="#studio" data-t="nav_studio"></a>
        <a href="#contact" data-t="nav_contact"></a>
        <button class="ctl" id="lang" type="button" aria-label="Language"></button>
        <button class="ctl" id="theme" type="button" aria-label="Theme">◐</button>
      </nav>
    </header>
    <div class="hero-in">
      <span class="eyebrow" data-t="kicker"></span>
      <h1 data-t="h1"></h1>
      <p class="sub" data-t="sub"></p>
      <div class="cta">
        <a class="btn primary" href="#games" data-t="cta1"></a>
        <a class="btn" href="#contact" data-t="cta2"></a>
      </div>
    </div>
  </div>
</div>

<section id="games"><div class="wrap">
  <div class="sec-h"><span class="eyebrow" data-t="g_eyebrow"></span><h2 data-t="g_h"></h2></div>
  <div class="game">
    <div class="stage">
      <div class="hero-sprite"><img src="data:image/png;base64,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" alt="" width="112" height="103"></div>
    </div>
    <div class="game-body">
      <span class="status"><span class="px"></span><span data-t="status"></span></span>
      <h3 lang="en" dir="ltr">The Last Origami</h3>
      <p data-t="g_p"></p>
      <p data-t="focus"></p>
      <dl>
        <dt data-t="k_genre"></dt><dd data-t="v_genre"></dd>
        <dt data-t="k_plat"></dt><dd data-t="v_plat"></dd>
      </dl>
    </div>
  </div>
</div></section>

<section class="studio" id="studio"><div class="wrap">
  <div class="studio-grid">
    <div class="sec-h" style="margin:0"><span class="eyebrow" data-t="s_eyebrow"></span><h2 data-t="s_h"></h2></div>
    <p data-t="s_p"></p>
  </div>
  <div class="pr">
    <div><h3 data-t="p1h"></h3><p data-t="p1"></p></div>
    <div><h3 data-t="p2h"></h3><p data-t="p2"></p></div>
    <div><h3 data-t="p3h"></h3><p data-t="p3"></p></div>
  </div>
</div></section>

<section id="contact"><div class="wrap contact">
  <span class="eyebrow" data-t="c_eyebrow"></span>
  <h2 data-t="c_h"></h2>
  <p data-t="c_p"></p>
  <div class="mail"><code id="addr">one-pixel@one-pixel-stodio.com</code><button class="btn" id="copy" type="button"></button></div>
</div></section>

<footer class="wrap"><span data-t="foot"></span><span lang="en" dir="ltr">© 2026 One Pixel</span></footer>

<script>
const T={
ar:{nav_games:'الألعاب',nav_studio:'الاستوديو',nav_contact:'تواصل',kicker:'استوديو ألعاب مستقل',h1:'بكسل واحد. عالم كامل.',sub:'نصنع ألعابًا صغيرة الحجم وكبيرة الإحساس، بأيدٍ قليلة وانتباه كبير لكل إطار.',cta1:'شاهد لعبتنا',cta2:'تواصل معنا',
g_eyebrow:'لعبتنا الأولى',g_h:'عالم من ورق، وبطل واحد',g_p:'في The Last Origami تلعب بطلًا صغيرًا بوشاح أحمر، في عالم كله مطوي من الورق.',
focus:'وضع التركيز: كل ضربة تشحن 0.4 ثانية، حتى ثانيتين من الوقت البطيء، وتوقفه متى شئت.',
k_genre:'النوع',v_genre:'أكشن',k_plat:'المنصة',v_plat:'المتصفح',status:'قيد التطوير',
s_eyebrow:'عن الاستوديو',s_h:'نبدأ من بكسل',s_p:'One Pixel استوديو صغير يؤمن أن بكسلًا واحدًا في مكانه الصحيح يكفي ليحرّك لاعبًا. نبدأ من فكرة واحدة، نبنيها حتى تُلعب، ثم نصقلها حتى تُحَسّ.',
p1h:'ابدأ صغيرًا',p1:'نختبر كل فكرة بأبسط شكل ممكن قبل أن نزيّنها.',p2h:'العب أولًا',p2:'لا تدخل ميزة إلى اللعبة قبل أن تُجرَّب باليد.',p3h:'الإحساس قبل الحجم',p3:'نقيس اللعبة بما تحسّه اليد، لا بعدد الملفات.',
c_eyebrow:'تواصل',c_h:'تحب أن نتحدث؟',c_p:'للتعاون أو الصحافة أو تجربة نسخة اللعب المبكرة.',copy:'انسخ البريد',copied:'تم النسخ',foot:'صُنع ببكسل واحد في كل مرة.'},
en:{nav_games:'Games',nav_studio:'Studio',nav_contact:'Contact',kicker:'Independent game studio',h1:'One pixel. A whole world.',sub:'We make small games with a big feel, with few hands and close attention to every frame.',cta1:'See our game',cta2:'Get in touch',
g_eyebrow:'Our first game',g_h:'A paper world, one hero',g_p:'In The Last Origami you play a small hero in a red scarf, in a world folded entirely from paper.',
focus:'Focus mode: each hit charges 0.4 seconds, up to two seconds of slow motion, and you can stop it whenever you like.',
k_genre:'Genre',v_genre:'Action',k_plat:'Platform',v_plat:'Browser',status:'In development',
s_eyebrow:'About the studio',s_h:'We start from one pixel',s_p:'One Pixel is a small studio that believes a single pixel in the right place is enough to move a player. We start with one idea, build it until it plays, then polish it until it feels right.',
p1h:'Start small',p1:'We test every idea in its simplest form before we dress it up.',p2h:'Play first',p2:'No feature goes into the game before someone has tried it by hand.',p3h:'Feel over size',p3:'We measure a game by what the hands feel, not by how many files it has.',
c_eyebrow:'Contact',c_h:'Want to talk?',c_p:'For collaboration, press, or the early playtest build.',copy:'Copy email',copied:'Copied',foot:'Made one pixel at a time.'}
};
const root=document.documentElement;
let lang='ar';
try{const s=localStorage.getItem('op-lang');if(s==='en'||s==='ar')lang=s}catch(e){}
function applyLang(){
  const d=T[lang];root.lang=lang;root.dir=lang==='ar'?'rtl':'ltr';
  document.querySelectorAll('[data-t]').forEach(el=>{el.textContent=d[el.dataset.t]});
  document.getElementById('lang').textContent=lang==='ar'?'EN':'عربي';
  document.getElementById('copy').textContent=d.copy;
  try{localStorage.setItem('op-lang',lang)}catch(e){}
}
document.getElementById('lang').onclick=()=>{lang=lang==='ar'?'en':'ar';applyLang()};
document.getElementById('theme').onclick=()=>{
  const dark=root.dataset.theme?root.dataset.theme==='dark':matchMedia('(prefers-color-scheme: dark)').matches;
  root.dataset.theme=dark?'light':'dark';
};
applyLang();

/* copy email */
document.getElementById('copy').onclick=async function(){
  const t=document.getElementById('addr');
  try{await navigator.clipboard.writeText(t.textContent)}catch(e){const r=document.createRange();r.selectNodeContents(t);const s=getSelection();s.removeAllRanges();s.addRange(r)}
  this.textContent=T[lang].copied;setTimeout(()=>{this.textContent=T[lang].copy},1600);
};

/* hero: a grid that grows from one red pixel */
(function(){
  const cv=document.getElementById('grid'),ctx=cv.getContext('2d'),S=14,G=2;
  const reduce=matchMedia('(prefers-reduced-motion: reduce)').matches;
  let w=0,h=0,dpr=1,mx=-999,my=-999,t0=performance.now();
  function size(){dpr=Math.min(2,devicePixelRatio||1);w=cv.clientWidth;h=cv.clientHeight;cv.width=w*dpr;cv.height=h*dpr;ctx.setTransform(dpr,0,0,dpr,0,0)}
  size();addEventListener('resize',size);
  const hero=cv.parentElement;
  hero.addEventListener('pointermove',e=>{const r=cv.getBoundingClientRect();mx=e.clientX-r.left;my=e.clientY-r.top});
  hero.addEventListener('pointerleave',()=>{mx=my=-999});
  const hash=(x,y)=>{const n=Math.sin(x*12.9898+y*78.233)*43758.5453;return n-Math.floor(n)};
  let tick=0,fg='#000',ac='#c00';
  function frame(now){
    if(tick++%20===0){const cs=getComputedStyle(document.documentElement);fg=cs.getPropertyValue('--fg').trim()||fg;ac=cs.getPropertyValue('--accent').trim()||ac}
    const k=reduce?1:Math.min(1,(now-t0)/2200),e=1-Math.pow(1-k,3),maxR=Math.hypot(w,h)*.75,R=e*maxR;
    ctx.clearRect(0,0,w,h);
    const cols=Math.ceil(w/S),rows=Math.ceil(h/S),cx=w/2,cy=h*.45;
    for(let r=0;r<rows;r++)for(let c=0;c<cols;c++){
      const x=c*S,y=r*S,px=x+S/2,py=y+S/2,d=Math.hypot(px-cx,py-cy);
      let a=0,col=fg;
      if(d<R){a=.05+.07*hash(c,r)+(.03*Math.sin(now/900+c*.4+r*.3))}
      if(k<1&&Math.abs(d-R)<S*1.6){a=.55;col=ac}
      const dm=Math.hypot(px-mx,py-my);
      if(dm<110&&d<R){a=Math.max(a,(1-dm/110)*.75);col=ac}
      if(a>0){ctx.globalAlpha=Math.max(0,a);ctx.fillStyle=col;ctx.fillRect(x+G/2,y+G/2,S-G,S-G)}
    }
    ctx.globalAlpha=1;ctx.fillStyle=ac;const o=Math.round(cx/S)*S-S/2,p=Math.round(cy/S)*S-S/2;ctx.fillRect(o,p,S,S);
    if(!reduce||tick<2)requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
})();
</script>

</body></html>
