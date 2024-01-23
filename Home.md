# Mosrti da Tasca
## Corso di Mobile Computing 2023/2024
## Versione 1.1.1

### Introduzione
Scopo del progetto è la realizzazione di un prototipo di client per un gioco online geo- referenziato. Nel gioco, alcuni mostri (ovviamente virtuali) sono distribuiti in coordinate geografiche corrispondenti al mondo reale. Ogni giocatore si deve spostare nel mondo reale, trovare dei mostri e sconfiggerli. Nel combattere contro i mostri, l’utente perde dei punti vita. L’utente può guadagnare punti vita trovando delle caramelle virtuali, posizionate in coordinate geografiche del mondo reale. Alcuni oggetti virtuali, chiamati artefatti, sparsi per il mondo, potenziano il giocatore. Ogni volta che un utente sconfigge un mostro, guadagna punti esperienza. Una classifica mostra chi ha più punti esperienza, tra gli utenti in gioco.
Ogni volta che un mostro viene sconfitto, sparisce e il server ne crea uno identico in un’altra posizione della mappa. Il funzionamento è analogo per le caramelle e gli artefatti.

### Descrizione del sistema
Il sistema è composto da un server (fornito dal docente), e da un client, che dovrà essere realizzato dagli studenti. Le funzionalità descritte nel seguito dovranno essere accessibili via applicazione mobile.
* **Registrazione implicita.** Ogni utente dispone di un numero di sessione che lo identifica rispetto al server. Al primo avvio l’applicazione richiede un numero di sessione al server e poi lo memorizza in modo persistente. In tutte le comunicazioni tra client e server, il client indica il proprio numero di sessione.
* **Profilo.** Nella schermata di profilo l’utente vede il proprio nome utente, la propria immagine di profilo, i propri punti vita, i propri punti esperienza e gli artefatti equipaggiati (ci sono tre categorie di artefatti, un utente può avere un solo artefatto per ogni categoria). L’utente può modificare nome utente e immagine di profilo. All’inizio del gioco l’utente ha 100 punti vita e 0 punti esperienza. Inoltre, l’utente può modificare l’opzione “condividi mia posizione con altri giocatori” (sarà chiarito in seguito a cosa serve questa opzione).
* **Mappa di gioco.** L’utente può vedere sulla mappa la propria posizione e gli oggetti virtuali nei paraggi. Con “oggetti virtuali” intendiamo i mostri, le caramelle e gli artefatti. L’utente vede anche la posizione degli utenti nei paraggi che hanno attivato l’opzione “condividi mia posizione con altri giocatori”. Selezionando un oggetto virtuale o un utente se ne mostra il dettaglio (vedi sotto). Per quanto riguarda la visualizzazione degli oggetti sulla mappa, ci sono due approcci possibili: 1) mostrare un generico marcatore per tutti gli oggetti dello stesso tipo (es: un marcatore per i mostri, uno per le caramelle, uno per gli artefatti) e un marcatore per gli utenti, oppure 2) mostrare come marcatore di uno specifico oggetto virtuale, l’immagine di quello specifico oggetto virtuale (analogo per gli utenti). Entrambe le soluzioni sono valide.
* **Lista oggetti.** L’utente può vedere in una lista gli oggetti virtuali nei paraggi. Per ognuno ne mostra i dettagli (inclusa l’immagine) e il fatto che sia “a portata di mano” (concetto spiegato nel seguito). Selezionando un elemento dalla lista, l’app ne mostra il dettaglio.
* **Dettaglio di un oggetto virtuale.** Una schermata mostra i dettagli di un mostro, caramella o artefatto. Se l’oggetto è “a portata di mano” (concetto spiegato nel seguito) l’utente lo può attivare (cioè combattere un mostro, mangiare una caramella o equipaggiare un artefatto).
* **Combattimento.** Ogni mostro è caratterizzato da: un nome, un’immagine, la posizione e un livello. Quando l’utente attiva un mostro (cioè lo combatte) perde punti vita compresi tra [livello_mostro, 2*livello_mostro], valore scelto casualmente dal server. L’applicazione informa il giocatore di quanti punti vita potrebbe perdere prima di combattere. Se un utente perde più punti vita di quelli che ha, muore e questo significa che perde tutti i punti esperienza, tutti gli oggetti equipaggiati e torna in vita con 100 punti vita. Se invece sopravvive, guadagna punti esperienza pari al livello del mostro sconfitto.
* **Ricarica.** Ogni caramella è caratterizzata da: un nome, un’immagine, la posizione e un livello. Quando l’utente attiva una caramella (cioè la mangia) guadagna punti vita compresi tra [livello_caramella, 2*livello_caramella], valore scelto casualmente dal server. Il valore dei punti vita non può mai superare 100 (a meno di possedere un artefatto, vedi sotto).
* **Artefatti.** Ogni artefatto è caratterizzata da: un nome, un’immagine, un tipo, la posizione e un livello. Il tipo può essere “arma”, “armatura”, “amuleto”. Ogni utente può possedere un solo artefatto di ogni tipo, dunque quando ne attiva uno (cioè lo equipaggia) automaticamente lascia cadere quello precedentemente indossato.
* * Le armi permettono di sconfiggere i mostri subendo meno danni. I danni subiti sono diminuiti in una percentuale definita dal livello dell’arma. Per esempio un’arma di livello 20 permette di subire il 20% in meno dei danni durante un combattimento.
* * Le armature permettono di aumentare il numero massimo di punti vita. Per esempio con un’armatura di livello 20 il numero massimo di punti vita è 120.
* * Amuleto permette di aumentare la distanza alla quale gli oggetti virtuali sono considerati a portata di mano. Senza nessun artefatto di tipo “amuleto”, gli oggetti virtuali sono considerati a portata di mano se si trovano a 100m dall’utente. Un artefatto di tipo amuleto aumenta tale distanza in modo proporzionale al suo livello (aumenta la distanza di x% dove x è il livello dell’amuleto). Per esempio un artefatto di tipo amuleto di livello 20 permette di raggiungere oggetti virtuali a 120m.
* **Classifica.** L’utente può vedere la classifica dei primi 20 giocatori, ordinati per punti esperienza. Per ciascuno vede: nome, immagine di profilo e punti esperienza. Selezionando un giocatore dall’elenco, si vede la schermata di dettagli utente di quell’utente.
* **Dettagli utente.** Mostra i dettagli di un utente: nome, immagine di profilo, punti vita, punti esperienza. Inoltre, se quell’utente ha autorizzato la condivisione della propria posizione, ne mostra la posizione sulla mappa.

