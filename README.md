

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday ❤️</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Georgia,serif;
}

body{
background:linear-gradient(to bottom,#05070d,#111827);
height:100vh;
overflow:hidden;
display:flex;
justify-content:center;
align-items:center;
color:white;
}

/* Stars */

.star{
position:absolute;
width:2px;
height:2px;
background:white;
border-radius:50%;
animation:twinkle 3s infinite;
}

@keyframes twinkle{
50%{opacity:.2;}
}

/* Door */

#door{
width:180px;
height:320px;
background:linear-gradient(#8b5a2b,#5c3317);
border:8px solid #3d220f;
border-radius:8px;
cursor:pointer;
position:relative;
transition:1.5s;
transform-origin:left;
box-shadow:0 0 30px rgba(0,0,0,.6);
}

#door::before{
content:"";
position:absolute;
right:20px;
top:50%;
width:12px;
height:12px;
background:gold;
border-radius:50%;
}

#container{
text-align:center;
}

#tap{
margin-top:20px;
font-size:18px;
opacity:.8;
animation:fade 2s infinite;
}

@keyframes fade{
50%{opacity:.3;}
}

#message{
display:none;
max-width:330px;
font-size:20px;
line-height:1.8;
animation:appear 2s;
}

@keyframes appear{
from{
opacity:0;
transform:translateY(20px);
}
to{
opacity:1;
transform:translateY(0);
}
}

button{
margin-top:30px;
padding:15px 35px;
font-size:18px;
border:none;
border-radius:30px;
background:#ff4d88;
color:white;
cursor:pointer;
}

button:hover{
transform:scale(1.05);
}

</style>

</head>
<body>

<div id="container">

<div id="door" onclick="openDoor()"></div>

<div id="tap">✨ Tap the door ✨</div>

<div id="message">

<h2>My baby... ❤️</h2>

<br>

Your birthdays may not have felt special to you...

<br><br>

But they've always been the day I waited for with the biggest smile.

<br><br>

I know distance stole so many birthdays from us...

But today...

I wanted to give you everything my heart has been saving.

<br><br>

<b>Happy Birthday, my kichi kichi baby.</b>

<br><br>

Come in...

There's something waiting for you. ❤️

<br>

<button onclick="nextPage()">
Open My Heart →
</button>

</div>

</div>

<script>

//stars

for(let i=0;i<120;i++){

let s=document.createElement("div");

s.className="star";

s.style.left=Math.random()*100+"vw";

s.style.top=Math.random()*100+"vh";

s.style.animationDelay=Math.random()*3+"s";

document.body.appendChild(s);

}

function openDoor(){

document.getElementById("door").style.transform="perspective(800px) rotateY(-105deg)";

document.getElementById("tap").style.display="none";

setTimeout(()=>{

document.getElementById("door").style.display="none";

document.getElementById("message").style.display="block";

},1200);

}

function nextPage(){

alert("Chapter 1 - My Little Vaava ❤️ (We'll build this next)");

}

</script>

</body>
</html>
