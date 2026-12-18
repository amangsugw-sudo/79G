
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>79G - Jogo de Alvo</title>
<style>
*{box-sizing:border-box}
body{
margin:0;
font-family:Arial,sans-serif;
background:#09091b;
color:white;
text-align:center;
}
header{
background:#171432;
padding:20px;
color:#a78bfa;
font-size:28px;
font-weight:bold;
}
.container{
padding:25px 15px;
}
h1{color:#b9a3ff}
.pontos{
display:flex;
justify-content:center;
gap:30px;
margin:25px 0;
font-size:19px;
}
.arena{
position:relative;
width:100%;
max-width:350px;
height:350px;
margin:auto;
background:#171735;
border:2px solid #8b5cf6;
border-radius:18px;
overflow:hidden;
}
#alvo{
position:absolute;
width:65px;
height:65px;
border-radius:50%;
background:radial-gradient(circle,white 12%,#ef4444 13%,#ef4444 35%,white 36%,white 50%,#ef4444 51%);
border:3px solid white;
cursor:pointer;
left:140px;
top:140px;
}
button{
background:#8b5cf6;
color:white;
border:0;
padding:14px 25px;
border-radius:10px;
font-size:17px;
font-weight:bold;
margin:15px;
cursor:pointer;
}
button:disabled{opacity:.5}
#mensagem{color:#c4b5fd;font-size:18px}
</style>
</head>
<body>
<header>79G</header>

<div class="container">
<h1>🎯 Jogo de Alvo</h1>
<p>Acerte o alvo e faça muitos pontos!</p>

<div class="pontos">
<div>Pontos: <b id="pontos">0</b></div>
<div>Tempo: <b id="tempo">30</b>s</div>
</div>

<div class="arena" id="arena">
<div id="alvo"></div>
</div>

<p id="mensagem">Clique em começar para jogar!</p>
<button id="iniciar">Começar jogo</button>
<button id="voltar" onclick="location.href='index.html'">Voltar ao 79G</button>
</div>

<script>
let pontos=0;
let tempo=30;
let ativo=false;
let relogio;

const alvo=document.getElementById("alvo");
const arena=document.getElementById("arena");
const placar=document.getElementById("pontos");
const contador=document.getElementById("tempo");
const iniciar=document.getElementById("iniciar");
const mensagem=document.getElementById("mensagem");

function moverAlvo(){
const maxX=arena.clientWidth-alvo.offsetWidth;
const maxY=arena.clientHeight-alvo.offsetHeight;
alvo.style.left=Math.random()*maxX+"px";
alvo.style.top=Math.random()*maxY+"px";
}

iniciar.onclick=function(){
if(ativo)return;
pontos=0;
tempo=30;
ativo=true;
placar.textContent=pontos;
contador.textContent=tempo;
mensagem.textContent="Boa sorte! Acerte o alvo!";
iniciar.disabled=true;
moverAlvo();

relogio=setInterval(()=>{
tempo--;
contador.textContent=tempo;
if(tempo<=0){
clearInterval(relogio);
ativo=false;
iniciar.disabled=false;
mensagem.textContent="Fim de jogo! Você fez "+pontos+" pontos!";
}
},1000);
};

alvo.onclick=function(){
if(!ativo)return;
pontos++;
placar.textContent=pontos;
moverAlvo();
};
</script>
</body>
</html>

