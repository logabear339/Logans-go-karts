<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Go-Kart Shooter</title>
<style>
  body { margin:0; overflow:hidden; background:#3a3; }
  canvas { display:block; margin:auto; background:#5c5; }
</style>
</head>
<body>
<canvas id="game" width="800" height="600"></canvas>
<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const keys = {};
document.addEventListener("keydown", e => keys[e.code] = true);
document.addEventListener("keyup", e => keys[e.code] = false);

let player = {x:400, y:500, w:40, h:60, speed:5, color:"red"};
let bullets = [];
let enemies = [];
let particles = [];
let powerups = [];
let power = null;
let powerTimer = 0;
let shootTimer = 0;

// Spawn initial enemies
for(let i=0;i<4;i++){
  enemies.push({x:Math.random()*760, y:Math.random()*200+50, w:40, h:60, color:"blue", speed:2});
}

function drawKart(kart){
  ctx.fillStyle = kart.color;
  ctx.fillRect(kart.x, kart.y, kart.w, kart.h);
  // wheels
  ctx.fillStyle = "black";
  ctx.beginPath();
  ctx.arc(kart.x+8, kart.y+8, 6, 0, Math.PI*2);
  ctx.arc(kart.x+kart.w-8, kart.y+8, 6, 0, Math.PI*2);
  ctx.arc(kart.x+8, kart.y+kart.h-8, 6, 0, Math.PI*2);
  ctx.arc(kart.x+kart.w-8, kart.y+kart.h-8, 6, 0, Math.PI*2);
  ctx.fill();
  // driver head
  ctx.fillStyle = "yellow";
  ctx.beginPath();
  ctx.arc(kart.x+kart.w/2, kart.y+10, 6, 0, Math.PI*2);
  ctx.fill();
}

function loop(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  // === Input ===
  if(keys.ArrowUp) player.y -= player.speed;
  if(keys.ArrowDown) player.y += player.speed;
  if(keys.ArrowLeft) player.x -= player.speed;
  if(keys.ArrowRight) player.x += player.speed;

  // === Shooting ===
  shootTimer--;
  if(keys.Space && shootTimer<=0){
    bullets.push({x:player.x+player.w/2, y:player.y, r:6});
    shootTimer = 5; // rapid fire
  }

  // === Bullets ===
  for(let i=bullets.length-1;i>=0;i--){
    let b = bullets[i];
    b.y -= 10;
    // flame + smoke
    particles.push({x:b.x, y:b.y, r:8, c:"orange", life:10});
    particles.push({x:b.x+Math.random()*4-2, y:b.y+4, r:10, c:"rgba(100,100,100,0.5)", life:20});
    if(b.y<0) bullets.splice(i,1);
  }

  // === Particles ===
  for(let i=particles.length-1;i>=0;i--){
    let p = particles[i];
    ctx.fillStyle = p.c;
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r, 0, Math.PI*2);
    ctx.fill();
    p.r *= 0.9;
    p.life--;
    if(p.life<=0) particles.splice(i,1);
  }

  // === Enemies follow player ===
  for(let e of enemies){
    let dx = player.x - e.x;
    let dy = player.y - e.y;
    let dist = Math.hypot(dx,dy);
    if(dist>0){
      e.x += dx/dist * e.speed;
      e.y += dy/dist * e.speed;
    }
    drawKart(e);
  }

  // === Bullets hit enemies ===
  for(let i=bullets.length-1;i>=0;i--){
    let b = bullets[i];
    for(let j=enemies.length-1;j>=0;j--){
      let e = enemies[j];
      if(b.x>e.x && b.x<e.x+e.w && b.y>e.y && b.y<e.y+e.h){
        enemies.splice(j,1);
        bullets.splice(i,1);
        // 75% drop chance
        if(Math.random()<0.75){
          powerups.push({x:e.x+e.w/2, y:e.y+e.h/2, type:Math.random()<0.5?"speed":"invisible"});
        }
        break;
      }
    }
  }

  // === Power-up spawn pickup ===
  for(let i=powerups.length-1;i>=0;i--){
    let p = powerups[i];
    ctx.fillStyle = p.type=="speed"?"red":"yellow";
    ctx.beginPath();
    ctx.arc(p.x,p.y,15,0,Math.PI*2);
    ctx.fill();
    if(player.x<p.x+15 && player.x+player.w>p.x-15 &&
       player.y<p.y+15 && player.y+player.h>p.y-15){
      power = p.type;
      powerTimer = 600;
      powerups.splice(i,1);
    }
  }

  // === Power-up effects ===
  if(power){
    powerTimer--;
    if(power=="speed") player.speed = 8;
    if(power=="invisible"){
      ctx.globalAlpha = 0.3;
    }
    if(powerTimer<=0){
      power = null;
      player.speed = 5;
      ctx.globalAlpha = 1;
    }
  }

  // === Draw player ===
  drawKart(player);
  ctx.globalAlpha = 1;

  // === HUD ===
  ctx.fillStyle="white";
  ctx.font="20px sans-serif";
  ctx.fillText("Power-up: "+(power?power:"none"), 10, 25);

  requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
