# 세포들

<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>세포들</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#101713;color:white;font-family:Arial,sans-serif;touch-action:none}
canvas{display:block;width:100vw;height:100dvh}
#hud{position:fixed;top:10px;left:14px;z-index:2;font-size:13px;line-height:1.65;pointer-events:none;text-shadow:0 1px 4px black}
.bar{width:155px;height:8px;background:#34443a;border-radius:10px;overflow:hidden;margin:2px 0 5px}
#hpBar{height:100%;width:100%;background:#50e58a}
#xpBar{height:100%;width:0%;background:#91edaa}
#bossHUD{position:fixed;top:12px;left:50%;transform:translateX(-50%);width:190px;text-align:center;z-index:3;display:none;font-size:12px;text-shadow:0 1px 4px black}
#bossBar{height:10px;background:#34443a;border-radius:10px;overflow:hidden;margin-top:5px}
#bossFill{height:100%;width:100%;background:#42ff70}
#notice{position:fixed;top:145px;left:50%;transform:translateX(-50%);z-index:4;color:#fff;font-weight:bold;text-shadow:0 0 10px #fff;text-align:center;pointer-events:none}
#joystick{position:fixed;left:25px;bottom:35px;width:120px;height:120px;border-radius:50%;background:#ffffff20;border:2px solid #ffffff50;z-index:3;touch-action:none}
#stick{position:absolute;width:48px;height:48px;left:34px;top:34px;border-radius:50%;background:#b7edc8;opacity:.8}
.control{position:fixed;right:24px;width:78px;height:78px;border-radius:50%;font-weight:bold;color:white;z-index:3;touch-action:none}
#attack{bottom:35px;background:#a33c3c;border:2px solid #ff9b9b}
#ability{bottom:125px;background:#244c35;border:2px solid #9cffb0}
#ability.active{background:#b5a0ff;color:#160e2b;box-shadow:0 0 25px #a98cff}
.control:disabled{opacity:.5}
.overlay{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;background:#101713ed;z-index:5;text-align:center;padding:20px}
.overlay h1{font-size:48px;letter-spacing:5px;margin:0 0 12px;color:#a4edb5}
.overlay p{color:#b7c7bb;line-height:1.8}
.overlay button{margin-top:22px;padding:15px 55px;border:0;border-radius:12px;background:#8de6a4;color:#102116;font-size:19px;font-weight:bold}
.hidden{display:none!important}

/* 미니맵 */
#miniMapWrap{
 position:fixed;
 top:12px;
 right:12px;
 width:130px;
 z-index:4;
 pointer-events:none;
 background:#101713e8;
 border:1px solid #8ee9a899;
 border-radius:9px;
 padding:5px;
}
#miniMapTitle{
 font-size:9px;
 color:#a4edb5;
 text-align:center;
 letter-spacing:2px;
 margin-bottom:4px;
}
#miniMap{
 display:block;
 width:120px;
 height:120px;
 border-radius:4px;
 background:#17251c;
}
</style>
</head>
<body>

<canvas id="game"></canvas>

<!-- 미니맵 -->
<div id="miniMapWrap">
 <div id="miniMapTitle">WORLD MAP</div>
 <canvas id="miniMap" width="120" height="120"></canvas>
</div>

<div id="hud">
 <div>체력: <span id="hp">50/50</span></div>
 <div class="bar"><div id="hpBar"></div></div>
 <div>세포 크기: 12</div>
 <div>성장 레벨: <span id="level">1</span></div>
 <div>흡수 가능 크기: <span id="power">12</span></div>
 <div>공격력: <span id="damage">10</span></div>
 <div>총알 쿨타임: <span id="cooldown">1.0</span>초</div>
 <div>경험치: <span id="xp">0</span></div>
 <div class="bar"><div id="xpBar"></div></div>
 <div>생존 시간: <span id="time">0</span>초</div>
 <div>처치한 적: <span id="eaten">0</span></div>
</div>

<div id="bossHUD">
 <div>☠ NEON CELL BOSS</div>
 <div id="bossHP">10000 / 10000</div>
 <div id="bossBar"><div id="bossFill"></div></div>
</div>

<div id="notice"></div>

<div id="joystick"><div id="stick"></div></div>
<button id="ability" class="control">폭주<br>READY</button>
<button id="attack" class="control">공격<br>FIRE</button>

<div class="overlay" id="startScreen">
 <h1>세포들</h1>
 <p>먹고 성장하라.<br>더 강한 적에게 맞서라.<br>그리고 살아남아라.</p>
 <button id="startButton">게임 시작</button>
</div>

<div class="overlay hidden" id="gameOver">
 <h1>GAME OVER</h1>
 <p id="result"></p>
 <button id="restartButton">다시 시작</button>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
const $=id=>document.getElementById(id);

const miniMap=$("miniMap");
const miniCtx=miniMap.getContext("2d");

let W,H,dpr;

function resize(){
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

let player,foods,cells,playerBullets,enemyBullets,boss,boxes;
let running=false,elapsed=0,startTime=0;
let xp=0,level=1,eaten=0;
let abilityEnd=0,abilityReady=0,lastShot=0;
let lastDamageTime=0,lastContact=0;
let nextBossTime=120,spawnTimer=0,boxTimer=0;
let boxEffectEnd=0,boxEffect="";
let killEffectEnd=0;
let lastFrame=0,noticeEnd=0;
let attackHeld=false;
let joyPointer=null;

const input={x:0,y:0};
const keys={};
const COLORS=["#e87575","#8b83df","#e8a45f","#62c8bb","#d47db7"];

function rand(a,b){return Math.random()*(b-a)+a}
function distance(a,b){return Math.hypot(a.x-b.x,a.y-b.y)}

function xpRequired(){return 8+(level-1)*5}
function absorptionPower(){return 8+level*4}

function attackDamage(){
 return 10+Math.floor(level/10)*5;
}

function attackCooldown(){
 return Math.max(.1,1-Math.floor(level/10)*.1);
}

function maxHealth(){
 return 50+Math.floor(level/10)*10+(level>=100?50:0);
}

function makeFood(){
 const special=Math.random()<.07;
 return {
  x:rand(30,WORLD-30),
  y:rand(30,WORLD-30),
  r:special?6:Math.max(1.5,4.5-level*.22),
  color:special?"#ffe600":["#f5d76e","#e9a2d0","#8ed9e9","#b4ed91"][Math.floor(rand(0,4))],
  xp:special?10:1,
  special
 };
}

function makeDrop(x,y,r){
 return {
  x,y,r:Math.max(4,r*.45),
  xp:3+Math.floor(r/5),
  triangle:true,
  color:"#a6f4a6"
 };
}

function makeCell(){
 const elite=Math.random()<.12;
 const r=rand(9,43);
 return {
  x:rand(50,WORLD-50),
  y:rand(50,WORLD-50),
  r,hp:120,maxHp:120,
  elite,
  speed:rand(25,65)*(elite?1.15:1),
  angle:rand(0,Math.PI*2),
  turn:rand(-1,1),
  color:elite?"#ffffff":COLORS[Math.floor(rand(0,COLORS.length))],
  shootTimer:rand(0,2),
  hitFlash:0
 };
}

function makeBoss(){
 const a=rand(0,Math.PI*2);
 return {
  x:Math.max(100,Math.min(WORLD-100,player.x+Math.cos(a)*500)),
  y:Math.max(100,Math.min(WORLD-100,player.y+Math.sin(a)*500)),
  size:75,
  hp:10000,
  maxHp:10000,
  speed:35,
  shootTimer:0
 };
}

function makeBox(){
 return {x:rand(80,WORLD-80),y:rand(80,WORLD-80),r:15};
}

/* 카메라 위치 계산 */
function getCamera(){
 const viewW=Math.min(W,WORLD);
 const viewH=Math.min(H,WORLD);

 return {
  x:Math.max(0,Math.min(WORLD-viewW,player.x-viewW/2)),
  y:Math.max(0,Math.min(WORLD-viewH,player.y-viewH/2))
 };
}

/* 실시간 미니맵 */
function drawMinimap(){
 const mw=miniMap.width;
 const mh=miniMap.height;

 const sx=mw/WORLD;
 const sy=mh/WORLD;

 miniCtx.clearRect(0,0,mw,mh);

 // 배경
 miniCtx.fillStyle="#17251c";
 miniCtx.fillRect(0,0,mw,mh);

 // 격자
 miniCtx.strokeStyle="#ffffff15";
 miniCtx.lineWidth=.5;

 for(let i=0;i<=WORLD;i+=200){
  miniCtx.beginPath();
  miniCtx.moveTo(i*sx,0);
  miniCtx.lineTo(i*sx,mh);
  miniCtx.stroke();

  miniCtx.beginPath();
  miniCtx.moveTo(0,i*sy);
  miniCtx.lineTo(mw,i*sy);
  miniCtx.stroke();
 }

 // 먹이
 for(const f of foods){
  if(f.special){
   miniCtx.fillStyle="#ffe600";
   miniCtx.fillRect(f.x*sx-.7,f.y*sy-.7,1.4,1.4);
  }
 }

 // 일반 적과 엘리트 적
 for(const c of cells){
  miniCtx.beginPath();
  miniCtx.arc(
   c.x*sx,
   c.y*sy,
   c.elite?2.2:1.5,
   0,
   Math.PI*2
  );
  miniCtx.fillStyle=c.elite?"#ffffff":"#ff6666";
  miniCtx.fill();
 }

 // 보스
 if(boss){
  miniCtx.fillStyle="#39ff65";
  miniCtx.shadowColor="#39ff65";
  miniCtx.shadowBlur=8;
  miniCtx.fillRect(
   boss.x*sx-3,
   boss.y*sy-3,
   6,
   6
  );
  miniCtx.shadowBlur=0;
 }

 // 미스터리 상자
 for(const b of boxes){
  miniCtx.fillStyle="#bdaaff";
  miniCtx.fillRect(
   b.x*sx-1.5,
   b.y*sy-1.5,
   3,
   3
  );
 }

 // 플레이어
 if(player){
  miniCtx.beginPath();
  miniCtx.arc(
   player.x*sx,
   player.y*sy,
   3,
   0,
   Math.PI*2
  );
  miniCtx.fillStyle="#8ee9a8";
  miniCtx.shadowColor="#8ee9a8";
  miniCtx.shadowBlur=8;
  miniCtx.fill();
  miniCtx.shadowBlur=0;

  // 현재 화면 범위
  const cam=getCamera();

  miniCtx.strokeStyle="#ffffffcc";
  miniCtx.lineWidth=1;
  miniCtx.strokeRect(
   cam.x*sx,
   cam.y*sy,
   Math.min(W,WORLD)*sx,
   Math.min(H,WORLD)*sy
  );
 }

 // 외곽선
 miniCtx.strokeStyle="#8ee9a8";
 miniCtx.lineWidth=1;
 miniCtx.strokeRect(0,0,mw,mh);
}

function resetGame(){
 player={
  x:WORLD/2,
  y:WORLD/2,
  r:PLAYER_SIZE,
  speed:190,
  hp:50,
  maxHp:50,
  color:"#8ee9a8"
 };

 foods=Array.from({length:320},makeFood);
 cells=Array.from({length:12},makeCell);
 playerBullets=[];
 enemyBullets=[];
 boxes=[];
 boss=null;

 xp=0;
 level=1;
 eaten=0;
 elapsed=0;

 abilityEnd=0;
 abilityReady=0;
 lastShot=0;
 lastDamageTime=0;
 lastContact=0;

 nextBossTime=120;
 spawnTimer=0;
 boxTimer=0;

 boxEffectEnd=0;
 boxEffect="";
 killEffectEnd=0;
 attackHeld=false;

 input.x=0;
 input.y=0;
 $("stick").style.transform="translate(0px,0px)";
 $("bossHUD").style.display="none";
 $("notice").textContent="";

 startTime=performance.now();
 running=true;

 $("startScreen").classList.add("hidden");
 $("gameOver").classList.add("hidden");

 updateHUD();
}

function gainXP(n){
 xp+=n;

 while(xp>=xpRequired()){
  xp-=xpRequired();
  level++;
  player.maxHp=maxHealth();
  player.hp=Math.min(player.maxHp,player.hp+10);
  showNotice("LEVEL UP! "+level);
 }
}

function showNotice(t){
 $("notice").textContent=t;
 noticeEnd=performance.now()+1800;
}

function updateHUD(){
 $("level").textContent=level;
 $("power").textContent=absorptionPower();
 $("damage").textContent=attackDamage();
 $("cooldown").textContent=attackCooldown().toFixed(1);

 $("hp").textContent=Math.ceil(player.hp)+"/"+player.maxHp;
 $("hpBar").style.width=player.hp/player.maxHp*100+"%";
 $("hpBar").style.background=player.hp/player.maxHp<.3?"#ff5252":"#50e58a";

 $("xp").textContent=Math.floor(xp)+"/"+xpRequired();
 $("xpBar").style.width=xp/xpRequired()*100+"%";

 $("time").textContent=Math.floor(elapsed);
 $("eaten").textContent=eaten;
}

function takeDamage(n,now){
 if(now<abilityEnd)return;

 player.hp-=n;
 lastDamageTime=now;

 if(player.hp<=0){
  player.hp=0;
  updateHUD();
  endGame();
 }
}

function regenerate(now,dt){
 if(now-lastDamageTime>=3000){
  player.hp=Math.min(player.maxHp,player.hp+5*dt);
 }
}

function activateAbility(){
 const now=performance.now();

 if(!running||now<abilityReady)return;

 abilityEnd=now+5000;
 abilityReady=now+40000;

 showNotice("★ 폭주 발동!");
}

$("ability").addEventListener("pointerdown",e=>{
 e.preventDefault();
 activateAbility();
});

function updateAbilityButton(now){
 const b=$("ability");

 if(now<abilityEnd){
  b.textContent="폭주\n발동 중";
  b.disabled=true;
  b.classList.add("active");
 }else if(now<abilityReady){
  b.textContent="대기\n"+Math.ceil((abilityReady-now)/1000)+"초";
  b.disabled=true;
  b.classList.remove("active");
 }else{
  b.textContent="폭주\nREADY";
  b.disabled=false;
  b.classList.remove("active");
 }
}

$("attack").addEventListener("pointerdown",e=>{
 e.preventDefault();
 attackHeld=true;
 $("attack").setPointerCapture(e.pointerId);
});

function releaseAttack(){attackHeld=false}

$("attack").addEventListener("pointerup",releaseAttack);
$("attack").addEventListener("pointercancel",releaseAttack);
$("attack").addEventListener("lostpointercapture",releaseAttack);

addEventListener("keydown",e=>{
 keys[e.key.toLowerCase()]=true;

 if(e.key===" ")attackHeld=true;

 if(["ArrowUp","ArrowDown","ArrowLeft","ArrowRight"," "].includes(e.key)){
  e.preventDefault();
 }
});

addEventListener("keyup",e=>{
 keys[e.key.toLowerCase()]=false;
 if(e.key===" ")attackHeld=false;
});

// 조이스틱
const joystick=$("joystick");
const stick=$("stick");

function moveJoystick(e){
 const rect=joystick.getBoundingClientRect();

 let dx=e.clientX-(rect.left+rect.width/2);
 let dy=e.clientY-(rect.top+rect.height/2);

 const max=38;
 const len=Math.hypot(dx,dy);

 if(len>max){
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
 if(e.pointerId===joyPointer)moveJoystick(e);
});

function releaseJoystick(e){
 if(e.pointerId!==joyPointer)return;

 joyPointer=null;
 input.x=0;
 input.y=0;

 stick.style.transform="translate(0px,0px)";
}

joystick.addEventListener("pointerup",releaseJoystick);
joystick.addEventListener("pointercancel",releaseJoystick);

// 가장 가까운 대상
function nearestTarget(){
 let target=null;
 let best=Infinity;

 for(const c of cells){
  const d=distance(player,c);
  if(d<best){
   best=d;
   target=c;
  }
 }

 if(boss){
  const d=distance(player,boss);
  if(d<best){
   best=d;
   target=boss;
  }
 }

 return target;
}

// 플레이어 발사
function shootPlayer(now){
 const boost=now<abilityEnd;
 const cooldown=boost?0:attackCooldown()*1000;

 if(now-lastShot<cooldown)return;

 const target=nearestTarget();
 if(!target)return;

 const angle=Math.atan2(
  target.y-player.y,
  target.x-player.x
 );

 const count=level>=100?4:1;
 const spread=count===4?[-.20,-.065,.065,.20]:[0];

 for(const offset of spread){
  const a=angle+offset;

  playerBullets.push({
   x:player.x,
   y:player.y,
   vx:Math.cos(a)*520,
   vy:Math.sin(a)*520,
   r:boost?9:4,
   damage:boost?20:attackDamage(),
   life:2,
   star:boost
  });
 }

 lastShot=now;
}

function shootEnemy(c){
 const a=Math.atan2(
  player.y-c.y,
  player.x-c.x
 );

 enemyBullets.push({
  x:c.x,
  y:c.y,
  vx:Math.cos(a)*230,
  vy:Math.sin(a)*230,
  r:5,
  damage:c.elite?15:10,
  life:5,
  boss:false
 });
}

function shootBoss(b){
 const a=Math.atan2(
  player.y-b.y,
  player.x-b.x
 );

 enemyBullets.push({
  x:b.x,
  y:b.y,
  vx:Math.cos(a)*210,
  vy:Math.sin(a)*210,
  angle:a,
  w:27,
  h:9,
  damage:30,
  life:5,
  boss:true
 });
}

// 플레이어 총알 업데이트
function updatePlayerBullets(dt){
 for(let i=playerBullets.length-1;i>=0;i--){
  const b=playerBullets[i];

  b.x+=b.vx*dt;
  b.y+=b.vy*dt;
  b.life-=dt;

  let hit=false;

  for(let j=cells.length-1;j>=0;j--){
   const c=cells[j];

   if(distance(b,c)<c.r+b.r){
    c.hp-=b.damage;
    c.hitFlash=.12;
    hit=true;

    if(c.hp<=0){
     foods.push(makeDrop(c.x,c.y,c.r));
     eaten++;
     cells.splice(j,1);
    }
    break;
   }
  }

  if(!hit&&boss){
   if(
    Math.abs(b.x-boss.x)<boss.size/2+b.r&&
    Math.abs(b.y-boss.y)<boss.size/2+b.r
   ){
    boss.hp-=b.damage;
    hit=true;

    if(boss.hp<=0){
     gainXP(100);
     foods.push(makeDrop(boss.x,boss.y,100));
     boss=null;
     $("bossHUD").style.display="none";
     showNotice("BOSS DEFEATED!");
    }
   }
  }

  if(
   hit||b.life<=0||
   b.x<0||b.x>WORLD||
   b.y<0||b.y>WORLD
  ){
   playerBullets.splice(i,1);
  }
 }
}

// 적 탄환
function updateEnemyBullets(dt,now){
 for(let i=enemyBullets.length-1;i>=0;i--){
  const b=enemyBullets[i];

  b.x+=b.vx*dt;
  b.y+=b.vy*dt;
  b.life-=dt;

  let hit=false;

  if(b.boss){
   const dx=player.x-b.x;
   const dy=player.y-b.y;

   const cos=Math.cos(-b.angle);
   const sin=Math.sin(-b.angle);

   const lx=dx*cos-dy*sin;
   const ly=dx*sin+dy*cos;

   const cx=Math.max(-b.w/2,Math.min(b.w/2,lx));
   const cy=Math.max(-b.h/2,Math.min(b.h/2,ly));

   hit=Math.hypot(lx-cx,ly-cy)<player.r;
  }else{
   hit=distance(player,b)<player.r+b.r;
  }

  if(hit){
   takeDamage(b.damage,now);
   enemyBullets.splice(i,1);
   continue;
  }

  if(
   b.life<=0||
   b.x<0||b.x>WORLD||
   b.y<0||b.y>WORLD
  ){
   enemyBullets.splice(i,1);
  }
 }
}

// 미스터리 상자 효과
function activateBox(now){
 const choice=Math.floor(Math.random()*3);

 if(choice===0){
  boxEffect="speed";
  boxEffectEnd=now+5000;
  showNotice("상자 효과: 이동속도 +50!");
 }else if(choice===1){
  boxEffect="rapid";
  boxEffectEnd=now+2000;
  showNotice("상자 효과: 총알 쿨타임 제거!");
 }else{
  boxEffect="kill";
  boxEffectEnd=now+1000;
  killEffectEnd=now+1000;

  for(let i=cells.length-1;i>=0;i--){
   const c=cells[i];

   if(distance(player,c)<=350){
    foods.push(makeDrop(c.x,c.y,c.r));
    cells.splice(i,1);
    eaten++;
   }
  }

  showNotice("상자 효과: 주변 적 섬멸!");
 }
}

// 보스 HUD
function updateBossHUD(){
 if(!boss){
  $("bossHUD").style.display="none";
  return;
 }

 $("bossHUD").style.display="block";
 $("bossHP").textContent=Math.ceil(boss.hp)+" / 10000";
 $("bossFill").style.width=Math.max(0,boss.hp/10000*100)+"%";
}

// 게임 업데이트
function update(dt,now){
 if(!running)return;

 elapsed=(now-startTime)/1000;

 let dx=input.x;
 let dy=input.y;

 if(keys["arrowleft"]||keys["a"])dx--;
 if(keys["arrowright"]||keys["d"])dx++;
 if(keys["arrowup"]||keys["w"])dy--;
 if(keys["arrowdown"]||keys["s"])dy++;

 const len=Math.hypot(dx,dy);

 if(len>1){
  dx/=len;
  dy/=len;
 }

 const speed=player.speed*(
  now<boxEffectEnd&&boxEffect==="speed"?1.5:1
 );

 player.x=Math.max(
  player.r,
  Math.min(WORLD-player.r,player.x+dx*speed*dt)
 );

 player.y=Math.max(
  player.r,
  Math.min(WORLD-player.r,player.y+dy*speed*dt)
 );

 regenerate(now,dt);

 if(attackHeld){
  if(now<boxEffectEnd&&boxEffect==="rapid"){
   shootPlayerRapid(now);
  }else{
   shootPlayer(now);
  }
 }

 // 먹이
 for(let i=foods.length-1;i>=0;i--){
  const f=foods[i];

  if(distance(player,f)<player.r+f.r){
   gainXP(f.xp);
   foods.splice(i,1);
  }
 }

 while(foods.length<320){
  foods.push(makeFood());
 }

 // 적 수 증가
 spawnTimer+=dt;

 const limit=Math.min(
  50,
  12+Math.floor(elapsed/30)*3
 );

 if(spawnTimer>=3&&cells.length<limit){
  cells.push(makeCell());
  spawnTimer=0;
 }

 // 미스터리 상자 생성
 boxTimer+=dt;

 if(boxTimer>=1){
  boxTimer=0;

  if(boxes.length<2&&Math.random()<.003){
   boxes.push(makeBox());
  }
 }

 // 상자 획득
 for(let i=boxes.length-1;i>=0;i--){
  if(distance(player,boxes[i])<player.r+boxes[i].r+5){
   boxes.splice(i,1);
   activateBox(now);
  }
 }

 // 적 움직임과 공격
 for(const c of cells){
  c.angle+=c.turn*dt*.5;

  let vx=Math.cos(c.angle);
  let vy=Math.sin(c.angle);

  const d=distance(player,c);

  if(d<300){
   if(c.r>absorptionPower()){
    vx=(c.x-player.x)/(d||1);
    vy=(c.y-player.y)/(d||1);
   }else{
    vx=(player.x-c.x)/(d||1);
    vy=(player.y-c.y)/(d||1);
   }
  }

  c.x+=vx*c.speed*dt;
  c.y+=vy*c.speed*dt;

  c.x=Math.max(c.r,Math.min(WORLD-c.r,c.x));
  c.y=Math.max(c.r,Math.min(WORLD-c.r,c.y));

  c.shootTimer-=dt;

  if(c.shootTimer<=0&&d<650){
   shootEnemy(c);
   c.shootTimer=2;
  }

  c.hitFlash=Math.max(0,c.hitFlash-dt);

  // 적 접촉 피해
  if(d<player.r+c.r&&now-lastContact>1000){
   takeDamage(c.elite?15:10,now);
   lastContact=now;
  }
 }

 updatePlayerBullets(dt);

 // 보스 2분 간격
 if(elapsed>=nextBossTime&&!boss){
  boss=makeBoss();
  nextBossTime+=120;
  enemyBullets=[];
  showNotice("WARNING! BOSS APPEARED!");
 }

 if(boss){
  const dx=player.x-boss.x;
  const dy=player.y-boss.y;
  const d=Math.hypot(dx,dy)||1;

  boss.x+=dx/d*boss.speed*dt;
  boss.y+=dy/d*boss.speed*dt;

  boss.shootTimer-=dt;

  if(boss.shootTimer<=0){
   shootBoss(boss);
   boss.shootTimer=1.5;
  }

  if(
   Math.abs(player.x-boss.x)<boss.size/2+player.r&&
   Math.abs(player.y-boss.y)<boss.size/2+player.r&&
   now-lastContact>1000
  ){
   takeDamage(30,now);
   lastContact=now;
  }
 }

 updateEnemyBullets(dt,now);
 updateBossHUD();
 updateHUD();
 updateAbilityButton(now);

 if(now>noticeEnd){
  $("notice").textContent="";
 }
}

// 빠른 발사
function shootPlayerRapid(now){
 const old=lastShot;
 const target=nearestTarget();

 if(!target)return;
 if(now-old<80)return;

 const angle=Math.atan2(
  target.y-player.y,
  target.x-player.x
 );

 const count=level>=100?4:1;
 const spread=count===4?[-.20,-.065,.065,.20]:[0];

 for(const off of spread){
  const a=angle+off;

  playerBullets.push({
   x:player.x,
   y:player.y,
   vx:Math.cos(a)*520,
   vy:Math.sin(a)*520,
   r:4,
   damage:attackDamage(),
   life:2,
   star:false
  });
 }

 lastShot=now;
}

// 게임 오버
function endGame(){
 if(!running)return;

 running=false;

 $("result").textContent=
  "생존 시간: "+Math.floor(elapsed)+
  "초 / 처치한 적: "+eaten+
  " / 최종 레벨: "+level;

 $("gameOver").classList.remove("hidden");
}

// 셀 그리기
function drawCell(x,y,r,color,flash=0){
 ctx.beginPath();
 ctx.arc(x,y,r,0,Math.PI*2);

 ctx.fillStyle=flash>0?"white":color;
 ctx.fill();

 ctx.lineWidth=Math.max(1,r*.08);
 ctx.strokeStyle="#ffffff66";
 ctx.stroke();

 ctx.beginPath();
 ctx.arc(x-r*.25,y-r*.25,r*.17,0,Math.PI*2);
 ctx.fillStyle="#ffffff66";
 ctx.fill();
}

// 별 모양
function drawStar(x,y,r,color){
 ctx.save();
 ctx.translate(x,y);
 ctx.beginPath();

 for(let i=0;i<10;i++){
  const a=-Math.PI/2+i*Math.PI/5;
  const rr=i%2===0?r:r*.45;
  const px=Math.cos(a)*rr;
  const py=Math.sin(a)*rr;

  if(i===0)ctx.moveTo(px,py);
  else ctx.lineTo(px,py);
 }

 ctx.closePath();
 ctx.fillStyle=color;
 ctx.shadowColor=color;
 ctx.shadowBlur=15;
 ctx.fill();
 ctx.restore();
}

// 보스
function drawBoss(b){
 const s=b.size;

 ctx.save();
 ctx.shadowColor="#39ff65";
 ctx.shadowBlur=25;

 ctx.fillStyle="#20e84d";
 ctx.fillRect(b.x-s/2,b.y-s/2,s,s);

 ctx.shadowBlur=0;
 ctx.strokeStyle="#b5ffbd";
 ctx.lineWidth=3;
 ctx.strokeRect(b.x-s/2,b.y-s/2,s,s);

 ctx.fillStyle="#102116";
 ctx.fillRect(b.x-17,b.y-9,8,8);
 ctx.fillRect(b.x+9,b.y-9,8,8);

 ctx.restore();
}

// 탄환
function drawBullet(b){
 if(b.star){
  drawStar(b.x,b.y,b.r,"#ffdc55");
  return;
 }

 ctx.save();
 ctx.shadowColor=b.boss?"#62ff79":"#ff7777";
 ctx.shadowBlur=12;

 if(b.boss){
  ctx.translate(b.x,b.y);
  ctx.rotate(b.angle);
  ctx.fillStyle="#67ff7b";
  ctx.fillRect(-b.w/2,-b.h/2,b.w,b.h);
 }else{
  ctx.beginPath();
  ctx.arc(b.x,b.y,b.r,0,Math.PI*2);
  ctx.fillStyle="#ff7070";
  ctx.fill();
 }

 ctx.restore();
}

// 상자
function drawBox(b){
 ctx.save();

 ctx.shadowColor="#ffffff";
 ctx.shadowBlur=15;
 ctx.fillStyle="#eee";
 ctx.fillRect(b.x-11,b.y-11,22,22);

 ctx.shadowBlur=0;
 ctx.strokeStyle="#b4a5ff";
 ctx.lineWidth=3;
 ctx.strokeRect(b.x-11,b.y-11,22,22);

 ctx.fillStyle="#555";
 ctx.font="bold 16px Arial";
 ctx.textAlign="center";
 ctx.textBaseline="middle";
 ctx.fillText("?",b.x,b.y);

 ctx.restore();
}

// 메인 화면 그리기
function draw(now){
 ctx.clearRect(0,0,W,H);
 ctx.fillStyle="#101713";
 ctx.fillRect(0,0,W,H);

 if(!player){
  requestAnimationFrame(draw);
  return;
 }

 // 카메라가 플레이어를 따라감
 const cam=getCamera();

 ctx.save();
 ctx.translate(-cam.x,-cam.y);

 // 격자
 ctx.strokeStyle="#ffffff0b";
 ctx.lineWidth=1;

 for(let x=0;x<=WORLD;x+=50){
  ctx.beginPath();
  ctx.moveTo(x,0);
  ctx.lineTo(x,WORLD);
  ctx.stroke();
 }

 for(let y=0;y<=WORLD;y+=50){
  ctx.beginPath();
  ctx.moveTo(0,y);
  ctx.lineTo(WORLD,y);
  ctx.stroke();
 }

 // 먹이
 for(const f of foods){
  if(f.triangle){
   ctx.beginPath();
   ctx.moveTo(f.x,f.y-f.r);
   ctx.lineTo(f.x+f.r,f.y+f.r);
   ctx.lineTo(f.x-f.r,f.y+f.r);
   ctx.closePath();
   ctx.fillStyle=f.color;
   ctx.fill();
  }else{
   ctx.beginPath();
   ctx.arc(f.x,f.y,f.r,0,Math.PI*2);
   ctx.fillStyle=f.color;

   if(f.special){
    ctx.shadowColor="#ffe600";
    ctx.shadowBlur=18;
   }

   ctx.fill();
   ctx.shadowBlur=0;
  }
 }

 // 상자
 for(const b of boxes)drawBox(b);

 // 적
 for(const c of cells){
  drawCell(c.x,c.y,c.r,c.color,c.hitFlash);

  const bw=c.r*2;

  ctx.fillStyle="#222";
  ctx.fillRect(c.x-bw/2,c.y-c.r-9,bw,4);

  ctx.fillStyle=c.elite?"#eeeeff":"#ff6969";
  ctx.fillRect(
   c.x-bw/2,
   c.y-c.r-9,
   bw*Math.max(0,c.hp/120),
   4
  );
 }

 // 보스
 if(boss)drawBoss(boss);

 // 총알
 for(const b of playerBullets)drawBullet(b);
 for(const b of enemyBullets)drawBullet(b);

 // 상자 섬멸 효과
 if(now<killEffectEnd){
  ctx.beginPath();
  ctx.arc(player.x,player.y,350,0,Math.PI*2);
  ctx.strokeStyle="#ffffff";
  ctx.lineWidth=4;
  ctx.stroke();
 }

 // 폭주 효과
 const boost=now<abilityEnd;

 if(boost){
  ctx.beginPath();
  ctx.arc(
   player.x,
   player.y,
   PLAYER_SIZE+12+Math.sin(now/60)*4,
   0,
   Math.PI*2
  );
  ctx.strokeStyle="#c5a5ff";
  ctx.lineWidth=4;
  ctx.stroke();
 }

 // 플레이어 외형
 const color=level>=100?"#9b42ff":
  boost?"#d7baff":"#8ee9a8";

 drawCell(player.x,player.y,PLAYER_SIZE,color);

 if(level>=100){
  ctx.beginPath();
  ctx.arc(player.x,player.y,PLAYER_SIZE+5,0,Math.PI*2);
  ctx.strokeStyle="#b879ff";
  ctx.lineWidth=3;
  ctx.shadowColor="#a33cff";
  ctx.shadowBlur=20;
  ctx.stroke();
  ctx.shadowBlur=0;
 }

 ctx.restore();

 // 미니맵은 카메라와 별도로 화면에 고정
 drawMinimap();

 requestAnimationFrame(draw);
}
// ==========================================
// UPDATE 1 : 능력 카드 + 보스 자석 시스템
// ==========================================

// 능력치
const cardStats = {
 extraShots: 0,
 damage: 0,
 speed: 0,
 maxHP: 0,
 xpBonus: 0,
 magnetRange: 0,
 regen: 0
};

let cardOpen = false;
let cardQueue = 0;
let selectedCards = [];
let acquiredCards = [];
let magnets = [];

// 능력 카드 목록
const CARD_LIST = [
 {
  name:"다중 발사",
  desc:"총알 발사 개수 +1",
  apply:()=>cardStats.extraShots++
 },
 {
  name:"화력 강화",
  desc:"공격력 +5",
  apply:()=>cardStats.damage+=5
 },
 {
  name:"초고속 이동",
  desc:"이동속도 +15%",
  apply:()=>cardStats.speed+=.15
 },
 {
  name:"생명력 강화",
  desc:"최대 체력 +20",
  apply:()=>{
   cardStats.maxHP+=20;
   player.maxHp+=20;
   player.hp+=20;
  }
 },
 {
  name:"경험치 증폭",
  desc:"획득 경험치 +25%",
  apply:()=>cardStats.xpBonus+=.25
 },
 {
  name:"재생 능력",
  desc:"체력 회복 속도 증가",
  apply:()=>cardStats.regen+=3
 },
 {
  name:"강력한 탄환",
  desc:"공격력 +10",
  apply:()=>cardStats.damage+=10
 },
 {
  name:"신속한 발사",
  desc:"총알 쿨타임 15% 감소",
  apply:()=>cardStats.speed+=0
 },
 {
  name:"자석 감지",
  desc:"자석 획득 범위 증가",
  apply:()=>cardStats.magnetRange+=60
 },
 {
  name:"생명력 회복",
  desc:"체력 30 즉시 회복",
  apply:()=>player.hp=Math.min(player.maxHp,player.hp+30)
 },
 {
  name:"세포 강화",
  desc:"최대 체력 +10, 공격력 +5",
  apply:()=>{
   player.maxHp+=10;
   player.hp=Math.min(player.maxHp,player.hp+10);
   cardStats.damage+=5;
  }
 },
 {
  name:"전투 본능",
  desc:"공격력 +3, 이동속도 +10%",
  apply:()=>{
   cardStats.damage+=3;
   cardStats.speed+=.1;
  }
 }
];

// 카드 UI
const cardStyle=document.createElement("style");
cardStyle.textContent=`
#cardScreen{
 position:fixed;inset:0;z-index:20;
 background:#07110df2;
 display:flex;flex-direction:column;
 justify-content:center;align-items:center;
 padding:18px;text-align:center;
}
#cardScreen.hidden{display:none}
#cardScreen h1{
 color:#a4edb5;font-size:30px;
 margin:0 0 8px;
}
#cardScreen p{color:#c5d5c9}
#cardChoices{
 display:flex;gap:12px;
 justify-content:center;flex-wrap:wrap;
 width:100%;max-width:650px;
}
.cardChoice{
 width:160px;min-height:180px;
 padding:15px 10px;
 border:2px solid #83d99a;
 border-radius:15px;
 background:#1b3024;
 color:white;
 font-size:14px;
}
.cardChoice strong{
 display:block;color:#a4edb5;
 font-size:18px;margin-bottom:15px;
}
.cardChoice button{
 width:100%;padding:12px 5px;
 border:0;border-radius:8px;
 background:#8de6a4;color:#102116;
 font-weight:bold;margin-top:15px;
}
#cardInfo{color:#a4edb5;font-size:12px}
@media(max-width:450px){
 .cardChoice{width:30%;min-width:100px;padding:9px 5px}
 .cardChoice strong{font-size:14px}
}
`;
document.head.appendChild(cardStyle);

const cardScreen=document.createElement("div");
cardScreen.id="cardScreen";
cardScreen.className="hidden";
cardScreen.innerHTML=`
 <h1>ABILITY SELECT</h1>
 <p>새로운 능력을 선택하세요!</p>
 <div id="cardChoices"></div>
 <div id="cardInfo">능력 카드 선택 중에는 게임이 일시정지됩니다.</div>
`;
document.body.appendChild(cardScreen);

// 카드 3장 생성
function openCardSelection(){
 if(!running)return;

 cardOpen=true;
 cardScreen.classList.remove("hidden");

 const choices=$("cardChoices");
 choices.innerHTML="";

 const available=CARD_LIST.filter(c=>!acquiredCards.includes(c.name));
 const pool=available.length>=3?available:CARD_LIST;
 const shuffled=[...pool].sort(()=>Math.random()-.5);
 const selected=shuffled.slice(0,3);

 selected.forEach(card=>{
  const item=document.createElement("div");
  item.className="cardChoice";
  item.innerHTML=`
   <strong>${card.name}</strong>
   <div>${card.desc}</div>
   <button>선택하기</button>
  `;

  item.querySelector("button").onclick=()=>{
   card.apply();
   acquiredCards.push(card.name);
   cardOpen=false;
   cardScreen.classList.add("hidden");
   showNotice(card.name+" 획득!");
   updateHUD();

   if(cardQueue>0){
    cardQueue--;
    setTimeout(openCardSelection,250);
   }
  };

  choices.appendChild(item);
 });
}

// 기존 경험치 함수 확장
const originalGainXP=gainXP;

gainXP=function(n){
 const before=level;

 originalGainXP(Math.floor(n*(1+cardStats.xpBonus)));

 for(let lv=before+1;lv<=level;lv++){
  if(lv%5===0)cardQueue++;
 }

 if(cardQueue>0&&!cardOpen){
  cardQueue--;
  openCardSelection();
 }
};

// 공격력 카드 적용
const originalAttackDamage=attackDamage;

attackDamage=function(){
 return originalAttackDamage()+cardStats.damage;
};

// 이동속도 카드 적용
const originalUpdate=update;

update=function(dt,now){
 if(cardOpen)return;

 originalUpdate(dt,now);

 if(!running)return;

 // 체력 재생 카드
 if(cardStats.regen>0&&now-lastDamageTime>=3000){
  player.hp=Math.min(
   player.maxHp,
   player.hp+cardStats.regen*dt
  );
 }

 // 자석 획득
 for(let i=magnets.length-1;i>=0;i--){
  const m=magnets[i];

  if(distance(player,m)<player.r+m.r+cardStats.magnetRange){
   foods.forEach(f=>gainXP(f.xp));
   foods=[];
   magnets.splice(i,1);
   showNotice("★ MAGNET! 모든 먹이 흡수!");
   updateHUD();
  }
 }
};

// 이동속도 적용
const originalPlayerSpeed=playerSpeedForCard;

function playerSpeedForCard(){
 return player.speed*(1+cardStats.speed);
}

// 기존 이동속도 계산 부분에 카드 효과 적용
// 아래 함수는 update 안에서 실제 이동속도를 적용하기 위한 보조 기능
const speedStyle=document.createElement("style");
speedStyle.textContent="";
document.head.appendChild(speedStyle);

// 총알 발사 개수 카드 적용
function cardShotCount(){
 return Math.min(8,(level>=100?4:1)+cardStats.extraShots);
}

shootPlayer=function(now){
 const boost=now<abilityEnd;
 const cooldown=boost?0:attackCooldown()*1000;

 if(now-lastShot<cooldown)return;

 const target=nearestTarget();
 if(!target)return;

 const angle=Math.atan2(
  target.y-player.y,
  target.x-player.x
 );

 const count=cardShotCount();

 for(let i=0;i<count;i++){
  const offset=(i-(count-1)/2)*.13;
  const a=angle+offset;

  playerBullets.push({
   x:player.x,y:player.y,
   vx:Math.cos(a)*520,
   vy:Math.sin(a)*520,
   r:boost?9:4,
   damage:boost?20:attackDamage(),
   life:2,star:boost
  });
 }

 lastShot=now;
};

// 빠른 발사 효과에도 카드 발사 수 적용
shootPlayerRapid=function(now){
 if(now-lastShot<80)return;

 const target=nearestTarget();
 if(!target)return;

 const angle=Math.atan2(
  target.y-player.y,
  target.x-player.x
 );

 const count=cardShotCount();

 for(let i=0;i<count;i++){
  const offset=(i-(count-1)/2)*.13;
  const a=angle+offset;

  playerBullets.push({
   x:player.x,y:player.y,
   vx:Math.cos(a)*520,
   vy:Math.sin(a)*520,
   r:4,
   damage:attackDamage(),
   life:2,
   star:false
  });
 }

 lastShot=now;
};

// 보스 처치 감지 및 자석 드롭
const originalUpdatePlayerBullets=updatePlayerBullets;

updatePlayerBullets=function(dt){
 const previousBoss=boss;

 originalUpdatePlayerBullets(dt);

 if(previousBoss&&!boss){
  magnets.push({
   x:previousBoss.x,
   y:previousBoss.y,
   r:13
  });
  showNotice("★ 보스 보상: 자석 등장!");
 }
};

// 자석 그리기
const originalDraw=draw;

draw=function(now){
 originalDraw(now);

 if(!player||magnets.length===0)return;

 const camX=Math.max(0,Math.min(WORLD-W,player.x-W/2));
 const camY=Math.max(0,Math.min(WORLD-H,player.y-H/2));

 ctx.save();
 ctx.translate(-camX,-camY);

 for(const m of magnets){
  ctx.save();
  ctx.shadowColor="#ffe600";
  ctx.shadowBlur=20;
  ctx.fillStyle="#ffe600";
  ctx.beginPath();
  ctx.arc(m.x,m.y,m.r,0,Math.PI*2);
  ctx.fill();

  ctx.shadowBlur=0;
  ctx.fillStyle="#594500";
  ctx.font="bold 16px Arial";
  ctx.textAlign="center";
  ctx.textBaseline="middle";
  ctx.fillText("M",m.x,m.y);
  ctx.restore();
 }

 ctx.restore();
};

// 게임 초기화 시 카드 초기화
const originalResetGame=resetGame;

resetGame=function(){
 originalResetGame();

 cardStats.extraShots=0;
 cardStats.damage=0;
 cardStats.speed=0;
 cardStats.maxHP=0;
 cardStats.xpBonus=0;
 cardStats.magnetRange=0;
 cardStats.regen=0;

 cardOpen=false;
 cardQueue=0;
 acquiredCards=[];
 magnets=[];

 cardScreen.classList.add("hidden");
};
 
// ==========================================
// UPDATE 2 : 카드 및 자석 오류 수정
// ==========================================

// 1. 발사속도 카드 정상 작동
cardStats.cooldown = 0;

const rapidCard = CARD_LIST.find(c => c.name === "신속한 발사");

if(rapidCard){
 rapidCard.apply = () => {
  cardStats.cooldown = Math.min(
   .6,
   cardStats.cooldown + .15
  );
 };
}

const oldCooldownForCard = attackCooldown;

attackCooldown = function(){
 return Math.max(
  .08,
  oldCooldownForCard() * (1 - cardStats.cooldown)
 );
};

// 2. 이동속도 카드 실제 적용
const updateWithCards = update;

update = function(dt, now){
 if(cardOpen)return;

 const originalSpeed = player.speed;

 player.speed = originalSpeed * (1 + cardStats.speed);

 try{
  updateWithCards(dt, now);
 }finally{
  player.speed = originalSpeed;
 }
};

// 3. 자석 기본 획득 범위 설정
// 자석 감지 카드를 얻으면 범위가 추가로 증가
const resetWithFix = resetGame;

resetGame = function(){
 resetWithFix();

 cardStats.cooldown = 0;
 cardStats.magnetRange = 80;
};

// 4. 미니맵에 자석 표시
const oldDrawMinimap = drawMinimap;

drawMinimap = function(){
 oldDrawMinimap();

 if(!magnets || !magnets.length)return;

 const sx = miniMap.width / WORLD;
 const sy = miniMap.height / WORLD;

 for(const m of magnets){
  miniCtx.save();

  miniCtx.fillStyle = "#ffe600";
  miniCtx.shadowColor = "#ffe600";
  miniCtx.shadowBlur = 8;

  miniCtx.beginPath();
  miniCtx.arc(
   m.x * sx,
   m.y * sy,
   3,
   0,
   Math.PI * 2
  );
  miniCtx.fill();

  miniCtx.restore();
 }
};

// 5. 카드 선택 중 공격 및 이동 방지
// 기존 카드 선택창과 게임 일시정지 유지

// 6. 초기화 시 능력치 확인
cardStats.extraShots = 0;
cardStats.damage = 0;
cardStats.speed = 0;
cardStats.maxHP = 0;
cardStats.xpBonus = 0;
cardStats.regen = 0;
cardStats.cooldown = 0;

// ==========================================
// UPDATE 2 COMPLETE
// ==========================================

// 게임 루프
function loop(now){
 const dt=Math.min((now-lastFrame)/1000||0,.04);
 lastFrame=now;

 update(dt,now);

 requestAnimationFrame(loop);
}

$("startButton").onclick=resetGame;
$("restartButton").onclick=resetGame;

// 초기 데이터
player={
 x:WORLD/2,
 y:WORLD/2,
 r:PLAYER_SIZE,
 speed:190,
 hp:50,
 maxHp:50
};

foods=Array.from({length:320},makeFood);
cells=Array.from({length:12},makeCell);
playerBullets=[];
enemyBullets=[];
boxes=[];
boss=null;

updateHUD();

requestAnimationFrame(loop);
requestAnimationFrame(draw);
</script>
</body>
</html>