La progettazione dello schema di navigazione e delle singole schermate è a discrezione degli studenti. Gli studenti possono scegliere lo stile grafico che preferiscono. In linea di principio, lo stile dovrebbe essere coerente con lo stile degli oggetti (testo e immagini) mandate dal server. Per questo progetto, l’importante è che l’applicazione sia coerente e ben caratterizzata graficamente, non è un problema se non è coerente con i dati (testo e immagini) mandate dal server. Si ricorda tuttavia che la UX deve essere consistente con un gioco.

### Comunicazione con il server
Le API rese disponibili dal server sono documentate nel seguito.
URL base: https://develop.ewlab.di.unimi.it/mc/mostri/

Chiamata
* /users (POST) --> Il numero di sessione (nel seguito chiamato sid), diverso per ogni utente e lo user id (uid)
* /objects (GET) --> Ritorna gli oggetti virtuali nei paraggi dell’utente. Per ogni oggetto ritorna l’ID, la posizione e il tipo
* /objects/ID (GET) --> Ritorna i dettaglio per l’oggetto virtuale identificato dal ID specificato
* /objects/ID/activate (POST) --> Attiva l’oggetto con l’ID specificato. Ritorna i dati dell’utente (se è morto, vita, esperienza, l’ID dei tre artefatti)
* /users (GET) --> Ritorna gli utenti che hanno abilitato la condivisione e che si trovano nei paraggi dell’utente. Per ogni utente ritorna l’ID, i punti vita, l’esperienza, il numero di versione del profilo, la posizione e il timestamp di quando la posizione è stata comunicata, vita e esperienza.
* /users/ID (GET) --> Ritorna i dettaglio per l’utente identificato dal ID specificato
* /users/ID (PATCH) --> Aggiorna “name”, “picture” e “positionshare” (cioè l’intenzione di condividere la posizione con gli altri giocatori) ai valori indicati in input. Ciascuno dei tre parametri può essere omesso, ma almeno uno dei tre deve essere indicato.
* /ranking (GET) --> Ritorna l'elenco dei primi 20 utenti, ordinati per esperienza. Per ogni utente restituisce uid, life, experience, profileversion e positionshare.
Se positionshare è vero, restituisce anche lat e lon.

