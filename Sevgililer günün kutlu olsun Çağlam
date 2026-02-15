<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Çağla ❤️</title>

<style>
body{
    margin:0;
    height:100vh;
    background:linear-gradient(135deg,#141e30,#243b55);
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    font-family:Arial, Helvetica, sans-serif;
    overflow:hidden;
    color:white;
    text-align:center;
}

#intro{
    font-size:35px;
    cursor:pointer;
    animation:pulse 2s infinite;
}

@keyframes pulse{
    0%{opacity:0.5;}
    50%{opacity:1;}
    100%{opacity:0.5;}
}

.hidden{display:none;}

h1{
    font-size:32px;
    min-height:50px;
}

button{
    padding:15px 35px;
    margin:15px;
    font-size:20px;
    border:none;
    border-radius:30px;
    cursor:pointer;
    transition:0.3s;
}

#yes{
    background:hotpink;
    color:white;
}

#yes:hover{
    transform:scale(1.1);
}

#no{
    background:white;
    color:black;
    position:absolute;
}

.heart{
    position:fixed;
    top:-10px;
    font-size:24px;
    animation:fall linear forwards;
}

@keyframes fall{
    to{
        transform:translateY(110vh);
        opacity:0;
    }
}

.overlay{
    position:fixed;
    width:100%;
    height:100%;
    background:black;
    opacity:0;
    pointer-events:none;
    transition:1.5s;
}

#final{
    display:none;
    font-size:32px;
    padding:20px;
    animation:fadeIn 3s forwards;
}

@keyframes fadeIn{
    from{opacity:0;}
    to{opacity:1;}
}
</style>
</head>

<body>

<div class="overlay" id="overlay"></div>

<div id="intro" onclick="startSite()">
Hazır mısın Çağla? ❤️ (Dokun)
</div>

<h1 id="question" class="hidden"></h1>

<div id="buttons" class="hidden">
<button id="yes" onclick="startLove()">Evet 💖</button>
<button id="no" onclick="moveNo()">Hayır 😅</button>
</div>

<div id="final">
Sen benim en güzel başlangıcımsın.  
Bir yıl değil…  
Ömrümün her günü seninle olsun istiyorum ❤️
</div>

<iframe id="music" width="0" height="0"
src=""
frameborder="0"
allow="autoplay">
</iframe>

<script>

let text="Benimle bir yıl daha geçirir misin? ❤️";
let i=0;

function startSite(){
document.getElementById("intro").classList.add("hidden");
document.getElementById("question").classList.remove("hidden");
typeWriter();
}

function typeWriter(){
if(i<text.length){
document.getElementById("question").innerHTML+=text.charAt(i);
i++;
setTimeout(typeWriter,50);
}else{
document.getElementById("buttons").classList.remove("hidden");
}
}

function moveNo(){
const btn=document.getElementById("no");
btn.style.top=Math.random()*80+"%";
btn.style.left=Math.random()*80+"%";
}

function startLove(){

document.getElementById("overlay").style.opacity="0.7";
document.getElementById("question").style.display="none";
document.getElementById("buttons").style.display="none";
document.getElementById("final").style.display="block";

// 🎧 Müzik Başlat
document.getElementById("music").src=
"https://www.youtube.com/embed/7F8ew3WyUeA?autoplay=1&loop=1&playlist=7F8ew3WyUeA";

for(let i=0;i<70;i++){
let heart=document.createElement("div");
heart.classList.add("heart");
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"%";
heart.style.animationDuration=(Math.random()*3+2)+"s";
document.body.appendChild(heart);
}
}

</script>

</body>
</html>
