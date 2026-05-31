<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>زهري 🤍</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Cairo',sans-serif;
}

body{
background:linear-gradient(180deg,#ffd6e7,#ffeaf3,#fff7fb);
overflow-x:hidden;
min-height:100vh;
color:#5b2b3a;
position:relative;
}

body::before{
content:"";
position:fixed;
inset:0;
background:url('https://i.imgur.com/6Iej2c3.png');
opacity:0.05;
pointer-events:none;
}

.floating{
position:fixed;
width:100%;
height:100%;
overflow:hidden;
pointer-events:none;
z-index:1;
}

.float{
position:absolute;
bottom:-100px;
animation:fly linear infinite;
opacity:.8;
}

@keyframes fly{
0%{
transform:translateY(0) rotate(0deg);
opacity:0;
}
15%{
opacity:1;
}
100%{
transform:translateY(-120vh) rotate(360deg);
opacity:0;
}
}

.container{
position:relative;
z-index:5;
padding:20px;
display:flex;
justify-content:center;
}

.main{
width:100%;
max-width:430px;
}

.hero{
background:rgba(255,255,255,.65);
backdrop-filter:blur(12px);
border-radius:35px;
padding:25px;
box-shadow:0 10px 35px rgba(255,105,180,.18);
text-align:center;
animation:fade .9s ease;
}

@keyframes fade{
from{
opacity:0;
transform:translateY(20px);
}
to{
opacity:1;
transform:translateY(0);
}
}

.title{
font-size:42px;
color:#ff4f8b;
font-weight:700;
}

.subtitle{
margin-top:10px;
line-height:2;
font-size:17px;
}

.badge{
margin-top:18px;
background:#fff0f6;
padding:12px;
border-radius:18px;
font-size:16px;
}

.musicBtn{
margin-top:18px;
border:none;
background:#ff5d99;
color:white;
padding:14px 20px;
border-radius:18px;
font-size:16px;
cursor:pointer;
transition:.3s;
box-shadow:0 8px 20px rgba(255,93,153,.3);
}

.musicBtn:hover{
transform:scale(1.04);
}

.section{
margin-top:22px;
background:rgba(255,255,255,.65);
backdrop-filter:blur(10px);
border-radius:30px;
padding:22px;
box-shadow:0 8px 25px rgba(255,105,180,.12);
}

.section h2{
color:#ff4f8b;
margin-bottom:12px;
font-size:25px;
}

.gameFlower{
font-size:75px;
cursor:pointer;
transition:.2s;
user-select:none;
}

.gameFlower:active{
transform:scale(1.2);
}

.counter{
margin-top:10px;
font-size:18px;
}

.hidden{
display:none;
}

.message{
line-height:2.3;
font-size:18px;
animation:fade 1s ease;
}

.miniGame{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:10px;
margin-top:15px;
}

.box{
height:80px;
background:#fff0f6;
border-radius:18px;
display:flex;
justify-content:center;
align-items:center;
font-size:30px;
cursor:pointer;
transition:.2s;
}

.box:hover{
transform:scale(1.04);
}

.progress{
margin-top:18px;
height:14px;
background:#ffe1ed;
border-radius:50px;
overflow:hidden;
}

.bar{
height:100%;
width:0%;
background:#ff5d99;
transition:.4s;
}

.randomBtn{
width:100%;
margin-top:15px;
border:none;
background:#ff5d99;
padding:14px;
border-radius:18px;
font-size:16px;
color:white;
cursor:pointer;
}

.randomText{
margin-top:14px;
line-height:2;
font-size:17px;
min-height:60px;
}

.memory{
margin-top:14px;
background:#fff3f8;
padding:15px;
border-radius:20px;
line-height:2;
font-size:16px;
}

.footer{
margin-top:20px;
text-align:center;
font-size:15px;
opacity:.8;
line-height:2;
}

.spark{
position:absolute;
width:6px;
height:6px;
background:white;
border-radius:50%;
animation:sparkle 2s infinite;
}

@keyframes sparkle{
0%{
transform:scale(0);
opacity:0;
}
50%{
transform:scale(1);
opacity:1;
}
100%{
transform:scale(0);
opacity:0;
}
}

</style>
</head>

<body>

<div class="floating"></div>

<div class="container">

<div class="main">

<div class="hero">

<div class="title">
زهري 🌷
</div>

<div class="subtitle">
هذا مو مجرد موقع  
هذا مكان صغير سويته حتى يخفف عنج  
ويذكّرج شكد انتي غالية علية
</div>

<div class="badge">
البصرة تعشق كربلاء 🫂♥️
</div>

<button class="musicBtn" onclick="playLove()">
اضغطي هنا 💗
</button>

</div>

<div class="section">

<h2>
لعبة الوردة
</h2>

<p style="line-height:2;">
اضغطي على الوردة 10 مرات حتى يطلع السر
</p>

<div style="text-align:center;margin-top:15px;">
<span class="gameFlower" id="flower">🌷</span>
</div>

<div class="counter">
الضغطات:
<span id="count">0</span> / 10
</div>

<div class="progress">
<div class="bar" id="bar"></div>
</div>

<div id="loveMessage" class="message hidden" style="margin-top:20px;">

زهري...

<br><br>

آسف على كل لحظة ضوجتج بيهه  
وعلى كل تصرف غثج أو تعب گلبچ  
يمكن مرات ماعرفت أعبر صح  
بس والله ماكو يوم ما خفت عليج بي

<br><br>

أحبج بصورة ما يشبهها أي شعور  
ووجودج بحياتي غير بيه هواي للاحسن وانتي تعرفين  
ضحكتج وحدها تكفي حتى يتعدل يوم كامل

<br><br>

أريد أبقى الشخص الي يطمن قلبچ  
مو الشخص الي يزعله  
وأريد كل مرة تدخلين هالموقع  
تتذكرين شكد انتي محبوبة

<br><br>

من حبيبج الي يموت عليج ويعشقج  
<br>
( محمد 🩶🪽 )

</div>

</div>

<div class="section">

<h2>
لعبة التخمين
</h2>

<p style="line-height:2;">
وين مضمومة الگلوب؟
</p>

<div class="miniGame">

<div class="box" onclick="pickBox(this)">?</div>
<div class="box" onclick="pickBox(this)">?</div>
<div class="box" onclick="pickBox(this)">?</div>
<div class="box" onclick="pickBox(this)">?</div>
<div class="box" onclick="pickBox(this)">?</div>
<div class="box" onclick="pickBox(this)">?</div>

</div>

<p id="gameResult" style="margin-top:15px;line-height:2;"></p>

</div>

<div class="section">

<h2>
رسائل عشوائية
</h2>

<button class="randomBtn" onclick="randomLove()">
جيب رسالة جديدة
</button>

<div class="randomText" id="randomText"></div>

</div>

<div class="section">

<h2>
أشياء أحبها بيج
</h2>

<div class="memory">
ضحكتج  
<br>
اهتمامج  
<br>
طيبة قلبج  
<br>
طريقة حچيچ  
<br>
وجودج الي يخلي كلشي أهدأ
</div>

</div>

<div class="footer">
هذا المكان سويته حتى توخرين الضوجة شوي  
وتعرفين شكد مكانج چبير بالگلب 🤍
</div>

</div>

</div>

<script>

const floating = document.querySelector('.floating');

for(let i=0;i<50;i++){

const item = document.createElement('div');

item.classList.add('float');

item.innerHTML = Math.random() > 0.5 ? '🌸' : '💗';

item.style.left = Math.random()*100 + 'vw';

item.style.fontSize = (14 + Math.random()*20)+'px';

item.style.animationDuration = (5 + Math.random()*7)+'s';

item.style.animationDelay = Math.random()*5+'s';

floating.appendChild(item);

}

let clicks = 0;

const flower = document.getElementById('flower');

flower.addEventListener('click',()=>{

clicks++;

document.getElementById('count').innerText = clicks;

document.getElementById('bar').style.width = (clicks*10)+'%';

flower.style.transform='scale(1.2)';

setTimeout(()=>{
flower.style.transform='scale(1)';
},150);

if(clicks >= 10){

document.getElementById('loveMessage').classList.remove('hidden');

flower.innerHTML='💖';

}

});

function pickBox(box){

const result = document.getElementById('gameResult');

const win = Math.floor(Math.random()*6);

document.querySelectorAll('.box').forEach((b,index)=>{

if(index === win){

b.innerHTML='💗';

}else{

b.innerHTML='🌸';

}

});

if(box.innerHTML === '💗'){

result.innerHTML='فزتي 🤍 القلب كله الج';

}else{

result.innerHTML='حتى لو ما فزتي... القلب أصلًا ملكج';

}

}

const texts = [

"تره حتى الزعل ميليق بزهري",

"ضحكتج تسوى مدينة كاملة",

"إذا انتي بخير فكلشي بخير",

"كل الورود تغار منج",

"وجودج يغير مود يوم كامل",

"انتي الراحة مو مجرد شخص",

"مستحيل أتعود على يوم بدونج",

"حتى الضوج يختفي من تضحكين",

"أحبج أكثر مما تتصورين"

];

function randomLove(){

const random = Math.floor(Math.random()*texts.length);

document.getElementById('randomText').innerHTML = texts[random];

}

function playLove(){

alert("بس أريدج تبتسمين 🤍");

}

</script>

</body>
</html>
