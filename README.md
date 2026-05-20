<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport"
content="width=device-width, initial-scale=1.0">

<title>Painel Monster</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{
background:#dcdcdc;
display:flex;
justify-content:center;
align-items:center;
min-height:100vh;
padding:20px;
}

.container{
width:100%;
max-width:430px;
background:#fff;
padding:25px;
border-radius:25px;
box-shadow:0 0 20px rgba(0,0,0,0.15);
}

h1{
text-align:center;
font-size:34px;
color:#111;
margin-bottom:10px;
}

.sub{
text-align:center;
color:#666;
margin-bottom:25px;
}

.tabs{
display:flex;
gap:10px;
margin-bottom:20px;
}

.tabs button{
flex:1;
padding:15px;
border:none;
border-radius:15px;
font-size:17px;
font-weight:bold;
cursor:pointer;
}

.active{
background:#111;
color:#fff;
}

.normal{
background:#eee;
color:#111;
}

.tab{
display:none;
}

.show{
display:block;
}

select{
width:100%;
padding:15px;
margin-bottom:15px;
border:none;
border-radius:14px;
background:#f1f1f1;
font-size:16px;
}

.option{
background:#f1f1f1;
padding:14px;
border-radius:14px;
margin-bottom:10px;
display:flex;
align-items:center;
gap:10px;
}

.generate{
width:100%;
padding:16px;
border:none;
border-radius:15px;
background:#111;
color:#fff;
font-size:18px;
font-weight:bold;
cursor:pointer;
}

.result{
margin-top:20px;
padding:18px;
border-radius:15px;
background:#f1f1f1;
display:none;
line-height:1.8;
}

.installBtn{
width:100%;
padding:16px;
border:none;
border-radius:15px;
background:#111;
color:#fff;
font-size:18px;
font-weight:bold;
cursor:pointer;
margin-top:15px;
}

.bar{
width:100%;
height:18px;
background:#ccc;
border-radius:20px;
overflow:hidden;
margin-top:15px;
display:none;
}

.progress{
height:100%;
width:0%;
background:#111;
}

.installed{
text-align:center;
margin-top:12px;
font-weight:bold;
display:none;
}

</style>
</head>

<body>

<div class="container">

<h1>Painel Monster</h1>

<p class="sub">
Melhores sensibilidade e DPI para subir capa
</p>

<div class="tabs">

<button id="btnSensi"
class="active">

Sensibilidade

</button>

<button id="btnAux"
class="normal">

Auxílio

</button>

</div>

<div id="sensi"
class="tab show">

<select id="marca">

<option>
Selecione a marca
</option>

<option>Apple</option>
<option>Samsung</option>
<option>Xiaomi</option>
<option>Motorola</option>

</select>

<select id="modelo">

<option>
Selecione o modelo
</option>

</select>

<select id="nivel">

<option>
Escolha a intensidade
</option>

<option value="baixa">
Baixa
</option>

<option value="media">
Média
</option>

<option value="alta">
Alta
</option>

</select>

<button class="generate"
onclick="gerarSensi()">

GERAR

</button>

<div class="result"
id="resultado">

</div>

</div>

<div id="auxilio"
class="tab">

<div class="option">

<input type="checkbox">

Só Capa

</div>

<div class="option">

<input type="checkbox">

Movimentação Rápida

</div>

<div class="option">

<input type="checkbox">

Gelo Rápido

</div>

<div class="option">

<input type="checkbox">

Atravessa Parede

</div>

<div class="option">

<input type="checkbox">

Calibre de Sensibilidade

</div>

<button class="installBtn"
onclick="instalar()">

INSTALAR

</button>

<div class="bar"
id="bar">

<div class="progress"
id="progress">

</div>

</div>

<div class="installed"
id="installed">

INSTALADO

</div>

</div>

</div>

<script>

const modelos = {

Apple:[
"iPhone 11",
"iPhone 12",
"iPhone 13",
"iPhone 14",
"iPhone 15"
],

Samsung:[
"S23",
"S24",
"S25"
],

Xiaomi:[
"Xiaomi 13",
"Xiaomi 14"
],

Motorola:[
"Edge 30",
"Edge 40"
]

};

const marca =
document.getElementById("marca");

const modelo =
document.getElementById("modelo");

marca.addEventListener("change", ()=>{

modelo.innerHTML =
"<option>Selecione o modelo</option>";

if(modelos[marca.value]){

modelos[marca.value].forEach(item=>{

let option =
document.createElement("option");

option.textContent = item;

modelo.appendChild(option);

});

}

});

document.getElementById("btnSensi")
.onclick = ()=>{

document.getElementById("sensi")
.classList.add("show");

document.getElementById("auxilio")
.classList.remove("show");

document.getElementById("btnSensi")
.className = "active";

document.getElementById("btnAux")
.className = "normal";

};

document.getElementById("btnAux")
.onclick = ()=>{

document.getElementById("auxilio")
.classList.add("show");

document.getElementById("sensi")
.classList.remove("show");

document.getElementById("btnAux")
.className = "active";

document.getElementById("btnSensi")
.className = "normal";

};

function gerarSensi(){

const nivel =
document.getElementById("nivel").value;

let geral;
let red;
let doisx;
let quatrox;
let awm;
let resolucao;

if(marca.value === "Apple"){

if(nivel === "baixa"){

geral = 95;
red = 90;
doisx = 84;
quatrox = 76;
awm = 52;

resolucao = "120";

}

if(nivel === "media"){

geral = 128;
red = 122;
doisx = 114;
quatrox = 98;
awm = 72;

resolucao = "120";

}

if(nivel === "alta"){

geral = 178;
red = 172;
doisx = 162;
quatrox = 148;
awm = 90;

resolucao = "120";

}

}else{

if(nivel === "baixa"){

geral = 95;
red = 90;
doisx = 84;
quatrox = 76;
awm = 52;

resolucao = "520 DPI";

}

if(nivel === "media"){

geral = 128;
red = 122;
doisx = 114;
quatrox = 98;
awm = 72;

resolucao = "680 DPI";

}

if(nivel === "alta"){

geral = 178;
red = 172;
doisx = 162;
quatrox = 148;
awm = 90;

resolucao = "820 DPI";

}

}

document.getElementById("resultado")
.style.display = "block";

document.getElementById("resultado")
.innerHTML = `

<b>Resolução / DPI:</b>

<br>

${resolucao}

<br><br>

<b>Sensibilidade:</b>

<br>

Geral: ${geral}

<br>

Red Dot: ${red}

<br>

2x: ${doisx}

<br>

4x: ${quatrox}

<br>

AWM: ${awm}

`;

}

function instalar(){

const bar =
document.getElementById("bar");

const progress =
document.getElementById("progress");

const installed =
document.getElementById("installed");

bar.style.display = "block";

let width = 0;

let interval =
setInterval(()=>{

width++;

progress.style.width =
width + "%";

if(width >= 100){

clearInterval(interval);

installed.style.display =
"block";

}

},30);

}

</script>

</body>
</html>
