<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Interactive Living Room - A-Frame</title>
  <script src="https://aframe.io/releases/1.6.0/aframe.min.js"></script>
<style>body{margin:0} [hidden]{display:none!important} #panel{position:fixed;max-width:calc(100% - 32px);z-index:9999;top:8px;left:8px;color:white;background:#172b39;padding:8px;border-radius:8px}button{padding:10px} #status{font:14px sans-serif}</style>
</head>
<body>
<div id="panel">
 <span id="design">
  <button onclick="color('#B5473A')">Red Sofa</button>
  <button onclick="color('#2F5D7C')">Blue Sofa</button>
  <button onclick="setLayout('A')">Layout A</button>
  <button onclick="setLayout('B')">Layout B</button>
  <button onclick="wall('#E8DCC8')">Beige Wall</button>
  <button onclick="wall('#A8BBA2')">Green Wall</button>
  <button onclick="resetRoom()">Reset</button>
 </span>
 <button id="enter">Enter VR</button>
 <button id="exit" hidden>Exit VR</button>
 <button id="reset" hidden>Recenter</button>
 <span id="status"></span>
</div>
 <a-scene vr-mode-ui="enabled: false" background="color: #D9E8F0">
    <a-box position="0 -0.05 -2" width="5" height="0.1" depth="4" color="#D8C2A8"></a-box>
    <a-box id="backWall" position="0 1.5 -4" width="5" height="3" depth="0.1" color="#E8DCC8"></a-box>
    <a-box position="-2.5 1.5 -2" width="0.1" height="3" depth="4" color="#C5D0C9"></a-box>
    <a-box position="2.5 1.5 -2" width="0.1" height="3" depth="4" color="#C5D0C9"></a-box>
     <!-- Seating group: three-seat sofa, two tables and a floor lamp move together -->
  <a-entity id="seating" position="0 0 -3.4" rotation="0 0 0">
   <!-- Sofa: base, backrest and two arms -->
   <a-box class="sofaColor" position="0 0.27 0" width="2.1" height="0.24" depth="0.85" color="#B5473A"></a-box>
   <a-box class="sofaColor" position="0 0.69 -0.34" width="2.1" height="0.6" depth="0.18" color="#B5473A"></a-box>
   <a-box class="sofaColor" position="-0.98 0.49 0.03" width="0.16" height="0.22" depth="0.8" color="#B5473A"></a-box>
   <a-box class="sofaColor" position="0.98 0.49 0.03" width="0.16" height="0.22" depth="0.8" color="#B5473A"></a-box>
   <!-- Three seat cushions and three back cushions = three people -->
   <a-box class="sofaColor" position="-0.6 0.45 0.09" width="0.57" height="0.13" depth="0.64" color="#B5473A"></a-box>
   <a-box class="sofaColor" position="-0.6 0.77 -0.2" width="0.55" height="0.42" depth="0.13" color="#B5473A"></a-box>
   <a-box class="sofaColor" position="0 0.45 0.09" width="0.57" height="0.13" depth="0.64" color="#B5473A"></a-box>
   <a-box class="sofaColor" position="0 0.77 -0.2" width="0.55" height="0.42" depth="0.13" color="#B5473A"></a-box>
   <a-box class="sofaColor" position="0.6 0.45 0.09" width="0.57" height="0.13" depth="0.64" color="#B5473A"></a-box>
   <a-box class="sofaColor" position="0.6 0.77 -0.2" width="0.55" height="0.42" depth="0.13" color="#B5473A"></a-box>
   <!-- Sofa legs -->
   <a-box position="-0.95 0.08 -0.33" width="0.08" height="0.16" depth="0.08" color="#3B2A20"></a-box>
   <a-box position="-0.95 0.08 0.33" width="0.08" height="0.16" depth="0.08" color="#3B2A20"></a-box>
   <a-box position="0.95 0.08 -0.33" width="0.08" height="0.16" depth="0.08" color="#3B2A20"></a-box>
   <a-box position="0.95 0.08 0.33" width="0.08" height="0.16" depth="0.08" color="#3B2A20"></a-box>
   <!-- Coffee table -->
   <a-box position="0 0.4 0.95" width="1.0" height="0.06" depth="0.5" color="#8A5A36"></a-box>
   <a-box position="-0.43 0.185 0.76" width="0.06" height="0.37" depth="0.06" color="#3B2A20"></a-box>
   <a-box position="-0.43 0.185 1.14" width="0.06" height="0.37" depth="0.06" color="#3B2A20"></a-box>
   <a-box position="0.43 0.185 0.76" width="0.06" height="0.37" depth="0.06" color="#3B2A20"></a-box>
   <a-box position="0.43 0.185 1.14" width="0.06" height="0.37" depth="0.06" color="#3B2A20"></a-box>
   <!-- Side table -->
   <a-cylinder position="1.35 0.55 0" radius="0.23" height="0.05" color="#8A5A36"></a-cylinder>
   <a-cylinder position="1.35 0.27 0" radius="0.04" height="0.52" color="#3B2A20"></a-cylinder>
   <a-cylinder position="1.35 0.015 0" radius="0.17" height="0.03" color="#3B2A20"></a-cylinder>
   <!-- Floor lamp with a warm light -->
   <a-cylinder position="-1.35 0.02 0" radius="0.18" height="0.04" color="#3B2A20"></a-cylinder>
   <a-cylinder position="-1.35 0.72 0" radius="0.025" height="1.4" color="#3B2A20"></a-cylinder>
   <a-cone position="-1.35 1.53 0" radius-bottom="0.24" radius-top="0.14" height="0.3" color="#E9B96E" material="emissive: #F4C76B; emissiveIntensity: 0.35; side: double"></a-cone>
   <a-entity position="-1.35 1.4 0.05" light="type: point; color: #FFD9A0; intensity: 0.35; distance: 3.5; decay: 1"></a-entity>
  </a-entity>
  <!-- General room lighting -->
  <a-entity light="type: ambient; color: #FFFFFF; intensity: 0.68"></a-entity>
  <a-entity light="type: directional; color: #FFFFFF; intensity: 0.42" position="1 3 2"></a-entity>
 <a-camera id="view" position="0 1.6 0" look-controls="magicWindowTrackingEnabled: false" wasd-controls="acceleration: 18"></a-camera>
  </a-scene>
