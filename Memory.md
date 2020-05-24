Questo gioco creato in html e javascript simula una partita a memory, in cui le carte sono sempre nello stesso ordine.

Prima si crea l'area di gioco, in cui andranno posizionate le carte e dopo si crea un array con all'interno le carte che vogliamo utilizzare; creiamo la funzione memory, che distribuisce con un ciclo for e ridimensiona, in modo che ogni immagine abbia le stesse dimensioni; ogni carta ha un numero in modo che possano essere identificate le posizioni sul tavolo.
Quando due carte vengono cliccate si controlla che esse siano uguali e se non lo sono vengono coperte, se sono uguali vengono sostituite con un immagine vuota.

**DEFINIZIONI e CODICE**

_Array_ = Un array (detto anche vettore o matrice) in informatica, indica una struttura dati complessa, statica e omogenea.
Gli array, presenti praticamente in tutti i linguaggi di programmazione, sono ispirati alla nozione matematica di vettore (quando monodimensionali) o di matrice (nel caso di array bidimensionali). L'array è in genere classificato come un costruttore di tipo: esso consente di definire nuovi tipi di dati a partire da tipi preesistenti, attraverso l'aggregazione di diversi oggetti tutti di uno stesso tipo. Ciascun oggetto componente è individuato attraverso un indice intero, nel caso monodimensionale, o attraverso D indici interi nel caso D-dimensionale.

_Oggetto_ =  in informatica ed in particolar modo nell'ambito della programmazione, si intende nella maniera più generica una regione di memoria allocata.

In questo programma sono stati utilizzati diversi e nuovi attributi come:

1.  _document.querySelector("#element")_ = Seleziona tutto il documento all'interno dell'elemento specificato
2.  _elemento.setAttribute_ = Imposta il valore di un attributo sull'elemento specificato
3.  _elemento.addEventListener_ = Imposta una funzione che verrà chiamata ogni volta che l'evento specificato verrà eseguito 
4.  _elemento.removeEventListener_ = Rimuove un evento specificato precedentemente aggiunto
5.  _elemento.push_ = Aggiunge uno o più elementi alla fine di un array
6.  _console.log("messaggio")_ = Scrive nella console il messaggio specificato, a cui si possono aggiungere variabile per 
  vederne il valore