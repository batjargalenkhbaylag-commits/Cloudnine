<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Cloud Nine</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Nunito+Sans:wght@400;500;600;700;800;900&display=swap');
:root{--ink:#171b1d;--muted:#94a0b2;--pink:#ed2780;--cyan:#43c5d8;--line:#e4e8ec}
*{box-sizing:border-box}
html,body{margin:0;padding:0}
body{font-family:'Nunito Sans',Arial,sans-serif;color:var(--ink);background:#fff}
a{color:inherit;text-decoration:none}
button,input{font:inherit}
.topbar{height:76px;padding:7px 3%;display:flex;align-items:center;gap:26px;background:#fff}
.logo{flex:0 0 205px;font-size:29px;font-weight:900;letter-spacing:-1.5px;white-space:nowrap}
.search{height:48px;flex:1;min-width:150px;display:flex;align-items:center;background:#f1f1f2;border-radius:12px;padding:0 15px}
.search input{width:100%;border:0;outline:0;background:transparent;font-size:18px}
.search button{border:0;background:none;color:#8996a9;font-size:31px;cursor:pointer}
.support{font-size:18px;white-space:nowrap}
.app-cta{background:var(--pink);color:white;padding:10px 19px;border-radius:12px;font-size:18px;font-weight:800;white-space:nowrap}
.head-icon{position:relative;font:39px/1 Arial;min-width:40px;text-align:center}
.head-icon small{position:absolute;right:0;top:-5px;font:13px Arial}
.nav{height:85px;padding:0 28px;display:flex;align-items:center;gap:22px;overflow-x:auto;white-space:nowrap;border-bottom:1px solid #eee}
.nav a{font-size:17px;font-weight:800;position:relative}
.nav .active{color:var(--pink)}
.nav .active em{position:absolute;top:-17px;left:50%;transform:translateX(-50%);background:var(--pink);color:white;border-radius:8px;padding:0 5px;font-size:10px;line-height:15px;font-style:normal}
.nav button{border:0;background:none;font-size:27px;cursor:pointer}
.nav-divider{height:24px;border-left:1px solid #d9dfe4}
.nav-extra{display:flex;align-items:center;gap:8px}
.nav-extra b{font-size:25px}
main{min-height:300px}
.footer{padding:125px 20px 28px;color:#465052}
.footer-grid{display:grid;grid-template-columns:1.05fr 1.05fr 1.05fr 1.6fr 1.55fr;gap:35px;align-items:start}
.footer-grid section{display:flex;flex-direction:column;gap:18px;min-width:0}
.footer h3{margin:0 0 2px;font-size:18px;font-weight:900;color:#384143}
.footer-grid section>a,.footer-grid p{margin:0;font-size:17px;line-height:1.55}
.cyan{color:var(--cyan)}
.social{display:flex;gap:20px;margin-top:4px}
.social a{width:26px;height:26px;border-radius:50%;background:#a0a9b5;color:white;text-align:center;line-height:26px;font-weight:900;font-size:19px}
.download-content{display:flex;gap:35px;align-items:center}
.stores{display:flex;flex-direction:column;gap:10px}
.store-badge{height:57px;width:176px;border-radius:9px;background:#050505;color:white;border:1px solid #aaa;display:flex;align-items:center;gap:9px;padding:5px 10px;font:10px Arial}
.store-badge strong{display:block;font-size:20px;font-weight:600}
.store-badge .symbol{font-size:27px}
.google{width:192px}
.google .symbol{color:#20c7a5}
.qr{width:112px;height:112px;border:7px solid #111;display:grid;place-items:center;background:repeating-conic-gradient(#111 0 25%,#fff 0 50%) 0/12px 12px;color:#111;font-weight:900}
.qr span{background:white;padding:4px}
.bottom{margin-top:80px;display:flex;justify-content:space-between;align-items:center;gap:20px}
.partners{display:flex;align-items:center;gap:15px;color:#050505}
.partners strong{font-size:23px;font-weight:900;letter-spacing:-1px}
.partners span{color:#c3c7cb;font-size:28px}
.partners .next{color:#172536;font-style:italic}
.bottom p{margin:0;font-size:17px}
.notice{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#222;color:white;padding:11px 18px;border-radius:10px;opacity:0;pointer-events:none;transition:opacity .2s}
.notice.show{opacity:1}
@media(max-width:1100px){
.topbar{gap:15px}
.logo{flex-basis:auto;font-size:24px}
.support{display:none}
.footer-grid{grid-template-columns:repeat(3,1fr)}
.download{grid-column:span 2}
}
@media(max-width:700px){
.topbar{height:auto;min-height:65px;padding:10px 15px;flex-wrap:wrap;gap:12px}
.logo{font-size:22px;flex:1}
.search{order:5;flex-basis:100%;height:42px}
.app-cta{padding:8px 11px;font-size:14px}
.head-icon{font-size:30px;min-width:30px}
.nav{height:58px;padding:0 15px;gap:18px}
.nav a{font-size:15px}
.footer{padding:55px 18px 22px}
.footer-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:32px 20px}
.footer-grid section>a,.footer-grid p{font-size:15px}
.download{grid-column:span 2}
.download-content{gap:12px}
.qr{width:88px;height:88px}
.bottom{margin-top:50px;flex-direction:column;align-items:flex-start}
.bottom p{font-size:13px}
}
</style>
</head>
<body>
<header>
<div class="topbar">
<a class="logo" href="#">CLOUD NĪNE</a>
<div class="search">
<input id="searchInput" type="search" placeholder="Эндээс бүхнийг хайж болно..." aria-label="Хайх">
<button id="searchBtn" aria-label="Хайх">⌕</button>
</div>
<a class="support" href="#footer">Support ﹀</a>
<a class="app-cta" href="#app">Get our app ▯</a>
<a class="head-icon" href="#" aria-label="Хүслийн жагсаалт">♡<small id="wishCount">0</small></a>
<a class="head-icon" href="#" aria-label="Сагс">♧<small id="cartCount">0</small></a>
<a class="head-icon" href="#" aria-label="Нэвтрэх">♙</a>
</div>
<nav class="nav" aria-label="Үндсэн цэс">
<button aria-label="Цэс">☰</button>
<a href="#">Бүгд</a>
<a href="#">Арьс арчилгаа</a>
<a href="#">Нүүр будалт</a>
<a class="active" href="#">Үс арчилгаа<em>ШИНЭ</em></a>
<a href="#">Бие арчилгаа</a>
<a href="#">Хүүхдийн</a>
<span class="nav-divider"></span>
<a href="#">Брэнд</a>
<a href="#">Бэлгийн карт</a>
<a href="#">Men have skin too</a>
<a class="nav-extra" href="#"><b>▣</b> Skin Analysis</a>
<a class="nav-extra" href="#"><b>☆</b> Loyalty</a>
<a class="nav-extra" href="#"><b>♜</b> Ranking</a>
</nav>
</header>
<main class="page-content"></main>
<footer class="footer" id="footer">
<div class="footer-grid">
<section>
<h3>Бид хэн бэ?</h3>
<a href="#">Бидний тухай</a>
<a href="#">Албан ёсны брэндүүд</a>
<a class="cyan" href="#">We're hiring!</a>
<div class="social">
<a href="#">f</a><a href="#">◎</a>
</div>
</section>
<section>
<h3>Онцлох</h3>
<a href="#">Үнэлгээний жагсаалт</a>
<a href="#">Лояалти хөтөлбөр</a>
<a href="#">Бэлгийн карт</a>
</section>
<section>
<h3>Тусламж</h3>
<a href="#">Салбар</a>
<a href="#">Түгээмэл асуулт хариулт</a>
<a href="#">Үйлчилгээний нөхцөл</a>
<a href="#">Нууцлалын бодлого</a>
</section>
<section>
<h3>Холбоо барих</h3>
<a href="tel:77552323">7755-2323</a>
<a href="mailto:info@cloudnine.mn">info@cloudnine.mn</a>
<p>Улаанбаатар хот, Хан-уул<br>дүүрэг, NM тауэр</p>
</section>
<section class="download" id="app">
<h3>Апп татах</h3>
<div class="download-content">
<div class="stores">
<a href="#" class="store-badge"><span class="symbol">●</span><span>Download on the<strong>App Store</strong></span></a>
<a href="#" class="store-badge google"><span class="symbol">▶</span><span>GET IT ON<strong>Google Play</strong></span></a>
</div>
<div class="qr"><span>QR</span></div>
</div>
</section>
</div>
<div class="bottom">
<div class="partners"><strong>CLOUD NĪNE</strong><span>×</span><strong class="next">NEXTSTORE</strong></div>
<p>© 2026 Cloudnine. Бүх эрх хуулиар хамгаалагдсан.</p>
</div>
</footer>
<div class="notice" id="notice" role="status"></div>
<script>
const notice=document.getElementById('notice');
function showNotice(message){
notice.textContent=message;
notice.classList.add('show');
clearTimeout(window.noticeTimer);
window.noticeTimer=setTimeout(()=>notice.classList.remove('show'),2200);
}
document.getElementById('searchBtn').addEventListener('click',()=>{
const q=document.getElementById('searchInput').value.trim();
showNotice(q ? '“'+q+'” хайх хэсгийг дараа нь холбоно' : 'Хайх үгээ оруулна уу');
});
document.getElementById('searchInput').addEventListener('keydown',e=>{
if(e.key==='Enter') document.getElementById('searchBtn').click();
});
document.querySelectorAll('.nav a, .footer a, .head-icon, .support, .app-cta').forEach(a=>{
if(a.getAttribute('href')==='#') a.addEventListener('click',e=>{
e.preventDefault();
showNotice('Энэ холбоосыг дараагийн шатанд холбож болно');
});
});
</script>
</body>
</html>
