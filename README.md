# 세포들
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>세포들</title>

<style>
* { box-sizing:border-box; }

body {
  margin:0;
  overflow:hidden;
  background:#101713;
  color:white;
  font-family:Arial,sans-serif;
  touch-action:none;
}

canvas {
  display:block;
  width:100vw;
  height:100dvh;
}

#hud {
  position:fixed;
  top:12px;
  left:14px;
  z-index:2;
  font-size:14px;
  line-height:1.8;
  pointer-events:none;
}

#xpBox {
  width:145px;
  height:7px;
  background:#34443a;
  border-radius:10px;
  overflow:hidden;
  margin-top:3px;
}

#xpBar {
  height:100%;
  width:0%;
  background:#91edaa;
}

#ability {
  position:fixed;
  right:24px;
  bottom:35px;
  width:82px;
  height:82px;
  border:2px solid #9cffb0;
  border-radius:50%;
  background:#244c35;
  color:white;
  font-weight:bold;
  font-size:14px;
  z-index:3;
  touch-action:none;
}

#ability.active {
  background:#8aeea5;
  color:#102116;
  box-shadow:0 0 25px #8aeea5;
}

#ability:disabled { opacity:.5; }

#joystick {
  position:fixed;
  left:25px;
  bottom:35px;
  width:120px;
  height:120px;
  border-radius:50%;
  background:#ffffff20;
  border:2px solid #ffffff50;
  z-index:3;
  touch-action:none;
}

#stick {
  position:absolute;
  width:48px;
  height:48px;
  left:34px;
  top:34px;
  border-radius:50%;
  background:#b7edc8;
  opacity:.8;
}

.overlay {
  position:fixed;
  inset:0;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  background:#101713ed;
  z-index:5;
  text-align:center;
  padding:20px;
}

.overlay h1 {
  font-size:48px;
  letter-spacing:5px;
  margin:0 0 12px;
  color:#a4edb5;
}

.overlay p {
  color:#b7c7bb;
  line-height:1.8;
}

.overlay button {
  margin-top:22px;
  padding:15px 55px;
  border:none;
  border-radius:12px;
  background:#8de6a4;
  color:#102116;
  font-size:19px;
  font-weight:bold;
}

.hidden { display:none; }
</style>
</head>

<body>

<canvas id="game"></canvas>

<div id="hud">
  <div>세포 크기: <span id="size">12</span></div>
  <div>성장 레벨: <span id="level">1</span></div>
  <div>흡수 가능 크기: <span id="power">12</span></div>
  <div>경험치: <span id="xp">0</span></div>
  <div id="xpBox"><div id="xpBar"></div></div>
  <div>생존 시간: <span id="time">0</span>초</div>
  <div>먹은 세포: <span id="eaten">0</span></div>
</div>

<div id="joystick">
  <div id="stick"></div>
</div>

<button id="ability">폭주<br>READY</button>

<div class="overlay" id="startScreen">
  <h1>세포들</h1>
  <p>먹고 성장하라.<br>더 강한 세포를 흡수하라.</p>
  <button id="startButton">게임 시작</button>
</div>

<div class="overlay hidden" id="gameOver">
  <h1>GAME OVER</h1>
  <p id="result"></p>
  <button id="restartButton">다시 시작</button>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const $ = id => document.getElementById(id);

let W,H,dpr;

function resize() {
  W=innerWidth;
  H=innerHeight;
  dpr=Math.min(devicePixelRatio||1,2);

  canvas.width=W*dpr;
  canvas.height=H*dpr;

  ctx.setTransform(dpr,0,0,dpr,0,0);
}

addEventListener("resize",resize);
resize();

const WORLD=2600;
const PLAYER_SIZE=12;

let player,foods,cells;
let running=false;

let startTime=0;
let elapsed=0;
let eaten=0;

let xp=0;
let level=1;

let abilityEnd=0;
let abilityReady=0;

let lastFrame=0;

