# Message In A Bot
Con _Message In A Bot_ gli studenti potranno trovare più facilmente un appartamento, andare alla ricerca di una festa per la serata, chiedere aiuto in caso di smarrimento di un oggetto o cercare un testo scolastico di seconda mano. L'interazione con un bot testuale permette di reperire l'informazione ricercata in brevissimo tempo.
### Group members
| Matricola | Nome  | Cognome | Indirizzo email |
| ------------- | ------------- | ------------- | ------------- |
| 178263 | Giacomo | Callegari | giacomo.callegari@studenti.unitn.it |
| 180362 | Davide | Schmidt | davide.schmidt@studenti.unitn.it |
| 180683 | Fabio | Molignoni | fabio.molignoni@studenti.unitn.it |

## Vision

![Risultati](https://i.imgur.com/klbPyNn.png)
* Attraverso il bot è possibile cercare, creare, cancellare gli annunci e inviare messaggi privati ad un utente.
* È possibile filtrare la ricerca attraverso i comandi laterali
![Prodotto](https://i.imgur.com/LxRvRuA.png)
* Cliccando un annuncio presente nella pagina dei risultati si possono visualizzare ulteriori dettagli sul prodotto
* È possibile commentare chiedendo ulteriori informazioni o contattare privatamente il venditore
![Profilo](https://i.imgur.com/0KQrrLS.png)
* La sezione "Le mie conversazioni" permette di gestire i messaggi privati
* La sezione "I miei annunci" permette di gestire gli annunci creati (modificandoli o eliminandoli)

### Acceptance strategy
L'utente può consultare il sito attraverso la comunicazione con un bot, scrivendo nella barra di ricerca posta nella parte alta dell'interfaccia. Potrà scrivere:
* annunci da cercare (es: "appartamento in centro a Trento")
* profili da visualizzare (es: "visualizza il profilo di Mario Rossi")
* valutazioni dei venditori (es: "assegna 4.5/5 a Mario Rossi")
* messaggi privati da inviare (es: "invia un messaggio a Mario Rossi con il scritto: "Ci vediamo domani in atrio"")
* creazione/modifica/cancellazione degli annunci (es: " Crea un annuncio con titolo "Ripetizioni di Fisica 1", descrizione "Offro ripetizioni per ragazzi e ragazze del primo anno" e prezzo:10€")

Tali funzionalità potranno essere eseguite anche con la normale navigazione del sito.
Un utente non registrato potrà accedere al sito e vedere gli annunci, ma non potrà crearne o entrare in contatto con un venditore.
Nella prima release la comunicazione tra due utenti verrà effettuata attraverso la condivisione dell'indirizzo email utilizzato durante la fase di registrazione.

### Final demo
Durante la demo della prima release verranno mostrate le principali funzionalità dell'applicazione:
* iscrizione al sito
* accesso al sito
* ricerca
* ricerca con filtro
* inserimento di un annuncio
* eliminazione di un annuncio

## Components/Architecture

| Applicazione | Utilizzo |
| ------------ | -------- |
| Node.js | Server |
| Diagflow | API Bot |
| MongoDB | Database |
| Heroku | Deploy Server |
| mLab | Hosting Database |
| GitHub Pages | Hosting pagine |

## Organization
### Branching
La gestione dei branch nella repository di GitHub avverrà seguendo  il paradigma GitFlow Workflow.
![GitFlow](https://i.imgur.com/Xm3iJIF.png)
### User stories
| User story | N. Release |
| ---------- | ---------- |
| L'utente può iscriversi alla piattaforma | 1 |
| L'utente può effettuare l'accesso alla piattaforma | 1 |
| L'utente può inserire un annuncio, che può essere un annuncio di ricerca alloggio, richiesta di acquisto, vendita libri, un'offerta di lavoro, segnalazione di smarrimento o pubblicità per un evento. | 1 |
| L'utente può inserire delle immagini relative all'annuncio. | 1 |
| L'utente può cancellare un annuncio | 1 |
| L'utente può visualizzare un annuncio | 1 |
| L'utente può visualizzare gli ultimi annunci inseriti nella pagina principale del sito | 1 |
| L'utente può cancellarsi dalla piattaforma | 1 |
| L'utente può modificare gli annunci creati | 1 |
| L'utente può mettersi in contatto con il creatore dell'annuncio | 2 |
| L'utente può filtrare le ricerche per luogo | 2 |
| L'utente può ricevere messaggi riguardanti gli annunci pubblicati | 2 |
| L'utente può salvare gli annunci visti | 2 |
| L'utente può votare l'inserzionista | 2 |

Nella suddivisone delle release si è deciso di sfruttare la prima per implementare le funzionalità di base del sito (ovvero tutta la parte relativa alla gestione degli annunci) e utilizzare la seconda per sviluppare le funzionalità avanzate (come la comunicazione interna al sito).

### Comunicazione
La comunicazione all'interno del team avverrà tramite Waffle e attraverso un gruppo Telegram

### Suddivisione compiti

| Compito | Studente |
| ------- | -------- |
| Front-End | Davide |
| Server | Fabio |
| Database | Giacomo |
