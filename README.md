# SportToolSan42

Auswertung Sportprüfungen: app web in un solo file (`index.html`) per valutare **FTA, KKT, HiBa Halle e MSL Ausb**, con la scheda **SSU SPORT** per le note finali.
Interfaccia in **italiano, tedesco e francese** (pulsante IT | DE | FR in alto a destra).

Indirizzo dell'app: <https://panzadabira.github.io/SportToolsan42/>

## Cosa fa
- Anagrafica inserita una sola volta, valida per tutti i test (con classe / sezione).
- Calcolo di punti, valutazioni, note, qualifiche e MSL Brevet con le tabelle e le formule dei file Excel (verificate contro i file originali, vedi "Limiti").
- **FTA**: risultato finale oppure singoli tentativi (medicinale, salto in lungo da fermo, equilibrio su una gamba); resistenza su pista oppure navetta 20 m.
- **KKT**: punti = giri × 12 + ostacoli, anche inserendo giri e ostacoli a mano.
- **Timer** per l'uso in campo (vedi sotto).
- **SSU SPORT** (DE: UOS SPORT, FR: ESO SPORT): note 1-10 e 1-5 di FTA, KKT e HiBa Halle con le due medie, ed esportazione delle note in Excel per i capoclasse.
- Numero di pettorina (posizione nella lista Persone) visibile in tutte le schede, filtro per classe e ricerca.
- Incolla lista e risultati da Excel, classifiche (anche in CSV), export Excel (.xlsx), backup JSON.
- Lavoro con più tablet: blocco lista, distribuzione, file per unione e unione per ID con gestione dei conflitti.
- Guida integrata (pulsante **Guida** in alto, accanto alla lingua) con cinque voci: installazione e dati, più tablet, FTA, KKT e HiBa, SSU SPORT ed export.

## Timer
Si aprono con il pulsante **⏱ TIMER** accanto a "Tentativi" (FTA) o a "Giri e ostacoli (a mano)" (KKT). I numeri delle persone si scelgono toccandoli (con menu classe e "Tutta la classe") o scrivendoli in "Numeri in gara".
- **FTA**: Forza del tronco (Rumpfkraft), Pista di atletica (Rundbahn) e Navetta 20 m (20m-Pendellauf). Un cronometro unico con "Via"; una tessera per postazione (numero postazione, pettorina, nome): toccandola il tempo va nella lista. "Annulla ultimo" corregge.
- **KKT**: 12 minuti per persona con partenza singola (o "Via a tutti"). Ogni tocco sulla tessera = +1 giro (− toglie un giro, × annulla la partenza). Da 11:00 la tessera lampeggia; a 12:00 il cronometro si ferma e si inseriscono l'ostacolo raggiunto (0-11) e il salvataggio nelle colonne KKT.
- I cronometri continuano anche dopo un ricaricamento della pagina. Cronometri e selezione dei numeri restano sul dispositivo e non vanno in backup né nei file per unione.

## Come si usa
La scheda **Guida** nell'app (IT/DE/FR) riassume questi passi.

1. Apri l'indirizzo dell'app sul tablet (consigliato: "Aggiungi a schermata Home").
2. **Persone**: sul tablet principale incolla la lista da Excel (colonne B:O del Masterblatt). Con **Compila a blocco** riempi una colonna (es. classe / sezione) per più persone.
3. **Dati → Blocca lista**, poi **Scarica backup** e invialo ai tablet solo con un canale sicuro (es. Threema). Sui tablet: **Ripristina da backup**, prima di inserire risultati.
4. Nei test imposta la **Presenza** (presente, assente, dispensato, licenziato) e inserisci i risultati, a mano o con i timer. Con i tentativi il risultato finale si calcola da solo.
5. A fine inserimento ogni tablet scarica il **file per unione** (senza numero AVS) e lo invia al tablet principale con il canale sicuro.
6. Sul tablet principale: **Unisci file…**. Le persone sono abbinate per ID e controllate con nome e Jahrgang. L'unione aggiunge solo i valori mancanti; se due tablet hanno valori diversi per la stessa disciplina si sceglie "qui" o "file", e la scelta vale per tutti i tentativi della disciplina. I tentativi arrivano solo se sono stati inseriti in modalità "Tentativi".
7. **SSU SPORT**: note delle tre discipline e "Esporta note (.xlsx)" (un foglio per classe, senza AVS; rosso = insufficiente, nero = non svolto con il motivo). **Classifiche** e **Esporta Excel (.xlsx)** da Dati. Fai il backup a fine giornata.

## Dati e protezione dei dati
- Nessun dato lascia il dispositivo: l'app non invia dati a nessun server e il repository contiene solo l'app, nessun dato di persone.
- I dati sono salvati nel browser del singolo tablet. Cancellare i dati dei siti o i cookie, usare la navigazione privata o cambiare browser/indirizzo li fa sparire: fai un **backup a fine di ogni disciplina e a fine giornata**.
- Backup e file per unione contengono nomi e risultati (il backup anche il numero AVS). Invia i file solo con il canale autorizzato per il servizio (p. es. Threema, non WhatsApp) e cancellali quando non servono più. Verifica la direttiva in vigore con il responsabile della protezione dei dati.
- L'app non ha password né cifratura propria: usa il blocco schermo con codice sui dispositivi e cancella i dati dai telefoni privati a fine giornata.
- Proteggi l'account GitHub che pubblica l'app con la verifica in due passaggi.

## Limiti
- Non incluse le stampe dei file Excel (Erfassungsliste, Profil, Radar, Laufblatt) né i menu AO a cascata.
- Le parole calcolate (erfüllt, gut, Hervorragend…) e J/N restano in tedesco in tutte le lingue.
- Le traduzioni dei termini militari in italiano e francese sono da verificare.
- Verifica contro Excel: FTA, KKT, HiBa Halle e MSL Ausb confrontate con migliaia di casi casuali, senza differenze di calcolo. Due comportamenti dell'Excel originale non sono replicati: Ausdauer/Pendel tra 0:50 e 0:59 (Excel dà il massimo dei punti, l'app 0 punti) e MSL con "disp" in TP1, TP2.x o nota d'esperienza (Excel calcola le medie contando il testo come 0, l'app lascia vuoto).
- Classifiche ed esportazione Excel non sono verificate allo stesso modo.
- I timer non sono stati provati su una giornata di test intera: fai una prova generale con 3-4 persone prima dell'uso.
