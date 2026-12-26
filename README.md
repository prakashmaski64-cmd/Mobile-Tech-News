<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Mobile Tech News & Gadget Reviews</title>
<meta name="claude:search" content="A demo gadget review website with news, guides, reviews, filters, device comparison, comments, ratings, a rule-based chat assistant, an admin dashboard, and a live updates & auto-refresh control center.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#f3f6fb;--card:#fff;--ink:#101a33;--mute:#56617a;--line:#d5ddeb;--blue:#2447e6;--on:#fff;--hi:#ffd43b;--ok:#16a34a;--warn:#d97706;--err:#dc2626;color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0e1528;--card:#18213a;--ink:#eaf0ff;--mute:#a4b0cc;--line:#2c3856;--blue:#8aa0ff;--on:#0e1528;--ok:#4ade80;--warn:#fbbf24;--err:#f87171;color-scheme:dark}}
:root[data-theme=dark]{--bg:#0e1528;--card:#18213a;--ink:#eaf0ff;--mute:#a4b0cc;--line:#2c3856;--blue:#8aa0ff;--on:#0e1528;--ok:#4ade80;--warn:#fbbf24;--err:#f87171;color-scheme:dark}
:root{box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}*{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 system-ui,sans-serif}
h1,h2,h3{font-family:'Bricolage Grotesque',system-ui;line-height:1.15;margin:.3em 0}h1{font-size:clamp(2rem,6vw,3.4rem)}
a{color:var(--blue)}header,main,footer{max-width:1040px;margin:auto;padding:12px 16px}
header{display:flex;flex-wrap:wrap;gap:14px;align-items:center;border-bottom:3px solid var(--ink)}header b{font:800 1.3rem 'Bricolage Grotesque',system-ui;margin-right:auto}nav{display:flex;flex-wrap:wrap;gap:10px;align-items:center}nav a{text-decoration:none;color:var(--ink)}
.pill{display:inline-block;border:1px solid var(--line);border-radius:999px;padding:4px 10px;margin:3px;font-size:.86rem}.feature{background:linear-gradient(135deg,var(--blue),#6b7fff);color:white;padding:22px;border-radius:12px;margin:14px 0}.feature a{color:white}.muted{color:var(--mute)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px}
.grid-2{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr));gap:16px}
.card{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:14px}
.pic{height:150px;display:grid;place-items:center}.pic i{display:block;width:70px;height:130px;border:4px solid var(--ink);border-radius:14px;background:var(--blue)}.pic .Smartwatch{width:80px;height:90px;border-radius:26px}.pic .Earbuds{width:100px;height:60px;border-radius:40px}.pic .Tablet{width:110px}.pic .Accessory{width:90px;height:90px;border-radius:50%}
.score{display:inline-block;background:var(--hi);color:#101a33;font-weight:700;padding:0 8px;border-radius:4px}
input,select,textarea,button{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:6px;padding:7px 10px;max-width:100%}
button{background:var(--blue);color:var(--on);border:0;cursor:pointer}
button.ghost{background:transparent;color:var(--ink);border:1px solid var(--line)}
button.danger{background:var(--err);color:#fff}
button.ok{background:var(--ok);color:#062812;font-weight:700}
button:disabled{opacity:.55;cursor:not-allowed}
:focus-visible{outline:3px solid var(--hi)}
.row{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0;align-items:center}meter{width:100%}
.scroll{overflow-x:auto}table{border-collapse:collapse;width:100%}td,th{border:1px solid var(--line);padding:7px 10px;text-align:left}
#bot{position:fixed;right:14px;bottom:calc(14px + env(safe-area-inset-bottom,0px));z-index:5}#chat{position:fixed;right:14px;bottom:calc(64px + env(safe-area-inset-bottom,0px));width:min(360px,92vw);z-index:5;box-shadow:0 8px 30px #0004}#log{height:300px;overflow:auto}#log p{margin:6px 0;padding:6px 10px;border-radius:8px;background:var(--bg)}#log p.me{background:var(--blue);color:var(--on)}[hidden]{display:none}

/* Live status bar, pulsing dot, ticker, progress bar, toasts */
.live-bar{
  display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px;
  background:rgba(16,26,51,.88);color:#f4f7ff;border:1px solid #ffffff26;backdrop-filter:blur(10px);
  border-radius:14px;padding:10px 14px;margin-bottom:16px;font-size:.9rem;box-shadow:0 8px 24px #07112b30
}
.live-bar a{color:#ffd43b;font-weight:600;text-decoration:none}
.live-bar a:hover{text-decoration:underline}
.dot{width:10px;height:10px;border-radius:50%;display:inline-block;background:var(--mute);flex:0 0 auto;vertical-align:middle}
.dot.on{background:#22c55e;box-shadow:0 0 0 0 rgba(34,197,94,.7);animation:pulse 1.8s infinite}
.dot.warn{background:#f59e0b}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(34,197,94,.7)}70%{box-shadow:0 0 0 9px rgba(34,197,94,0)}100%{box-shadow:0 0 0 0 rgba(34,197,94,0)}}
.live-ticker{
  display:flex;align-items:center;gap:10px;padding:10px 14px;border-radius:12px;margin:12px 0;
  background:var(--card);border:1px solid var(--line);border-left:5px solid var(--ok);overflow:hidden
}
.ticker-badge{font-size:.75rem;font-weight:800;letter-spacing:.05em;text-transform:uppercase;background:var(--ok);color:#052e16;padding:2px 8px;border-radius:999px;flex:0 0 auto}
.ticker-text{flex:1;min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-size:.95rem}
.badge{display:inline-flex;align-items:center;gap:6px;padding:3px 9px;border-radius:999px;font-size:.78rem;font-weight:700;background:var(--bg);border:1px solid var(--line);color:var(--ink)}
.badge.active{background:rgba(22,163,74,.15);border-color:var(--ok);color:var(--ok)}
.badge.off{opacity:.8}
.progress{height:8px;width:100%;background:var(--bg);border-radius:999px;overflow:hidden;border:1px solid var(--line);margin:8px 0}
.progress>div{height:100%;background:linear-gradient(90deg,var(--blue),#22c55e);width:0%;transition:width .25s linear}
.feed-list{max-height:260px;overflow:auto;display:grid;gap:8px;margin-top:10px}
.feed-item{padding:10px 12px;border-radius:10px;background:var(--bg);border:1px solid var(--line);font-size:.92rem}
.feed-item small{color:var(--mute);display:block;margin-bottom:2px}
#toasts{position:fixed;left:14px;bottom:calc(14px + env(safe-area-inset-bottom,0px));z-index:50;display:grid;gap:8px;max-width:min(360px,90vw);pointer-events:none}
.toast{pointer-events:auto;background:rgba(16,26,51,.96);color:#fff;border:1px solid #ffffff28;border-left:4px solid #22c55e;border-radius:12px;padding:10px 14px;box-shadow:0 12px 32px #0006;font-size:.9rem;animation:slideIn .2s ease}
@keyframes slideIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
code.inline{background:var(--bg);border:1px solid var(--line);padding:1px 6px;border-radius:5px;font-size:.86em;word-break:break-all}
.nav-live{background:#ffffff1a;border:1px solid #ffffff30;display:inline-flex;align-items:center;gap:6px}

/* Visual refresh: photographic backdrop, responsive navigation and accessible controls */
body{
  background:
    linear-gradient(180deg,rgba(8,16,38,.78),rgba(12,20,42,.92) 420px,var(--bg) 820px),
    url('https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=2000&q=85') center top/cover fixed;
}
header{
  position:sticky;top:0;z-index:10;max-width:none;padding:12px max(16px,calc((100vw - 1040px)/2));
  background:rgba(10,18,39,.94);backdrop-filter:blur(14px);border-bottom:1px solid #ffffff28;color:#fff
}
header b{color:#fff}
nav a{color:#f4f7ff;padding:7px 9px;border-radius:8px}
nav a:hover,nav a:focus-visible{background:#ffffff20;color:#fff}
main{padding-top:20px;min-height:70vh}
#app>h1:first-child,#app>h2{color:var(--ink)}
#app>h1:first-child{color:#fff;text-shadow:0 2px 18px #0008}
#app>.page-sub{color:#e2e8f0;margin-top:0}
.feature{
  background:linear-gradient(110deg,rgba(20,48,130,.94),rgba(74,91,218,.78)),
  url('https://images.unsplash.com/photo-1598327105666-5b89351aff97?auto=format&fit=crop&w=1400&q=85') center/cover;
  border:1px solid #ffffff38;box-shadow:0 18px 45px #07112b45;padding:clamp(22px,5vw,42px);border-radius:20px
}
.card{border-radius:16px;box-shadow:0 8px 24px #07112b12;transition:transform .18s ease,box-shadow .18s ease;overflow:hidden}
.card:hover{transform:translateY(-2px);box-shadow:0 14px 30px #07112b20}
.pic{height:175px;margin:-14px -14px 12px;background:linear-gradient(145deg,#e8efff,#cbd8f7);overflow:hidden}
.pic img{width:100%;height:100%;object-fit:cover;display:block}
footer{color:var(--mute);text-align:center;border-top:1px solid var(--line);margin-top:28px;padding:18px 16px}
footer .footer-copy{margin:0 0 4px;color:var(--ink);font-weight:600}
input,select,textarea{min-height:44px}
button{min-height:44px;padding:9px 14px;border-radius:10px}
#bot{border-radius:999px;box-shadow:0 8px 25px #0005;padding:12px 18px}
#chat{border-radius:16px;background:var(--card)}
.skip-link{position:absolute;left:-999px;top:8px;background:#fff;color:#111;padding:10px;z-index:99}
.skip-link:focus{left:8px}
.menu-toggle{display:none}
@media(max-width:720px){
  header{padding:10px 14px;gap:8px}
  header b{font-size:1.12rem}
  .menu-toggle{display:inline-flex;align-items:center;justify-content:center;margin-left:auto}
  nav{display:none;order:3;width:100%;gap:5px;flex-wrap:wrap;padding:6px 0 2px}
  header.menu-open nav{display:flex}
  nav a{font-size:.92rem;padding:8px 10px;background:#ffffff12}
  main{padding:16px 13px}
  .grid{grid-template-columns:repeat(auto-fit,minmax(min(100%,220px),1fr));gap:12px}
  .card{padding:12px}
  .pic{margin:-12px -12px 10px;height:155px}
  .row{align-items:stretch}
  .row>label{flex:1 1 145px}
  .row input,.row select{width:100%}
  #chat{right:10px;bottom:calc(68px + env(safe-area-inset-bottom,0px));width:calc(100vw - 20px)}
  #log{height:min(42vh,300px)}
  .scroll{max-width:100%}
  table{min-width:520px}
}
@media(prefers-reduced-motion:reduce){.card{transition:none}.card:hover{transform:none}.dot.on{animation:none}}
</style></head><body>
<a class="skip-link" href="#app">Skip to content</a>
<header><b>Mobile Tech News</b><button class="menu-toggle" id="menuToggle" aria-expanded="false" aria-controls="mainNav">☰ Menu</button><nav id="mainNav"><a href="#home">Home</a><a href="#news">News & guides</a><a href="#reviews">Reviews</a><a href="#compare">Compare</a><a href="#finder">Phone Finder</a><a href="#brands">Brands</a><a href="#rumors">Rumor Mill</a><a href="#admin">Admin</a><a href="#live" class="nav-live"><span class="dot" id="navDot"></span>Live Updates</a></nav></header>
<main>
  <div id="liveBar" class="live-bar" role="status" aria-live="polite">
    <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap">
      <span class="dot" id="barDot"></span>
      <strong id="barStatus">Live system idle</strong>
      <span id="barMode" style="opacity:.85">· Meta: OFF · JS: OFF</span>
    </div>
    <div style="display:flex;align-items:center;gap:12px;flex-wrap:wrap">
      <span id="barSync" style="opacity:.85">Last synced: —</span>
      <a href="#live">Open Live Control Center →</a>
    </div>
  </div>
  <div id="app"></div>
</main>
<footer>
  <p class="footer-copy">© 2026 Mobile Tech News. All rights reserved.</p>
  <small>Demo site. All devices, prices and news are fictional sample content. Build <span id="footBuild">v2.4.0</span>.</small>
</footer>
<div id="toasts" aria-live="polite"></div>
<button id="bot">Ask the assistant</button>
<div id="chat" class="card" hidden><div id="log" aria-live="polite"></div><form id="ask" class="row"><input id="q" aria-label="Your question" placeholder="Camera phone under $500"><button>Send</button></form></div>
<script>
const $=s=>document.querySelector(s),esc=s=>String(s).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const K=['Design','Display','Performance','Camera','Battery','Value'];
const P=(id,name,brand,cat,price,date,s,screen,chip,cam,batt,charge,pros,cons,note)=>({id,name,brand,cat,price,date,s,screen,chip,cam,batt,charge,pros,cons,note});
const seed={products:[
P(1,'Nova X5','Nova','Smartphone',799,'2026-11-10',[9,9,9,9,7,7],'6.7" OLED 120 Hz','N9','50+48+12 MP','4700 mAh','65 W','Superb camera, bright screen','Average battery','Low-light photos stayed sharp; heavy use ended the day near 15%.'),
P(2,'Orbit A3','Orbit','Smartphone',329,'2026-10-02',[7,7,7,6,9,9],'6.6" LCD 90 Hz','O600','50+2 MP','6000 mAh','25 W','Two-day battery, low price','Weak night camera','Comfortably lasted two days of messaging and video.'),
P(3,'Vertex Play','Vertex','Smartphone',549,'2026-09-18',[7,9,10,7,8,8],'6.8" OLED 144 Hz','V8 Gaming','64+8 MP','5500 mAh','80 W','Fast for games, quick charging','Bulky','Held a steady frame rate through 40 minutes of gaming.'),
P(4,'Orbit Tab 11','Orbit','Tablet',449,'2026-08-05',[8,8,8,6,9,8],'11" LCD 120 Hz','O800','13 MP','8500 mAh','33 W','Long battery, good for notes','Basic camera','A dependable study and streaming tablet.'),
P(5,'Nova Watch 2','Nova','Smartwatch',249,'2026-11-28',[9,8,8,0,7,7],'1.4" OLED','W3','None','3 days','Fast charging, 50% in 30 min','Accurate tracking, fast charging','Works best with Nova phones','GPS tracks matched our measured route closely.'),
P(6,'Vertex Buds','Vertex','Earbuds',99,'2026-07-12',[8,0,8,0,8,9],'None','VB1','None','28 h with case','USB-C','Comfortable, good value','Modest noise cancelling','Clear calls indoors, some wind noise outdoors.'),
P(7,'Volt 65 Charger','Volt','Accessory',39,'2026-06-20',[8,0,9,0,0,9],'None','GaN','None','None','65 W, two ports','Small and powerful','No cable included','Charged a phone and tablet together without overheating.'),
P(8,'iPhone Duo','Apple','Smartphone',1499,'2026-12-20',[10,10,10,9,8,7],'7.9" Fold OLED 120 Hz + 6.3" Cover','A19 Pro','48+48+12 MP','4850 mAh','45 W MagSafe','Seamless dual-screen multitasking, premium hinge, top video','Expensive, heavier than slab phones','App continuity between cover and inner display felt effortless during testing.'),
P(9,'iPhone 17 Pro','Apple','Smartphone',1099,'2026-12-12',[9,9,10,10,8,7],'6.3" Super Retina XDR 120 Hz','A19 Pro','48+48+48 MP','4200 mAh','45 W / 25 W MagSafe','Best-in-class video, titanium build, crisp 5x zoom','Slow wired charging vs rivals','Consistent color science across all three rear lenses.'),
P(10,'Samsung Galaxy S26 Ultra','Samsung','Smartphone',1299,'2026-12-18',[9,10,10,10,9,7],'6.9" AMOLED 120 Hz','Snapdragon 8 Elite 2','200+50+50+12 MP','5200 mAh','45 W','Brilliant anti-reflective screen, S Pen, versatile zoom','Large footprint','Held up easily through a full day of camera and navigation use.'),
P(11,'Samsung Galaxy Z Fold 7','Samsung','Smartphone',1799,'2026-11-22',[9,10,9,8,8,6],'8.0" Fold AMOLED + 6.5" Cover','Snapdragon 8 Elite 2','50+12+10 MP','4600 mAh','25 W','Thinnest Galaxy Fold yet, great desktop mode','Pricey, modest charging speed','Crease is far less noticeable in bright outdoor light.'),
P(12,'Xiaomi 16 Ultra','Xiaomi','Smartphone',1099,'2026-12-10',[9,9,10,10,9,8],'6.73" LTPO AMOLED 120 Hz','Snapdragon 8 Elite 2','50+50+50+200 MP Leica','5600 mAh','90 W wired / 50 W wireless','Incredible Leica optics, massive battery, super-fast charging','HyperOS has occasional pre-installed apps','Low-light portrait detail rivaled dedicated cameras.'),
P(13,'Xiaomi 16T Pro','Xiaomi','Smartphone',699,'2026-11-15',[8,9,9,8,9,9],'6.67" AMOLED 144 Hz','Dimensity 9400+','50+50+12 MP','5500 mAh','120 W','Blazing 120 W charging, flagship value','Average ultrawide at night','Went from 0 to 100% in under 24 minutes.'),
P(14,'Google Pixel 10 Pro','Google','Smartphone',999,'2026-10-28',[9,9,8,10,8,8],'6.3" LTPO OLED 120 Hz','Tensor G5','50+48+48 MP','4900 mAh','37 W','Cleanest Android experience, 7 years of updates, sharp stills','Gaming thermals behind rivals','On-device AI editing worked quickly without cloud lag.'),
P(15,'OnePlus 14','OnePlus','Smartphone',799,'2026-11-30',[8,9,10,8,10,9],'6.82" LTPO OLED 120 Hz','Snapdragon 8 Elite 2','50+50+48 MP','6000 mAh','100 W','Huge silicon-carbon battery, smooth OxygenOS','Camera slightly behind Ultra rivals','Two full days of mixed use on a single charge.'),
P(16,'Nothing Phone (3)','Nothing','Smartphone',649,'2026-10-14',[10,8,8,8,8,9],'6.7" OLED 120 Hz','Snapdragon 8s Gen 4','50+50 MP','5100 mAh','50 W','Standout Glyph design, clean software, great price','No telephoto lens','Unique notification lights remain genuinely useful.'),
P(17,'Oppo Find X9 Pro','Oppo','Smartphone',999,'2026-11-05',[9,9,9,10,9,8],'6.78" LTPO AMOLED 120 Hz','Dimensity 9500','50+50+50+50 MP Hasselblad','5910 mAh','80 W','Dual periscope zoom, standout battery life','Limited regional availability','Balanced Hasselblad color tuning for portraits.'),
P(18,'Vivo X200 Ultra','Vivo','Smartphone',1049,'2026-11-12',[9,9,9,10,9,8],'6.82" LTPO AMOLED 120 Hz','Snapdragon 8 Elite 2','50+50+200 MP ZEISS','6000 mAh','90 W','Best telephoto zoom in class, long endurance','Bulky camera island','Concert and wildlife zoom shots looked remarkably crisp.'),
P(19,'Realme GT 7 Pro','Realme','Smartphone',599,'2026-10-20',[8,9,9,7,10,9],'6.78" OLED 120 Hz','Snapdragon 8 Elite','50+50+8 MP','6500 mAh','120 W','Unbeatable battery and speed for the money','Basic ultrawide camera','Strong option for gamers and heavy travelers.'),
P(20,'Motorola Edge 60 Ultra','Motorola','Smartphone',749,'2026-09-29',[9,9,8,8,8,9],'6.7" pOLED 144 Hz','Snapdragon 8s Gen 4','50+50+64 MP','4800 mAh','125 W','Fast 125 W charging, near-stock Android, slim feel','Fewer OS updates than Samsung/Google','Comfortable in one hand with a vibrant curved screen.')],
posts:[
{id:1,type:'Breaking news',title:'Nova confirms spring launch event',date:'2026-12-22',body:'Nova says it will show new phones and a watch this spring. Prices and specifications have not been announced. The company hinted at camera improvements.'},
{id:2,type:'Software update',title:'Orbit OS update improves battery life',date:'2026-12-15',body:'The update is rolling out in stages to Orbit phones. It reduces background activity and adds a battery health screen. Back up your data before installing.'},
{id:3,type:'How-to guide',title:'Five ways to make your battery last longer',date:'2026-12-01',body:'Lower screen brightness. Turn off unused location access. Use dark mode on OLED screens. Avoid heat while charging. Check which apps drain power in settings.'},
{id:4,type:'Buying guide',title:'How to choose a phone for your budget',date:'2026-11-20',body:'Decide what you do most: photos, games or everyday tasks. Set a price limit. Compare battery and camera scores. Check how long software updates are promised.'},
{id:5,type:'Rumor',title:'Nova X6 may bring a brighter display',date:'2026-12-24',body:'Unconfirmed industry chatter suggests the next Nova flagship could use a brighter OLED panel and a refreshed camera system. Nova has not confirmed these details. Treat this report as a rumor.'},
{id:6,type:'Rumor',title:'Orbit A4 leak points to a bigger battery',date:'2026-12-19',body:'An unverified listing claims the upcoming Orbit A4 could feature a larger battery and a faster refresh-rate display. The specifications and launch timing remain unconfirmed.'},
{id:7,type:'Breaking news',title:'iPhone Duo launches with dual-screen continuity',date:'2026-12-26',body:'Apple’s new iPhone Duo pairs a 7.9-inch inner foldable OLED display with a 6.3-inch cover screen powered by the A19 Pro chip. Early reviews praise its seamless app handoff and durability, though its $1,499 price keeps it in the ultra-premium tier.'},
{id:8,type:'Software update',title:'Samsung One UI 8.5 rolling out to Galaxy S26 & Z Fold 7',date:'2026-12-25',body:'Samsung has started pushing One UI 8.5 with improved camera HDR processing, smoother animations, and expanded Galaxy AI offline translation. Check Settings > Software update to download.'},
{id:9,type:'Software update',title:'Xiaomi HyperOS 3 update targets battery & thermal efficiency',date:'2026-12-23',body:'Xiaomi 16 Ultra and 16T Pro owners are receiving HyperOS 3 with better background app freezing and cooler fast-charging profiles.'},
{id:10,type:'Breaking news',title:'Pixel 10 Pro, OnePlus 14 & Vivo X200 Ultra lead 2026 camera tests',date:'2026-12-21',body:'Our end-of-year camera roundup compares Apple, Samsung, Xiaomi, Google, Oppo, and Vivo flagships. All deliver standout results, with Vivo and Xiaomi edging ahead in zoom and Pixel leading in point-and-shoot consistency.'},
{id:11,type:'Rumor',title:'Samsung Galaxy S27 Slim & Xiaomi 17 Mix leaks surface',date:'2026-12-26',body:'Unconfirmed supply-chain reports claim Samsung is testing an ultra-thin Galaxy S27 Slim while Xiaomi explores a tri-fold Mix concept for late 2027. Treat these leaks as unconfirmed.'}],
comments:{}};
let db=seed;
try{
  const saved=JSON.parse(localStorage.getItem('mtn'));
  if(saved){
    // Merge any newly added seed products/posts into existing browser storage
    const pIds=new Set((saved.products||[]).map(x=>x.id));
    const aIds=new Set((saved.posts||[]).map(x=>x.id));
    saved.products=[...(saved.products||[]),...seed.products.filter(x=>!pIds.has(x.id))];
    saved.posts=[...(saved.posts||[]),...seed.posts.filter(x=>!aIds.has(x.id))];
    saved.comments=saved.comments||{};
    db=saved;
  }
}catch(e){}
const save=()=>{try{localStorage.setItem('mtn',JSON.stringify(db))}catch(e){}};
const live=a=>a.filter(x=>!x.archived);
const score=p=>{const a=p.s.filter(n=>n);return(a.reduce((x,y)=>x+y,0)/a.length).toFixed(1)};
const productPhotos={
  1:'https://images.unsplash.com/photo-1598327105666-5b89351aff97?auto=format&fit=crop&w=900&q=85',
  2:'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=900&q=85',
  3:'https://images.unsplash.com/photo-1616348436168-de43ad0db179?auto=format&fit=crop&w=900&q=85',
  4:'https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?auto=format&fit=crop&w=900&q=85',
  5:'https://images.unsplash.com/photo-1523275335684-37898b6baf30?auto=format&fit=crop&w=900&q=85',
  6:'https://images.unsplash.com/photo-1606220945770-b5b6c2c55bf1?auto=format&fit=crop&w=900&q=85',
  7:'https://images.unsplash.com/photo-1583863788434-e58a36330cf0?auto=format&fit=crop&w=900&q=85',
  8:'https://images.unsplash.com/photo-1592750475338-74b7b21085ab?auto=format&fit=crop&w=900&q=85',
  9:'https://images.unsplash.com/photo-1695048133142-1a20484d2569?auto=format&fit=crop&w=900&q=85',
  10:'https://images.unsplash.com/photo-1610945265064-0e34e5519bbf?auto=format&fit=crop&w=900&q=85',
  11:'https://images.unsplash.com/photo-1678911820864-e2c567c655d7?auto=format&fit=crop&w=900&q=85',
  12:'https://images.unsplash.com/photo-1510557880182-3d4d3cba35a5?auto=format&fit=crop&w=900&q=85',
  13:'https://images.unsplash.com/photo-1565849904461-04a58ad377e0?auto=format&fit=crop&w=900&q=85',
  14:'https://images.unsplash.com/photo-1580910051074-3eb694886505?auto=format&fit=crop&w=900&q=85',
  15:'https://images.unsplash.com/photo-1585060544812-6b45742d762f?auto=format&fit=crop&w=900&q=85',
  16:'https://images.unsplash.com/photo-1556656793-08538906a9f8?auto=format&fit=crop&w=900&q=85',
  17:'https://images.unsplash.com/photo-1574944985070-8f3ebc6b79d2?auto=format&fit=crop&w=900&q=85',
  18:'https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=900&q=85',
  19:'https://images.unsplash.com/photo-1533228100845-08145b01de14?auto=format&fit=crop&w=900&q=85',
  20:'https://images.unsplash.com/photo-1546054454-aa26e2b734c7?auto=format&fit=crop&w=900&q=85'
};
const fallbackImg=p=>`https://placehold.co/900x540/18213a/eaf0ff?text=${encodeURIComponent(p.name)}`;
const photoFor=p=>p.img||productPhotos[p.id]||(p.cat==='Smartphone'?'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=900&q=85':p.cat==='Tablet'?'https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?auto=format&fit=crop&w=900&q=85':p.cat==='Smartwatch'?'https://images.unsplash.com/photo-1523275335684-37898b6baf30?auto=format&fit=crop&w=900&q=85':p.cat==='Earbuds'?'https://images.unsplash.com/photo-1606220945770-b5b6c2c55bf1?auto=format&fit=crop&w=900&q=85':'https://images.unsplash.com/photo-1583863788434-e58a36330cf0?auto=format&fit=crop&w=900&q=85');
const card=p=>`<article class="card"><div class="pic"><img class="product-photo" src="${photoFor(p)}" alt="${esc(p.name)}" loading="lazy" onerror="this.onerror=null;this.src='${fallbackImg(p)}'"></div><h3><a href="#r-${p.id}">${esc(p.name)}</a></h3><p>${p.cat}, $${p.price} <span class="score">${score(p)}/10</span></p></article>`;
const news=p=>`<article class="card"><small>${p.type}, ${p.date}</small><h3><a href="#p-${p.id}">${esc(p.title)}</a></h3><p>${esc(p.body.split('. ')[0])}.</p></article>`;
const opts=(a,l)=>`<option value="">${l}</option>`+[...new Set(a)].map(x=>`<option>${esc(x)}</option>`).join('');
const byDate=a=>live(a).sort((x,y)=>y.date.localeCompare(x.date));
const comments=key=>{const c=db.comments[key]||[];const r=c.filter(x=>x.r);return`<h2>Comments and ratings</h2><p>${r.length?'Reader rating: '+(r.reduce((a,x)=>a+x.r,0)/r.length).toFixed(1)+'/5':'No ratings yet. Be the first.'}</p>${c.map(x=>`<div class="card"><b>${esc(x.n)}</b> ${'★'.repeat(x.r)}<br>${esc(x.t)}</div>`).join('')}<form class="row" data-c="${key}"><input name="n" required placeholder="Your name"><select name="r" aria-label="Rating"><option value="5">5 stars</option><option value="4">4 stars</option><option value="3">3 stars</option><option value="2">2 stars</option><option value="1">1 star</option></select><input name="t" required placeholder="Your opinion"><button>Post comment</button></form>`};
const share=`<button onclick="navigator.clipboard?.writeText?navigator.clipboard.writeText(location.href).then(()=>this.textContent='Link copied').catch(()=>fallbackCopy(this)):fallbackCopy(this)">Copy link to share</button>`;
function fallbackCopy(btn){const t=document.createElement('textarea');t.value=location.href;document.body.appendChild(t);t.select();try{document.execCommand('copy');btn.textContent='Link copied'}catch(e){btn.textContent='Copy from address bar'}t.remove()}
let picks=[1,3],edit=null;

/* =====================================================================
   AUTO-REFRESH & LIVE UPDATES ENGINE (All 5 Techniques)
   ===================================================================== */
const fmtTime=d=>new Date(d).toLocaleTimeString([],{hour:'2-digit',minute:'2-digit',second:'2-digit'});
function toast(msg,color='#22c55e'){
  const el=document.createElement('div');
  el.className='toast';
  el.style.borderLeftColor=color;
  el.textContent=msg;
  $('#toasts').appendChild(el);
  setTimeout(()=>el.remove(),4200);
}

// Persistent build / CMS state
let cmsState={version:2,minor:4,patch:0,lastBuild:'Initial seed build',lastCmsSync:null,provider:'Sanity CMS Webhook'};
try{cmsState=Object.assign(cmsState,JSON.parse(localStorage.getItem('mtn_cms')||'{}'))}catch(e){}
const saveCms=()=>{try{localStorage.setItem('mtn_cms',JSON.stringify(cmsState))}catch(e){}};
const buildLabel=()=>`v${cmsState.version}.${cmsState.minor}.${cmsState.patch}`;

// Live state
const liveState={
  metaOn:false, metaSec:30, metaLeft:0, metaTimer:null,
  jsOn:false, jsSec:30, jsLeft:0, jsTimeout:null, jsTick:null,
  fetchOn:true, fetchSec:15, fetchUrl:'', fetchTimer:null, fetchCount:0,
  pushOn:false, pushMode:'sim', wsUrl:'', ws:null, pushTimer:null,
  lastSync:null,
  ticker:'Live feed ready — toggle AJAX Fetch polling or WebSocket Push in Live Updates.',
  feed:[],
  pushLog:[]
};

// Mock JSON endpoint generator using a real Blob URL so fetch() genuinely executes
const sampleSnippets=[
  {tag:'Price Drop',text:'Nova X5 dropped $30 at partner retailers ($769).'},
  {tag:'Benchmark',text:'Vertex Play sustained 142 fps in 30-min thermal test.'},
  {tag:'Battery Lab',text:'Orbit A3 hit 18h 40m continuous video playback.'},
  {tag:'Firmware',text:'Nova Watch 2 update v2.1 improves GPS lock speed.'},
  {tag:'Rumor Wire',text:'Supply-chain note hints at 200 MP sensor for Nova X6.'},
  {tag:'Accessory',text:'Volt 65 Charger back in stock in matte charcoal.'},
  {tag:'Audio',text:'Vertex Buds firmware adds low-latency gaming mode.'}
];
function makeMockBlobUrl(){
  const item=sampleSnippets[Math.floor(Math.random()*sampleSnippets.length)];
  const payload={ok:true,syncedAt:new Date().toISOString(),source:'mock-blob-api',item};
  return URL.createObjectURL(new Blob([JSON.stringify(payload)],{type:'application/json'}));
}

function updateLiveBar(){
  const active=liveState.metaOn||liveState.jsOn||liveState.fetchOn||liveState.pushOn;
  const barDot=$('#barDot'),navDot=$('#navDot');
  barDot?.classList.toggle('on',active);
  navDot?.classList.toggle('on',active);
  const parts=[];
  if(liveState.fetchOn)parts.push('AJAX Poll');
  if(liveState.pushOn)parts.push(liveState.ws?'WebSocket':'Push Sim');
  if(liveState.metaOn)parts.push(`Meta ${liveState.metaLeft}s`);
  if(liveState.jsOn)parts.push(`JS ${liveState.jsLeft}s`);
  $('#barStatus').textContent=parts.length?`Live: ${parts.join(' · ')}`:'Live system idle';
  $('#barMode').textContent=`· Meta: ${liveState.metaOn?'ON':'OFF'} · JS: ${liveState.jsOn?'ON':'OFF'}`;
  $('#barSync').textContent=`Last synced: ${liveState.lastSync?fmtTime(liveState.lastSync):'—'}`;
  const fb=$('#footBuild');if(fb)fb.textContent=buildLabel();
  // Update home ticker if present
  const tt=$('#homeTickerText');if(tt)tt.textContent=liveState.ticker;
  // Update countdowns on #live view if present
  const mc=$('#metaCount');if(mc)mc.textContent=liveState.metaOn?`Reloading in ${liveState.metaLeft}s`:'Inactive';
  const jc=$('#jsCount');if(jc)jc.textContent=liveState.jsOn?`Reloading in ${liveState.jsLeft}s`:'Inactive';
  const jp=$('#jsProgress');if(jp)jp.style.width=liveState.jsOn?`${Math.max(0,((liveState.jsSec-liveState.jsLeft)/liveState.jsSec)*100)}%`:'0%';
  const mb=$('#metaBadge');if(mb){mb.textContent=liveState.metaOn?'ACTIVE':'OFF';mb.className='badge '+(liveState.metaOn?'active':'off')}
  const jb=$('#jsBadge');if(jb){jb.textContent=liveState.jsOn?'ACTIVE':'OFF';jb.className='badge '+(liveState.jsOn?'active':'off')}
}

function renderLiveLists(){
  const fl=$('#liveFeedList');
  if(fl){
    fl.innerHTML=liveState.feed.length?liveState.feed.slice(0,8).map(f=>`<div class="feed-item"><small>${esc(f.tag)} · ${esc(f.time)} · ${esc(f.source)}</small>${esc(f.text)}</div>`).join(''):'<p class="muted">No fetched items yet. Click "Fetch Now" or keep polling active.</p>';
  }
  const pl=$('#pushLogList');
  if(pl){
    pl.innerHTML=liveState.pushLog.length?liveState.pushLog.slice(0,10).map(e=>`<div class="feed-item"><small>${esc(e.channel)} · ${esc(e.time)}</small>${esc(e.text)}</div>`).join(''):'<p class="muted">No push events received yet. Connect the stream to listen for instant alerts.</p>';
  }
}

// 1. Full Page Reload (HTML Meta Tag)
function setMetaRefresh(on,sec=30){
  liveState.metaOn=on;
  liveState.metaSec=Math.max(5,+sec||30);
  const old=document.head.querySelector('meta[http-equiv="refresh"]');
  if(old)old.remove();
  clearInterval(liveState.metaTimer);
  if(on){
    const m=document.createElement('meta');
    m.httpEquiv='refresh';
    m.content=String(liveState.metaSec);
    document.head.appendChild(m);
    liveState.metaLeft=liveState.metaSec;
    liveState.metaTimer=setInterval(()=>{
      liveState.metaLeft=Math.max(0,liveState.metaLeft-1);
      updateLiveBar();
    },1000);
    toast(`Meta refresh tag injected (${liveState.metaSec}s)`,'#f59e0b');
  }else{
    liveState.metaLeft=0;
    toast('Meta refresh tag removed','#64748b');
  }
  updateLiveBar();
}

// 2. Full Page Reload (JavaScript setTimeout)
function setJsReload(on,sec=30){
  liveState.jsOn=on;
  liveState.jsSec=Math.max(5,+sec||30);
  clearTimeout(liveState.jsTimeout);
  clearInterval(liveState.jsTick);
  if(on){
    liveState.jsLeft=liveState.jsSec;
    liveState.jsTimeout=setTimeout(()=>location.reload(),liveState.jsSec*1000);
    liveState.jsTick=setInterval(()=>{
      liveState.jsLeft=Math.max(0,liveState.jsLeft-1);
      updateLiveBar();
    },1000);
    toast(`JS reload timer armed (${liveState.jsSec}s)`,'#f59e0b');
  }else{
    liveState.jsLeft=0;
    toast('JS reload timer cancelled','#64748b');
  }
  updateLiveBar();
}

// 3. Live Data Updates (AJAX / Fetch API)
async function runFetchPoll(){
  let url=liveState.fetchUrl.trim();
  let isBlob=false;
  if(!url){url=makeMockBlobUrl();isBlob=true}
  try{
    const res=await fetch(url,{cache:'no-store'});
    const data=await res.json();
    const item=data.item||{tag:'API Update',text:JSON.stringify(data).slice(0,110)};
    const entry={tag:item.tag||'Live',text:item.text||'Data updated',time:fmtTime(Date.now()),source:isBlob?'fetch(Blob JSON)':'fetch(Custom URL)'};
    liveState.feed.unshift(entry);
    liveState.fetchCount++;
    liveState.lastSync=Date.now();
    liveState.ticker=`[${entry.tag}] ${entry.text}`;
    renderLiveLists();
    updateLiveBar();
    if(liveState.fetchCount===1)toast(`Fetch API synced: ${entry.tag}`,'#22c55e');
  }catch(err){
    liveState.feed.unshift({tag:'Fetch Error',text:`Could not fetch endpoint: ${err.message}`,time:fmtTime(Date.now()),source:'error'});
    renderLiveLists();
    toast('Fetch failed — check URL or use mock Blob API','#ef4444');
  }finally{
    if(isBlob)URL.revokeObjectURL(url);
  }
}
function setFetchPolling(on,sec=15){
  liveState.fetchOn=on;
  liveState.fetchSec=Math.max(5,+sec||15);
  clearInterval(liveState.fetchTimer);
  if(on){
    runFetchPoll();
    liveState.fetchTimer=setInterval(runFetchPoll,liveState.fetchSec*1000);
  }
  updateLiveBar();
}

// 4. Real-Time Push Updates (WebSockets / Server-Sent Events simulation + optional real wss://)
const pushBus=new EventTarget();
const bc=('BroadcastChannel' in window)?new BroadcastChannel('mtn_live_push'):null;
const pushAlerts=[
  'Breaking: Nova spring keynote stream link just went live.',
  'Live Score Update: Vertex Play battery efficiency revised +0.2.',
  'Alert: Orbit OS 14.2 security patch spotted in rollout.',
  'Market Watch: Volt 65 Charger flash deal ends in 2 hours.',
  'Leak Alert: Unverified Orbit Tab 12 stylus render circulating.'
];
pushBus.addEventListener('push',e=>{
  const d=e.detail;
  liveState.pushLog.unshift(d);
  liveState.lastSync=Date.now();
  liveState.ticker=`[PUSH] ${d.text}`;
  renderLiveLists();
  updateLiveBar();
  toast(d.text,'#3b82f6');
});
if(bc)bc.onmessage=ev=>{if(ev.data?.text)pushBus.dispatchEvent(new CustomEvent('push',{detail:ev.data}))};

function connectPush(on){
  clearInterval(liveState.pushTimer);
  if(liveState.ws){try{liveState.ws.close()}catch(e){}liveState.ws=null}
  liveState.pushOn=on;
  if(!on){updateLiveBar();toast('Push stream disconnected','#64748b');return}
  const url=liveState.wsUrl.trim();
  if(url && /^wss?:\/\//i.test(url)){
    try{
      const ws=new WebSocket(url);
      liveState.ws=ws;
      ws.onopen=()=>toast('Connected to WebSocket '+url,'#22c55e');
      ws.onmessage=ev=>pushBus.dispatchEvent(new CustomEvent('push',{detail:{channel:'WebSocket',text:String(ev.data).slice(0,140),time:fmtTime(Date.now())}}));
      ws.onerror=()=>toast('WebSocket error — falling back to simulated stream','#ef4444');
      ws.onclose=()=>{if(liveState.ws===ws)liveState.ws=null;updateLiveBar()};
    }catch(e){toast('Invalid WebSocket URL','#ef4444')}
  }else{
    const fire=()=>{
      const msg=pushAlerts[Math.floor(Math.random()*pushAlerts.length)];
      const payload={channel:'SSE/WS Sim',text:msg,time:fmtTime(Date.now())};
      pushBus.dispatchEvent(new CustomEvent('push',{detail:payload}));
      if(bc)bc.postMessage(payload);
    };
    fire();
    liveState.pushTimer=setInterval(fire,12000);
  }
  updateLiveBar();
}

// 5. Automated Content & Code Updates (Headless CMS + CI/CD)
function triggerCmsRebuild(){
  const btn=$('#cmsBtn');if(btn){btn.disabled=true;btn.textContent='Syncing CMS & rebuilding...'}
  setTimeout(()=>{
    cmsState.patch++;
    cmsState.lastCmsSync=new Date().toISOString();
    const titles=[
      'Headless CMS Sync: Early camera sample roundup',
      'Headless CMS Sync: Fast-charging cable buying checklist',
      'Headless CMS Sync: Mid-range OLED brightness comparison'
    ];
    const title=titles[cmsState.patch%titles.length]+` (${buildLabel()})`;
    db.posts.unshift({
      id:Date.now(),
      type:'CMS Auto-Update',
      title,
      date:new Date().toISOString().slice(0,10),
      body:'This article was pulled automatically via the simulated Headless CMS webhook and published after a CI/CD rebuild. Check the News & guides section to read or edit it in Admin.'
    });
    save();
    cmsState.lastBuild=`${buildLabel()} deployed at ${fmtTime(Date.now())}`;
    saveCms();
    liveState.lastSync=Date.now();
    liveState.ticker=`[CI/CD] Deployed ${buildLabel()} with fresh CMS article!`;
    toast(`CI/CD Complete: ${buildLabel()} live + new article synced`,'#22c55e');
    if(location.hash==='#live')view();
    updateLiveBar();
  },1200);
}

/* =====================================================================
   ORIGINAL VIEWS + NEW #live VIEW
   ===================================================================== */
const menuToggle=$('#menuToggle');
if(menuToggle)menuToggle.addEventListener('click',()=>{
  const open=$('header').classList.toggle('menu-open');
  menuToggle.setAttribute('aria-expanded',String(open));
  menuToggle.textContent=open?'✕ Close':'☰ Menu';
});
$('#mainNav')?.addEventListener('click',e=>{
  if(e.target.closest('a')&&window.matchMedia('(max-width:720px)').matches){
    $('header').classList.remove('menu-open');
    menuToggle?.setAttribute('aria-expanded','false');
    if(menuToggle)menuToggle.textContent='☰ Menu';
  }
});

function liveView(){
  const hasMeta=!!document.head.querySelector('meta[http-equiv="refresh"]');
  return `<h1>Live Updates & Auto-Refresh</h1>
  <p class="page-sub">Control center for all five automatic refresh and live-update techniques.</p>
  <div class="grid-2">
    <section class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:8px">
        <h2>1. Meta Tag Reload</h2>
        <span id="metaBadge" class="badge ${hasMeta?'active':'off'}">${hasMeta?'ACTIVE':'OFF'}</span>
      </div>
      <p class="muted">Injects <code class="inline">&lt;meta http-equiv="refresh" content="30"&gt;</code> into <code class="inline">&lt;head&gt;</code> to force a full page reload.</p>
      <div class="row">
        <label>Seconds <input id="metaSecInput" type="number" min="5" max="600" value="${liveState.metaSec}" style="width:90px"></label>
        <button id="metaToggleBtn" class="${liveState.metaOn?'danger':''}">${liveState.metaOn?'Remove Meta Tag':'Enable Meta Refresh'}</button>
      </div>
      <p><strong id="metaCount">${liveState.metaOn?'Reloading in '+liveState.metaLeft+'s':'Inactive'}</strong> · <span class="muted">Off by default so browsing isn't interrupted.</span></p>
    </section>

    <section class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:8px">
        <h2>2. JS Full Page Reload</h2>
        <span id="jsBadge" class="badge ${liveState.jsOn?'active':'off'}">${liveState.jsOn?'ACTIVE':'OFF'}</span>
      </div>
      <p class="muted">Runs <code class="inline">setTimeout(() => location.reload(), ms)</code> with a live countdown bar.</p>
      <div class="row">
        <label>Interval <select id="jsSecSelect">
          <option value="15" ${liveState.jsSec==15?'selected':''}>15 seconds</option>
          <option value="30" ${liveState.jsSec==30?'selected':''}>30 seconds</option>
          <option value="60" ${liveState.jsSec==60?'selected':''}>60 seconds</option>
        </select></label>
        <button id="jsToggleBtn" class="${liveState.jsOn?'danger':''}">${liveState.jsOn?'Cancel Timer':'Start Reload Timer'}</button>
      </div>
      <div class="progress"><div id="jsProgress"></div></div>
      <p><strong id="jsCount">${liveState.jsOn?'Reloading in '+liveState.jsLeft+'s':'Inactive'}</strong></p>
    </section>

    <section class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:8px">
        <h2>3. AJAX / Fetch Polling</h2>
        <span class="badge ${liveState.fetchOn?'active':'off'}">${liveState.fetchOn?'POLLING':'PAUSED'}</span>
      </div>
      <p class="muted">Calls <code class="inline">fetch()</code> inside <code class="inline">setInterval()</code> against a local Blob JSON API (or your custom URL) to update the feed seamlessly.</p>
      <div class="row">
        <input id="fetchUrlInput" placeholder="Optional custom JSON URL (blank = mock Blob API)" value="${esc(liveState.fetchUrl)}" style="flex:1 1 200px">
      </div>
      <div class="row">
        <label>Every (s) <input id="fetchSecInput" type="number" min="5" max="120" value="${liveState.fetchSec}" style="width:80px"></label>
        <button id="fetchToggleBtn" class="${liveState.fetchOn?'ghost':''}">${liveState.fetchOn?'Pause Polling':'Start Polling'}</button>
        <button id="fetchNowBtn" class="ok">Fetch Now</button>
      </div>
      <div id="liveFeedList" class="feed-list"></div>
    </section>

    <section class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:8px">
        <h2>4. Real-Time Push (WS / SSE)</h2>
        <span class="badge ${liveState.pushOn?'active':'off'}">${liveState.pushOn?'CONNECTED':'OFFLINE'}</span>
      </div>
      <p class="muted">Maintains an open stream (simulated via <code class="inline">EventTarget</code> &amp; <code class="inline">BroadcastChannel</code>, or connect a real <code class="inline">wss://</code> endpoint) for instant alerts.</p>
      <div class="row">
        <input id="wsUrlInput" placeholder="Optional wss:// endpoint (blank = simulated stream)" value="${esc(liveState.wsUrl)}" style="flex:1 1 200px">
      </div>
      <div class="row">
        <button id="pushToggleBtn" class="${liveState.pushOn?'danger':''}">${liveState.pushOn?'Disconnect Stream':'Connect Stream'}</button>
      </div>
      <div id="pushLogList" class="feed-list"></div>
    </section>
  </div>

  <section class="card" style="margin-top:16px">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap">
      <h2>5. Automated Content &amp; Code Updates (Headless CMS / CI/CD)</h2>
      <span class="badge active">Build ${buildLabel()}</span>
    </div>
    <p class="muted">Simulates a <strong>${esc(cmsState.provider)}</strong> webhook pulling fresh editorial content and a <strong>GitHub Actions</strong> CI/CD pipeline rebuilding and redeploying the site.</p>
    <div class="row">
      <button id="cmsBtn">Trigger Sync / Rebuild</button>
      <span class="muted">Last deploy: <strong>${esc(cmsState.lastBuild)}</strong>${cmsState.lastCmsSync?' · Synced '+fmtTime(cmsState.lastCmsSync):''}</span>
    </div>
  </section>`;
}

function view(){
const [v,id]=(location.hash.slice(1)||'home').split('-'),all=byDate(db.products),posts=byDate(db.posts);let h='';
if(v==='r'){const p=all.find(x=>x.id==id);h=p?`<h1>${esc(p.name)} review</h1><p><span class="score">Verdict ${score(p)}/10</span> $${p.price}</p><div class="card" style="padding:0;overflow:hidden;margin-bottom:14px"><img src="${photoFor(p)}" alt="${esc(p.name)}" style="width:100%;max-height:420px;object-fit:cover;display:block" onerror="this.onerror=null;this.src='${fallbackImg(p)}'"></div><h2>Testing notes</h2><p>${esc(p.note)}</p><div class="grid"><div class="card"><h3>Pros</h3>${esc(p.pros)}</div><div class="card"><h3>Cons</h3>${esc(p.cons)}</div><div class="card">${K.map((k,i)=>p.s[i]?`${k} ${p.s[i]}/10<meter max="10" value="${p.s[i]}"></meter>`:'').join('')}</div></div><h2>Specifications</h2>${table([p])}${share}${comments('r'+p.id)}`:'<h1>Review not found</h1>'}
else if(v==='p'){const p=posts.find(x=>x.id==id);h=p?`<small>${p.type}, ${p.date}</small><h1>${esc(p.title)}</h1><p>${esc(p.body)}</p>${share}${comments('p'+p.id)}`:'<h1>Article not found</h1>'}
else if(v==='news')h=`<h1>News and guides</h1><p><a href="#rumors">Go to Rumor Mill →</a></p><div class="row"><input id="ps" placeholder="Search articles"><select id="pt" aria-label="Category">${opts(posts.map(p=>p.type),'All categories')}</select></div><div id="list" class="grid"></div>`;
else if(v==='reviews')h=`<h1>Gadget reviews</h1><div class="row"><input id="s" placeholder="Search devices"><select id="b" aria-label="Brand">${opts(all.map(p=>p.brand),'All brands')}</select><select id="c" aria-label="Category">${opts(all.map(p=>p.cat),'All categories')}</select><input id="m" type="number" min="0" placeholder="Max price $"><label>Published since <input id="d" type="date"></label></div><div id="list" class="grid"></div>`;
else if(v==='compare')h=`<h1>Compare devices</h1><p>Choose up to three.</p><div class="row">${[0,1,2].map(i=>`<select data-i="${i}" aria-label="Device ${i+1}"><option value="">None</option>${all.map(p=>`<option value="${p.id}" ${picks[i]==p.id?'selected':''}>${esc(p.name)}</option>`).join('')}</select>`).join('')}</div>${table(picks.map(i=>all.find(p=>p.id==i)).filter(Boolean))}`;
else if(v==='finder')h=`<h1>Phone Finder</h1><p>Find a sample phone that fits your budget and priorities.</p><div class="card"><div class="row"><label>Maximum budget ($)<br><input id="fbudget" type="number" min="0" placeholder="e.g. 600"></label><label>What matters most?<br><select id="fuse"><option value="">Any priority</option><option value="3">Camera</option><option value="4">Battery life</option><option value="2">Gaming & performance</option><option value="1">Display</option><option value="5">Value for money</option></select></label><label>Brand<br><select id="fbrand">${opts(all.filter(p=>p.cat==='Smartphone').map(p=>p.brand),'Any brand')}</select></label></div><p class="muted">Results use the demo catalogue and review scores.</p></div><div id="finderlist" class="grid"></div>`;
else if(v==='brands'){const brands=[...new Set(['Apple','Google','Motorola','Nothing','OnePlus','Oppo','Realme','Samsung','Vivo','Xiaomi',...all.filter(p=>p.cat==='Smartphone').map(p=>p.brand)])].sort();h=`<h1>Phone Brands</h1><p>Explore phones by manufacturer. Brand availability reflects this demo catalogue.</p><div class="grid">${brands.map(b=>`<a class="card" href="#brand-${encodeURIComponent(b)}"><h2>${esc(b)}</h2><p>${all.filter(p=>p.cat==='Smartphone'&&p.brand===b).length} phone(s) in catalogue</p><span class="pill">Explore phones →</span></a>`).join('')}</div>`}
else if(v==='brand'){const b=decodeURIComponent(id||'');const matches=all.filter(p=>p.cat==='Smartphone'&&p.brand===b);h=`<h1>${esc(b)} phones</h1><p><a href="#brands">← All brands</a></p><div class="grid">${matches.map(card).join('')||'<p>No phones from this brand are in the demo catalogue yet. Add models through the Admin dashboard to populate this brand page.</p>'}</div>`}
else if(v==='rumors'){const rumors=posts.filter(p=>/rumou?r/i.test(p.type));h=`<h1>Rumor Mill</h1><p>Unconfirmed reports, leaks and launch speculation. These stories are not official announcements; details may change or prove inaccurate.</p><div class="grid">${rumors.map(news).join('')||'<p>No rumors published yet.</p>'}</div>`}
else if(v==='admin')h=admin();
else if(v==='live')h=liveView();
else h=`<h1>Know the gadget before you buy it</h1><div class="live-ticker" role="region" aria-label="Live tech ticker"><span class="ticker-badge">Live</span><span class="ticker-text" id="homeTickerText">${esc(liveState.ticker)}</span><a href="#live" style="font-size:.86rem;flex:0 0 auto">Controls →</a></div>${posts[0]?`<p class="card"><span class="score">Latest</span> <a href="#p-${posts[0].id}">${esc(posts[0].title)}</a></p>`:''}<h2>Featured reviews</h2><div class="grid">${[...all].sort((a,b)=>score(b)-score(a)).slice(0,3).map(card).join('')}</div><div class="feature"><h2>Find your next phone</h2><p>Choose by budget, camera, battery or gaming performance.</p><a href="#finder">Open Phone Finder →</a></div><div class="grid"><a class="card" href="#brands"><h2>Browse phone brands</h2><p>Explore manufacturers and their phones.</p></a><a class="card" href="#rumors"><h2>Rumor Mill</h2><p>Leaks and unconfirmed launch reports, clearly labeled.</p></a></div><h2>Trending articles</h2><div class="grid">${posts.slice(0,4).map(news).join('')}</div>`;
$('#app').innerHTML=h;filter();finderFilter();renderLiveLists();updateLiveBar()}
function finderFilter(){const l=$('#finderlist');if(!l)return;const budget=+($('#fbudget')?.value||0),use=$('#fuse')?.value||'',brand=$('#fbrand')?.value||'';const r=byDate(db.products).filter(p=>p.cat==='Smartphone'&&(!budget||p.price<=budget)&&(!brand||p.brand===brand)).sort((a,b)=>use?(b.s[+use]-a.s[+use]):(+score(b)- +score(a)));l.innerHTML=r.length?r.map(p=>`<article class="card"><h3>${esc(p.name)}</h3><p>${esc(p.brand)} · $${p.price} · <span class="score">${score(p)}/10</span></p><p>Best for: ${use?K[+use]+' ('+p.s[+use]+'/10)':'overall balance'}</p><a href="#r-${p.id}">Read review →</a> · <a href="#compare">Compare</a></article>`).join(''):'<p>No matching phones. Increase your budget or clear a filter.</p>'}
function table(a){if(!a.length)return'<p>Choose a device to see its specifications.</p>';const rows=[['Device','name'],['Price ($)','price'],['Display','screen'],['Chip','chip'],['Camera','cam'],['Battery','batt'],['Charging','charge']];return`<div class="scroll"><table>${rows.map(([l,k])=>`<tr><th>${l}</th>${a.map(p=>`<td>${esc(p[k])}</td>`).join('')}</tr>`).join('')}<tr><th>Score</th>${a.map(p=>`<td>${score(p)}/10</td>`).join('')}</tr></table></div>`}
function filter(){const l=$('#list');if(!l)return;const has=(t,q)=>t.toLowerCase().includes(q.toLowerCase());
const r=$('#s')?byDate(db.products).filter(p=>has(p.name+p.brand,$('#s').value)&&(!$('#b').value||p.brand===$('#b').value)&&(!$('#c').value||p.cat===$('#c').value)&&(!$('#m').value||p.price<=$('#m').value)&&p.date>=$('#d').value).map(card):byDate(db.posts).filter(p=>has(p.title+p.body,$('#ps').value)&&(!$('#pt').value||p.type===$('#pt').value)).map(news);
l.innerHTML=r.join('')||'<p>Nothing matches. Try clearing a filter.</p>'}
function admin(){const e=edit?db[edit.k].find(x=>x.id===edit.id):null,pe=edit&&edit.k==='posts'?e:null,pr=edit&&edit.k==='products'?e:null;
const inp=(n,l,v='',t='text')=>`<label>${l}<br><input name="${n}" type="${t}" required value="${esc(v)}"></label>`;
const list=k=>db[k].map(x=>`<div class="row card"><span style="margin-right:auto">${esc(x.title||x.name)}${x.archived?' (archived)':''}</span><button data-a="edit" data-k="${k}" data-id="${x.id}">Edit</button><button data-a="arch" data-k="${k}" data-id="${x.id}">${x.archived?'Restore':'Archive'}</button></div>`).join('');
return`<h1>Admin dashboard</h1><p class="page-sub">Demo panel with no login. Changes are saved in this browser only.</p><h2>${pe?'Edit':'Add'} article</h2><form class="row" data-f="posts">${inp('title','Title',pe?.title)}${inp('type','Category',pe?.type)}${inp('body','Text',pe?.body)}<button>Save article</button></form>${list('posts')}<h2>${pr?'Edit':'Add'} product</h2><form class="row" data-f="products">${[['name','Name'],['brand','Brand'],['cat','Category'],['price','Price ($)'],['screen','Display'],['chip','Chip'],['cam','Camera'],['batt','Battery'],['charge','Charging'],['pros','Pros'],['cons','Cons'],['note','Testing notes']].map(([n,l])=>inp(n,l,pr?.[n],n==='price'?'number':'text')).join('')}${inp('s','Six scores: '+K.join(', '),pr?pr.s.join(','):'8,8,8,8,8,8')}<button>Save product</button></form>${list('products')}<h2>Comments</h2>${Object.entries(db.comments).flatMap(([k,a])=>a.map((c,i)=>`<div class="row card"><span style="margin-right:auto">${esc(c.n)}: ${esc(c.t)}</span><button data-a="del" data-k="${k}" data-id="${i}">Delete</button></div>`)).join('')||'<p>No comments yet.</p>'}`}
onsubmit=e=>{e.preventDefault();const f=e.target,o=Object.fromEntries(new FormData(f));
if(f.id==='ask'){const q=$('#q').value.trim();if(q){say(q,'me');say(answer(q));$('#q').value=''}return}
if(f.dataset.c)(db.comments[f.dataset.c]??=[]).push({n:o.n,t:o.t,r:+o.r});
else{const k=f.dataset.f,old=edit&&edit.k===k&&db[k].find(x=>x.id===edit.id);
if(k==='products'){o.price=+o.price;o.s=K.map((_,i)=>Math.min(10,Math.max(0,+o.s.split(',')[i]||0)));if(!o.s.some(n=>n))o.s[0]=1;o.cat=o.cat.replace(/[^\w ]/g,'')}else o.type=o.type.replace(/[<>&"]/g,'');
  if(old)Object.assign(old,o);else db[k].push({...o,id:Date.now(),date:new Date().toISOString().slice(0,10)});edit=null}
save();view()};
onclick=e=>{
  const t=e.target;
  if(t.id==='metaToggleBtn'){setMetaRefresh(!liveState.metaOn,$('#metaSecInput')?.value||30);view();return}
  if(t.id==='jsToggleBtn'){setJsReload(!liveState.jsOn,$('#jsSecSelect')?.value||30);view();return}
  if(t.id==='fetchToggleBtn'){liveState.fetchUrl=$('#fetchUrlInput')?.value||'';setFetchPolling(!liveState.fetchOn,$('#fetchSecInput')?.value||15);view();return}
  if(t.id==='fetchNowBtn'){liveState.fetchUrl=$('#fetchUrlInput')?.value||'';runFetchPoll();return}
  if(t.id==='pushToggleBtn'){liveState.wsUrl=$('#wsUrlInput')?.value||'';connectPush(!liveState.pushOn);view();return}
  if(t.id==='cmsBtn'){triggerCmsRebuild();return}
  const d=t.dataset;if(!d.a)return;
  if(d.a==='edit')edit={k:d.k,id:+d.id};
  else if(d.a==='arch'){const x=db[d.k].find(x=>x.id==d.id);x.archived=!x.archived}
  else db.comments[d.k].splice(d.id,1);
  save();view()
};
onchange=e=>{if(['fbudget','fuse','fbrand'].includes(e.target.id))finderFilter()};
oninput=e=>{if(e.target.dataset.i){picks[e.target.dataset.i]=+e.target.value;view()}else if(e.target.closest('#app')){filter();finderFilter()}};
function say(h,c=''){$('#log').insertAdjacentHTML('beforeend',`<p class="${c}">${c?esc(h):h}</p>`);$('#log').scrollTop=1e6}
const link=p=>`<a href="#r-${p.id}">${esc(p.name)}</a>`;
function answer(q){q=q.toLowerCase();const all=live(db.products),named=all.filter(p=>q.includes(p.name.toLowerCase()));
const i=/camera|photo/.test(q)?3:/batter/.test(q)?4:/gam|perform|fast phone/.test(q)?2:/display|screen/.test(q)?1:/value|cheap/.test(q)?5:-1;
if(named.length>1){const r=[...named].sort((a,b)=>i<0?score(b)-score(a):b.s[i]-a.s[i]);return`${link(r[0])} comes out ahead${i<0?' overall':' for '+K[i].toLowerCase()}. ${r.map(p=>esc(p.name)+': '+(i<0?score(p):p.s[i])+'/10').join('; ')}. <a href="#compare">Open comparison</a>`}
if(named.length){const p=named[0];if(/charg/.test(q))return`${link(p)} charging: ${esc(p.charge)}.`;return`${link(p)} scores ${score(p)}/10, costs $${p.price}. Good: ${esc(p.pros)}. Weak: ${esc(p.cons)}.`}
if(/news|latest/.test(q))return byDate(db.posts).slice(0,3).map(p=>`<a href="#p-${p.id}">${esc(p.title)}</a>`).join('<br>');
if(/updat|how|guide|troubleshoot/.test(q))return'Guides and software updates are in <a href="#news">News & guides</a>.';
if(/compatib/.test(q))return'Compatibility depends on the model. Check the maker’s list before buying; our <a href="#reviews">reviews</a> note known limits.';
const m=q.match(/(?:under|below|budget|\$)\D*(\d+)/),brand=all.find(p=>q.includes(p.brand.toLowerCase()))?.brand,cat=/watch/.test(q)?'Smartwatch':/bud|audio/.test(q)?'Earbuds':/tablet/.test(q)?'Tablet':/charger|accessor/.test(q)?'Accessory':/phone|camera|gam/.test(q)?'Smartphone':'';
if(m||brand||cat||i>=0){const r=all.filter(p=>(!m||p.price<=+m[1])&&(!brand||p.brand===brand)&&(!cat||p.cat===cat)).sort((a,b)=>i<0?score(b)-score(a):b.s[i]-a.s[i]).slice(0,3);return r.length?'Best matches:<br>'+r.map(p=>`${link(p)}, $${p.price}`).join('<br>'):'No device matches. Try a higher budget or another brand.'}
return'Tell me a budget, brand or use (camera, gaming, battery), name a device, or ask for the latest news.'}
$('#bot').onclick=()=>{$('#chat').hidden=!$('#chat').hidden};
say('Hi! Tell me your budget and what you use your phone for.');
onhashchange=()=>{edit=null;view();scrollTo(0,0)};
// Boot app and start non-intrusive background AJAX polling
view();
setFetchPolling(true,15);
</script></body></html>
