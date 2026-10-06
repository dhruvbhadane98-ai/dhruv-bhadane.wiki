Welcome to the dhruv-bhadane wiki!
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🎮 DhruvGame — Ultimate Arcade</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}

:root{
  --bg:#060816;
  --card:#10162c;
  --card2:#171e3b;
  --purple:#7c5cff;
  --cyan:#00d9ff;
  --pink:#ff4d9d;
  --green:#20e3a2;
  --red:#ff4d6d;
  --yellow:#ffd166;
  --text:#fff;
  --muted:#aab1ce;
}

body{
  font-family:Arial,Helvetica,sans-serif;
  color:var(--text);
  min-height:100vh;
  background:
    radial-gradient(circle at 10% 10%,#7c5cff30,transparent 25%),
    radial-gradient(circle at 90% 20%,#00d9ff20,transparent 25%),
    var(--bg);
  overflow-x:hidden;
}

body:before{
  content:"";
  position:fixed;
  inset:0;
  pointer-events:none;
  opacity:.25;
  background-image:
    radial-gradient(#fff 1px,transparent 1px);
  background-size:55px 55px;
  animation:stars 20s linear infinite;
}

@keyframes stars{
  to{background-position:0 550px}
}

header{
  position:sticky;
  top:0;
  z-index:100;
  background:#060816dd;
  backdrop-filter:blur(18px);
  border-bottom:1px solid #ffffff14;
}

.nav{
  max-width:1250px;
  margin:auto;
  padding:15px 20px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:20px;
}

.logo{
  font-size:25px;
  font-weight:900;
  white-space:nowrap;
  background:linear-gradient(90deg,#fff,var(--cyan),var(--purple));
  -webkit-background-clip:text;
  color:transparent;
}

nav a{
  color:var(--muted);
  text-decoration:none;
  margin:0 10px;
}

nav a:hover{color:white}

.search{
  width:220px;
  padding:11px 15px;
  border:1px solid #ffffff15;
  border-radius:30px;
  background:#11172c;
  color:white;
  outline:none;
}

.hero{
  max-width:1250px;
  min-height:470px;
  margin:auto;
  padding:80px 20px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:40px;
}

.badge{
  display:inline-block;
  padding:8px 15px;
  border-radius:30px;
  background:#7c5cff20;
  border:1px solid #7c5cff55;
  color:#d7ceff;
  margin-bottom:20px;
}

.hero h1{
  font-size:clamp(45px,7vw,85px);
  line-height:.95;
  margin-bottom:20px;
}

.gradient{
  background:linear-gradient(90deg,#fff,var(--cyan),var(--purple),var(--pink));
  -webkit-background-clip:text;
  color:transparent;
}

.hero p{
  max-width:650px;
  color:var(--muted);
  font-size:18px;
  line-height:1.7;
}

.buttons{
  display:flex;
  gap:12px;
  flex-wrap:wrap;
  margin-top:28px;
}

.btn{
  border:0;
  padding:14px 22px;
  border-radius:12px;
  color:white;
  font-weight:bold;
  cursor:pointer;
  transition:.2s;
}

.btn:hover{
  transform:translateY(-3px);
  box-shadow:0 10px 30px #0008;
}

.primary{
  background:linear-gradient(135deg,var(--purple),#477dff);
}

.dark{
  background:#151c36;
  border:1px solid #ffffff15;
}

.hero-art{
  width:300px;
  height:300px;
  border-radius:45px;
  display:grid;
  place-items:center;
  font-size:120px;
  background:linear-gradient(135deg,#7c5cff35,#00d9ff15);
  box-shadow:0 30px 100px #0008;
  transform:rotate(5deg);
  animation:float 3s ease-in-out infinite;
}

@keyframes float{
  50%{transform:rotate(-5deg) translateY(-15px)}
}

.container{
  max-width:1250px;
  margin:auto;
  padding:40px 20px 70px;
}

.section-head{
  display:flex;
  justify-content:space-between;
  align-items:end;
  margin-bottom:25px;
}

.section-head h2{font-size:32px}
.section-head p{color:var(--muted);margin-top:5px}

.filters{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  margin-bottom:25px;
}

.filter{
  padding:10px 17px;
  border-radius:30px;
  background:#11172c;
  border:1px solid #ffffff12;
  color:#aeb5d0;
  cursor:pointer;
}

.filter.active,
.filter:hover{
  color:white;
  background:var(--purple);
}

.grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:18px;
}

.card{
  background:linear-gradient(145deg,var(--card),#0b1022);
  border:1px solid #ffffff10;
  border-radius:20px;
  overflow:hidden;
  transition:.25s;
}

.card:hover{
  transform:translateY(-8px);
  border-color:#7c5cff88;
  box-shadow:0 20px 50px #0007;
}

.icon{
  height:145px;
  display:grid;
  place-items:center;
  font-size:65px;
  background:
    radial-gradient(circle,#7c5cff35,transparent 60%),
    #11172c;
}

.info{padding:17px}
.info h3{margin-bottom:7px}
.info p{
  color:var(--muted);
  font-size:13px;
  min-height:38px;
  line-height:1.5;
}

.meta{
  display:flex;
  justify-content:space-between;
  margin-top:13px;
  color:#858dab;
  font-size:12px;
}

.play{
  width:100%;
  margin-top:14px;
  padding:10px;
  border:0;
  border-radius:10px;
  background:#7c5cff20;
  color:#cfc7ff;
  cursor:pointer;
  font-weight:bold;
}

.play:hover{
  background:var(--purple);
  color:white;
}

.stats{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:15px;
  margin-bottom:30px;
}

.stat{
  padding:20px;
  border:1px solid #ffffff10;
  background:#11172caa;
  border-radius:18px;
  text-align:center;
}

.stat b{
  display:block;
  font-size:28px;
  color:var(--cyan);
}

.stat span{color:var(--muted)}

.modal{
  position:fixed;
  inset:0;
  z-index:1000;
  display:none;
  align-items:center;
  justify-content:center;
  padding:20px;
  background:#000b;
  backdrop-filter:blur(10px);
}

.modal.show{display:flex}

.window{
  width:min(850px,100%);
  max-height:92vh;
  overflow:auto;
  background:#0c1228;
  border:1px solid #ffffff15;
  border-radius:25px;
  padding:25px;
  box-shadow:0 30px 100px #000;
  position:relative;
}

.close{
  position:absolute;
  right:18px;
  top:15px;
  width:40px;
  height:40px;
  border:0;
  border-radius:50%;
  background:#222a48;
  color:white;
  font-size:22px;
  cursor:pointer;
}

.window h2{margin-bottom:7px}
.description{color:var(--muted);margin-bottom:20px}

.area{
  min-height:380px;
  padding:25px;
  border-radius:18px;
  background:#070b1a;
  border:1px solid #ffffff0d;
  text-align:center;
}

.big{
  border:0;
  padding:13px 22px;
  margin:6px;
  border-radius:11px;
  color:white;
  font-weight:bold;
  background:linear-gradient(135deg,var(--purple),#477dff);
  cursor:pointer;
}

.result{
  min-height:45px;
  margin:20px 0;
  font-size:20px;
  font-weight:bold;
}

.input{
  padding:13px;
  border-radius:10px;
  border:1px solid #334064;
  background:#151b35;
  color:white;
  outline:none;
  text-align:center;
  font-size:18px;
}

.board{
  display:grid;
  grid-template-columns:repeat(3,80px);
  justify-content:center;
  gap:7px;
  margin:20px auto;
}

.board button{
  height:80px;
  font-size:30px;
  border:1px solid #303959;
  background:#171e39;
  color:white;
  border-radius:10px;
  cursor:pointer;
}

.memory{
  display:grid;
  grid-template-columns:repeat(4,70px);
  justify-content:center;
  gap:9px;
}

.memory button{
  height:70px;
  border:1px solid #303959;
  border-radius:10px;
  background:#171e39;
  color:transparent;
  font-size:28px;
  cursor:pointer;
}

.memory button.open{
  color:white;
  background:var(--purple);
}

canvas{
  max-width:100%;
  border-radius:15px;
  background:#050914;
  border:1px solid #ffffff15;
}

.game-buttons{
  margin-top:15px;
}

footer{
  padding:40px 20px;
  text-align:center;
  color:var(--muted);
  border-top:1px solid #ffffff10;
}

@media(max-width:1000px){
  .grid{grid-template-columns:repeat(3,1fr)}
}

@media(max-width:750px){
  nav{display:none}
  .hero{
    text-align:center;
    justify-content:center;
  }
  .hero-art{display:none}
  .grid{grid-template-columns:repeat(2,1fr)}
  .stats{grid-template-columns:repeat(2,1fr)}
}

@media(max-width:500px){
  .nav{padding:12px}
  .search{width:145px}
  .grid{grid-template-columns:1fr}
  .stats{grid-template-columns:1fr 1fr}
  .hero{padding-top:55px}
}
</style>
</head>

<body>

<header>
<div class="nav">
  <div class="logo">🎮 DhruvGame</div>

  <nav>
    <a href="#home">Home</a>
    <a href="#games">Games</a>
    <a href="#stats">Stats</a>
  </nav>

  <input id="search" class="search" placeholder="🔍 Search games...">
</div>
</header>

<main id="home">

<section class="hero">
<div>
  <span class="badge">🔥 20+ FREE MINI GAMES</span>

  <h1>
    Welcome to<br>
    <span class="gradient">DhruvGame</span>
  </h1>

  <p>
    Play exciting arcade, puzzle, action and classic games
    directly in your browser. No downloads. Just play!
  </p>

  <div class="buttons">
    <button class="btn primary" onclick="scrollGames()">🎮 Play Games</button>
    <button class="btn dark" onclick="randomGame()">🎲 Random Game</button>
  </div>
</div>

<div class="hero-art">🎮</div>
</section>

<section class="container" id="stats">

<div class="stats">
  <div class="stat">
    <b id="gamesPlayed">0</b>
    <span>Games Played</span>
  </div>

  <div class="stat">
    <b id="totalWins">0</b>
    <span>Total Wins</span>
  </div>

  <div class="stat">
    <b id="totalScore">0</b>
    <span>Total Score</span>
  </div>

  <div class="stat">
    <b id="bestScore">0</b>
    <span>Best Score</span>
  </div>
</div>

</section>

<section class="container" id="games">

<div class="section-head">
<div>
<h2>🎮 Game Collection</h2>
<p>Choose a game and start playing.</p>
</div>
</div>

<div class="filters">
<button class="filter active" data-filter="all">All</button>
<button class="filter" data-filter="classic">Classic</button>
<button class="filter" data-filter="puzzle">Puzzle</button>
<button class="filter" data-filter="arcade">Arcade</button>
<button class="filter" data-filter="action">Action</button>
</div>

<div class="grid" id="gameGrid">

<div class="card" data-category="classic" data-name="Tic Tac Toe">
<div class="icon">❌⭕</div>
<div class="info">
<h3>Tic Tac Toe</h3>
<p>Beat the computer.</p>
<div class="meta"><span>⭐ Classic</span><span>1P</span></div>
<button class="play" onclick="openGame('ttt')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="classic" data-name="Rock Paper Scissors">
<div class="icon">✊</div>
<div class="info">
<h3>Rock Paper Scissors</h3>
<p>Beat the computer.</p>
<div class="meta"><span>⚡ Easy</span><span>1P</span></div>
<button class="play" onclick="openGame('rps')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="puzzle" data-name="Number Guess">
<div class="icon">🔢</div>
<div class="info">
<h3>Number Guess</h3>
<p>Find the secret number.</p>
<div class="meta"><span>🧠 Puzzle</span><span>1P</span></div>
<button class="play" onclick="openGame('guess')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="puzzle" data-name="Memory Match">
<div class="icon">🧠</div>
<div class="info">
<h3>Memory Match</h3>
<p>Match all pairs.</p>
<div class="meta"><span>🧠 Brain</span><span>1P</span></div>
<button class="play" onclick="openGame('memory')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="arcade" data-name="Click Challenge">
<div class="icon">🖱️</div>
<div class="info">
<h3>Click Challenge</h3>
<p>Click as fast as possible.</p>
<div class="meta"><span>🔥 Fast</span><span>20s</span></div>
<button class="play" onclick="openGame('click')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="action" data-name="Reaction Test">
<div class="icon">⚡</div>
<div class="info">
<h3>Reaction Test</h3>
<p>Test your reaction speed.</p>
<div class="meta"><span>⚡ Speed</span><span>1P</span></div>
<button class="play" onclick="openGame('reaction')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="classic" data-name="Dice Roller">
<div class="icon">🎲</div>
<div class="info">
<h3>Dice Roller</h3>
<p>Roll the dice.</p>
<div class="meta"><span>🍀 Luck</span><span>Quick</span></div>
<button class="play" onclick="openGame('dice')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="classic" data-name="Coin Flip">
<div class="icon">🪙</div>
<div class="info">
<h3>Coin Flip</h3>
<p>Heads or tails?</p>
<div class="meta"><span>🍀 Luck</span><span>Quick</span></div>
<button class="play" onclick="openGame('coin')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="puzzle" data-name="Color Quiz">
<div class="icon">🎨</div>
<div class="info">
<h3>Color Quiz</h3>
<p>Choose the correct color.</p>
<div class="meta"><span>🎨 Quiz</span><span>1P</span></div>
<button class="play" onclick="openGame('color')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="puzzle" data-name="Math Challenge">
<div class="icon">➗</div>
<div class="info">
<h3>Math Challenge</h3>
<p>Solve math problems.</p>
<div class="meta"><span>🧠 Brain</span><span>1P</span></div>
<button class="play" onclick="openGame('math')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="action" data-name="Catch Box">
<div class="icon">📦</div>
<div class="info">
<h3>Catch Box</h3>
<p>Catch the moving box.</p>
<div class="meta"><span>🔥 Action</span><span>20s</span></div>
<button class="play" onclick="openGame('catch')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="arcade" data-name="High Low">
<div class="icon">📈</div>
<div class="info">
<h3>High Low</h3>
<p>Guess higher or lower.</p>
<div class="meta"><span>🎯 Strategy</span><span>1P</span></div>
<button class="play" onclick="openGame('highlow')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="classic" data-name="Snake">
<div class="icon">🐍</div>
<div class="info">
<h3>Snake</h3>
<p>Eat food and grow.</p>
<div class="meta"><span>🎮 Classic</span><span>Keyboard</span></div>
<button class="play" onclick="openGame('snake')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="arcade" data-name="Balloon Pop">
<div class="icon">🎈</div>
<div class="info">
<h3>Balloon Pop</h3>
<p>Pop as many balloons as possible.</p>
<div class="meta"><span>🎯 Arcade</span><span>20s</span></div>
<button class="play" onclick="openGame('balloon')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="puzzle" data-name="Quick Tap">
<div class="icon">👆</div>
<div class="info">
<h3>Quick Tap</h3>
<p>Tap the target quickly.</p>
<div class="meta"><span>⚡ Speed</span><span>20s</span></div>
<button class="play" onclick="openGame('tap')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="action" data-name="Dodge">
<div class="icon">💥</div>
<div class="info">
<h3>Dodge Blocks</h3>
<p>Avoid falling blocks.</p>
<div class="meta"><span>🔥 Action</span><span>1P</span></div>
<button class="play" onclick="openGame('dodge')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="arcade" data-name="Target">
<div class="icon">🎯</div>
<div class="info">
<h3>Target Trainer</h3>
<p>Hit targets before time runs out.</p>
<div class="meta"><span>🎯 Aim</span><span>20s</span></div>
<button class="play" onclick="openGame('target')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="classic" data-name="Pong">
<div class="icon">🏓</div>
<div class="info">
<h3>Mini Pong</h3>
<p>Beat the computer.</p>
<div class="meta"><span>🏆 Classic</span><span>1P</span></div>
<button class="play" onclick="openGame('pong')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="arcade" data-name="Star Catcher">
<div class="icon">⭐</div>
<div class="info">
<h3>Star Catcher</h3>
<p>Catch falling stars.</p>
<div class="meta"><span>⭐ Arcade</span><span>20s</span></div>
<button class="play" onclick="openGame('stars')">PLAY NOW</button>
</div>
</div>

<div class="card" data-category="puzzle" data-name="Pattern Memory">
<div class="icon">🟦</div>
<div class="info">
<h3>Pattern Memory</h3>
<p>Remember the flashing pattern.</p>
<div class="meta"><span>🧠 Brain</span><span>1P</span></div>
<button class="play" onclick="openGame('pattern')">PLAY NOW</button>
</div>
</div>

</div>
</section>
</main>

<footer>
<strong>🎮 DhruvGame</strong><br><br>
Made with ❤️ using HTML, CSS & JavaScript<br>
© 2026 DhruvGame
</footer>

<div class="modal" id="modal">
<div class="window">

<button class="close" onclick="closeGame()">×</button>

<h2 id="title">Game</h2>
<p class="description" id="description"></p>

<div class="area" id="area"></div>

</div>
</div>

<script>
/* =========================
   GLOBAL SYSTEM
========================= */

const modal=document.getElementById("modal");
const area=document.getElementById("area");
const title=document.getElementById("title");
const description=document.getElementById("description");

let timerIds=[];
let animationIds=[];

let stats={
  played:Number(localStorage.getItem("dgPlayed")||0),
  wins:Number(localStorage.getItem("dgWins")||0),
  score:Number(localStorage.getItem("dgScore")||0),
  best:Number(localStorage.getItem("dgBest")||0)
};

function updateStats(){
  gamesPlayed.textContent=stats.played;
  totalWins.textContent=stats.wins;
  totalScore.textContent=stats.score;
  bestScore.textContent=stats.best;

  localStorage.setItem("dgPlayed",stats.played);
  localStorage.setItem("dgWins",stats.wins);
  localStorage.setItem("dgScore",stats.score);
  localStorage.setItem("dgBest",stats.best);
}

updateStats();

function record(score=0,win=false){
  stats.played++;
  stats.score+=score;

  if(win) stats.wins++;

  if(score>stats.best)
    stats.best=score;

  updateStats();
}

function cleanup(){
  timerIds.forEach(clearInterval);
  timerIds.forEach(clearTimeout);
  animationIds.forEach(cancelAnimationFrame);

  timerIds=[];
  animationIds=[];

  document.onkeydown=null;
}

function openGame(id){
  cleanup();

  modal.classList.add("show");

  const data={
    ttt:["❌⭕ Tic Tac Toe","Beat the computer."],
    rps:["✊ Rock Paper Scissors","Choose your weapon."],
    guess:["🔢 Number Guess","Find the secret number."],
    memory:["🧠 Memory Match","Match all pairs."],
    click:["🖱️ Click Challenge","Click as many times as possible."],
    reaction:["⚡ Reaction Test","Test your reaction speed."],
    dice:["🎲 Dice Roller","Roll the dice."],
    coin:["🪙 Coin Flip","Choose heads or tails."],
    color:["🎨 Color Quiz","Find the correct color."],
    math:["➗ Math Challenge","Solve math problems."],
    catch:["📦 Catch Box","Catch the moving box."],
    highlow:["📈 High Low","Guess higher or lower."],
    snake:["🐍 Snake","Eat food and grow."],
    balloon:["🎈 Balloon Pop","Pop balloons."],
    tap:["👆 Quick Tap","Tap the target."],
    dodge:["💥 Dodge Blocks","Avoid falling blocks."],
    target:["🎯 Target Trainer","Hit targets."],
    pong:["🏓 Mini Pong","Beat the computer."],
    stars:["⭐ Star Catcher","Catch falling stars."],
    pattern:["🟦 Pattern Memory","Remember the pattern."]
  };

  title.textContent=data[id][0];
  description.textContent=data[id][1];

  const games={
    ttt, rps, guess, memory, clickGame,
    reaction, dice, coin, color, math,
    catchGame, highlow, snake, balloon,
    tap, dodge, target, pong, stars, pattern
  };

  games[id]();
}

function closeGame(){
  cleanup();
  modal.classList.remove("show");
  area.innerHTML="";
}

modal.addEventListener("click",e=>{
  if(e.target===modal) closeGame();
});

document.addEventListener("keydown",e=>{
  if(e.key==="Escape") closeGame();
});

function scrollGames(){
  document.getElementById("games").scrollIntoView({behavior:"smooth"});
}

function randomGame(){
  const ids=[
    "ttt","rps","guess","memory","clickGame",
    "reaction","dice","coin","color","math",
    "catchGame","highlow","snake","balloon",
    "tap","dodge","target","pong","stars","pattern"
  ];

  openGame(ids[Math.floor(Math.random()*ids.length)]);
}

/* =========================
   SEARCH
========================= */

document.getElementById("search").addEventListener("input",function(){
  const q=this.value.toLowerCase();

  document.querySelectorAll(".card").forEach(card=>{
    card.style.display=
      card.dataset.name.toLowerCase().includes(q)
      ?"block":"none";
  });
});

/* =========================
   FILTER
========================= */

document.querySelectorAll(".filter").forEach(button=>{
  button.onclick=()=>{
    document.querySelectorAll(".filter")
      .forEach(b=>b.classList.remove("active"));

    button.classList.add("active");

    const f=button.dataset.filter;

    document.querySelectorAll(".card").forEach(card=>{
      card.style.display=
        f==="all"||card.dataset.category===f
        ?"block":"none";
    });
  };
});

/* =========================
   TIC TAC TOE
========================= */

function ttt(){

let board=["","","","","","","","",""];
let over=false;

area.innerHTML=`
<div>YOU = X | COMPUTER = O</div>
<div class="board" id="tttBoard"></div>
<div class="result" id="tttResult">Your turn!</div>
<button class="big" onclick="ttt()">Restart</button>
`;

const boardEl=document.getElementById("tttBoard");
const result=document.getElementById("tttResult");

function draw(){
 boardEl.innerHTML="";
 board.forEach((v,i)=>{
   const b=document.createElement("button");
   b.textContent=v;
   b.onclick=()=>move(i);
   boardEl.appendChild(b);
 });
}

function winner(){
 const wins=[
  [0,1,2],[3,4,5],[6,7,8],
  [0,3,6],[1,4,7],[2,5,8],
  [0,4,8],[2,4,6]
 ];

 for(const w of wins){
   if(board[w[0]] &&
      board[w[0]]===board[w[1]] &&
      board[w[0]]===board[w[2]])
      return board[w[0]];
 }

 return board.includes("")?null:"draw";
}

function finish(w){
 over=true;

 if(w==="X"){
   result.textContent="🎉 YOU WIN!";
   record(10,true);
 }else if(w==="O"){
   result.textContent="🤖 COMPUTER WINS!";
   record(0,false);
 }else{
   result.textContent="🤝 DRAW!";
   record(3,false);
 }
}

function move(i){
 if(board[i]||over)return;

 board[i]="X";

 let w=winner();

 if(w){
   draw();
   finish(w);
   return;
 }

 draw();

 timerIds.push(setTimeout(()=>{
   const empty=board
    .map((x,i)=>x===""?i:null)
    .filter(x=>x!==null);

   if(!empty.length)return;

   const m=empty[Math.floor(Math.random()*empty.length)];

   board[m]="O";

   const result2=winner();

   draw();

   if(result2)finish(result2);

 },300));
}

draw();
}

/* =========================
   RPS
========================= */

function rps(){
area.innerHTML=`
<h2>Choose Your Weapon</h2>

<button class="big" onclick="playRPS('Rock')">✊ Rock</button>
<button class="big" onclick="playRPS('Paper')">✋ Paper</button>
<button class="big" onclick="playRPS('Scissors')">✌️ Scissors</button>

<div class="result" id="rpsResult">Choose!</div>
`;

window.playRPS=function(player){

const choices=["Rock","Paper","Scissors"];
const computer=choices[Math.floor(Math.random()*3)];

let win=
(player==="Rock"&&computer==="Scissors")||
(player==="Paper"&&computer==="Rock")||
(player==="Scissors"&&computer==="Paper");

let text;

if(player===computer){
 text="🤝 DRAW!";
 record(2);
}else if(win){
 text="🎉 YOU WIN!";
 record(10,true);
}else{
 text="🤖 COMPUTER WINS!";
 record(0);
}

document.getElementById("rpsResult").innerHTML=
`You: ${player}<br>
Computer: ${computer}<br><br>${text}`;
};
}

/* =========================
   NUMBER GUESS
========================= */

let secret;

function guess(){

secret=Math.floor(Math.random()*100)+1;
let attempts=0;

area.innerHTML=`
<h3>Guess 1 - 100</h3>

<br>

<input class="input" id="guessInput"
type="number" placeholder="Your guess">

<br>

<button class="big" onclick="makeGuess()">GUESS</button>

<div class="result" id="guessResult">Good luck!</div>
`;

window.makeGuess=function(){

const value=Number(
document.getElementById("guessInput").value
);

const result=document.getElementById("guessResult");

if(value<1||value>100){
 result.textContent="Enter 1 - 100";
 return;
}

attempts++;

if(value===secret){
 result.textContent=
 `🎉 Correct! ${attempts} attempts`;
 record(Math.max(1,100-attempts),true);
}else if(value<secret){
 result.textContent="📈 Too Low!";
}else{
 result.textContent="📉 Too High!";
}
};
}

/* =========================
   MEMORY
========================= */

function memory(){

let emojis=[
"🍎","🍎","🚀","🚀",
"🐶","🐶","⚽","⚽",
"🎮","🎮","🔥","🔥",
"⭐","⭐","🍕","🍕"
];

emojis.sort(()=>Math.random()-.5);

area.innerHTML=`
<div class="memory" id="memoryBoard"></div>
<div class="result" id="memoryResult"></div>
<button class="big" onclick="memory()">Restart</button>
`;

const board=document.getElementById("memoryBoard");

let first=null;
let second=null;
let lock=false;
let matches=0;

emojis.forEach(emoji=>{

const b=document.createElement("button");
b.textContent=emoji;

b.onclick=()=>{

if(lock||b===first||b.classList.contains("open"))return;

b.classList.add("open");

if(!first){
 first=b;
 return;
}

second=b;
lock=true;

if(first.textContent===second.textContent){

matches++;
first=null;
second=null;
lock=false;

if(matches===8){
 document.getElementById("memoryResult")
 .textContent="🏆 YOU FOUND ALL PAIRS!";
 record(50,true);
}

}else{

timerIds.push(setTimeout(()=>{
 first.classList.remove("open");
 second.classList.remove("open");
 first=null;
 second=null;
 lock=false;
},600));

}

};

board.appendChild(b);
});
}

/* =========================
   CLICK GAME
========================= */

function clickGame(){

let score=0;
let time=20;

area.innerHTML=`
<div class="result">
Time: <span id="ct">20</span>
|
Score: <span id="cs">0</span>
</div>

<button id="clickTarget" class="big"
style="width:90px;height:90px;border-radius:50%">
CLICK
</button>
`;

const target=document.getElementById("clickTarget");

target.onclick=()=>{
score++;
document.getElementById("cs").textContent=score;

target.style.transform=
`translate(${Math.random()*250-125}px,
${Math.random()*180-90}px)`;
};

const timer=setInterval(()=>{
time--;

document.getElementById("ct").textContent=time;

if(time<=0){
 clearInterval(timer);
 target.disabled=true;
 target.textContent="DONE";
 record(score,score>10);
}

},1000);

timerIds.push(timer);
}

/* =========================
   REACTION
========================= */

function reaction(){

area.innerHTML=`
<div id="reactionBox"
style="
height:240px;
display:grid;
place-items:center;
background:#292f48;
border-radius:18px;
font-size:25px;
cursor:pointer">
CLICK TO START
</div>

<div class="result" id="reactionResult"></div>
`;

const box=document.getElementById("reactionBox");
let ready=false;
let start;

box.onclick=()=>{

if(!ready){

box.textContent="WAIT...";
box.style.background="#a62e4b";

const t=1500+Math.random()*3000;

timerIds.push(setTimeout(()=>{
 ready=true;
 start=performance.now();

 box.textContent="CLICK NOW!";
 box.style.background="#18b97c";
},t));

}else{

const ms=Math.round(performance.now()-start);

document.getElementById("reactionResult")
.textContent=`⚡ ${ms} ms`;

record(Math.max(1,1000-ms),ms<350);

ready=false;
box.textContent="CLICK TO TRY AGAIN";
box.style.background="#292f48";
}
};
}

/* =========================
   DICE
========================= */

function dice(){

area.innerHTML=`
<div style="font-size:110px" id="diceFace">🎲</div>
<div class="result" id="diceResult">Roll!</div>
<button class="big" onclick="rollDice()">ROLL DICE</button>
`;

window.rollDice=()=>{
const n=Math.floor(Math.random()*6)+1;
const faces=["⚀","⚁","⚂","⚃","⚄","⚅"];

document.getElementById("diceFace").textContent=faces[n-1];
document.getElementById("diceResult").textContent=`You rolled ${n}!`;

record(n);
};
}

/* =========================
   COIN
========================= */

function coin(){

area.innerHTML=`
<h2>Heads or Tails?</h2>

<button class="big" onclick="flip('Heads')">🟡 HEADS</button>
<button class="big" onclick="flip('Tails')">⚪ TAILS</button>

<div class="result" id="coinResult"></div>
`;

window.flip=choice=>{
const answer=Math.random()<.5?"Heads":"Tails";

document.getElementById("coinResult").textContent=
answer===choice
?"🎉 CORRECT!"
:`❌ It was ${answer}`;

record(answer===choice?10:0,answer===choice);
};
}

/* =========================
   COLOR
========================= */

function color(){

const colors=[
["RED","#ff4d6d"],
["BLUE","#4285f4"],
["GREEN","#20e3a2"],
["YELLOW","#ffd166"],
["PURPLE","#9b5de5"]
];

const answer=colors[Math.floor(Math.random()*colors.length)];

area.innerHTML=`
<div style="
width:140px;height:140px;
border-radius:50%;
margin:20px auto;
background:${answer[1]}">
</div>

<div id="colorButtons"></div>
<div class="result" id="colorResult"></div>
`;

colors.sort(()=>Math.random()-.5);

colors.forEach(c=>{
const b=document.createElement("button");
b.className="big";
b.textContent=c[0];

b.onclick=()=>{
const correct=c[0]===answer[0];

document.getElementById("colorResult").textContent=
correct?"🎉 CORRECT!":`❌ Answer: ${answer[0]}`;

record(correct?10:0,correct);
};

document.getElementById("colorButtons").appendChild(b);
});
}

/* =========================
   MATH
========================= */

function math(){

let score=0;
let answer;

area.innerHTML=`
<div class="result">
Score: <span id="mathScore">0</span>
</div>

<h1 id="mathQuestion"></h1>

<input class="input" id="mathInput" type="number">

<br>

<button class="big" onclick="checkMath()">SUBMIT</button>

<div class="result" id="mathResult"></div>
`;

function question(){

const a=Math.floor(Math.random()*20)+1;
const b=Math.floor(Math.random()*20)+1;

answer=a+b;

document.getElementById("mathQuestion")
.textContent=`${a} + ${b} = ?`;

document.getElementById("mathInput").value="";
}

window.checkMath=()=>{
const value=Number(document.getElementById("mathInput").value);

if(value===answer){
 score++;
 document.getElementById("mathScore").textContent=score;
 document.getElementById("mathResult").textContent="✅ Correct!";
 record(5,true);
 question();
}else{
 document.getElementById("mathResult").textContent="❌ Try Again";
}
};

question();
}

/* =========================
   CATCH BOX
========================= */

function catchGame(){

let score=0;
let time=20;

area.innerHTML=`
<div>
Time: <span id="catchTime">20</span>
|
Score: <span id="catchScore">0</span>
</div>

<div id="catchArena"
style="
height:270px;
margin-top:20px;
position:relative;
overflow:hidden;
background:#11172c;
border-radius:18px">
<button id="catchTarget"
style="
position:absolute;
width:60px;height:60px;
border:0;
border-radius:15px;
background:#7c5cff;
cursor:pointer">
📦
</button>
</div>
`;

const arena=document.getElementById("catchArena");
const target=document.getElementById("catchTarget");

function move(){
target.style.left=
Math.random()*(arena.clientWidth-60)+"px";

target.style.top=
Math.random()*(arena.clientHeight-60)+"px";
}

target.onclick=()=>{
score++;
document.getElementById("catchScore").textContent=score;
move();
};

move();

const timer=setInterval(()=>{
time--;

document.getElementById("catchTime").textContent=time;

if(time<=0){
 clearInterval(timer);
 target.remove();
 record(score,score>=10);
}
},1000);

timerIds.push(timer);
}

/* =========================
   HIGH LOW
========================= */

function highlow(){

let current=Math.floor(Math.random()*100)+1;
let score=0;

area.innerHTML=`
<h1 id="hlNumber">${current}</h1>

<p>Will the next number be higher or lower?</p>

<button class="big" onclick="highLow('higher')">📈 HIGHER</button>
<button class="big" onclick="highLow('lower')">📉 LOWER</button>

<div class="result" id="hlResult"></div>
`;

window.highLow=choice=>{

const next=Math.floor(Math.random()*100)+1;

const correct=
choice==="higher"
?next>current
:next<current;

if(next===current){
 document.getElementById("hlResult").textContent="🤝 SAME!";
}else if(correct){
 score++;
 document.getElementById("hlResult").textContent=
 `🎉 Correct! ${next}`;
 record(5,true);
}else{
 document.getElementById("hlResult").textContent=
 `❌ Wrong! ${next}`;
}

current=next;
document.getElementById("hlNumber").textContent=current;
};
}

/* =========================
   SNAKE
========================= */

function snake(){

area.innerHTML=`
<canvas id="snakeCanvas" width="420" height="420"></canvas>
<div class="result">
Score: <span id="snakeScore">0</span>
</div>
<p>Use Arrow Keys / WASD</p>
<button class="big" onclick="snake()">Restart</button>
`;

const canvas=document.getElementById("snakeCanvas");
const ctx=canvas.getContext("2d");

const size=21;

let snakeBody=[
{x:10,y:10},
{x:9,y:10},
{x:8,y:10}
];

let food={
 x:Math.floor(Math.random()*size),
 y:Math.floor(Math.random()*size)
};

let dx=1,dy=0;
let score=0;
let running=true;

document.onkeydown=e=>{

if((e.key==="ArrowUp"||e.key==="w")&&dy!==1){
 dx=0;dy=-1;
}

if((e.key==="ArrowDown"||e.key==="s")&&dy!==-1){
 dx=0;dy=1;
}

if((e.key==="ArrowLeft"||e.key==="a")&&dx!==1){
 dx=-1;dy=0;
}

if((e.key==="ArrowRight"||e.key==="d")&&dx!==-1){
 dx=1;dy=0;
}
};

function draw(){

ctx.fillStyle="#050914";
ctx.fillRect(0,0,420,420);

snakeBody.forEach((p,i)=>{
ctx.fillStyle=i===0?"#00d9ff":"#7c5cff";
ctx.fillRect(p.x*20,p.y*20,18,18);
});

ctx.fillStyle="#ff4d6d";
ctx.fillRect(food.x*20,food.y*20,18,18);
}

function loop(){

if(!running)return;

const head={
x:snakeBody[0].x+dx,
y:snakeBody[0].y+dy
};

if(
head.x<0||head.x>=size||
head.y<0||head.y>=size||
snakeBody.some(p=>p.x===head.x&&p.y===head.y)
){
 running=false;
 record(score,score>=10);
 ctx.fillStyle="white";
 ctx.font="30px Arial";
 ctx.fillText("GAME OVER",125,210);
 return;
}

snakeBody.unshift(head);

if(head.x===food.x&&head.y===food.y){

score++;
document.getElementById("snakeScore").textContent=score;

food={
x:Math.floor(Math.random()*size),
y:Math.floor(Math.random()*size)
};

}else{
snakeBody.pop();
}

draw();

timerIds.push(setTimeout(loop,100));
}

loop();
}

/* =========================
   BALLOON POP
========================= */

function balloon(){

let score=0;
let time=20;

area.innerHTML=`
<div>Time: <span id="bt">20</span> |
Score: <span id="bs">0</span></div>

<div id="balloonArea"
style="
height:300px;
position:relative;
overflow:hidden">
</div>
`;

const box=document.getElementById("balloonArea");

function create(){

const b=document.createElement("button");

b.textContent="🎈";
b.style.position="absolute";
b.style.fontSize="45px";
b.style.background="none";
b.style.border="0";
b.style.cursor="pointer";

b.style.left=Math.random()*90+"%";
b.style.top=Math.random()*80+"%";

b.onclick=()=>{
score++;
document.getElementById("bs").textContent=score;
b.remove();
};

box.appendChild(b);

timerIds.push(setTimeout(()=>b.remove(),1200));
}

const spawn=setInterval(create,500);

const timer=setInterval(()=>{
time--;
document.getElementById("bt").textContent=time;

if(time<=0){
clearInterval(spawn);
clearInterval(timer);
box.innerHTML="<h2>🎉 TIME UP!</h2>";
record(score,score>=10);
}
},1000);

timerIds.push(spawn,timer);
}

/* =========================
   QUICK TAP
========================= */

function tap(){

let score=0;
let time=20;

area.innerHTML=`
<div>Time: <span id="tt">20</span> |
Score: <span id="ts">0</span></div>

<button id="tapButton"
class="big"
style="width:130px;height:130px;border-radius:50%;margin:50px">
TAP!
</button>
`;

const button=document.getElementById("tapButton");

button.onclick=()=>{
score++;
document.getElementById("ts").textContent=score;

button.style.transform=
`translate(${Math.random()*180-90}px,
${Math.random()*100-50}px)`;
};

const timer=setInterval(()=>{
time--;
document.getElementById("tt").textContent=time;

if(time<=0){
clearInterval(timer);
button.disabled=true;
record(score,score>=15);
}
},1000);

timerIds.push(timer);
}

/* =========================
   DODGE BLOCKS
========================= */

function dodge(){

area.innerHTML=`
<canvas id="dodgeCanvas" width="500" height="350"></canvas>
<p>Move with ← → keys</p>
`;

const c=document.getElementById("dodgeCanvas");
const ctx=c.getContext("2d");

let player=220;
let blocks=[];
let score=0;
let running=true;

document.onkeydown=e=>{
if(e.key==="ArrowLeft")player-=20;
if(e.key==="ArrowRight")player+=20;

player=Math.max(0,Math.min(460,player));
};

function loop(){

if(!running)return;

ctx.fillStyle="#050914";
ctx.fillRect(0,0,500,350);

ctx.fillStyle="#00d9ff";
ctx.fillRect(player,315,40,25);

if(Math.random()<.04){
blocks.push({
x:Math.random()*470,
y:-30,
speed:3+Math.random()*3
});
}

blocks.forEach(b=>b.y+=b.speed);

blocks.forEach(b=>{
ctx.fillStyle="#ff4d6d";
ctx.fillRect(b.x,b.y,30,30);

if(
b.x<player+40&&
b.x+30>player&&
b.y<340&&
b.y+30>315
){
running=false;
record(score,score>20);
ctx.fillStyle="white";
ctx.font="30px Arial";
ctx.fillText("GAME OVER",170,170);
}
});

blocks=blocks.filter(b=>b.y<370);

score++;
if(document.getElementById("dodgeScore"))
document.getElementById("dodgeScore").textContent=score;

animationIds.push(requestAnimationFrame(loop));
}

loop();
}

/* =========================
   TARGET TRAINER
========================= */

function target(){

let score=0;
let time=20;

area.innerHTML=`
<div>Time: <span id="targetTime">20</span> |
Score: <span id="targetScore">0</span></div>

<div id="targetArea"
style="
height:300px;
position:relative;
background:#11172c;
border-radius:18px">
</div>
`;

const box=document.getElementById("targetArea");

function spawn(){

box.innerHTML="";

const t=document.createElement("button");

t.textContent="🎯";
t.style.position="absolute";
t.style.fontSize="45px";
t.style.border="0";
t.style.background="none";
t.style.cursor="pointer";

t.style.left=Math.random()*85+"%";
t.style.top=Math.random()*75+"%";

t.onclick=()=>{
score++;
document.getElementById("targetScore").textContent=score;
spawn();
};

box.appendChild(t);
}

spawn();

const timer=setInterval(()=>{
time--;

document.getElementById("targetTime").textContent=time;

if(time<=0){
clearInterval(timer);
box.innerHTML="<h2>🏆 GAME OVER</h2>";
record(score,score>=15);
}
},1000);

timerIds.push(timer);
}

/* =========================
   PONG
========================= */

function pong(){

area.innerHTML=`
<canvas id="pongCanvas" width="600" height="350"></canvas>
<p>Move with W / S</p>
`;

const c=document.getElementById("pongCanvas");
const ctx=c.getContext("2d");

let player=140;
let enemy=140;
let ball={x:300,y:175,dx:4,dy:3};

document.onkeydown=e=>{
if(e.key.toLowerCase()==="w")player-=15;
if(e.key.toLowerCase()==="s")player+=15;

player=Math.max(0,Math.min(290,player));
};

function loop(){

ctx.fillStyle="#050914";
ctx.fillRect(0,0,600,350);

ctx.fillStyle="#7c5cff";
ctx.fillRect(20,player,15,60);

ctx.fillStyle="#00d9ff";
ctx.fillRect(565,enemy,15,60);

ctx.fillStyle="#fff";
ctx.beginPath();
ctx.arc(ball.x,ball.y,9,0,Math.PI*2);
ctx.fill();

ball.x+=ball.dx;
ball.y+=ball.dy;

if(ball.y<10||ball.y>340)
ball.dy*=-1;

enemy+=ball.y>enemy+30?3:-3;
enemy=Math.max(0,Math.min(290,enemy));

if(
ball.x<40&&
ball.y>player&&
ball.y<player+60
){
ball.dx=Math.abs(ball.dx);
}

if(
ball.x>550&&
ball.y>enemy&&
ball.y<enemy+60
){
ball.dx=-Math.abs(ball.dx);
}

if(ball.x<0||ball.x>600){
ball={x:300,y:175,dx:ball.x<0?4:-4,dy:3};
}

animationIds.push(requestAnimationFrame(loop));
}

loop();
}

/* =========================
   STAR CATCHER
========================= */

function stars(){

let score=0;
let time=20;

area.innerHTML=`
<div>Time: <span id="starTime">20</span> |
Score: <span id="starScore">0</span></div>

<div id="starArea"
style="
height:300px;
position:relative;
background:#050914;
border-radius:18px;
overflow:hidden">
</div>
`;

const box=document.getElementById("starArea");

function spawn(){

const star=document.createElement("button");

star.textContent="⭐";
star.style.position="absolute";
star.style.fontSize="35px";
star.style.background="none";
star.style.border="0";
star.style.cursor="pointer";

star.style.left=Math.random()*90+"%";
star.style.top="-40px";

box.appendChild(star);

let y=-40;

const move=setInterval(()=>{
y+=3;
star.style.top=y+"px";

if(y>310){
clearInterval(move);
star.remove();
}
},30);

star.onclick=()=>{
score++;
document.getElementById("starScore").textContent=score;
clearInterval(move);
star.remove();
};
}

const spawnTimer=setInterval(spawn,500);

const timer=setInterval(()=>{
time--;
document.getElementById("starTime").textContent=time;

if(time<=0){
clearInterval(spawnTimer);
clearInterval(timer);
box.innerHTML="<h2>⭐ TIME UP!</h2>";
record(score,score>=10);
}
},1000);

timerIds.push(spawnTimer,timer);
}

/* =========================
   PATTERN MEMORY
========================= */

function pattern(){

let sequence=[];
let user=[];
let level=0;
let playing=false;

area.innerHTML=`
<div class="result">
Level: <span id="patternLevel">0</span>
</div>

<div style="
display:grid;
grid-template-columns:repeat(2,100px);
gap:10px;
justify-content:center">

${[0,1,2,3].map(i=>
`<button class="big patternBtn"
data-i="${i}"
style="height:100px;font-size:30px">
${["🔴","🔵","🟢","🟡"][i]}
</button>`).join("")}

</div>

<div class="result" id="patternResult">
Press START
</div>

<button class="big" id="patternStart">START</button>
`;

const buttons=document.querySelectorAll(".patternBtn");

buttons.forEach(b=>{
b.onclick=()=>{
if(!playing)return;

user.push(Number(b.dataset.i));

if(user[user.length-1]!==sequence[user.length-1]){
 playing=false;
 document.getElementById("patternResult").textContent="❌ GAME OVER";
 record(level*10,level>=3);
 return;
}

if(user.length===sequence.length){
playing=false;
level++;
document.getElementById("patternLevel").textContent=level;
document.getElementById("patternResult").textContent="🎉 Correct!";
timerIds.push(setTimeout(next,700));
}
};
});

document.getElementById("patternStart").onclick=()=>{
sequence=[];
level=0;
next();
};

function next(){

user=[];
playing=false;

sequence.push(Math.floor(Math.random()*4));

let i=0;

const show=setInterval(()=>{

buttons.forEach(b=>b.style.opacity=".35");

const n=sequence[i];

buttons[n].style.opacity="1";

timerIds.push(setTimeout(()=>{
buttons[n].style.opacity="1";
},250));

i++;

if(i>=sequence.length){
clearInterval(show);

timerIds.push(setTimeout(()=>{
buttons.forEach(b=>b.style.opacity="1");
playing=true;
},500));
}

},500);

timerIds.push(show);
}
}

</script>

</body>
</html>
```