<script>
// Change the upholstery colour of every sofa part
function color(c){document.querySelectorAll(".sofaColor").forEach(e=>e.setAttribute("color",c));}
// Two layouts: A = sofa on the back wall, B = sofa turned 45 degrees towards the corner
const layouts={A:{position:"0 0 -3.4",rotation:"0 0 0"},B:{position:"-0.95 0 -2.75",rotation:"0 45 0"}};
function setLayout(name){
 const g=document.querySelector("#seating");
 g.setAttribute("position",layouts[name].position);
 g.setAttribute("rotation",layouts[name].rotation);
}
// Change the back wall finish
function wall(c){document.querySelector("#backWall").setAttribute("color",c);}
function resetRoom(){color("#B5473A");setLayout('A');wall("#E8DCC8");}
const scene=document.querySelector('a-scene'), view=document.querySelector('#view');
const enter=document.querySelector('#enter'), exit=document.querySelector('#exit'), reset=document.querySelector('#reset'), status=document.querySelector('#status');
scene.addEventListener('loaded',()=>{
 const T=AFRAME.THREE, renderer=scene.renderer, stereo=new T.StereoCamera();
 stereo.eyeSep=0.064; stereo.aspect=0.5;
 const original=renderer.render.bind(renderer), size=new T.Vector2();
 let active=false, saved, raw=null, reference=null;
 const euler=new T.Euler(), q=new T.Quaternion(), z=new T.Vector3(0,0,1), fix=new T.Quaternion(-Math.sqrt(.5),0,0,Math.sqrt(.5));
 const rad=T.MathUtils.degToRad;
 function orientation(e){
  if(e.alpha==null||e.beta==null||e.gamma==null)return;
  const angle=screen.orientation?.angle ?? window.orientation ?? 0;
  euler.set(rad(e.beta),rad(e.alpha),-rad(e.gamma),'YXZ');
  raw=new T.Quaternion().setFromEuler(euler).multiply(fix).multiply(q.setFromAxisAngle(z,-rad(angle)));
  if(!reference){reference=raw.clone();status.textContent='Tracking active';}
  view.object3D.quaternion.copy(saved.rotation).multiply(reference.clone().invert().multiply(raw));
 }
 // Render the same scene from two separated eye cameras.
 renderer.render=function(world,camera){
  if(!active || camera!==scene.camera)return original(world,camera);
  camera.updateMatrixWorld(true); stereo.update(camera);
  renderer.getSize(size); const w=Math.floor(size.x/2), h=size.y;
  renderer.setScissorTest(true);
  renderer.setViewport(0,0,w,h);renderer.setScissor(0,0,w,h);original(world,stereo.cameraL);
  renderer.setViewport(w,0,size.x-w,h);renderer.setScissor(w,0,size.x-w,h);original(world,stereo.cameraR);
  renderer.setScissorTest(false);renderer.setViewport(0,0,size.x,h);
 };
 enter.onclick=async()=>{
  if(!window.isSecureContext){status.textContent='Use HTTPS for sensors';return;}
  if(!window.DeviceOrientationEvent){status.textContent='Orientation unavailable';return;}
  try{if(typeof DeviceOrientationEvent.requestPermission==='function' && await DeviceOrientationEvent.requestPermission()!=='granted'){status.textContent='Permission denied';return;}}catch(e){status.textContent='Sensor permission failed';return;}
  saved={rotation:view.object3D.quaternion.clone()}; reference=null;raw=null;
  view.setAttribute('look-controls','enabled',false);view.setAttribute('wasd-controls','enabled',false);
  active=true;document.querySelector("#design").hidden=true;enter.hidden=true;exit.hidden=false;reset.hidden=false;status.textContent='Waiting for sensor data; hold phone horizontally';
  window.addEventListener('deviceorientation',orientation);
 };
 reset.onclick=()=>{if(raw)reference=raw.clone();};
 exit.onclick=()=>{active=false;window.removeEventListener('deviceorientation',orientation);view.object3D.quaternion.copy(saved.rotation);view.setAttribute('look-controls','enabled',true);view.setAttribute('wasd-controls','enabled',true);document.querySelector("#design").hidden=false;enter.hidden=false;exit.hidden=true;reset.hidden=true;status.textContent='Normal view';};
});
</script>
</body>
</html>
