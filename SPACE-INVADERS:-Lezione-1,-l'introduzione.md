# **INTRODUZIONE**

La prima parte del progetto consiste nel predisporre l'introduzione che verrà mostrata all'avvio del programma. Per prima cosa, si è creata la classe SpaceInvaders (che contiene il main) e che estende la classe JFrame, con cui potremo creare la finestra per l'utilizzo dell'interfaccia grafica.

Per poter fare in modo che la chiusura della finestra corrisponda anche all'interruzione del programma, inseriamo anche il comando **"this.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE)"** nel costruttore della classe **SpaceInvaders**.

Infine, si crea la "tela" su cui disegnare lo sfondo e gli elementi del gioco, da inserire successivamente nella finestra di gioco. Questa tela, rappresentata dalla classe **Canvas**, viene estesa nella classe **Space**, in cui peraltro si imposta lo sfondo nero e la dimensione del canvas.

# **STEP 1: Schermata Statica di introduzione**