### Semplificazioni
Si osservi che il sistema è un prototipo e dunque molti aspetti non strettamente necessari sono ignorati. Questo include:
* Le tecniche per garantire la sicurezza sono molto basiche e non sono adottate tecniche di protezione della privacy.
* Il sistema non è protetto contro client che hanno un comportamento malevolo (es: sarebbe semplice scrivere un client che continua a sconfiggere mostri e a mangiare caramelle anche se l’utente non è effettivamente nelle vicinanze).
* Si richiede di implementare solo le funzionalità descritte in questo documento; molte funzionalità generalmente necessarie non sono richieste.
* Si richiede di implementare il client in una sola lingua (Italiano o Inglese, a scelta dello studente). Però l’implementazione deve essere consistente e in una lingua sola.
* Tutte le immagini dei mostri e delle caramelle sono quadrate. Le immagini dei profili sono create dagli utenti e possono avere qualunque form factor.
* Nel progetto sono adottate le due seguenti tecniche di ottimizzazione delle prestazioni:
* Gli stessi oggetti virtuali si possono ripetere più volte. Ad esempio un mostro con ID=1 può comparire più volte nel corso del tempo. Per questo motivo il dispositivo mobile deve memorizzare in modo persistente i dati degli oggetti virtuali e richiederli al server solo
quando non disponibili.
* Gli utenti hanno associato un numero di versione del profilo. Quando il profilo viene
modificato, il numero viene incrementato dal server. Il client deve memorizzare i dati di un utente in modo persistente e richiederli al server solo quando non sono disponibili in locale.
* Si possono caricare solo immagini di dimensione inferiore ai 100KB. Tenete presente che il vincolo è imposto sul server in base alla lunghezza della rappresentazione in base64, dunque 100KB è un valore indicativo (potrebbe essere che un’immagine di esattamente 100KB sia rifiutata e/o troncata).
* La lunghezza massima del nome utente è di 15 caratteri.
* Nel progetto non sono considerati i problemi di sincronizzazione distribuita. Es: mentre un utente affronta un mostro, lo stesso mostro potrebbe essere stato appena sconfitto da un altro giocatore.
* Non sono previste modalità per fare in modo che il server comunichi nuove informazioni al client in modo asincrono. È dunque compito degli studenti fare in modo che l’applicazione client aggiorni periodicamente le informazioni di proprio interesse (es: gli oggetti sulla mappa).

### Osservazioni Importanti
È vietato caricare immagini o altri dati personali degli studenti o di altre persone (tutti i dati devono essere inventati).
È proibito caricare immagini e/o messaggi di testo inappropriati o protetti da copyright. Analogamente è proibito utilizzare numeri di sessione di altri utenti. L’inosservanza di tali disposizioni comporta l’impossibilità dello studente responsabile a partecipare alle prove d’esame per un numero di appelli deciso dal docente e la segnalazione di quanto accaduto al consiglio di coordinamento didattico.
Tenete presente che la vostra applicazione riceverà dati forniti anche da altri utenti. Dovete ad esempio gestire il caso in cui l’immagine sia trasmessa in modo errato. Per convenzione, decidiamo che l’immagine Base64 inviata al server non deve contenere il prefisso HTML per le immagini.

### Testing
Allo scopo di facilitare il testing dell’applicazione si applicano le seguenti tecniche.
* Gli oggetti hanno una posizione fissa e non si spostano (es: dopo che un mostro è stato affrontato rimane nello stesso punto in cui era). Questo chiaramente rende il gioco molto
sciocco, ma ne semplifica anche molto il testing.
* Vengono rese disponibili due chiamate che non devono essere implementate dal client,
ma solo utilizzate dal programmatore esternamente al client (es: su postman) per creare e distruggere degli oggetti virtuali.