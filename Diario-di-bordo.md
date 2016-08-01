-Ogni iterazione ha durata di una settimana-

## Venerdì 29 Luglio - prima iterazione

Per questa iterazione ci occupiamo del caso d'uso registrazione e login dell'user.

Valentina si occuperà della parte del layout, mentre Gianmarco della parte Java.
Si crea la classe Utente (con Builder e static chaining), con i seguenti parametri:
- ID
- Email
- Password
- Nome e cognome (da aggiungere successivamente)

Dobbiamo valutare la modalità di salvataggio del contesto, per verificare se l'user è stato loggato o meno.
(Sono state utilizzate le SHARED_PREFERENCES).

Creazione dell'utente, con i dati immessi nella registrazione, e chiamata Volley per fare una richiesta PUT nel database di Mongo ed inserirlo. (backend del server)

Classe di utility per non fare il cast nel findviewbyid, SplashActivity (con controllo se l'utente già è loggato o no) e backend in MongoDB.

Parte relativa alla scelta delle categorie da parte dell'utente, dopo essersi registrati.


