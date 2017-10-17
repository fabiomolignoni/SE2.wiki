# Message In A Bot
Con _Message In A Bot_ gli studenti potranno trovare più facilmente un appartamento, andare alla ricerca di una festa per la serata, chiedere aiuto in caso di smarrimento di un oggetto o cercare un testo scolastico di seconda mano. L'interazione con un bot testuale e la suddivisione in categorie permetteranno di reperire l'informazione ricercata in brevissimo tempo.
### Group members
| Matricola | Nome  | Cognome | Indirizzo email |
| ------------- | ------------- | ------------- | ------------- |
| 178263 | Giacomo | Callegari | giacomo.callegari@studenti.unitn.it |
| 180362 | Davide | Schmidt | davide.schmidt@studenti.unitn.it |
| 180683 | Fabio | Molignoni | fabio.molignoni@studenti.unitn.it |

## Vision
* Attraverso il bot è possibile cercare, creare, cancellare gli annunci e inviare messaggi privati ad un utente.
![Risultati](https://i.imgur.com/7ZlrN4u.png)
* Attraverso il bot verranno visualizzati i risultati della ricerca 
* È possibile filtrare la ricerca attraverso i comandi laterali
![Prodotto](https://i.imgur.com/wrtRm6T.png)
* Cliccando un annuncio presente nella pagina dei risultati si possono visualizzare ulteriori dettagli sul prodotto
* È possibile commentare chiedendo ulteriori informazioni o contattare privatamente il venditore
![Profilo](https://i.imgur.com/rZInoZJ.png)
* La sezione "Le mie conversazioni" permette di gestire i messaggi privati

### Final demo
Durante la demo verranno mostrate le principali funzionalità dell'applicazione:
* iscrizione al sito
* accesso al sito
* ricerca
* ricerca con filtro
* inserimento di un annuncio
* eliminazione di un annuncio

### Acceptance strategy
L'applicazione verrà presentata ad un insieme di utenti che frequentano l'università, a cui verrà richiesto di eseguire funzioni base (iscrizione e accesso al sito, ricerca ed inserimento di un annuncio)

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

### User stories
| User story | N. Release |
| ---------- | ---------- |
| L'utente può iscriversi alla piattaforma | 1 |
| L'utente può effettuare l'accesso alla piattaforma | 1 |
| L'utente può inserire un annuncio, che può essere un annuncio di ricerca alloggio, richiesta di acquisto, vendita libri, un'offerta di lavoro, segnalazione di smarrimento o pubblicità per un evento. | 1 |
| L'utente può inserire delle immagini relative all'annuncio. | 1 |
| L'utente può cancellare un annuncio | 1 |
| L'utente può cancellarsi dalla piattaforma | 1 |
| L'utente può modificare gli annunci creati | 1 |
| L'utente può filtrare le ricerche per categoria | 1 |
| L'utente può mettersi in contatto con il creatore dell'annuncio | 2 |
| L'utente può filtrare le ricerche per luogo | 2 |
| L'utente può ricevere messaggi riguardanti gli annunci pubblicati | 2 |
| L'utente può salvare gli annunci visti | 2 |
| L'utente può votare un annuncio | 2 |


### Comunicazione
La comunicazione all'interno del team avverrà tramite Waffle e attraverso un gruppo Telegram

### Suddivisione compiti

| Compito | Studente |
| ------- | -------- |
| Front-End | Davide |
| Server | Fabio |
| Database | Giacomo |
