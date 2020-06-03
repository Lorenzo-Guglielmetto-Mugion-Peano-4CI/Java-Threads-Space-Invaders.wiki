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

# Movimento Navicella:

Per poter muovere in prima persona la navicella abbiamo bisogno di un "KeyListener", un oggetto che "ascolti" e restituisca un evento ogniqualvolta che uno specifico tasto della tastiera venga premuto, nel nostro caso le freccette destra e sinistra e la barra spaziatrice. Inseriamo quindi un KeyListener con il seguente codice:

- addKeyListener(new KeyInputHandler());

E richiediamo di ricevere le notifiche dell'avvenuto comando attraverso il codice:

- requestFocus();

KeyInputHandler, invece, è una classe che si occupa di gestire gli eventi causati dalla pressione del tasto; essa estende la classe predefinita KeyAdapter, da cui eredita i seguenti metodi:

- keyPressed(KeyEvent e){
  }; --> _richiamato quando un tasto viene tenuto premuto_

- keyReleased(KeyEvent e){
  }; --> _richiamato quando un tasto viene rilasciato_

- keyTyped(KeyEvent e){
  }; --> _richiamato quando un tasto viene premuto e subito rilasciato_

A tutti e tre i metodi viene passato il parametro "e" di tipo KeyEvent che rappresenta il tipo di tasto premuto. in base a quale tasto viene premuto, all'interno dei metodi avviene un controllo che confronta "e" con i codici dei tre tasti possibili e che poi attiva o disattiva il comando associato.

