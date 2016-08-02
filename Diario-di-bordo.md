-Ogni iterazione ha durata di 5 giorni-

# 29 Luglio, 2 Agosto - Iterazione 1 

Per questa iterazione ci occupiamo del caso d'uso registrazione e login dell'user.

Valentina si occuperà della parte del layout, mentre Gianmarco della parte Java.
Si crea la classe Utente (con Builder e static chaining), con i seguenti parametri:
- Email, Password **obbligatori**
- Nome e cognome **opzionali**

Dobbiamo valutare la modalità di salvataggio del contesto, per verificare se l'user è stato loggato o meno.
(Sono state utilizzate le SHARED_PREFERENCES).

Creazione dell'utente, con i dati immessi nella registrazione, e chiamata Volley per fare una richiesta PUT nel database di Mongo ed inserirlo. (backend del server)

Classe di utility per non fare il cast nel findviewbyid (**TODO**), SplashActivity (con controllo se l'utente già è loggato o no) e backend in node.js & mongodb.

Completato backend per login/registrazione, create due API : /api/user
- put (registrazione) 
- post (login, per non inviare password in chiaro nell'uri)

Completato client unico per richieste volley

---

L'activity principale è la SplashActivity, che mostra l'icona dell'applicazione, mentre controlla che esista un utente nelle SharedPreferences.

E' stata creata una classe UserManager che consente di editare e leggere le SharedPreferences, e salvare oggetti sotto forma di stringhe in formato JSON. La classe User utilizza i design pattern di Builder e chaining, ed ha tutte le proprietà "public final" per non sprecare memoria con getter e setter inutili nel mobile.

Nel caso in cui l'utente non esista, viene aperta l'activity corrispondente. Utilizzando la libreria di Volley per effettuare richieste HTTP, si è eseguita una PUT per "registrare" l'utente. Una classe VolleyRequest si occupa di inizializzare la RequestQueue, mentre la classe CustomJsonRequest è effettivamente la richiesta da aggiungere alla RequestQueue.

Il passaggio da un activity ad un altra è eseguito con l'Intent.

###Diagramma casi d'uso

![casi d'uso iterazione 1](img/it1_uc.jpg)
