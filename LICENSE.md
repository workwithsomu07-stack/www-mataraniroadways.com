<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fancy 3D Truck Website</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r152/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.152.0/examples/js/controls/OrbitControls.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.152.0/examples/js/loaders/GLTFLoader.js"></script>
<style>
* {margin:0; padding:0; box-sizing:border-box; font-family: 'Roboto', sans-serif;}
body {background: linear-gradient(135deg, #f9f9f9, #d0e6f7); color: #333; overflow-x:hidden;}
header {height:100vh; display:flex; flex-direction:column; justify-content:center; align-items:center; text-align:center;}
h1 {font-size:3rem; color:#1f4068; margin-bottom:1rem; opacity:0; transform:translateY(-50px);}
p {font-size:1.2rem; color:#555; max-width:600px; margin-bottom:20px; opacity:0; transform:translateY(50px);}
section {padding:100px 20px; text-align:center; opacity:0; transform:translateY(50px);}
.btn {background:#ff6b6b; color:#fff; padding:15px 30px; border:none; border-radius:8px; cursor:pointer; font-weight:bold; transition:0.3s;}
.btn:hover {background:#ff4757;}
#truck-container {width:100%; height:500px; margin-bottom:50px;}
</style>
</head>
<body>

<header>
<h1>Welcome to Our Transport Services</h1>
<p>Interactive 3D truck experience with fancy animations and colorful design. Contact us at workwithsomu07@gmail.com or 6204816883</p>
<button class="btn">Contact Us</button>
</header>

<section id="about">
<h2>About Us</h2>
<p>We provide the best logistics and transportation solutions in Dhanbad and nearby regions. Fast, reliable, and professional service.</p>
</section>

<section id="services">
<h2>Our Services</h2>
<p>Transportation, Logistics, Warehousing, and more. Interactive 3D experience to showcase our fleet.</p>
</section>

<section id="contact">
<h2>Contact</h2>
<p>Email: workwithsomu07@gmail.com | Phone: 6204816883 | Address: Kanko near HP petrolpump, near Katras to Rajganj Road, Dhanbad, Jharkhand</p>
</section>

<div id="truck-container"></div>

<script>
const scene = new THREE.Scene();
scene.background = new THREE.Color(0xd0e6f7);

const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
camera.position.set(0,2,5);

const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth, 500);
document.getElementById('truck-container').appendChild(renderer.domElement);

const controls = new THREE.OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.dampingFactor = 0.05;
controls.enablePan = false;
controls.minDistance = 3;
controls.maxDistance = 10;

const light = new THREE.DirectionalLight(0xffffff,1);
light.position.set(5,10,7.5);
scene.add(light);
scene.add(new THREE.AmbientLight(0xffffff,0.5));

// Load realistic GLTF truck model
const loader = new THREE.GLTFLoader();
loader.load('truck_model/scene.gltf', function (gltf) {
    scene.add(gltf.scene);
    gltf.scene.scale.set(0.5, 0.5, 0.5);
}, undefined, function (error) {
    console.error(error);
});

gsap.utils.toArray('header h1, header p, section').forEach(el => {
    gsap.from(el, {duration:1, y:50, opacity:0, ease:'power2.out', scrollTrigger:{trigger:el, start:'top 80%'}});
});

const btn = document.querySelector('.btn');
btn.addEventListener('mouseenter', ()=>{ gsap.to(btn, {scale:1.1, duration:0.3}); });
btn.addEventListener('mouseleave', ()=>{ gsap.to(btn, {scale:1, duration:0.3}); });

function animate(){
    requestAnimationFrame(animate);
    controls.update();
    renderer.render(scene, camera);
}
animate();

window.addEventListener('resize',()=>{
    camera.aspect = window.innerWidth / 500;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth,500);
});
</script>

</body>
</html>