const input={x:0,y:0};
const keys={};

const COLORS=[
  "#e87575",
  "#8b83df",
  "#e8a45f",
  "#62c8bb",
  "#d47db7"
];

function rand(min,max) {
  return Math.random()*(max-min)+min;
}

function distance(a,b) {
  return Math.hypot(a.x-b.x,a.y-b.y);
}

// 성장에 필요한 경험치
function xpRequired() {
  return 8+(level-1)*5;
}

// 현재 흡수할 수 있는 세포 크기
function absorptionPower() {
  return 8+level*4;
}

// 먹이 크기: 레벨이 오를수록 작아짐
function foodSize() {
  return Math.max(1.5,4.5-level*0.22);
}

function makeFood() {
  return {
    x:rand(30,WORLD-30),
    y:rand(30,WORLD-30),
    r:foodSize(),
    color:[
      "#f5d76e",
      "#e9a2d0",
      "#8ed9e9",
      "#b4ed91"
    ][Math.floor(rand(0,4))]
  };
}

function makeCell() {
  const r=rand(9,43);

  return {
    x:rand(50,WORLD-50),
    y:rand(50,WORLD-50),
    r,
    speed:rand(25,65),
    angle:rand(0,Math.PI*2),
    turn:rand(-1,1),
    color:COLORS[Math.floor(rand(0,COLORS.length))]
  };
}

function resetGame() {
  player={
    x:WORLD/2,
    y:WORLD/2,
    r:PLAYER_SIZE,
    speed:190,
    color:"#8ee9a8"
  };

  foods=Array.from({length:230},makeFood);
  cells=Array.from({length:32},makeCell);

  eaten=0;
  xp=0;
  level=1;
  elapsed=0;

  abilityEnd=0;
  abilityReady=0;

  input.x=0;
  input.y=0;

  stick.style.transform="translate(0px,0px)";

  startTime=performance.now();
  running=true;

  $("startScreen").classList.add("hidden");
  $("gameOver").classList.add("hidden");

  updateHUD();
}

// 경험치 획득
function gainXP(amount) {
  xp+=amount;

  while(xp>=xpRequired()) {
    xp-=xpRequired();
    level++;

    // 레벨업 효과
    player.color="#b4ffc6";
    setTimeout(()=>{
      if(player) player.color="#8ee9a8";
    },300);
  }
}

function updateHUD() {
  $("size").textContent=PLAYER_SIZE;
  $("level").textContent=level;
  $("power").textContent=absorptionPower();
  $("xp").textContent=Math.floor(xp)+"/"+xpRequired();
  $("xpBar").style.width=(xp/xpRequired()*100)+"%";
  $("time").textContent=Math.floor(elapsed);
  $("eaten").textContent=eaten;
}

// 폭주 능력
function activateAbility() {
  const now=performance.now();

  if(!running || now<abilityReady) return;

  abilityEnd=now+5000;
  abilityReady=now+40000;

  $("ability").classList.add("active");
}

$("ability").addEventListener("pointerdown",e=>{
  e.preventDefault();
  activateAbility();
});

function updateAbilityButton(now) {
  const button=$("ability");

  if(now<abilityEnd) {
    button.textContent="폭주\n발동 중";
    button.disabled=true;
    button.classList.add("active");
  }
  else if(now<abilityReady) {
    button.textContent="대기\n"+
      Math.ceil((abilityReady-now)/1000)+"초";

    button.disabled=true;
    button.classList.remove("active");
  }
  else {
    button.textContent="폭주\nREADY";
    button.disabled=false;
    button.classList.remove("active");
  }
}

// 키보드 조작
addEventListener("keydown",e=>{
  keys[e.key.toLowerCase()]=true;

  if(["ArrowUp","ArrowDown","ArrowLeft","ArrowRight"," "].includes(e.key)) {
    e.preventDefault();
  }
});

