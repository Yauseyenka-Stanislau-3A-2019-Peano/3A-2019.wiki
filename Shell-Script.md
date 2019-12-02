

Shell Script:

Terminale ----> Interprete comandi, interni o esterni

    nano nome.sh: lettura o scrittura di un file .sh(script)
    source nome.sh: esegue file .sh(script)
    $"variabile": lettura di ciò che è contenuto dentro la variabile

Esercizio 1

utente@utente ~ $ echo 'nome=Domenico' >> script.sh

utente@utente ~ $ cat script.sh

nome=Domenico

utente@utente ~ $ ls

Documenti GlassFish_Server Immagini Modelli Musica NetBeansProjects Ocsinventory-Unix-Agent-2.3 pt Pubblici Scaricati script.sh Scrivania Video

utente@utente ~ $ echo 'nato_a=Torino' >> script.sh

utente@utente ~ $ cat script.sh

nome=Domenico

nato_a=Torino

utente@utente ~ $ echo 'echo "Il mio nome: $nome"' >> script.sh

utente@utente ~ $ cat script.sh

nome=Domenico

nato_a=Torino

echo "Il mio nome: $nome"

utente@utente ~ $ echo 'echo "Sono nato a $nato_a"' >> script.sh

utente@utente ~ $ cat script.sh

nome=Domenico

nato_a=Torino

echo "Il mio nome: $nome"

echo "Sono nato a $nato_a"

utente@utente ~ $

CICLO/LOOP

for nome (in parole);do..(comando/i)...;done

ES

1)for nome in Bianchi Rossi Verdi

do

echo $nome

done

2)for nome in "Mario Bianchi" "Roberto Rossi" "Veronica Verdi"

do

echo $nome

done