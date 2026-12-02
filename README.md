# SportToolSan42

Auswertung Sportprüfungen: app web in un solo file (`index.html`) per valutare **FTA, KKT, HiBa Halle e MSL Ausb**.
Interfaccia in **italiano, tedesco e francese** (pulsante IT | DE | FR in alto a destra).

Indirizzo dell'app (dopo l'attivazione di GitHub Pages): <https://panzadabira.github.io/SportToolSan42/>

## Cosa fa
- Anagrafica inserita una sola volta, valida per tutti i test.
- Calcolo di punti, valutazioni, note, qualifiche e MSL Brevet con le tabelle e le formule dei file Excel (verificate contro i file originali).
- Incolla lista e risultati da Excel, classifiche, export Excel (.xlsx) e CSV, backup JSON.
- Lavoro con più tablet: blocco lista, distribuzione, file per unione e unione per ID con gestione dei conflitti.

## Come si usa
1. Apri l'indirizzo dell'app sul tablet (consigliato: "Aggiungi a schermata Home").
2. **Persone**: inserisci o incolla la lista (colonne B:O del Masterblatt).
3. Inserisci i risultati nelle schede FTA, KKT, HiBa Halle, MSL Ausb (o usa "Incolla risultati").
4. **Classifiche** per classifica e stampa; **Dati** per export e backup.

### Più tablet
1. Sul tablet principale carica la lista e premi **Blocca lista**.
2. Scarica il backup e caricalo sugli altri tablet con **Ripristina da backup** (prima di inserire risultati).
3. A fine inserimento ogni tablet scarica il **file per unione** (senza numero AVS).
4. Sul tablet principale: **Unisci file…**. Le persone sono abbinate per ID e controllate con nome e Jahrgang; i conflitti si risolvono a mano prima di applicare.

## Dati e protezione dei dati
- Nessun dato lascia il dispositivo: il repository contiene solo l'app, nessun dato di persone.
- I dati sono salvati nel browser del singolo tablet. Cancellare i dati di navigazione o usare la navigazione privata li elimina: fai un **backup a fine giornata**.
- Backup e file per unione contengono nomi e risultati (il backup anche il numero AVS). Invia i file solo con il canale autorizzato per il servizio (p. es. Threema) e cancellali quando non servono più. Verifica la direttiva in vigore con il responsabile della protezione dei dati.

## Limiti
- Non incluse le stampe dei file Excel (Erfassungsliste, Profil, Radar, Laufblatt) né i menu AO a cascata.
- Le parole calcolate (erfüllt, gut, Hervorragend…) e J/N restano in tedesco in tutte le lingue.
- Le traduzioni dei termini militari in italiano e francese sono da verificare.
- Non ancora provata su tablet reali con dati reali: fai una prova generale prima dell'uso.
