<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Wallet App</title>

<style>

body{
margin:0;
font-family:Arial;
background:#0f172a;
color:white;
display:flex;
justify-content:center;
align-items:center;
height:100vh;
}

.phone{
width:360px;
background:#1e293b;
border-radius:25px;
padding:20px;
box-shadow:0 20px 40px rgba(0,0,0,0.5);
}

.balance{
background:#22c55e;
padding:20px;
border-radius:15px;
color:white;
text-align:center;
}

.balance h1{
margin:10px 0;
}

.section{
margin-top:20px;
}

input{
width:100%;
padding:12px;
margin-top:10px;
border-radius:10px;
border:none;
}

button{
width:100%;
padding:14px;
margin-top:10px;
border:none;
border-radius:10px;
background:#22c55e;
color:white;
font-size:16px;
cursor:pointer;
}

.history{
margin-top:20px;
background:#334155;
padding:10px;
border-radius:10px;
max-height:120px;
overflow:auto;
}

.tx{
padding:8px;
border-bottom:1px solid rgba(255,255,255,0.1);
}

.loading{
display:none;
text-align:center;
margin-top:15px;
}

</style>

</head>

<body>

<div class="phone">

<div class="balance">
Solde disponible
<h1 id="solde">5000 €</h1>
</div>

<div class="section">

<h3>Envoyer de l'argent</h3>

<input id="nom" placeholder="Destinataire">
<input id="montant" type="number" placeholder="Montant">

<button onclick="envoyer()">Envoyer</button>

<div class="loading" id="loading">
Traitement du transfert...
</div>

</div>

<div class="history" id="history">
<div class="tx">+ 1200 € salaire</div>
<div class="tx">- 45 € restaurant</div>
</div>

</div>

<script>

let solde=5000

function envoyer(){

let nom=document.getElementById("nom").value
let montant=parseFloat(document.getElementById("montant").value)

if(!nom || !montant) return

document.getElementById("loading").style.display="block"

setTimeout(function(){

solde-=montant

document.getElementById("solde").innerHTML=solde+" €"

let ligne=document.createElement("div")
ligne.className="tx"
ligne.innerHTML="- "+montant+" € → "+nom

document.getElementById("history").prepend(ligne)

document.getElementById("loading").style.display="none"

},2000)

}

</script>

</body>
</html>
