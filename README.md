<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Midnight Garden</title>

<style>
body {
  margin:0;
  padding:0;
  background: radial-gradient(circle at center, #1a001f, #000);
  color:#ffd6f0;
  text-align:center;
  font-family: Georgia, serif;
  overflow:hidden;
}

h1 {
  margin-top:30px;
  font-size:36px;
  text-shadow:0 0 12px #ff4da6;
}

p {
  opacity:.85;
}

button {
  padding:10px 18px;
  margin:6px;
  font-size:15px;
  background:#330022;
  color:#ffb3d9;
  border:1px solid #ff4da6;
  border-radius:8px;
  cursor:pointer;
}

button:hover {
  background:#550033;
}

#garden {
  position:relative;
  height:78vh;
  width:100%;
  cursor:crosshair;
}

/* flower glow */
.flower {
  position:absolute;
  animation: bloom .35s ease-out;
  filter: drop-shadow(0 0 8px #ff66cc);
}

@keyframes bloom {
  from {transform:scale(.2); opacity:0;}
  to {transform:scale(1); opacity:1;}
}

/* falling petals */
.petal {
  position:absolute;
  top:-20px;
  animation: fall linear forwards;
  opacity:.7;
}

@keyframes fall {
  to {
    transform: translateY(110vh) rotate(360deg);
    opacity:.2;
  }
}

.quote {
  position:absolute;
  bottom:12px;
  width:100%;
  font-size:14px;
  opacity:.7;
}
</style>
</head>

<body>

<h1>🌹 Midnight Love Garden 🌹</h1>
<p>Plant your feelings in the dark</p>

<button onclick="toggleMusic()">🎵 Music</button>
<button onclick="clearGarden()">Clear</button>
<button onclick="toggleAuto()">Auto Bloom</button>

<audio id="music" loop>
  <source src="romantic.mp3" type="audio/mpeg">
</audio>

<div id="garden"></div>

<div class="quote">
“In the dark, every flower blooms like a secret love.”
</div>

<script>
const garden = document.getElementById("garden");
const music = document.getElementById("music");
let auto = null;

/* plant flower */
function plantFlower(x,y){
  const f = document.createElement("div");
  const flowers = ["🌹","🥀","🌺","🌸"];
  f.className="flower";
  f.innerText = flowers[Math.floor(Math.random()*flowers.length)];
  f.style.left=x+"px";
  f.style.top=y+"px";
  f.style.fontSize=(28+Math.random()*42)+"px";
  garden.appendChild(f);
}

/* click plant */
garden.onclick = e => {
  plantFlower(e.offsetX, e.offsetY);
};

/* clear */
function clearGarden(){
  garden.innerHTML="";
}

/* auto bloom */
function toggleAuto(){
  if(auto){
    clearInterval(auto);
    auto=null;
  } else {
    auto=setInterval(()=>{
      plantFlower(
        Math.random()*garden.clientWidth,
        Math.random()*garden.clientHeight
      );
    },180);
  }
}

/* music */
function toggleMusic(){
  if(music.paused) music.play();
  else music.pause();
}

/* falling petals background */
function createPetal(){
  const p = document.createElement("div");
  p.className="petal";
  p.innerText="🌸";
  p.style.left=Math.random()*100+"vw";
  p.style.fontSize=(12+Math.random()*18)+"px";
  p.style.animationDuration=(4+Math.random()*6)+"s";
  document.body.appendChild(p);
  setTimeout(()=>p.remove(),10000);
}

setInterval(createPetal, 400);
</script>

</body>
</html>
