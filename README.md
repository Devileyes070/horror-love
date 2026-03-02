<!DOCTYPE html>
<html>
<head>
<title>For Rasmalai 💖</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body{
margin:0;
background:black;
color:white;
text-align:center;
font-family:cursive;
overflow:hidden;
}

#start{
position:absolute;
top:40%;
width:100%;
}

button{
padding:15px 35px;
font-size:20px;
border:none;
border-radius:30px;
background:pink;
cursor:pointer;
}

#letter{
display:none;
position:absolute;
top:20%;
width:100%;
padding:20px;
}

#clock{
position:absolute;
top:10px;
right:20px;
font-size:16px;
color:pink;
}

/* HEARTS */
.heart{
position:absolute;
color:pink;
font-size:20px;
animation: float 5s linear infinite;
}

@keyframes float{
0%{transform:translateY(100vh);opacity:1;}
100%{transform:translateY(-10vh);opacity:0;}
}

/* HORROR GHOST */
#ghost{
position:fixed;
top:50%;
left:50%;
transform:translate(-50%,-50%) scale(0);
font-size:200px;
z-index:999;
animation: zoom 0.4s forwards;
}

@keyframes zoom{
0%{transform:translate(-50%,-50%) scale(0);}
100%{transform:translate(-50%,-50%) scale(1.2);}
}

/* SCREEN SHAKE */
.shake{
animation: shakeScreen 0.2s infinite;
}

@keyframes shakeScreen{
0%{transform:translate(5px,5px);}
25%{transform:translate(-5px,-5px);}
50%{transform:translate(5px,-5px);}
75%{transform:translate(-5px,5px);}
100%{transform:translate(5px,5px);}
}

/* FLASH EFFECT */
.flash{
animation: flash 0.1s alternate infinite;
}

@keyframes flash{
from{background:black;}
to{background:red;}
}

</style>
</head>

<body>

<div id="clock"></div>

<div id="start">
<h1>Hey Rasmalai 😘</h1>
<p>Someone shy (Oi 👀) wants to say something...</p>
<button onclick="startLove()">Open 💌</button>
</div>

<div id="letter">
<h2>My Sweet Rasmalai 💕</h2>
<p>
Oi… every time you call me "Oi"<br>
my heart secretly smiles ❤️<br><br>

From the first day till now,<br>
you became my calm, my chaos, my happiness.<br><br>

On 18 September — our special day 💞<br><br>

Will you stay with your shy Oi forever? 💍✨
</p>
</div>

<audio id="music" loop>
<source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" type="audio/mp3">
</audio>

<script>
function startLove(){
document.getElementById("start").style.display="none";
document.getElementById("letter").style.display="block";
document.getElementById("music").play();
startHearts();
setTimeout(showHorror,7000);
}

function showHorror(){

// Stop romantic music
document.getElementById("music").pause();

// Add ghost face
let ghost=document.createElement("div");
ghost.id="ghost";
ghost.innerHTML="👹";
document.body.appendChild(ghost);

// Add scream sound
let scream=new Audio("https://www.soundjay.com/human/sounds/scream-01.mp3");
scream.play();

// Screen shake
document.body.classList.add("shake");

// Flash red
document.body.classList.add("flash");

// Phone vibration (works on mobile)
if(navigator.vibrate){
navigator.vibrate([500,200,500,200,1000]);
}

// Remove after 4 seconds
setTimeout(()=>{
ghost.remove();
document.body.classList.remove("shake");
document.body.classList.remove("flash");
alert("HAHA 😈 Just kidding Rasmalai 💖");
},4000);
}

function startHearts(){
setInterval(()=>{
let heart=document.createElement("div");
heart.className="heart";
heart.style.left=Math.random()*100+"vw";
heart.innerHTML="💖";
document.body.appendChild(heart);
setTimeout(()=>heart.remove(),5000);
},300);
}

function updateClock(){
let now=new Date();
document.getElementById("clock").innerHTML=
now.toLocaleTimeString();
}
setInterval(updateClock,1000);
updateClock();

</script>

</body>
</html>
