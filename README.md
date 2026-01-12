<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Free Level Up Tournament</title>

<meta name="description" content="Free Level Up Tournament app – join gaming tournaments, see rules and updates. Educational & demo app only.">
<meta name="robots" content="index, follow">

<style>
:root{
  --neon:#00f5ff;
  --pink:#ff2bdc;
  --bg:#0b0b0b;
  --card:#151515;
}
body{
  margin:0;
  font-family:system-ui,Arial;
  background:radial-gradient(1200px 500px at top,#111,#050505);
  color:#fff;
}
header{
  text-align:center;
  padding:22px;
  font-size:26px;
  font-weight:900;
  color:var(--pink);
  text-shadow:0 0 14px var(--neon);
}
nav{
  display:flex;
  justify-content:center;
  gap:10px;
  background:#0f0f0f;
  padding:10px;
  position:sticky;
  top:0;
}
nav button{
  background:#1c1c1c;
  border:1px solid #333;
  color:#fff;
  padding:8px 14px;
  border-radius:10px;
  cursor:pointer;
}
nav button.active{
  border-color:var(--neon);
  color:var(--neon);
}
.container{
  max-width:600px;
  margin:auto;
  padding:18px;
}
.card{
  background:var(--card);
  padding:18px;
  border-radius:18px;
  margin-bottom:18px;
  box-shadow:0 0 22px rgba(0,245,255,.2);
}
h2{margin-top:0;color:var(--neon)}
input{
  width:100%;
  padding:10px;
  border-radius:10px;
  border:0;
  margin-top:8px;
}
button.main{
  width:100%;
  padding:12px;
  border:0;
  border-radius:12px;
  background:linear-gradient(90deg,var(--neon),var(--pink));
  font-weight:800;
  cursor:pointer;
  margin-top:10px;
}
button.main:hover{
  box-shadow:0 0 18px var(--neon);
}
.page{display:none}
.page.active{display:block}
.footer{
  text-align:center;
  font-size:12px;
  color:#aaa;
  padding:16px;
}
</style>
</head>

<body>

<header>FREE LEVEL UP TOURNAMENT</header>

<nav>
  <button class="active" onclick="go('home',this)">Home</button>
  <button onclick="go('tournaments',this)">Tournaments</button>
  <button onclick="go('join',this)">Join</button>
  <button onclick="go('rules',this)">Rules</button>
</nav>

<div class="container">

<!-- HOME -->
<div id="home" class="page active">
  <div class="card">
    <h2>🎮 Welcome Gamer</h2>
    <p>
      Free Level Up Tournament is a demo & educational gaming app.  
      Here you can view tournaments, learn rules, and understand how tournaments work.
    </p>
  </div>
</div>

<!-- TOURNAMENTS -->
<div id="tournaments" class="page">
  <div class="card">
    <h2>🏆 Upcoming Tournaments</h2>
    <ul>
      <li>Solo Practice Tournament – Free Entry</li>
      <li>Duo Skill Match – Educational</li>
      <li>Custom Room Demo Match</li>
    </ul>
  </div>
</div>

<!-- JOIN -->
<div id="join" class="page">
  <div class="card">
    <h2>📝 Join Tournament (Demo)</h2>
    <input id="name" placeholder="Your Name">
    <input id="uid" placeholder="Game UID">
    <button class="main" onclick="join()">Submit</button>
    <p id="msg" style="margin-top:10px;font-size:13px;"></p>
  </div>
</div>

<!-- RULES -->
<div id="rules" class="page">
  <div class="card">
    <h2>📜 Rules</h2>
    <p>
      • This is a demo & informational app only.  
      • No hacks, cheats, or rank boosting.  
      • Fair play only.  
      • All game rights belong to their owners.
    </p>
    <button class="main" onclick="share()">Share on WhatsApp</button>
  </div>
</div>

</div>

<div class="footer">
Educational demo app • Not affiliated with any game company
</div>

<script>
function go(id,btn){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
}

function join(){
  const n=document.getElementById('name').value;
  const u=document.getElementById('uid').value;
  if(!n || !u){alert("Fill all fields");return;}
  document.getElementById('msg').innerText=
  "Thank you "+n+"! Your demo entry has been recorded.";
}

function share(){
  const text=encodeURIComponent("Check this Free Level Up Tournament demo app 👇");
  window.open("https://wa.me/?text="+text+" "+location.href,"_blank");
}
</script>

</body>
</html>
