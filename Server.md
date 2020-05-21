## Server
Il server si occuperà dello scambio di messaggi tra i porta medicine e le applicazioni utente.

Si comporrà quindi di un'architettura [three-tier](https://it.wikipedia.org/wiki/Architettura_three-tier): verrà utilizzato un DBMS per la persistenza delle informazioni a cui solo il server avrà accesso, mentre i client (ovvero porta medicine e applicazioni utente) accederanno ad esse passando per l'interfaccia esposta dal server.

Il database dovrà quindi essere popolato sia con:
* i dati prodotti dai vari porta medicine, relativi a se le assunzioni sono avvenute e quando
* i dati relativi all'applicazione utente, che permette di configurare quali medicine assumere e con che cadenza

Verrà quindi esposto un web-service con un API Rest per potere fornire le informazioni alle applicazioni utente.

La comunicazione con i porta medicine, invece, dovrà essere bidirezionale. Con questo si intende che:
* i portamedicine devono spedire al server tutte le assunzioni
* il server deve comunicare a i portamedicine eventuali cambiamenti nelle configurazioni delle assunzioni
Si potrebbero adottare quindi due vie:
* utilizzare sempre un API rest, facendo operazioni di polling a intervallo costante dai porta medicine. Questo significa che ogni portamedicine dovrebbe effettuare a intervallo costante, ad esempio 1 volta ogni 5 minuti, una serie di richieste all'API per ottenere i dati necessari.
* utilizzare un socket, aperto dal portamedicine al suo avvio e mantenuto aperto fino al suo spegnimento. Il server potrebbe quindi comunicare informazioni al portamedicine nell'esatto istante in cui si ha un cambiamento.

Abbiamo deciso di adottare la seconda via. 

La prima infatti risulterebbe in un costante scambio di grandi quantità di informazioni. l'API Rest, essendo stateless, non avrebbe idea dello stato di ogni porta medicine e quindi sarebbe costretto a reinviare ogni volta l'intera configurazione. 

Nel secondo invece la configurazione sarebbe mandata completa solo all'apertura della connessione. Dopodiché il server manderebbe solo gli effettivi cambiamenti. Questo perché andremo a utilizzare il TCP, un protocollo connesso e affidabile, e quindi il server ha la sicurezza che il client abbia ricevuto tutti i messaggi precedenti e quindi le due configurazioni sono sincronizzate.