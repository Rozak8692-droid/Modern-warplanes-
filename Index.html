<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>MODERN WARPLANES 4D: INFINITE SKY 360°</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  body{background:#000;overflow:hidden;font-family:Arial,sans-serif;touch-action:none;user-select:none}
  #gameWrap{position:relative;width:100vw;height:100dvh;overflow:hidden;background:#000}
  canvas{position:absolute;inset:0;width:100%;height:100%;display:block}
  #hud{position:absolute;top:0;left:0;right:0;padding:10px;display:flex;justify-content:space-between;pointer-events:none;z-index:10}
  .pill{background:rgba(0,0,0,.6);color:#fff;padding:6px 12px;border-radius:999px;font-weight:900;font-size:12px;border:1px solid rgba(255,255,255,.3);backdrop-filter:blur(4px)}
  .pill b{color:#facc15}
  #radarBox{position:absolute;top:55px;right:10px;width:110px;height:110px;border-radius:50%;background:radial-gradient(circle, rgba(0,255,100,.25), rgba(0,0,0,.85));border:2px solid #22ff88;overflow:hidden;z-index:10;box-shadow:0 0 20px #22ff8888}
  #radarBox::after{content:"";position:absolute;inset:0;background:conic-gradient(from 0deg, rgba(0,255,100,.5), transparent 60deg);animation:spin 2s linear infinite;border-radius:50%}
  @keyframes spin{to{transform:rotate(360deg)}}
  #radarDot{position:absolute;width:100%;height:100%;z-index:2}
  .rDot{position:absolute;width:7px;height:7px;border-radius:50%;background:#ff4444;box-shadow:0 0 8px red}
  .rMe{position:absolute;left:50%;top:50%;width:8px;height:8px;background:#22ff88;border-radius:50%;transform:translate(-50%,-50%);z-index:3;box-shadow:0 0 10px #22ff88}
  #centerLabel{position:absolute;left:50%;top:35%;transform:translateX(-50%);text-align:center;z-index:11;pointer-events:none;width:90%}
  #centerLabel h1{color:#fff;font-size:28px;text-shadow:0 4px 0 #000,0 0 20px #38bdf8;letter-spacing:1px}
  #centerLabel p{color:#fff;background:rgba(0,0,0,.65);padding:8px 16px;border-radius:999px;margin-top:10px;font-weight:700;font-size:13px;display:inline-block}
  #controls{position:absolute;bottom:0;left:0;right:0;padding:14px;display:flex;justify-content:space-between;align-items:flex-end;z-index:12}
  #joy{width:110px;height:110px;border-radius:50%;background:rgba(255,255,255,.15);border:2px solid rgba(255,255,255,.5);position:relative;backdrop-filter:blur(2px)}
  #joyKnob{position:absolute;left:50%;top:50%;width:48px;height:48px;background:radial-gradient(circle at 30% 30%, #fff, #94a3b8);border-radius:50%;transform:translate(-50%,-50%);box-shadow:0 5px 15px rgba(0,0,0,.4)}
  #joy span{position:absolute;left:50%;top:-20px;transform:translateX(-50%);color:#fff;font-size:10px;font-weight:900;white-space:nowrap;text-shadow:0 1px 3px #000}
  #btns{display:flex;flex-direction:column;gap:8px;align-items:flex-end}
  #fireBtn{width:80px;height:80px;border-radius:50%;background:radial-gradient(circle at 30% 30%, #ff6b6b, #dc2626);border:3px solid #fff;color:#fff;font-size:24px;font-weight:900;box-shadow:0 0 20px #ef4444aa}
  #fireBtn:active{transform:scale(.92)}
  .btnRow{display:flex;gap:8px}
  .actBtn{padding:8px 12px;border-radius:999px;background:#38bdf8;border:2px solid #fff;font-weight:900;color:#000;font-size:11px}
  #startBtn{position:absolute;left:50%;top:60%;transform:translateX(-50%);padding:14px 28px;font-size:16px;font-weight:900;background:#facc15;border:3px solid #fff;border-radius:999px;z-index:20;box-shadow:0 10px 30px rgba(0,0,0,.6);cursor:pointer}
  #healthBar{position:absolute;top:55px;left:10px;width:140px;z-index:10}
  #healthBar div:first-child{color:#fff;font-size:10px;font-weight:900;text-shadow:0 1px 3px #000;margin-bottom:3px}
  #hpFill{height:10px;background:#22c55e;border:2px solid #fff;border-radius:999px;transition:width .2s}
  #hpBg{height:10px;background:rgba(0,0,0,.6);border-radius:999px;overflow:hidden}
</style>
</head>
<body>
<div id="gameWrap">
  <canvas id="cv"></canvas>
  <div id="hud">
    <div class="pill">SCORE <b id="score">0</b></div>
    <div class="pill">✈️ <b id="kills">0</b> KILLS</div>
    <div class="pill">360° SKY</div>
  </div>
  <div id="healthBar"><div>❤️ HP PESAWAT</div><div id="hpBg"><div id="hpFill" style="width:100%"></div></div></div>
  <div id="radarBox"><div id="radarDot"></div><div class="rMe"></div></div>
  <div id="centerLabel">
    <h1>⚔️ MODERN WARPLANES 360°</h1>
    <p>Geser layar kanan untuk KAMERA 360° • Joystick kiri untuk TERBANG</p>
  </div>
  <div id="controls">
    <div id="joy"><span>🕹️ KEMUDI</span><div id="joyKnob"></div></div>
    <div id="btns">
      <div class="btnRow">
        <button class="actBtn" id="camResetBtn">🎯 RESET CAM</button>
        <button class="actBtn" id="missileBtn">🚀 MISSILE (<span id="misCount">8</span>)</button>
      </div>
      <button id="fireBtn">🔥</button>
    </div>
  </div>
  <button id="startBtn">▶️ LUNCURKAN 360° JET</button>
</div>

<script>
const cv=document.getElementById('cv'), ctx=cv.getContext('2d');
let W,H; function resize(){W=cv.width=innerWidth;H=cv.height=innerHeight} resize(); addEventListener('resize',resize);

let AC=null, engineOsc=null, engineGain=null;
function initAudio(){ if(AC) return; AC=new (window.AudioContext||window.webkitAudioContext)();
  engineOsc=AC.createOscillator(); engineGain=AC.createGain();
  engineOsc.type='sawtooth'; engineOsc.frequency.value=75; engineGain.gain.value=0.03;
  engineOsc.connect(engineGain).connect(AC.destination); engineOsc.start();
}
function sfx(freq,dur,type='square',vol=0.1){ if(!AC) return; let o=AC.createOscillator(),g=AC.createGain(); o.type=type; o.frequency.value=freq; g.gain.value=vol; o.connect(g).connect(AC.destination); o.start(); g.gain.exponentialRampToValueAtTime(0.001, AC.currentTime+dur); o.stop(AC.currentTime+dur); }
function boom(){ sfx(50,0.7,'sawtooth',0.3); sfx(100,0.4,'triangle',0.25); }

let started=false, score=0, kills=0, hp=100, missiles=8, time=0;
let player={x:0, y:0, z:0, vx:0, vy:0, vz:0, pitch:0, yaw:0, roll:0, speed:1.5, onCarrier:true, launchT:0};
let camYaw=0, camPitch=0.3, isCamDragging=false, camDragX=0, camDragY=0;
let bullets=[], enemies=[], particles=[], clouds=[], missilesArr=[];
let joy={active:false, dx:0, dy:0};
let carrier={x:0, y:-200, z:0};

for(let i=0;i<40;i++) clouds.push({x:(Math.random()-0.5)*5000, y:200+Math.random()*600, z:(Math.random()-0.5)*5000, s:120+Math.random()*180});

function resetGame(){
  player.x=0; player.y=-50; player.z=0; player.vx=0; player.vy=0; player.vz=0;
  player.pitch=0; player.yaw=-Math.PI/2; player.roll=0; player.onCarrier=true; player.launchT=0;
  camYaw=player.yaw+Math.PI; camPitch=0.3;
  enemies=[]; bullets=[]; particles=[]; missilesArr=[];
  score=0; kills=0; hp=100; missiles=8;
  for(let i=0;i<8;i++) spawnEnemy();
  updateHUD();
}

function spawnEnemy(){
  let dist=1200+Math.random()*1500;
  let angle=Math.random()*Math.PI*2;
  enemies.push({
    x: player.x + Math.cos(angle)*dist,
    y: (Math.random()-0.5)*400,
    z: player.z + Math.sin(angle)*dist,
    vx: (Math.random()-0.5)*2, vy: (Math.random()-0.5)*1, vz: (Math.random()-0.5)*2,
    hp: 40, shootT: Math.random()*100, yaw: Math.random()*Math.PI*2
  });
}

function updateHUD(){
  document.getElementById('score').textContent=score;
  document.getElementById('kills').textContent=kills;
  document.getElementById('misCount').textContent=missiles;
  document.getElementById('hpFill').style.width=hp+'%';
}

function explosion(x,y,z,big=false){
  boom();
  for(let i=0;i<(big?40:20);i++){
    particles.push({x,y,z,vx:(Math.random()-0.5)*(big?8:4), vy:(Math.random()-0.5)*(big?8:4), vz:(Math.random()-0.5)*(big?8:4), life:30+Math.random()*20, max:50, c:['#ff6b00','#facc15','#fff'][Math.floor(Math.random()*3)], r:3+Math.random()*5});
  }
}

function shoot(){
  if(!started||player.onCarrier) return;
  sfx(900,0.1,'square',0.08);
  let fwdX=Math.cos(player.yaw)*Math.cos(player.pitch), fwdY=Math.sin(player.pitch), fwdZ=Math.sin(player.yaw)*Math.cos(player.pitch);
  bullets.push({x:player.x+fwdX*30, y:player.y+fwdY*30, z:player.z+fwdZ*30, vx:fwdX*18+player.vx, vy:fwdY*18+player.vy, vz:fwdZ*18+player.vz, life:80});
}

function shootMissile(){
  if(missiles<=0||!started||player.onCarrier) return; missiles--; updateHUD();
  sfx(250,0.4,'sawtooth',0.15);
  let fwdX=Math.cos(player.yaw)*Math.cos(player.pitch), fwdY=Math.sin(player.pitch), fwdZ=Math.sin(player.yaw)*Math.cos(player.pitch);
  missilesArr.push({x:player.x, y:player.y, z:player.z, vx:fwdX*10, vy:fwdY*10, vz:fwdZ*10, life:150, target:enemies[0]});
}

// Kontrol Sentuh Kamera 360 & Joystick
cv.addEventListener('touchstart', e=>{
  for(let t of e.changedTouches){
    if(t.clientX > W/2){ isCamDragging=true; camDragX=t.clientX; camDragY=t.clientY; }
  }
  initAudio();
},{passive:true});

cv.addEventListener('touchmove', e=>{
  for(let t of e.changedTouches){
    if(isCamDragging && t.clientX > W/2){
      camYaw += (t.clientX - camDragX)*0.008;
      camPitch = Math.max(-1.2, Math.min(1.2, camPitch - (t.clientY - camDragY)*0.008));
      camDragX=t.clientX; camDragY=t.clientY;
    }
  }
},{passive:true});

cv.addEventListener('touchend', e=>{ isCamDragging=false; });

// Mouse support untuk PC
let isMouseDown=false, mouseX=0, mouseY=0;
cv.addEventListener('mousedown', e=>{ if(e.clientX>W/2){ isMouseDown=true; mouseX=e.clientX; mouseY=e.clientY; initAudio(); } });
addEventListener('mousemove', e=>{
  if(isMouseDown){
    camYaw += (e.clientX - mouseX)*0.008;
    camPitch = Math.max(-1.2, Math.min(1.2, camPitch - (e.clientY - mouseY)*0.008));
    mouseX=e.clientX; mouseY=e.clientY;
  }
});
addEventListener('mouseup', ()=> isMouseDown=false);

let joyEl=document.getElementById('joy'), knob=document.getElementById('joyKnob');
joyEl.addEventListener('touchstart', e=>{ joy.active=true; }, {passive:true});
joyEl.addEventListener('touchmove', e=>{
  let r=joyEl.getBoundingClientRect(), t=e.changedTouches[0];
  let dx=(t.clientX-(r.left+r.width/2))/40, dy=(t.clientY-(r.top+r.height/2))/40;
  joy.dx=Math.max(-1,Math.min(1,dx)); joy.dy=Math.max(-1,Math.min(1,dy));
  knob.style.transform=`translate(${joy.dx*25-24}px, ${joy.dy*25-24}px)`;
},{passive:false});
joyEl.addEventListener('touchend', ()=>{ joy.active=false; joy.dx=0; joy.dy=0; knob.style.transform='translate(-50%,-50%)'; });

document.getElementById('fireBtn').addEventListener('click', shoot);
document.getElementById('missileBtn').addEventListener('click', shootMissile);
document.getElementById('camResetBtn').addEventListener('click', ()=>{ camYaw=player.yaw+Math.PI; camPitch=0.3; });
document.getElementById('startBtn').addEventListener('click', ()=>{
  initAudio(); started=true; resetGame();
  document.getElementById('startBtn').style.display='none';
  document.getElementById('centerLabel').style.display='none';
});

function update(){
  time++;
  if(started){
    if(player.onCarrier){
      player.launchT++;
      player.x=carrier.x; player.z=carrier.z + (player.launchT*4 - 100); player.y=carrier.y-10;
      if(player.launchT>60){ player.onCarrier=false; player.vy=-5; sfx(400,0.8,'sawtooth',0.12); }
    } else {
      let turn=joy.dx*0.03; player.yaw+=turn; player.roll=turn*12;
      let pitchInput=joy.dy*0.025; player.pitch=Math.max(-1.3, Math.min(1.3, player.pitch - pitchInput));
      
      let fwdX=Math.cos(player.yaw)*Math.cos(player.pitch), fwdY=Math.sin(player.pitch), fwdZ=Math.sin(player.yaw)*Math.cos(player.pitch);
      player.vx = fwdX * 3.5; player.vy = fwdY * 3.5; player.vz = fwdZ * 3.5;
      player.x += player.vx; player.y += player.vy; player.z += player.vz;

      // Kamera otomatis mengikuti jika tidak digeser manual
      if(!isCamDragging && !isMouseDown){
        camYaw += (player.yaw + Math.PI - camYaw)*0.1;
        camPitch += (0.3 - camPitch)*0.1;
      }
    }

    // Musuh Tanpa Batas (Spawn otomatis di sekitar player)
    if(enemies.length < 12 && Math.random()<0.08) spawnEnemy();

    enemies.forEach((e,i)=>{
      let dx=player.x-e.x, dy=player.y-e.y, dz=player.z-e.z, dist=Math.hypot(dx,dy,dz);
      let targetYaw=Math.atan2(dz,dx);
      e.yaw += (targetYaw - e.yaw)*0.05;
      e.x += Math.cos(e.yaw)*2.2; e.z += Math.sin(e.yaw)*2.2; e.y += (player.y - e.y)*0.01;

      if(dist < 500 && Math.random()<0.03){
        sfx(200,0.15,'square',0.05);
        hp -= 10; updateHUD();
        if(hp<=0) gameOver();
      }
      if(dist > 4000){ enemies.splice(i,1); }
    });

    bullets.forEach((b,i)=>{
      b.x+=b.vx; b.y+=b.vy; b.z+=b.vz; b.life--;
      if(b.life<0) bullets.splice(i,1);
      enemies.forEach((e,ei)=>{
        if(Math.hypot(b.x-e.x, b.y-e.y, b.z-e.z) < 60){
          e.hp-=20; bullets.splice(i,1);
          if(e.hp<=0){ explosion(e.x,e.y,e.z,true); enemies.splice(ei,1); score+=150; kills++; if(kills%5==0) missiles+=3; updateHUD(); }
        }
      });
    });

    missilesArr.forEach((m,i)=>{
      if(enemies.length>0){ let t=enemies[0]; let dx=t.x-m.x, dy=t.y-m.y, dz=t.z-m.z; let d=Math.hypot(dx,dy,dz); m.vx+=(dx/d)*0.8; m.vy+=(dy/d)*0.8; m.vz+=(dz/d)*0.8; }
      m.x+=m.vx; m.y+=m.vy; m.z+=m.vz; m.life--;
      enemies.forEach((e,ei)=>{
        if(Math.hypot(m.x-e.x, m.y-e.y, m.z-e.z)<80){ explosion(e.x,e.y,e.z,true); enemies.splice(ei,1); missilesArr.splice(i,1); score+=300; kills++; updateHUD(); }
      });
      if(m.life<0) missilesArr.splice(i,1);
    });

    // Update Radar
    let rd=document.getElementById('radarDot'); rd.innerHTML='';
    enemies.forEach(e=>{
      let dx=e.x-player.x, dz=e.z-player.z;
      let rx=50 + (dx/30), rz=50 + (dz/30);
      if(rx>=0 && rx<=100 && rz>=0 && rz<=100){
        let dot=document.createElement('div'); dot.className='rDot'; dot.style.left=rx+'%'; dot.style.top=rz+'%'; rd.appendChild(dot);
      }
    });
  }
  particles.forEach((p,i)=>{ p.x+=p.vx; p.y+=p.vy; p.z+=p.vz; p.life--; if(p.life<0) particles.splice(i,1); });
}

function project3D(x,y,z){
  let dx=x-player.x, dy=y-player.y, dz=z-player.z;
  let cosY=Math.cos(-camYaw), sinY=Math.sin(-camYaw);
  let x1=dx*cosY - dz*sinY, z1=dx*sinY + dz*cosY;
  let cosP=Math.cos(-camPitch), sinP=Math.sin(-camPitch);
  let y2=dy*cosP - z1*sinP, z2=dy*sinP + z1*cosP;
  if(z2 < 10) return null;
  let fov=W;
  let px=W/2 + (x1/z2)*fov, py=H/2 + (y2/z2)*fov;
  return {x:px, y:py, scale:fov/z2, depth:z2};
}

function draw(){
  let grad=ctx.createLinearGradient(0,0,0,H);
  grad.addColorStop(0,'#0284c7'); grad.addColorStop(0.5,'#7dd3fc'); grad.addColorStop(1,'#1e3a8a');
  ctx.fillStyle=grad; ctx.fillRect(0,0,W,H);

  // Matahari
  let sun=project3D(player.x+2000, player.y-3000, player.z+5000);
  if(sun){ ctx.fillStyle='rgba(255,255,200,0.9)'; ctx.beginPath(); ctx.arc(sun.x, sun.y, 40*sun.scale, 0, Math.PI*2); ctx.fill(); }

  // Awan 3D
  clouds.forEach(c=>{
    let p=project3D(c.x, c.y, c.z);
    if(p && p.scale>0){
      ctx.fillStyle='rgba(255,255,255,0.8)';
      ctx.beginPath(); ctx.arc(p.x, p.y, c.s*p.scale, 0, Math.PI*2); ctx.fill();
    }
  });

  // Lautan 3D di bawah
  let seaY = 200;
  let p1=project3D(-5000, seaY, -5000), p2=project3D(5000, seaY, -5000), p3=project3D(5000, seaY, 5000), p4=project3D(-5000, seaY, 5000);
  if(p1 && p2 && p3 && p4){
    ctx.fillStyle='#0e7490'; ctx.beginPath(); ctx.moveTo(p1.x,p1.y); ctx.lineTo(p2.x,p2.y); ctx.lineTo(p3.x,p3.y); ctx.lineTo(p4.x,p4.y); ctx.fill();
  }

  // Musuh 3D
  enemies.forEach(e=>{
    let p=project3D(e.x, e.y, e.z);
    if(p && p.scale>0){
      ctx.fillStyle='#dc2626'; ctx.beginPath(); ctx.arc(p.x, p.y, 15*p.scale, 0, Math.PI*2); ctx.fill();
      ctx.fillStyle='#fff'; ctx.font='bold 10px Arial'; ctx.fillText('✈️ MUSUH', p.x-25, p.y-20*p.scale);
    }
  });

  // Peluru & Partikel
  ctx.fillStyle='#fde047'; bullets.forEach(b=>{ let p=project3D(b.x,b.y,b.z); if(p) { ctx.beginPath(); ctx.arc(p.x,p.y,3*p.scale,0,Math.PI*2); ctx.fill(); } });
  particles.forEach(pt=>{ let p=project3D(pt.x,pt.y,pt.z); if(p){ ctx.fillStyle=pt.c; ctx.beginPath(); ctx.arc(p.x,p.y,pt.r*p.scale,0,Math.PI*2); ctx.fill(); } });

  // Pesawat Player (jika kamera tidak pas di dalam kokpit)
  let pp=project3D(player.x, player.y, player.z);
  if(pp && pp.scale > 0.05){
    ctx.save(); ctx.translate(pp.x, pp.y); ctx.rotate(player.roll);
    ctx.fillStyle='#2563eb'; ctx.beginPath(); ctx.moveTo(0,-20*pp.scale); ctx.lineTo(15*pp.scale, 10*pp.scale); ctx.lineTo(-15*pp.scale, 10*pp.scale); ctx.closePath(); ctx.fill();
    // Tanda Panah Penunjuk Target
    ctx.strokeStyle='#22ff88'; ctx.lineWidth=2; ctx.beginPath(); ctx.moveTo(0,-30*pp.scale); ctx.lineTo(-6,-20*pp.scale); ctx.lineTo(6,-20*pp.scale); ctx.closePath(); ctx.stroke();
    ctx.restore();
  }
}

function gameOver(){
  started=false; explosion(player.x,player.y,player.z,true);
  setTimeout(()=>{ alert(`💥 GAME OVER!\nScore: ${score} | Kills: ${kills}`); document.getElementById('startBtn').style.display='block'; }, 500);
}

function loop(){ update(); draw(); requestAnimationFrame(loop); }
loop();
</script>
</body>
</html>
