-Ogni iterazione ha durata di 5 giorni-

# 29 Luglio, 2 Agosto - Iterazione 1 

Per questa iterazione ci si occupa del caso d'uso registrazione e login dell'utente.

Valentina si occuperà della parte del layout, mentre Gianmarco della parte Java.
Si crea la classe Utente (con Builder e static chaining), con i seguenti parametri:
- Email, Password **obbligatori**
- Nome e cognome **opzionali** (TODO)

Necessaria la valutazione della modalità di salvataggio dell'utente, per verificare se è loggato o meno, e la creazione dell'utente, con i dati immessi nella registrazione. Chiamata HTTP, tramite libreria **Volley** per fare una richiesta PUT/POST al web service e gestire il database mongodb.

- put (registrazione) 
- post (login, per non inviare password in chiaro nell'uri)

L'activity principale è la **SplashActivity**, che mostra l'icona dell'applicazione, mentre controlla che esista un utente nelle SharedPreferences.

E' stata creata una classe **UserManager** che consente di editare e leggere le SharedPreferences, e salvare oggetti sotto forma di stringhe in formato JSON. La classe User utilizza i design pattern di Builder e chaining, ed ha tutte le proprietà "public final" per non sprecare memoria con getter e setter inutili nel campo mobile.

Nel caso in cui l'utente non esista, viene eseguita l'activity corrispondente alla registrazione. Utilizzando la libreria di Volley per effettuare richieste HTTP, si è eseguita una PUT per "registrare" l'utente. Una classe **VolleyRequest** si occupa di inizializzare la **RequestQueue**, mentre la classe **CustomJsonRequest** è effettivamente la richiesta da aggiungere alla RequestQueue.

Per ogni richiesta è sufficiente istanziare un oggetto **CustomJsonRequest** ed eseguire l'override delle interfaccie Listener e VolleyError.

Il passaggio da un activity ad un altra è eseguito tramite l'Intent, in un secondo momento sarà necessario implementare l'interfaccia **Parcelable** (più ottimizzante di Serializable, in ambiente mobile) per gestire il passaggio di oggetti complessi tra le Activity.

E' stato istanziato un ProgressDialog per bloccare il thread principale, durante la registrazione e login

###Diagramma casi d'uso

![casi d'uso iterazione 1](img/it1_uc.jpg)

# 9 Agosto, 13 Agosto - Iterazione 2
In questa iterazione Valentina si occuperà della divisione delle categorie che l'utente sceglierà dopo essersi registrato.
Come prima cosa, si svilupperà il lato grafico, utilizzando un GridLayout ed un metodo di selezione temporaneo delle categorie cliccate.

Si è creato uno steppers per far completare il profilo all'utente. Il primo step tratta dell'inserimento dei dati personali, il secondo della scelta delle categorie ed il terzo della spiegazione dei microcrediti ( per ora lasciato in bianco).

E' stato realizzato un manager per il salvataggio degli stati dei singoli step.
Alla creazione dell'utente sono stati aggiunti dei campi opzionali nel Builder