addEventListener("keyup",e=>{
  keys[e.key.toLowerCase()]=false;
});

// 모바일 조이스틱
const joystick=$("joystick");
const stick=$("stick");

let joyPointer=null;

function moveJoystick(e) {
  const rect=joystick.getBoundingClientRect();

  const cx=rect.left+rect.width/2;
  const cy=rect.top+rect.height/2;

  let dx=e.clientX-cx;
  let dy=e.clientY-cy;

  const max=38;
  const len=Math.hypot(dx,dy);

  if(len>max) {
    dx=dx/len*max;
    dy=dy/len*max;
  }

  input.x=dx/max;
  input.y=dy/max;

  stick.style.transform=`translate(${dx}px,${dy}px)`;
}

joystick.addEventListener("pointerdown",e=>{
  e.preventDefault();
  joyPointer=e.pointerId;
  joystick.setPointerCapture(e.pointerId);
  moveJoystick(e);
});

joystick.addEventListener("pointermove",e=>{
  if(e.pointerId===joyPointer) moveJoystick(e);
});

function releaseJoystick(e) {
  if(e.pointerId!==joyPointer) return;

  joyPointer=null;
  input.x=0;
  input.y=0;

  stick.style.transform="translate(0px,0px)";
}

joystick.addEventListener("pointerup",releaseJoystick);
joystick.addEventListener("pointercancel",releaseJoystick);

// 게임 업데이트
function update(dt,now) {
  if(!running) return;

  elapsed=(now-startTime)/1000;

  let dx=input.x;
  let dy=input.y;

  if(keys["arrowleft"]||keys["a"]) dx-=1;
  if(keys["arrowright"]||keys["d"]) dx+=1;
  if(keys["arrowup"]||keys["w"]) dy-=1;
  if(keys["arrowdown"]||keys["s"]) dy+=1;

  const len=Math.hypot(dx,dy);

  if(len>1) {
    dx/=len;
    dy/=len;
  }

  const boost=now<abilityEnd;

  // 폭주 중 이동 속도 1.7배
  const speed=player.speed*(boost?1.7:1);

  player.x=Math.max(
    player.r,
    Math.min(WORLD-player.r,player.x+dx*speed*dt)
  );

  player.y=Math.max(
    player.r,
    Math.min(WORLD-player.r,player.y+dy*speed*dt)
  );

  // 먹이 흡수
  for(let i=foods.length-1;i>=0;i--) {
    const f=foods[i];

    if(distance(player,f)<player.r+f.r) {
      gainXP(1);
      foods.splice(i,1);
    }
  }

  while(foods.length<230) {
    foods.push(makeFood());
  }

  // 세포 이동 및 흡수
  for(let i=cells.length-1;i>=0;i--) {
    const c=cells[i];

    c.angle+=c.turn*dt*0.5;

    let vx=Math.cos(c.angle);
    let vy=Math.sin(c.angle);

    const d=distance(player,c);

    const normalPower=absorptionPower();

    // 폭주 중 흡수 범위 증가
    const currentPower=normalPower*(boost?2.2:1);

    if(d<300) {
      if(c.r>currentPower) {
        vx=(c.x-player.x)/(d||1);
        vy=(c.y-player.y)/(d||1);
      } else {
        vx=(player.x-c.x)/(d||1);
        vy=(player.y-c.y)/(d||1);
      }
    }

    c.x+=vx*c.speed*dt;
    c.y+=vy*c.speed*dt;

    c.x=Math.max(c.r,Math.min(WORLD-c.r,c.x));
    c.y=Math.max(c.r,Math.min(WORLD-c.r,c.y));

    if(distance(player,c)<player.r+c.r) {

      if(c.r<=currentPower) {
        gainXP(3+Math.floor(c.r/5));
        eaten++;
        cells.splice(i,1);
      }

      // 폭주 중에는 큰 세포에게 닿아도 무적
      else if(!boost) {
        endGame();
        return;
      }
    }
  }

  while(cells.length<32) {
    cells.push(makeCell());
  }

  updateHUD();
  updateAbilityButton(now);
}

