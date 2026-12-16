# MTGManager

**MTGManager** è un'applicazione multipiattaforma per **Android** e **Windows PC** progettata per gestire la tua collezione di *Magic: The Gathering*, i raccoglitori, i mazzi (con analisi avanzate dedicate a **Commander / EDH**), i prezzi multi-negozio e la sincronizzazione automatica tra dispositivi con architettura **Offline-First**.

---

## Download Ultima Versione

Scarica l'ultima release pubblicata direttamente dalla pagina [Latest Release (`latest-android`)](https://github.com/daniele96v/MTGManager-releases/releases/tag/latest-android):

| Piattaforma | File | Link Diretto |
| :--- | :--- | :--- |
| **Android** (Smartphone & Tablet) | `MTGManager-release.apk` | [Scarica APK Android](https://github.com/daniele96v/MTGManager-releases/releases/download/latest-android/MTGManager-release.apk) |
| **Windows PC** (x64) | `MTGManager-Windows-x64.msi` | [Scarica Installer Windows (.msi)](https://github.com/daniele96v/MTGManager-releases/releases/download/latest-android/MTGManager-Windows-x64.msi) |

---

## Funzionalità Principali

### Catalogo Carte Offline & Ricerca Avanzata
- **Database locale SQLite Offline-First**: consulta decine di migliaia di carte, testi Oracle, legalità e prezzi anche senza connessione internet.
- **Filtri rapidi e avanzati**: ricerca istantanea per nome, testo Oracle, colori e identità colore (con simboli MTG vettoriali interattivi), tipo, costo di mana (CMC), rarità, espansione, formato legale e fascia di prezzo.
- **Carte speciali & ristampe**: supporto completo per carte bifronte (DFC / Transform / Modal DFC con flip 3D), Split, Adventure, Meld, Token, zoom HD a schermo intero e cambio edizione/artwork in sovrimpressione.
- **Navigazione per espansione**: clicca sul set di qualsiasi carta per esplorare subito l'intera espansione.

### Collezione, Raccoglitori & Andamento Valore
- **Organizzazione flessibile**: gestisci **Raccoglitori** (*Collezione Principale*, *Scambi*, raccoglitori personalizzati), **Mazzi in Collezione** e **Liste / Wishlist** (escluse dal valore totale).
- **Dettagli per copia**: finitura (*Normal*, *Foil*, *Etched*), condizioni Cardmarket (*MT* → *PO*), lingua, note, flag **Proxy** (valutato €0,00 nel portfolio) e spostamento rapido tra raccoglitori.
- **Grafico Storico del Valore**: traccia automaticamente l'andamento del portfolio nel tempo (totale o singolo raccoglitore/mazzo) con minimo, massimo e variazione.
- **Ordinamento e raggruppamento personalizzabili**: 9 criteri di ordinamento (Data aggiunta, Nome, Prezzo, CMC, Colore WUBRG, Tipo, Rarità, Espansione & Numero, Quantità), direzione crescente/decrescente e raggruppamento multiplo.

### Deck Builder & Suite Completa Commander / EDH
- **Vista Mazzi moderna**: griglia a 2 colonne full-art su Android (con toggle Griglia/Lista, barra di ricerca mazzi e azioni rapide su pressione prolungata / menu `⋮`) e layout Master-Detail su PC (con menu contestuale su click destro).
- **Mazzi in Collezione**: monta un mazzo fisico spostando automaticamente le carte dai tuoi raccoglitori, rileva differenze (*Riconcilia*) e smonta il mazzo con 1 tap riportando ogni carta al proprio raccoglitore d'origine.
- **Validazione regole in tempo reale**: controllo formato (*Commander*, *Standard*, *Pioneer*, *Modern*, *Legacy*, *Vintage*, *Pauper*, *Brawl*, *Casual*), singleton/4x, identità colore e **alert automatici di cambio legalità**.
- **Report Avanzato & Rule 0**:
  - **Commander Bracket (1–5)** aggiornato alle definizioni WotC con rilevamento automatico di *Game Changers*, *Mass Land Denial*, *Extra Turns* e *Tutori*.
  - **Power Level (1.0 – 10.0)** e **Grafico Radar a 6 Assi** (*Manabase*, *Velocità*, *Consistenza*, *Interazione*, *Sinergia*, *Chiusura*).
  - **Salt Score, 11 Salt Families & 22 Salt Personalities** con *Loudest Card* e **Scheda Rule 0** copiabile con 1 clic.
  - **Analisi Matematica Manabase (Ipergeometrica)**: voti `0–100`, probabilità di Land Drop `T1–T6` e lista carte a rischio *Color Screw*.
- **Combo & Suggerimenti Live**:
  - Scheda **Combo** integrata con **Commander Spellbook** (combo complete e quasi complete con istruzioni passo-passo).
  - Scheda **EDHREC** con *Top Cards* e *High Synergy* per il tuo Comandante (filtrabili per *Solo carte possedute* e *Nascondi già nel mazzo*).
- **Statistiche & Simulatore Mano**: curva di mana, distribuzione colori vs fonti, ruoli funzionali confrontati con le medie EDHREC e simulatore mano iniziale con Mulligan.

### Scanner Fotocamera Android (OCR Offline)
- Scansione continua delle carte tramite fotocamera (CameraX + ML Kit) con riconoscimento offline sul catalogo locale.
- Coda di sessione persistente con revisione manuale, modifica massiva (*Foil/Normal*, *Main/Sideboard*), *Blocca Set* per l'apertura di bustine, indicatore copie già possedute, zoom/fuoco manuale e selettore lenti.

### Prezzi Multi-Negozio, Import/Export & Sync Cloud
- **Listini supportati**: **Cardmarket** (EUR), **TCGplayer** (USD), **Card Kingdom** (USD) e **Cardhoarder** (TIX) con conversione valuta EUR/USD.
- **Importazione & Esportazione**: importazione da file `.txt`/`.csv` (anche tramite **Drag & Drop** su PC) e da **URL pubblici Moxfield / Archidekt**; esportazione TXT e **Backup Locale JSON** completo.
- **Sincronizzazione Cloud PC ↔ Android**: sincronizzazione automatica e sicura del proprio account tra computer e smartphone.

### Personalizzazione & Interfaccia
- **4 modalità tema**: *Scuro*, *Nero OLED*, *Chiaro* e *Sistema*.
- **11 colori di accento selezionabili**: *Blu Nativo*, *Ambra*, *Oro*, *Verde Salvia*, *Turchese*, *Indaco*, *Lavanda*, *Corallo*, *Magenta*, *Rosso* e *Arancio* (sincronizzati tra dispositivi).

---

## Installazione & Aggiornamenti

### Android
1. Apri il link [Scarica APK Android](https://github.com/daniele96v/MTGManager-releases/releases/download/latest-android/MTGManager-release.apk) dal browser del telefono.
2. Apri il file `.apk` scaricato e, se richiesto, consenti l'installazione da app sconosciute.
3. **Aggiornamenti automatici**: all'avvio l'app verifica automaticamente se è disponibile una nuova versione e propone il download e l'installazione direttamente dall'app.
4. **Primo avvio**: vai in **Catalogo** (o **Impostazioni**) e scarica il catalogo carte + prezzi offline per abilitare ricerca istantanea, scanner e immagini.

### Windows PC
1. Scarica [MTGManager-Windows-x64.msi](https://github.com/daniele96v/MTGManager-releases/releases/download/latest-android/MTGManager-Windows-x64.msi).
2. Avvia l'installer `.msi` (crea automaticamente il collegamento nel Menu Start e sul Desktop).
3. Per aggiornare a una nuova versione è sufficiente installare il nuovo `.msi` sopra quello precedente (i database locali restano preservati).

---

## Sincronizzazione Cloud Personale (PC ↔ Android con Supabase gratuito)

MTGManager funziona **100% offline** anche senza alcun account. Se però vuoi sincronizzare automaticamente la tua collezione, i mazzi e le impostazioni tra **PC Windows** e **Android**, puoi collegare in 3 minuti un **tuo progetto gratuito su Supabase** (tutti i tuoi dati restano privati sotto il tuo controllo):

1. **Crea un progetto gratuito** su [supabase.com](https://supabase.com/) (*New Project*).
2. **Inizializza le tabelle**: nel menu a sinistra di Supabase apri **SQL Editor → New query**, incolla tutto il contenuto del file [**`supabase_setup.sql`**](https://github.com/daniele96v/MTGManager-releases/blob/main/supabase_setup.sql) e clicca **Run**.
3. *(Consigliato per uso personale)* In **Authentication → Providers → Email** puoi disattivare *"Confirm email"* se vuoi accedere subito senza attendere l'email di conferma.
4. **Copia URL e Chiave Pubblica**: vai su **Project Settings → API** (o *API Keys*) e copia:
   - **Project URL** (es. `https://xxxxxxxx.supabase.co`)
   - **Publishable Key** (es. `sb_publishable_...`, oppure la chiave pubblica `anon`)
5. **Collega i tuoi dispositivi**: apri **MTGManager → Impostazioni → Account & Sincronizzazione Cloud** sia su **Windows** che su **Android**, incolla **Project URL** e **Publishable Key** e clicca **Salva configurazione server**.
6. **Crea l'account e sincronizza**: su uno dei due dispositivi seleziona **Nuovo account**, inserisci la tua email e una password (lascia pure vuoto *Codice invito*) e registrati; sull'altro dispositivo fai **Accedi** con le stesse credenziali. Se entrambi i dispositivi hanno già dati locali, l'app ti chiederà se unirli (**Unisci locale + cloud**) o mantenere solo quelli cloud.

---

## Fonti Dati & Note Legali

- Dati carte, legalità, immagini e simbologia: [Scryfall](https://scryfall.com/)
- Listini prezzi multi-negozio: [MTGJSON](https://mtgjson.com/) & Scryfall
- Analisi Combo & Bracket: [Commander Spellbook](https://commanderspellbook.com/)
- Raccomandazioni e benchmark Commander: [EDHREC](https://edhrec.com/)

*MTGManager è un progetto fan-made non ufficiale conforme alla Fan Content Policy di Wizards of the Coast. Magic: The Gathering e i relativi marchi, immagini e simboli appartengono a Wizards of the Coast LLC.*
