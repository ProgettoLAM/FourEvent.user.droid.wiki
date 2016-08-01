## 29 Luglio - primo giorno

Per questa iterazione ci occupiamo del caso d'uso registrazione e login dell'user.

Valentina si occuperà della parte del layout, mentre Gianmarco della parte Java.
Si crea la classe Utente (con Builder e static chaining), con i seguenti parametri:
- ID
- Email
- Password
- Nome e cognome (da aggiungere successivamente)

Dobbiamo valutare la modalità di salvataggio del contesto, per verificare se l'user è stato loggato o meno.
(Sono state utilizzate le SHARED_PREFERENCES)
