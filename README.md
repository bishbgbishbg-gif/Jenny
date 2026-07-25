<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>I'm Sorry Jenny ❤️</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Arial',sans-serif;
}

body{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#ffd6e7,#fff0f8,#ffe4ef);
overflow:hidden;
}

.card{
background:white;
width:90%;
max-width:420px;
padding:35px;
border-radius:30px;
text-align:center;
box-shadow:0 15px 40px rgba(255,105,180,.25);
animation:fade .8s;
}

@keyframes fade{
from{opacity:0;transform:translateY(30px);}
to{opacity:1;transform:translateY(0);}
}

h1{
color:#ff4d94;
margin-bottom:15px;
}

p{
font-size:18px;
line-height:1.6;
color:#555;
margin-bottom:30px;
}

button{
padding:14px 28px;
border:none;
border-radius:30px;
font-size:18px;
cursor:pointer;
margin:10px;
transition:.25s;
}

.yes{
background:#ff4d94;
color:white;
}

.no{
background:#ddd;
position:absolute;
}

.buttons{
position:relative;
height:80px;
}

#bear{
font-size:70px;
margin-bottom:10px;
animation:bounce 2s infinite;
}

@keyframes bounce{
50%{transform:translateY(-10px);}
}

#heart{
font-size:80px;
animation:beat 1s infinite;
}

@keyframes beat{
50%{transform:scale(1.2);}
}
</style>

</head>
<body>

<div class="card" id="card">

<div id="page1">

<div id="bear">🧸</div>

<h1>I'm Sorry, Jenny... 🥺</h1>

<p>
I know I hurt you.<br>
I'm really sorry.<br>
You mean so much to me. ❤️
</p>

<h2>Will you forgive me?</h2>

<div class="buttons">

<button class="yes" onclick="page2()">Yes 💖</button>

<button class="no" id="no">No</button>

</div>

</div>

</div>

<script>

const no=document.getElementById("no");

function moveButton(){

no.style.left=Math.random()*(window.innerWidth-120)+"px";

no.style.top=Math.random()*(window.innerHeight-70)+"px";

}

no.addEventListener("mouseenter",moveButton);
no.addEventListener("click",(e)=>{
e.preventDefault();
moveButton();
});

function page2(){

document.getElementById("card").innerHTML=`
<div id="bear">🧸</div>

<h1>Yay!! ❤️</h1>

<p>
Thank you for giving me another chance.<br><br>

I promise I'll do my best to make you smile again. 🌸
</p>

<div id="heart">❤️</div>
`;

}

</script>

</body>
</html>