// 게임 오버
function endGame() {
  running=false;

  $("result").textContent=
    "생존 시간: "+Math.floor(elapsed)+"초 / "+
    "먹은 세포: "+eaten+" / "+
    "최종 레벨: "+level;

  $("gameOver").classList.remove("hidden");
}

// 세포 그리기
function drawCell(x,y,r,color) {
  ctx.beginPath();
  ctx.arc(x,y,r,0,Math.PI*2);
  ctx.fillStyle=color;
  ctx.fill();

  ctx.lineWidth=Math.max(1,r*.08);
  ctx.strokeStyle="#ffffff55";
  ctx.stroke();

  ctx.beginPath();
  ctx.arc(x-r*.25,y-r*.25,r*.17,0,Math.PI*2);
  ctx.fillStyle="#ffffff55";
  ctx.fill();
}

// 화면 그리기
function draw(now) {
  ctx.clearRect(0,0,W,H);

  ctx.fillStyle="#101713";
  ctx.fillRect(0,0,W,H);

  if(!player) {
    requestAnimationFrame(draw);
    return;
  }

  const camX=Math.max(
    0,Math.min(WORLD-W,player.x-W/2)
  );

  const camY=Math.max(
    0,Math.min(WORLD-H,player.y-H/2)
  );

  ctx.save();
  ctx.translate(-camX,-camY);

  // 배경 격자
  ctx.strokeStyle="#ffffff0b";
  ctx.lineWidth=1;

  for(let x=0;x<=WORLD;x+=50) {
    ctx.beginPath();
    ctx.moveTo(x,0);
    ctx.lineTo(x,WORLD);
    ctx.stroke();
  }

  for(let y=0;y<=WORLD;y+=50) {
    ctx.beginPath();
    ctx.moveTo(0,y);
    ctx.lineTo(WORLD,y);
    ctx.stroke();
  }

  // 먹이
  for(const f of foods) {
    ctx.beginPath();
    ctx.arc(f.x,f.y,f.r,0,Math.PI*2);
    ctx.fillStyle=f.color;
    ctx.fill();
  }

  // 다른 세포
  for(const c of cells) {
    drawCell(c.x,c.y,c.r,c.color);
  }

  const boost=now<abilityEnd;

  // 폭주 효과
  if(boost) {
    const pulse=1+Math.sin(now/65)*.12;

    ctx.beginPath();
    ctx.arc(
      player.x,
      player.y,
      player.r+10*pulse,
      0,
      Math.PI*2
    );

    ctx.strokeStyle="#aaffbd";
    ctx.lineWidth=4;
    ctx.stroke();

    ctx.beginPath();
    ctx.arc(
      player.x,
      player.y,
      player.r+17*pulse,
      0,
      Math.PI*2
    );

    ctx.strokeStyle="#8affae66";
    ctx.lineWidth=3;
    ctx.stroke();
  }

  // 플레이어 크기는 항상 고정
  drawCell(
    player.x,
    player.y,
    PLAYER_SIZE,
    boost?"#c2ffcf":player.color
  );

  ctx.restore();

  requestAnimationFrame(draw);
}

// 게임 루프
function loop(now) {
  const dt=Math.min((now-lastFrame)/1000||0,.04);

  lastFrame=now;

  update(dt,now);

  requestAnimationFrame(loop);
}

$("startButton").onclick=resetGame;
$("restartButton").onclick=resetGame;

// 초기 화면 준비
player={
  x:WORLD/2,
  y:WORLD/2,
  r:PLAYER_SIZE,
  speed:190,
  color:"#8ee9a8"
};

foods=Array.from({length:230},makeFood);
cells=Array.from({length:32},makeCell);

updateHUD();

requestAnimationFrame(loop);
requestAnimationFrame(draw);

</script>
</body>
