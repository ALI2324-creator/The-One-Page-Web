# The-One-Page-Web
...


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Country News Search</title>
<style>
:root{
--bg1:rgba(15,23,42,0.85);
--accent:#22d3ee;
--accent-2:#818cf8;
--text:#e2e8f0;
--muted:#94a3b8;
--card:rgba(11,18,35,0.9);
}
*{box-sizing:border-box}
body{
margin:0;
font-family: Arial, sans-serif;
color:var(--text);
min-height:100vh;
background: url('ALI.jfif') no-repeat center center fixed;
background-size: cover;
}
.overlay{
background:linear-gradient(120deg,var(--bg1),rgba(0,0,0,0.8));
min-height:100vh;
padding:20px;
}
.container{max-width:1100px;margin:0 auto}
header{display:flex;gap:14px;align-items:center;margin-bottom:16px}
.logo{width:40px;height:40px;border-radius:12px;background: linear-gradient(135deg, var(--accent), var(--accent-2));
animation: float 3s ease-in-out infinite;}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-6px)}}
h1{font-size:28px;margin:0}
.muted{color:var(--muted)}

.panel{background:rgba(0,0,0,0.5);border-radius:18px;padding:16px;margin-bottom:20px}
form{display:flex;gap:10px;flex-wrap:wrap}
input{flex:1 1 320px; min-width:220px; padding:14px 16px;border-radius:14px;border:1px solid rgba(255,255,255,.25);
background:rgba(255,255,255,.1); color:var(--text);}
button{padding:14px 18px; border:none; border-radius:14px; cursor:pointer;
background:linear-gradient(135deg, var(--accent), var(--accent-2)); color:#000; font-weight:bold;}

.results{display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:16px;margin-top:18px}
.card{position:relative; background:var(--card); border-radius:18px; overflow:hidden;
transform: translateY(8px); opacity:0; animation: fadeUp .6s ease forwards;}
@keyframes fadeUp{to{opacity:1; transform:none}}
.card img{width:100%; height:160px; object-fit:cover;}
.card .content{padding:12px}
.card .title{font-size:16px;margin:0 0 6px 0}
.card .meta{font-size:12px;color:var(--muted)}

.section-title{
margin-top:30px;
font-size:20px;
font-weight:bold;
}
</style>
</head>
<body>
<div class="overlay">
  <div class="container">
    <header>
      <div class="logo"></div>
      <h1>Country News Search</h1>
    </header>

    <section class="panel">
      <form id="newsForm">
        <input id="countryInput" type="text" placeholder="Enter country name…" required />
        <button type="submit">Search News</button>
      </form>
    </section>

    <div id="status" class="muted"></div>

    <h2 class="section-title">Top Headlines</h2>
    <section id="results" class="results"></section>

    <h2 class="section-title">Related News</h2>
    <section id="related" class="results"></section>
  </div>
</div>

<script>
const resultsEl = document.getElementById('results');
const relatedEl = document.getElementById('related');
const statusEl = document.getElementById('status');

document.getElementById('newsForm').addEventListener('submit', async (e)=>{
  e.preventDefault();
  const country = document.getElementById('countryInput').value.trim();
  if(!country) return;

  statusEl.textContent = `Searching news for ${country}...`;
  resultsEl.innerHTML = "";
  relatedEl.innerHTML = "";

  try {
    // --- Top Headlines ---
    await loadNews(country, resultsEl, 10);

    // --- Related News (extra query like covid style) ---
    await loadNews(country + " latest updates", relatedEl, 6);

    statusEl.textContent = `Showing latest news for ${country}`;
  } catch(err){
    statusEl.textContent = "Error loading news. Try again.";
  }
});

async function loadNews(query, container, limit=5){
  const rssUrl = `https://news.google.com/rss/search?q=${encodeURIComponent(query)}&hl=en&gl=US&ceid=US:en`;
  const proxied = `https://api.allorigins.win/get?url=${encodeURIComponent(rssUrl)}`;
  const res = await fetch(proxied);
  const data = await res.json();
  const xml = new window.DOMParser().parseFromString(data.contents, 'text/xml');
  const items = [...xml.querySelectorAll('item')].slice(0,limit);

  items.forEach((item,i)=>{
    const title = item.querySelector('title')?.textContent;
    const link = item.querySelector('link')?.textContent;
    const desc = item.querySelector('description')?.textContent;
    const card = document.createElement('div');
    card.className = "card";
    card.style.animationDelay = (i*100)+"ms";
    card.innerHTML = `
      <a href="${link}" target="_blank">
        <img src="https://picsum.photos/seed/${encodeURIComponent(title)}/400/200" alt="">
      </a>
      <div class="content">
        <h3 class="title"><a href="${link}" target="_blank">${title}</a></h3>
        <p class="meta">${desc}</p>
      </div>`;
    container.appendChild(card);
  });
}
</script>
</body>
</html>
