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
La scheda **Guida** nell'app (IT/DE/FR) riassume questi passi.

1. Apri l'indirizzo dell'app sul tablet (consigliato: "Aggiungi a schermata Home").
2. **Persone**: sul tablet principale incolla la lista da Excel (colonne B:O del Masterblatt). Con **Compila a blocco** riempi una colonna (es. classe) per più persone.
3. **Dati → Blocca lista**, poi **Scarica backup** e invialo ai tablet solo con un canale sicuro (es. Threema). Sui tablet: **Ripristina da backup**, prima di inserire risultati.
4. Nei test imposta la **Presenza** (presente, assente, dispensato, licenziato) e inserisci i risultati. In FTA e KKT puoi scegliere "Risultato finale" oppure "Tentativi" / "Giri e ostacoli" (KKT: punti = giri × 12 + ostacoli); il risultato finale si calcola da solo.
5. A fine inserimento ogni tablet scarica il **file per unione** (senza numero AVS) e lo invia al tablet principale con il canale sicuro.
6. Sul tablet principale: **Unisci file…**. Le persone sono abbinate per ID e controllate con nome e Jahrgang; i conflitti si risolvono a mano prima di applicare.
7. **Classifiche** e **Esporta Excel (.xlsx)** da Dati. Fai il backup a fine giornata.

## Dati e protezione dei dati
- Nessun dato lascia il dispositivo: il repository contiene solo l'app, nessun dato di persone.
- I dati sono salvati nel browser del singolo tablet. Cancellare i dati di navigazione o usare la navigazione privata li elimina: fai un **backup a fine giornata**.
- Backup e file per unione contengono nomi e risultati (il backup anche il numero AVS). Invia i file solo con il canale autorizzato per il servizio (p. es. Threema) e cancellali quando non servono più. Verifica la direttiva in vigore con il responsabile della protezione dei dati.

## Limiti
- Non incluse le stampe dei file Excel (Erfassungsliste, Profil, Radar, Laufblatt) né i menu AO a cascata.
- Le parole calcolate (erfüllt, gut, Hervorragend…) e J/N restano in tedesco in tutte le lingue.
- Le traduzioni dei termini militari in italiano e francese sono da verificare.
- Non ancora provata su tablet reali con dati reali: fai una prova generale prima dell'uso.
