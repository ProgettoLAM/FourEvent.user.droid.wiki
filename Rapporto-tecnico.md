###Iterazione 1 - Registrazione

L'activity principale è la **SplashActivity**, che mostra l'icona dell'applicazione, mentre controlla che esista un utente nelle SharedPreferences.

E' stata creata una classe **UserManager** che consente di editare e leggere le SharedPreferences, e salvare oggetti sotto forma di stringhe in formato JSON. La classe **User** utilizza i design pattern di Builder e chaining, ed ha tutte le proprietà "public final" per non sprecare memoria con getter e setter inutili nel mobile.

Nel caso in cui l'utente non esista, viene aperta l'activity corrispondente. Utilizzando la libreria di **Volley** per effettuare richieste HTTP, si è eseguita una PUT per "registrare" l'utente. Una classe **VolleyRequest** si occupa di inizializzare la **RequestQueue**, mentre la classe **CustomJsonRequest** è effettivamente la richiesta da aggiungere alla RequestQueue.

Il passaggio da un activity ad un altra è eseguito con l'**Intent**.
