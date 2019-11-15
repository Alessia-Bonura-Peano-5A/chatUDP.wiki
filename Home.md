#  CHATUDP Client/Server


Il protocollo UDP è un protocollo non orientato alla connessione e il flusso non è direzionale. Cioè la trasmissione dati è inviata senza avvertire il destinatario, il quale riceve i dati senza fare un riconoscimento del trasmettitore. 
Il protocollo UDP non è un protocollo affidabile,trasmette i pacchetti singolarmente e non necessita di ACK. 
Il client, nel protocollo UDP, quando vuole aprire una comunicazione con il server, apre un **socket** e invia direttamente la richiesta al server.
La differenza tra il client e il server è che il client comunica con uno o più server contemporaneamente, mentre il server rimane sempre in ascolto. Il **serverSocket** apre una connessione tra il server e il client con una porta; le porte si suddividono in porte riservate, il quale vengono utilizzate per i protocolli HTTP, FTP e SMTP e vanno da 0 a 1023 byte e poi ci sono le porte accessibili che vanno da 1024 a 65535 byte.
Un socket è una coppia di IP address e porta ed è un canale di trasmissione tra programmi.Un socket in java non riesce a gestire più di 8192 byte; un **datagramUDP** è lungo 65535 byte. 
Creando una CHATUDP tra un client e un server si utilizzano i socket. Per inizializzare i socket, nel codice si utilizza il **datagramSocket** e per inizializzare i pacchetti si utilizza il **datagramPacket** .
Per la creazione si utilizzano tre thread:

* main th: il quale stabilisce la connessione e gestiste i due th del client;
* th invia: il quale invia il messaggio digitato da utente; 
* th riceve: il quale riceve i messaggi dal server.

Il th invia passa come argomento :il socket, l'indirizzo IP e la porta e invia il messaggio al server, mentre il th riceve passa come argomento solamente il socket ,nel main con la riga di comando : nomeDelTh.start() ; fa partire il th ,mentre il metodo run, però lo esegue.
Nella classe Invia si implementa Runnable, si scrive su video promt il messaggio da inviare e lo leggo da tastiera. Si trasforma la stringa in un array di byte; si costruisce il pacchetto e si spedisce; invece nella classe Riceve si implementa Runnable, si crea un costruttore che renda accessibile il socket all'interno della classe, si definisce il buffer, si crea il pacchetto da spedire e si utilizza il ciclo while con la condizione di rimanere in ascolto fino a quando il th non viene interrotto. Dopo che il th viene interrotto, si converte il messaggio in una stringa e si scrive su schermo.

Per inizializzare il socket in un server si utilizzano il datagramSocket e il datagramPacket. Il primo si utilizza per creare un socket che ascolta, specificando la porta ,la quale indicherà al sistema operativo che programma usare per mandare il pacchetto. Il secondo, invece, ha nella memoria uno spazio per il pacchetto,perciò inizializzando il pacchetto verrà poi inserito nella RAM.
Per inizializzare il socket in un client si utilizzano il datagramPacket e il datagramSocket. Con il datagramPacket si inizializza il pacchetto che poi si inserirà nella memoria; con il datagramSocket invece si specifica la porta e l'indirizzo del server. Il socket verrà utilizzato sia per l'invio sia per la ricezione. Il sistema operativo darà una porta al client che rimarrà in ascolto. 

**DIFFERENZA TRA CLIENTECHO E CLIENTCHAT** : 

Il _CLIENTECHO_ prima manda il pacchetto e poi si mette in ascolto; il _CLIENTCHAT_ può mettersi in ascolto senza avere il bisogno di mandare un pacchetto; quando si mette in ascolto nel codice si utilizza la riga di comando : **socket.receive();** ,e poi si mette in attesa fino a quando non riceve un pacchetto, una volta che riceve si mette nuovamente in ascolto;invece quando deve mandare un pacchetto si usa : **socket.send();** .


**MODIFICHE APPORTATE NEL PROGRAMMA** :

* **l'utente aggiungere il proprio username una volta stabilita la connessione al server, in modo da essere identificato dagli altri utenti che si collegheranno.**
* **Aggiungere un'interfaccia grafica per rendere la chat più più semplice da utilizzare.**
* **Inviare gli ultimi 10 messaggi presenti in chat a ciascun nuovo client che si connette al server**

Nella prima modifica si aggiunge nella classe ReceiveFromServerAndPrint la riga di comando: System.out.println(user_name + " : " + received); per l'inserimento dell'username. 
Nella seconda modifica, invece si aggiunge una classe GUI nella quale si inseriscono i bottoni, TextField, TextArea, ScrollPane, dei menù. In questa classe si inseriscono dei metodi il quale faranno inserire l'username, il messaggio da mandare al server. 



