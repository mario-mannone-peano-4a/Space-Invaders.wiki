**Prima lezione della creazione Space Invaders by Mario Mannone**
> Creazione delle classi 

Creiamo una classe Space, una classe Intro e una classe denominata SpaceInvaders.

> Implementazione e spiegazione della classe Space

`Class Space extends Canvas `

La classe Space rappresenta lo spazio all'interno del gioco, dove facciamo muovere i componenti.
Estende Canvas perché, si tratta di "componenti dinamici" **disegnati** attraverso il metodo paint() che vedremo più avanti. //Da cambiare//

Space() {




System.out.println("Setting canvas background and dimentions");




setBackground(Color.BLACK);




setSize(800, 600);




} 

L'istruzione di stampa serve solo a informare l'utente che il programma sta impostando il background del canvas e le dimensioni.
Il  metodo setBackground() imposta lo sfondo io ad esempio ho impostato il nero.
Il metodo setSize() imposta la dimensione dello spazio.
**Sulla lezione 1 non verrà mostrato il suo funzionamento, ma il suo scopo è,dopo esser passati dalla classe Intro alla classe Space, il suo cambiamento attraverso i metodi sopracitati**

> Implementazione e spiegazione della classe Intro
`Class Intro extends Space`
SPIEGARE PERCHé
`private int i=0`
SPIEGARE PERCHè




public void run() throws InterruptedException {




setBackground(Color.BLACK);




setSize(800, 600);




for (i = 100; i >= 0; i -= 1) {




 System.out.println("i: " + i);




this.repaint();




Thread.sleep(50);




}




}

Questa classe è la schermata iniziale del videogioco, dove possiamo aggiungere i vari componenti attraverso dei metodi.
I metodi setBackground e setSize configurano le varie impostazioni scritte sulla classe Intro, dove appunto possiamo lavorare. 
Il ciclo for permette il movimento dinamico delle scritte da una dimensione grande a un carattere medio-piccolo
Perché richiamando il metodo this.repaint() che sarebbe la "forma esplicita" del metodo paint(), lo richiama e quindi si "riduce".
**CONTINUARE**





