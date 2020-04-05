**Codice della pagine Html**
<html>
<head>
</head>
<body>
<h1 id="titolo">Benvenuto</h1>
<h2 id="informazioni">Fai la tua scelta</h2>
<h3 id="carta" onclick="cliccatoCarta()">-CARTA</h3>
<h3 id="forbici" onclick="cliccatoForbici()">-FORBICI</h3>
<h3 id="sasso" onclick="cliccatoSasso()">-SASSO</h3>
<button id="pulsante" onclick="verdetto()">Conferma</button>
<script src="giuoco.js"/></script>
</body>
</html>


**Codice jv**
alert("Sono Javascript e sono pronto a servirti ;)");

var nomeGiocatore = window.prompt("Ciao, inserisci il tuo nome: ");

document.getElementById("titolo").innerHTML = "Benvenuto " + nomeGiocatore;

var sceltaUtente;

function cliccatoCarta() {
	sceltaUtente = "carta";
	alert(nomeGiocatore + " hai scelto " + sceltaUtente); 
}

function cliccatoForbici() {
	sceltaUtente = "forbici";
	alert(nomeGiocatore + " hai scelto " + sceltaUtente); 
}

function cliccatoSasso() {
	sceltaUtente = "sasso";
	alert(nomeGiocatore + " hai scelto " + sceltaUtente); 
}

function verdetto() {
	document.getElementById("carta").style.display = 'none';
	document.getElementById("forbici").style.display = 'none';
	document.getElementById("sasso").style.display = 'none';
	document.getElementById("pulsante").style.display = 'none';
	var sceltaComputer;
	if(sceltaUtente == "carta"){
		sceltaComputer = "forbici";
}
	if(sceltaUtente == "forbici"){
		sceltaComputer = "sasso";
}
    if(sceltaUtente == "sasso"){
		sceltaComputer = "carta";
}
document.getElementById("titolo").innerHTML = nomeGiocatore + " HAI PERSO MUHAUHAUHA";
document.getElementById("informazioni").innerHTML = "Il computer ha scelto " + sceltaComputer + ". Tu, stupido, hai scelto " + sceltaUtente;
}




**Svolgimento**

