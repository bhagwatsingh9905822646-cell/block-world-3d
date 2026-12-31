<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Block World 3D</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#8ec9ef;font-family:system-ui,Arial;color:white}
canvas{display:block;width:100%;height:100%;touch-action:none}
#hud{position:fixed;inset:10px 10px auto 10px;display:flex;justify-content:space-between;gap:8px;pointer-events:none;text-shadow:0 2px 3px #222}
.panel{background:#101820aa;border:1px solid #ffffff55;border-radius:12px;padding:8px 11px;font-size:13px}
#help{position:fixed;left:10px;top:58px;max-width:230px}
#cross{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);font-size:25px;text-shadow:0 1px 3px #000;pointer-events:none}
#controls{position:fixed;bottom:14px;left:12px;right:12px;display:flex;justify-content:space-between;align-items:end;pointer-events:none}
.pad,.actions{display:grid;gap:6px;pointer-events:auto}
.pad{grid-template-columns:repeat(3,48px);grid-template-rows:repeat(2,46px)}
.actions{grid-template-columns:repeat(2,64px)}
button{border:1px solid #ffffff88;background:#17212ddd;color:white;border-radius:12px;font-weight:700;font-size:14px;min-height:44px;touch-action:none}
button:active{background:#467ca8}
#tip{position:fixed;bottom:122px;left:50%;transform:translateX(-50%);white-space:nowrap}
@media(min-width:800px){#controls{opacity:.8}.pad button,.actions button{min-width:54px}}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud"><div class="panel"><b>BLOCK WORLD 3D</b><br><span id="stats">Loading world...</span></div><div class="panel">Block: <span id="blockname">Grass</span></div></div>
<div id="help" class="panel">Explore your tiny 3D world!<br>PC: WASD move · mouse look · Space jump<br>Tap the screen to look around on mobile.</div>
<div id="cross">+</div><div id="tip" class="panel">Tap BREAK or PLACE to edit the world</div>
<div id="controls">
 <div class="pad">
  <button data-key="w" style="grid-column:2">▲</button>
  <button data-key="a">◀</button><button data-key="s">▼</button><button data-key="d">▶</button>
 </div>
 <div class="actions"><button id="jump">JUMP</button><button id="break">BREAK</button><button id="place">PLACE</button><button id="cycle">NEXT BLOCK</button></div>
</div>
<script>
(()=>{
const c=document.getElementById('game'),ctx=c.getContext('2d');
let W=innerWidth,H=innerHeight, yaw=.7,pitch=-.18,px=0,pz=5,py=1.65,vy=0,ground=true;
function resize(){W=innerWidth;H=innerHeight;c.width=Math.floor(W*devicePixelRatio);c.height=Math.floor(H*devicePixelRatio);ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0)}
addEventListener('resize',resize);resize();
const blocks=[{n:'Grass',top:'#62b94b',side:'#43883b'},{n:'Dirt',top:'#9b6a43',side:'#765033'},{n:'Stone',top:'#aab2b8',side:'#737d85'},{n:'Wood',top:'#bd8a50',side:'#80542e'},{n:'Water',top:'#48b9e9',side:'#2688c2'}];
let selected=0,world=new Map();
const key=(x,y,z)=>`${x},${y},${z}`;
function put(x,y,z,t){world.set(key(x,y,z),t)}
for(let x=-9;x<=9;x++)for(let z=-9;z<=9;z++){let h=(Math.sin(x*.55)+Math.cos(z*.48))*0.45;let top=Math.round(h);for(let y=-2;y<=top;y++)put(x,y,z,y===top?0:(y>-1?1:2))}
for(let x=-5;x<=5;x+=5)for(let z=-4;z<=4;z+=5){put(x,1,z,3);put(x,2,z,3);put(x,3,z,3);put(x+1,1,z,3);put(x+1,2,z,3)}
let keys={};addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;if(e.key===' ')e.preventDefault()});addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
document.querySelectorAll('[data-key]').forEach(b=>{let k=b.dataset.key;b.onpointerdown=e=>{e.preventDefault();keys[k]=true};['pointerup','pointercancel','pointerleave'].forEach(v=>b.addEventListener(v,()=>keys[k]=false))});
let dragging=false,lastX=0,lastY=0;
c.addEventListener('pointerdown',e=>{if(e.pointerType==='mouse'){c.requestPointerLock?.();dragging=true}else{dragging=true;lastX=e.clientX;lastY=e.clientY}});
addEventListener('pointerup',()=>dragging=false);
addEventListener('mousemove',e=>{if(document.pointerLockElement===c){yaw-=e.movementX*.003;pitch=Math.max(-1.1,Math.min(.8,pitch-e.movementY*.003))}else if(dragging&&e.pointerType==='mouse'){yaw-=e.movementX*.003;pitch=Math.max(-1.1,Math.min(.8,pitch-e.movementY*.003))}});
c.addEventListener('pointermove',e=>{if(dragging&&e.pointerType!=='mouse'){yaw-=(e.clientX-lastX)*.006;pitch=Math.max(-1.1,Math.min(.8,pitch-(e.clientY-lastY)*.006));lastX=e.clientX;lastY=e.clientY}});
function floorAt(x,z){let h=-2;for(let y=4;y>=-2;y--)if(world.has(key(Math.round(x),y,Math.round(z)))){h=y;break}return h+1}
function target(){let dx=-Math.sin(yaw)*Math.cos(pitch),dy=Math.sin(pitch),dz=-Math.cos(yaw)*Math.cos(pitch);for(let d=.5;d<6;d+=.25){let x=Math.round(px+dx*d),y=Math.round(py+dy*d),z=Math.round(pz+dz*d);if(world.has(key(x,y,z)))return {x,y,z,dx,dy,dz}}return null}
function edit(add){let t=target();if(!t)return;if(add){let d=Math.max(1,Math.round(3));let x=Math.round(px+t.dx*d),y=Math.round(py+t.dy*d),z=Math.round(pz+t.dz*d);if(Math.abs(x-px)<1.2&&Math.abs(z-pz)<1.2&&Math.abs(y-py)<2)return;put(x,y,z,selected)}else world.delete(key(t.x,t.y,t.z))}
document.getElementById('break').onclick=()=>edit(false);
document.getElementById('place').onclick=()=>edit(true);
document.getElementById('cycle').onclick=()=>{selected=(selected+1)%blocks.length;document.getElementById('blockname').textContent=blocks[selected].n};
document.getElementById('jump').onpointerdown=()=>{if(ground){vy=5.5;ground=false}};
function project(v){let dx=v[0]-px,dy=v[1]-py,dz=v[2]-pz;let cy=Math.cos(yaw),sy=Math.sin(yaw),cp=Math.cos(pitch),sp=Math.sin(pitch);let xx=dx*cy-dz*sy, zz=dx*sy+dz*cy, yy=dy*cp-zz*sp;zz=zz*cp+dy*sp;if(zz<.15)return null;let f=Math.min(W,H)*.82;return [W/2+xx*f/zz,H*.51-yy*f/zz,zz]}
const faces=[[0,1,2,3,'top'],[4,5,6,7,'side'],[0,1,5,4,'side'],[1,2,6,5,'side'],[2,3,7,6,'side'],[3,0,4,7,'side']];
function draw(){
 ctx.clearRect(0,0,W,H);let sky=ctx.createLinearGradient(0,0,0,H);sky.addColorStop(0,'#79bce9');sky.addColorStop(.62,'#d6efff');sky.addColorStop(.63,'#83b95a');sky.addColorStop(1,'#44783d');ctx.fillStyle=sky;ctx.fillRect(0,0,W,H);
 let list=[];for(let [k,t] of world){let [x,y,z]=k.split(',').map(Number);if(Math.hypot(x-px,z-pz)>15)continue;let corners=[[x-.5,y+.5,z-.5],[x+.5,y+.5,z-.5],[x+.5,y+.5,z+.5],[x-.5,y+.5,z+.5],[x-.5,y-.5,z-.5],[x+.5,y-.5,z-.5],[x+.5,y-.5,z+.5],[x-.5,y-.5,z+.5]];let ps=corners.map(project);if(ps.some(p=>!p))continue;let depth=ps.reduce((a,p)=>a+p[2],0)/8;list.push({ps,t,depth})}
 list.sort((a,b)=>b.depth-a.depth);
 for(let o of list){for(let face of faces){let pts=face.slice(0,4).map(i=>o.ps[i]);let center=pts.reduce((a,p)=>a+p[2],0)/4;let normal=face[4];ctx.beginPath();ctx.moveTo(pts[0][0],pts[0][1]);for(let p of pts.slice(1))ctx.lineTo(p[0],p[1]);ctx.closePath();ctx.fillStyle=normal==='top'?blocks[o.t].top:blocks[o.t].side;ctx.fill();ctx.strokeStyle='#20332344';ctx.lineWidth=.7;ctx.stroke()}}
 // simple distant sun
 ctx.fillStyle='#fff2b2';ctx.beginPath();ctx.arc(W*.82,H*.17,28,0,Math.PI*2);ctx.fill();
 document.getElementById('stats').textContent=`Blocks ${world.size} · X ${Math.round(px)} Z ${Math.round(pz)}`;
}
let last=performance.now();
function loop(now){let dt=Math.min(.04,(now-last)/1000);last=now;
 let forward=(keys.w?1:0)-(keys.s?1:0),strafe=(keys.d?1:0)-(keys.a?1:0),speed=4;
 px+=(-Math.sin(yaw)*forward+Math.cos(yaw)*strafe)*speed*dt;pz+=(-Math.cos(yaw)*forward-Math.sin(yaw)*strafe)*speed*dt;
 vy-=14*dt;py+=vy*dt;let floor=floorAt(px,pz)+1.65;if(py<floor){py=floor;vy=0;ground=true}
 draw();requestAnimationFrame(loop)}
requestAnimationFrame(loop);
})();
</script>
</body></html>
