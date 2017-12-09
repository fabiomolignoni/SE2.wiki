## Componenti
| Applicazione | Utilizzo |
| ------------ | -------- |
| Node.js | Server |
| Telegram Bot API | API di Telegram per il bot |
| MongoDB | Database |
| Heroku | Deploy Server |
| mLab | Hosting Database |
| GitHub Pages | Hosting pagine |

L'applicazione sfrutterà molto GitHub per il deploy:
* le pagine del front-end verranno inserite all'interno di una cartella _docs_ e verranno hostate automaticamente tramite GitHub Pages
* il back-end verrà aggiornato automaticamente a ogni push su GitHub tramite la sincronizzazione offerta da Heroku.
Questo approccio ci permetterà di avere online sempre la versione più aggiornata.

Per quanto riguarda le API, queste verranno suddivise in due categorie:
* /users, dove sarà possibile aggiungere/aggiornare/eliminare/recuperare utenti
* /ads, dove sarà possibile aggiungere/aggiornare/eliminare/recuperare annunci