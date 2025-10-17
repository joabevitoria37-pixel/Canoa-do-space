<!doctype html>

<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no" />
<title>Canoa do Space</title>
<style>
  html,body{height:100%;margin:0;background:#0b3b2e;font-family:Arial,Helvetica,sans-serif;color:#fff}
  #game{display:block;margin:0 auto;background:#7fd3a6;touch-action: none}
  .overlay{position:fixed;left:10px;top:10px;background:rgba(0,0,0,0.4);padding:8px;border-radius:8px}
  .btn{background:#ffdd57;color:#000;padding:8px 12px;border-radius:8px;border:none;font-weight:bold}
  footer{position:fixed;left:10px;bottom:10px;color:#fff;opacity:0.9}
</style>
</head>
<body>
<canvas id="game" width="720" height="1280"></canvas>
<div class="overlay">Pontuação: <span id="score">0</span></div>
<div style="position:fixed;right:10px;top:10px"><button id="btnMute" class="btn">Mudo</button></div>
<footer>Toque na esquerda/direita da tela pra mover — Divirta-se, Space! 🌴</footer><script>
/* Canoa do Space — protótipo HTML5
   Amazonense, divertido e engraçado — feito rapidinho pro Space testar no celular.
   Salva esse arquivo como canoe_space.html e abre no navegador do celular.
*/

const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
let W = canvas.width, H = canvas.height;
let scoreEl = document.getElementById('score');
let btnMute = document.getElementById('btnMute');
let muted = false;

// ajuste para telas pequenas
function resizeToWindow(){
  const scale = Math.min(window.innerWidth / 360, window.innerHeight / 640);
  canvas.style.width = Math.floor(360 * scale) + 'px';
  canvas.style.height = Math.floor(640 * scale) + 'px';
}
resizeToWindow();
window.addEventListener('resize', resizeToWindow);

// Game state
let running = true;
let score = 0;
let speed = 3;
let spawnTimer = 0;
let obstacles = [];
let pickups = [];

// Player (canoa)
const player = {
  x: W/2,
  y: H - 120,
  w: 110,
  h: 36,
  vx: 0,
  color: '#6b3'
};

// Touch controls
let touching = false;
canvas.addEventListener('touchstart', e=>{ e.preventDefault(); handleInput(e.touches[0].clientX); });
canvas.addEventListener('touchmove', e=>{ e.preventDefault(); handleInput(e.touches[0].clientX); });
canvas.addEventListener('mousedown', e=>{ handleInput(e.clientX); });
canvas.addEventListener('mousemove', e=>{ if (e.buttons) handleInput(e.clientX); });

function handleInput(clientX){
  const rect = canvas.getBoundingClientRect();
  const x = (clientX - rect.left) * (W / rect.width);
  if (x < W/2) player.vx = -6; else player.vx = 6;
  touching = true;
}
window.addEventListener('mouseup', ()=>{ player.vx = 0; touching = false; });
window.addEventListener('touchend', ()=>{ player.vx = 0; touching = false; });

// Simple sound
function beep(f=440,d=0.05){ if (muted) return; try{ const a=new (window.AudioContext||window.webkitAudioContext)(); const o=a.createOscillator(); const g=a.createGain(); o.connect(g); g.connect(a.destination); o.frequency.value=f; o.start(); g.gain.value=0.1; g.gain.exponentialRampToValueAtTime(0.0001, a.currentTime + d); setTimeout(()=>{ o.stop(); a.close(); }, d*1000+50); }catch(e){} }

btnMute.addEventListener('click', ()=>{ muted = !muted; btnMute.innerText = muted ? 'Som: Off' : 'Som: On'; });

// Obstacles (troncos, pedras) and pickups (moedas)
function spawnObstacle(){
  const type = Math.random() < 0.7 ? 'tronco' : 'pedra';
  const w = type=='tronco' ? 120 : 60;
  const h = type=='tronco' ? 36 : 50;
  obstacles.push({x: Math.random()*(W-w-60)+30, y:-h, w, h, type});
}
function spawnPickup(){
  pickups.push({x: Math.random()*(W-40)+20, y:-30, r:18});
}

function rectsIntersect(a,b){
  return a.x < b.x + b.w && a.x + a.w > b.x && a.y < b.y + b.h && a.y + a.h > b.y;
}

function update(dt){
  // speed scale
  speed += dt*0.0005;

  // player movement
  player.x += player.vx;
  if (player.x < 30) player.x = 30;
  if (player.x + player.w > W-30) player.x = W - 30 - player.w;

  // spawn
  spawnTimer += dt;
  if (spawnTimer > 900 - Math.min(700, score*3)){
    spawnTimer = 0;
    if (Math.random() < 0.6) spawnObstacle();
    if (Math.random() < 0.3) spawnPickup();
  }

  // update obstacles
  for (let i = obstacles.length-1; i>=0; i--){
    const o = obstacles[i];
    o.y += speed * (o.type=='tronco' ? 1 : 1.2);
    if (o.y > H+100) obstacles.splice(i,1);
    else if (rectsIntersect({x:player.x,y:player.y,w:player.w,h:player.h}, o)){
      // colisão -> game over
      beep(220,0.2);
      running = false;
    }
  }

  // pickups
  for (let i = pickups.length-1; i>=0; i--){
    const p = pickups[i];
    p.y += speed*0.9;
    if (p.y > H+50) pickups.splice(i,1);
    else if (Math.abs((player.x+player.w/2) - p.x) < 50 && Math.abs((player.y+player.h/2)-p.y) < 40){
      pickups.splice(i,1);
      score += 10;
      beep(880,0.06);
    }
  }

  // score grows with time
  score += Math.floor(dt * 0.01);
  scoreEl.innerText = score;
}

function drawRiver(){
  // gradient river
  const grad = ctx.createLinearGradient(0,0,0,H);
  grad.addColorStop(0,'#7fd3a6');
  grad.addColorStop(1,'#3aa06e');
  ctx.fillStyle = grad;
  ctx.fillRect(0,0,W,H);

  // banks
  ctx.fillStyle = '#0b3b2e';
  ctx.fillRect(0,0,30,H);
  ctx.fillRect(W-30,0,30,H);
}

function drawPlayer(){
  // canoe body
  ctx.fillStyle = '#8b4513';
  roundRect(ctx, player.x, player.y, player.w, player.h, 16, true);
  // paddle person (simple)
  ctx.fillStyle = '#ffd89b';
  ctx.fillRect(player.x + player.w/2 - 8, player.y-22, 16, 22);
  ctx.beginPath(); ctx.arc(player.x+player.w/2, player.y-30, 10,0,Math.PI*2); ctx.fill();
}

function drawObstacles(){
  obstacles.forEach(o=>{
    if (o.type=='tronco'){
      ctx.fillStyle = '#a36b2a';
      roundRect(ctx,o.x,o.y,o.w,o.h,8,true);
      // linhas
      ctx.strokeStyle = 'rgba(0,0,0,0.12)'; ctx.lineWidth=2;
      ctx.beginPath(); ctx.moveTo(o.x+8,o.y+8); ctx.lineTo(o.x+o.w-8,o.y+8); ctx.stroke();
    } else {
      ctx.fillStyle = '#4a4a4a';
      ctx.beginPath(); ctx.ellipse(o.x+o.w/2, o.y+o.h/2, o.w/2, o.h/2, 0,0,Math.PI*2); ctx.fill();
    }
  });
}

function drawPickups(){
  pickups.forEach(p=>{
    ctx.fillStyle = '#ffdd57';
    ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI*2); ctx.fill();
    ctx.fillStyle='#cc9b30'; ctx.font='14px bold  Arial'; ctx.textAlign='center'; ctx.fillText('B', p.x, p.y+5);
  });
}

function roundRect(ctx, x, y, w, h, r, fill){
  ctx.beginPath(); ctx.moveTo(x+r,y); ctx.arcTo(x+w,y,x+w,y+h,r); ctx.arcTo(x+w,y+h,x,y+h,r); ctx.arcTo(x,y+h,x,y,r); ctx.arcTo(x,y,x+w,y,r); ctx.closePath();
  if (fill) ctx.fill(); else ctx.stroke();
}

function drawHUD(){
  // score already in overlay
  if (!running){
    ctx.fillStyle = 'rgba(0,0,0,0.6)'; ctx.fillRect(0, H/2-90, W, 180);
    ctx.fillStyle = '#fff'; ctx.textAlign='center'; ctx.font='36px Arial'; ctx.fillText('Game Over, Space!', W/2, H/2 - 10);
    ctx.font='20px Arial'; ctx.fillText('Toque pra reiniciar', W/2, H/2 + 30);
  }
}

// main loop
let last = performance.now();
function loop(now){
  const dt = now - last; last = now;
  if (running) update(dt);
  // draw
  drawRiver();
  drawObstacles();
  drawPickups();
  drawPlayer();
  drawHUD();
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

// spawn some initial bits
for (let i=0;i<3;i++) spawnObstacle();
for (let i=0;i<2;i++) spawnPickup();

// restart on touch when game over
canvas.addEventListener('click', ()=>{ if (!running){ resetGame(); } });
canvas.addEventListener('touchstart', ()=>{ if (!running){ resetGame(); } });

function resetGame(){
  score = 0; scoreEl.innerText = score; speed=3; obstacles=[]; pickups=[]; running=true; beep(660,0.08);
}

// small tutorial beep
setTimeout(()=>beep(660,0.05),200);

</script></body>
</html>
