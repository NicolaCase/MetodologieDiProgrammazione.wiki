# RPG - Gioco di Ruolo a Turni
## Cos'è il progetto
Ho sviluppato un gioco di ruolo a turni in Java. Il giocatore sceglie un eroe tra tre classi disponibili e affronta tre livelli con nemici diversi. La partita viene salvata automaticamente e può essere ripresa anche dopo aver chiuso il programma.

## Funzionalità implementate
Il gioco parte da un menu principale dove si può iniziare una nuova partita o caricarne una già salvata. Dopo aver scelto l'eroe si accede alla mappa del mondo con i tre livelli: il primo è subito disponibile, gli altri si sbloccano man mano che si avanza.

Nel combattimento il giocatore clicca su un nemico per attaccarlo, poi tutti i mostri ancora vivi rispondono. Quando si uccidono tutti i nemici di un livello l'eroe sale di livello, migliora le statistiche e recupera tutti gli HP prima di affrontare il livello successivo. Se l'eroe muore è game over e si torna al menu. Se si completa il terzo e ultimo livello la partita finisce con la vittoria.

## Responsabilità delle classi
Ho cercato di dividere bene le responsabilità tra i vari package in modo che ogni classe faccia una cosa sola.

Nel package interfaccia ci sono tre interfacce: Vitale per le entità che hanno punti vita, Combattente per quelle che sanno attaccare, ed Entita che le combina entrambe. Le ho separate perché non tutto quello che ha HP deve necessariamente attaccare, e tenere tutto in una sola interfaccia avrebbe violato l'Interface Segregation Principle.

Nel package modello ci sono le classi che rappresentano i dati: Eroe è la classe astratta base per i personaggi giocabili, con le sottoclassi Guerriero, Mago e Arciere che differiscono nel tipo di attacco e nel modo in cui crescono. Mostro è la classe astratta base per i nemici, con Orco, Vampiro e Serpente come implementazioni concrete. Livello contiene le informazioni di un livello: il nome, lo stato sbloccato o bloccato e la lista dei nemici.

Nel package controller c'è GestoreCombattimento che gestisce la logica del turno: fa attaccare l'eroe e poi fa contrattaccare tutti i mostri vivi. GestoreLivelli invece si occupa di leggere il file XML e costruire la lista dei livelli. GestorePartita era la classe principale di coordinamento nelle prime versioni.

Nel package logica SessioneGioco fa da punto di contatto tra l'interfaccia grafica e il dominio: i controller JavaFX parlano solo con questa classe. MappaMondo gestisce i livelli, tiene traccia di quali sono sbloccati e ricarica i nemici freschi dall'XML ogni volta che si entra in combattimento, così i livelli si possono sempre rigiocare.

Nel package persistenza CaricamentoFile gestisce il salvataggio e il caricamento della partita su file JSON.

Nel package view ci sono i quattro controller JavaFX: MenuController per il menu principale, SelezioneEroeController per la scelta dell'eroe, MappaController per la mappa dei livelli e CombattimentoController per la schermata di combattimento.

## Come sono organizzati i dati
Ho usato due formati diversi a seconda del tipo di dato.

Per i livelli ho usato un file XML perché la configurazione è fissa e non cambia durante il gioco. Ogni livello nell'XML specifica il tipo di nemico, quanti sono, i loro HP e la loro forza. Per leggerlo ho usato il DOM parser di Java, senza librerie esterne.

Per il salvataggio della partita ho usato JSON con la libreria Gson. Quando si completa un livello viene scritto un file con il tipo di eroe, le sue statistiche aggiornate e il numero dell'ultimo livello completato. Al caricamento viene letto questo file e l'eroe viene ricostruito nella sottoclasse giusta in base al campo tipo. Il campo livelloRaggiunto serve a sapere quali livelli sbloccare sulla mappa.

## Come si possono aggiungere nuove funzionalità
Per aggiungere un nuovo tipo di eroe basta creare una classe che estende Eroe e implementare i metodi attacca e aumentaStatisticheLivello. Nella schermata di selezione si aggiunge un pulsante che istanzia la nuova classe e il resto del sistema non va toccato.

Per aggiungere un nuovo nemico basta creare una classe che estende Mostro e aggiungere il suo tipo nel metodo creaMostro di GestoreLivelli. Da quel momento può essere usato nel file XML.

Per aggiungere nuovi livelli basta aggiungere una riga nel file livelli.xml senza modificare nessuna classe Java.

Se in futuro si volesse portare il gioco su un altro dispositivo o cambiare completamente l'interfaccia grafica, SessioneGioco funziona già come facade completo: si può sostituire tutto il package view senza toccare la logica. Allo stesso modo, se si volesse cambiare il formato del salvataggio, basta modificare solo CaricamentoFile.

## Uso degli strumenti di AI
Per questo progetto ho usato Claude come supporto in alcune parti specifiche dello sviluppo.

La base del progetto, cioè tutte le classi del modello come Eroe, Mostro e le loro sottoclassi, le interfacce Vitale, Combattente ed Entita, e la logica del combattimento con GestoreCombattimento, le ho scritte io. Sono concetti che abbiamo visto a lezione e mi sono trovato abbastanza a mio agio. Anche la lettura del file XML con GestoreLivelli l'ho gestita in autonomia.

Dove ho usato di più l'AI è stata la parte di interfaccia grafica con JavaFX e FXML, che non avevo mai usato prima. L'AI mi ha aiutato a capire come funziona il meccanismo dei quattro controller del progetto.

Un altro punto in cui ho chiesto aiuto è stato il salvataggio con Gson. Sapevo che dovevo serializzare l'oggetto eroe su file, ma non sapevo come gestire il caricamento quando hai una classe astratta con più sottoclassi concrete. L'AI mi ha spiegato come usare un campo tipo nel JSON per ricostruire la sottoclasse giusta.

Nicola Casenove - Matricola 119138 - AA 2025/26

