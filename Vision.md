## Idea
L'intento di MessageInABOT è quello di semplificare la ricerca di annunci all'interno dell'università. Le bacheche all'interno dell'ateneo sono certamente utili, in quanto forniscono un valido metodo per trovare libri, appunti o opportunità di lavoro, ma al tempo stesso risultano molto confusionarie. Un altro problema delle "bacheche tradizionali" è la dispersione dell'informazione: gli annunci non sono ovviamente presenti in tutte le bacheche di tutti gli edifici dell'università, quindi trovare l'annuncio desiderato può essere ancora più complesso.

MessageInABOT si pone quindi l'obiettivo di centralizzare la pubblicazione e la ricerca di annunci inerenti la vita universitaria, tentando quindi di fornire uno strumento più affidabile, ben organizzato e facile da consultare delle bacheche già presenti.

Abbiamo deciso di fornire, oltre a un sito, anche un bot di Telegram: riteniamo infatti che tale bot possa essere molto utile a utenti più esperti, che vogliono effettuare ricerche e ottenere risposte più velocemente rispetto alla tradizionale navigazione via browser.

## Mockup Sito
![Risultati](https://i.imgur.com/klbPyNn.png)
* È possibile cercare, creare, cancellare gli annunci e inviare messaggi privati ad un utente.
* È possibile filtrare la ricerca attraverso i comandi laterali
![Prodotto](https://i.imgur.com/QZ7tjn5.png)
* Cliccando un annuncio presente nella pagina dei risultati si possono visualizzare ulteriori dettagli sul prodotto
* È possibile commentare chiedendo ulteriori informazioni o contattare privatamente il venditore
![Profilo](https://i.imgur.com/WVcmiZa.png)
* La sezione "Le mie conversazioni" permette di gestire i messaggi privati
* La sezione "I miei annunci" permette di gestire gli annunci creati (modificandoli o eliminandoli)
* La sezione "Annunci salvati" permette di visualizzare gli annunci salvati


## Mockup Bot
![help](https://i.imgur.com/J6U0WAe.jpg)
* /help permette di ottenere i comandi disponibili
![cerca](https://i.imgur.com/cu7x5Pn.jpg)
* /cerca permette di inserire la query da cercare. Successivamente è possibile settare i vari filtri
![contatta](https://i.imgur.com/8eQWkFK.jpg)
* è possibile vedere i risultati della query e scegliere se continuare a vedere altri annunci oppure contattare un utente.

## Acceptance strategy
L'utente può consultare il sito e cercare un annuncio tramite la searchbar. Appariranno i post presenti nel sistema che sono correlate alla ricerca effettuata. L'utente può selezionare un'inserzione ed eventualmente contattare il creatore.  
Un utente non registrato potrà accedere al sito e vedere gli annunci, ma non potrà crearne.
Nella prima release la comunicazione tra due utenti verrà effettuata attraverso la condivisione dell'indirizzo email e il numero di telefono mentre, a partire dalla seconda, sarà fornito un sistema interno di chat.
La parte di ricerca degli annunci potrà essere effettuata anche all'interno del bot di telegram:
* Il comando /sito mostrerà l'indirizzo con cui accedere al sito
* Il comando /cerca permetterà di cercare un annuncio (e /continua mostrerà ulteriori risultati)
* Sotto ad ogni annuncio, un pulsante consentirà di visualizzare indirizzo email ed eventualmente numero di telefono dell'inserzionista

## Final demo
Durante la demo della prima release verranno mostrate le principali funzionalità dell'applicazione e del bot:
* ricerca di un annuncio
* come contattare un inserzionista
* login al sito e creazione di un annuncio
* ricerca di un annuncio tramite bot di Telegram
* visione dei contatti all'interno del bot di Telegram