# Inserimento sprite Alieni e Navicella:

Il codice ha bisogno di due sprite diversi, uno per la navicella che si guiderà e uno per gli alieni. Le due immagini devono essere inserite nella cartella del progetto per poi essere richiamate nel codice attraverso i seguenti comandi:
- ship = ImageIO.read(new File("Immagini/ship.png"));
- alien = ImageIO.read(new File("Immagini/alien.png")).

Per poterle aggiungere al Canvas su cui si disegna, invece, si utilizzano questi comando:

- g.drawImage(ship, Sx, 420, 80, 70, null);

- for (int k = 0; k < 400; k += 40) {
    g.drawImage(alien, n * 4 + k, H, 50, 50, null);
}

In questo modo, grazie al ciclo for del secondo comando, vengono aggiunti 10 sprite consecutivi degli alieni, uno dopo l'altro.
Le variabili "Sx" e "n", in questo caso, rappresentano l'asse X su cui si spostano gli alieni e la navicella; quest'ultima è fissa a un'altezza di 420 pixel, mentre gli alieni scenderanno con il diminuire della variabile "H".
