<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Embovascular | AI Vascular Intelligence</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<style>

body{
margin:0;
font-family:Arial;
background:#0a0f1f;
color:white;
}

nav{
display:flex;
justify-content:space-between;
padding:18px 40px;
background:#020617;
position:sticky;
top:0;
z-index:10;
}

nav a{
color:white;
text-decoration:none;
margin-left:20px;
font-weight:bold;
}

.logo{
font-size:22px;
font-weight:bold;
color:#0ea5e9;
}

.hero{
height:90vh;
display:flex;
align-items:center;
justify-content:space-between;
padding:0 60px;
background:linear-gradient(135deg,#1e3a8a,#0284c7);
}

.hero h1{
font-size:64px;
margin:0;
}

.hero p{
max-width:400px;
}

section{
padding:70px 60px;
max-width:1200px;
margin:auto;
}

.cards{
display:flex;
flex-wrap:wrap;
gap:25px;
}

.card{
background:#111827;
padding:25px;
border-radius:10px;
flex:1;
min-width:260px;
}

.metric{
font-size:40px;
color:#0ea5e9;
}

.dashboard{
display:none;
background:#020617;
padding:25px;
border-radius:10px;
margin-top:20px;
}

input,textarea{
width:100%;
padding:10px;
margin-top:10px;
border:none;
border-radius:6px;
}

button{
padding:12px;
margin-top:10px;
background:#0ea5e9;
border:none;
border-radius:6px;
color:white;
cursor:pointer;
}

canvas{
width:400px;
height:400px;
}

footer{
text-align:center;
padding:30px;
background:#020617;
margin-top:40px;
}

</style>
</head>

<body>

<nav>

<div class="logo">Embovascular</div>

<div>
<a href="#tech">Technology</a>
<a href="#ai">AI Platform</a>
<a href="#research">Research</a>
<a href="#doctor">Doctor Portal</a>
<a href="#investors">Investors</a>
</div>

</nav>

<div class="hero">

<div>

<h1>Vascular Intelligence</h1>

<p>
Embovascular develops artificial intelligence systems
for detection and treatment of vascular disease.
</p>

<p>Established 2024</p>

</div>

<canvas id="heartCanvas"></canvas>

</div>

<section id="tech">

<h2>Technology Platform</h2>

<div class="cards">

<div class="card">
<h3>AI Diagnostics</h3>
<p>Deep learning detection of embolic events.</p>
</div>

<div class="card">
<h3>Robotic Intervention</h3>
<p>Next generation catheter robotics.</p>
</div>

<div class="card">
<h3>Imaging Intelligence</h3>
<p>AI powered vascular imaging systems.</p>
</div>

</div>

</section>

<section id="ai">

<h2>AI Diagnostic Dashboard</h2>

<textarea id="symptoms" placeholder="Enter symptoms"></textarea>

<button onclick="runAI()">Run AI Analysis</button>

<p id="aiResult"></p>

</section>

<section id="research">

<h2>Research Publications</h2>

<div id="papers"></div>

</section>

<section id="doctor">

<h2>Doctor Portal</h2>

<input id="user" placeholder="Username">

<input id="pass" type="password" placeholder="Password">

<button onclick="login()">Login</button>

<div class="dashboard" id="dash">

<h3>Patient Case Submission</h3>

<input placeholder="Patient ID">

<textarea placeholder="Clinical notes"></textarea>

<button>Submit Case</button>

</div>

</section>

<section id="investors">

<h2>Investor Overview</h2>

<div class="cards">

<div class="card">

<div class="metric">$70B</div>

<p>Global vascular diagnostics market</p>

</div>

<div class="card">

<div class="metric">4</div>

<p>AI diagnostic models</p>

</div>

<div class="card">

<div class="metric">12+</div>

<p>research collaborations</p>

</div>

</div>

</section>

<footer>

<p>© 2024 Embovascular</p>

</footer>

<script>

/* 3D HEART MODEL */

const scene=new THREE.Scene()

const camera=new THREE.PerspectiveCamera(75,1,0.1,1000)

const renderer=new THREE.WebGLRenderer({
canvas:document.getElementById("heartCanvas"),
alpha:true
})

renderer.setSize(400,400)

const geometry=new THREE.SphereGeometry(1.5,32,32)

const material=new THREE.MeshBasicMaterial({
color:0xff0000,
wireframe:true
})

const heart=new THREE.Mesh(geometry,material)

scene.add(heart)

camera.position.z=4

function animate(){

requestAnimationFrame(animate)

heart.rotation.y+=0.01

renderer.render(scene,camera)

}

animate()

/* AI ANALYSIS */

function runAI(){

let text=document.getElementById("symptoms").value.toLowerCase()

let score=0

if(text.includes("chest")) score+=3
if(text.includes("breath")) score+=3
if(text.includes("numb")) score+=4
if(text.includes("speech")) score+=4

let result="Low vascular risk"

if(score>6)
result="High vascular risk detected"

document.getElementById("aiResult").innerText=result

}

/* RESEARCH DATABASE */

const papers=[

"AI Stroke Detection 2026",
"Pulmonary Embolism Imaging 2025",
"Robotic Catheter Navigation 2026"

]

const container=document.getElementById("papers")

papers.forEach(p=>{
container.innerHTML+=`<div class="card">${p}</div>`
})

/* LOGIN */

function login(){

let u=document.getElementById("user").value
let p=document.getElementById("pass").value

if(u==="doctor" && p==="vascular"){

document.getElementById("dash").style.display="block"

}

else{

alert("Invalid login")

}

}

</script>

</body>
</html>
