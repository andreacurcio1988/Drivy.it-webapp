Stile urbano e pulito per un'app che accompagna ragazzi e famiglie verso la patente, e per il gestionale che le autoscuole usano ogni giorno. L'urbano viene dalla **strada vera** — segnaletica, asfalto, linee di mezzeria, numeri da cartello — non dai graffiti: deve piacere a un diciassettenne e sembrare serio a un titolare di autoscuola.

## Voce e testi

- Scrivi in italiano, dando del **tu** allo studente ("Hai completato il capitolo"). Nel gestionale per le autoscuole usa un tono neutro e operativo ("Visita medica in scadenza il 12/11").
- Niente slogan in inglese: "La strada è tua", non "The future is yours".
- Frasi brevi, verbi d'azione sui bottoni: "Inizia il quiz", "Apri il capitolo", "Prenota la guida". Mai "Clicca qui".
- Maiuscola solo all'inizio della frase, tranne lo stile `hero`, che va sempre in maiuscolo.
- Incoraggia senza esagerare: "Ci sei quasi, ripassa 3 domande" invece di "Fantastico!!!".
- Niente emoji decorative nei testi.

## Colori

- Sfondo di pagina `surface`; card, fogli e campi in `surface-raised` con bordo `line`. Lo studio (teoria, quiz) e il gestionale stanno sempre su fondo chiaro.
- Testo principale `ink`, secondario `muted`. I link su fondo chiaro sono `ink` sottolineati.
- `brand` (lime) è il colore delle azioni e dei progressi: un solo bottone principale per schermata, fondo `brand` con testo `ink`. Il lime **non è mai un colore di testo su fondo chiaro**.
- `night` (blu notte) è la superficie d'impatto: hero del sito, card "Il tuo percorso", risultato del quiz. Al massimo un blocco `night` per schermata dell'app; sopra, testo `on-night`, secondario `night-muted`, numeri e accenti in `brand`. Le linee e i binari su `night` (parte da fare delle barre, bordi dei riquadri, segnaposto di foto e video) sono `night-line` (#2b3850), mai usato per il testo.
- `brand-soft` segnala ciò che è selezionato o attivo (tab, chip, capitolo corrente), con testo `ink`.
- `success` e `danger` indicano esiti e scadenze e vanno **sempre** accompagnati da un'icona o da una parola ("Corretta", "Scaduta"): hanno luminosità simile e da soli non sono distinguibili per chi è daltonico.
- Anello di focus: 2px pieno in `ink` con 2px di distacco su fondo chiaro, in `brand` su `night`.

## Caratteri

- Due famiglie da Google Fonts: Big Shoulders Display (`display`) per l'impatto, Figtree (`sans`) per tutto il resto. Su Android vanno incluse nel pacchetto dell'app.
- `hero` solo per hero, onboarding e risultato quiz, in maiuscolo, massimo 4-5 parole. `stat` per i numeri grandi (92%, 340 XP, 12 allievi in scadenza).
- Nelle schermate di studio niente stile `display` condensato: `display` (Figtree) per il titolo di schermata, `title` per le sezioni, `subtitle` per capitoli e testo delle domande, `body` per i contenuti, `label` per bottoni e tab, `caption` per i metadati.

## Spazi e forme

- Margine laterale dello schermo e padding delle card `space-4`; tra sezioni `space-6`; tra righe di una lista `space-3`; tra icona e testo `space-2`.
- Gli altri spazi hanno un uso solo: `space-1` (4) tra i trattini delle barre e tra icona e parola nei badge; `space-5` (20) per il padding delle card del gestionale; `space-8` (32) tra testata di sezione e contenuto nel sito.
- Card e bottoni `radius-md`; input, chip e badge `radius-sm`; nodi del percorso teoria e barre di progresso `radius-pill`; casella di spunta `radius-xs`.
- Profondità data da `surface-raised` + bordo `line`, non da ombre forti.
- Ogni elemento che si tocca ha un'area di almeno `touch` (44). Se deve sembrare più piccolo (pillole da 36, link brevi), l'area resta 44 e cambia solo l'aspetto: bordo trasparente sopra e sotto con `background-clip: padding-box` e contorno come ombra interna, oppure margine negativo sui link isolati.

## Motivi grafici

- Il motivo del marchio è la **segnaletica orizzontale**: tratteggi a pillola come la linea di mezzeria, in `brand` su `night` o in `night` su `brand`. Si usa come "strada" del percorso teoria, nelle barre di progresso e come separatore decorativo negli hero.
- Niente graffiti, colature o scritte spray nell'app e nel gestionale; si possono usare occasionalmente nei contenuti social.
- Foto: persone vere su strada, luce naturale, mai come sfondo dietro a testo lungo.

## Iconografia

- Icone a linea, tratto uniforme, angoli arrotondati (es. Material Symbols Rounded, coerenti con l'app Android attuale), in `ink` o `muted`; in `on-night` su `night`.
- Ogni stato (bloccato, disponibile, completato, corretta, sbagliata) ha la sua icona oltre al colore.

## Logo

- Il nome è provvisorio e non c'è ancora un logo: scrivi il nome in Big Shoulders Display 800, colore `ink` (o `on-night` su `night`), senza simboli disegnati.

## Componenti dell'app (telefono)

Misure fisse, uguali in tutte le schermate. Servono a Pietro per costruire un componente Compose per ciascuno.

- **Intestazioni: tre tipi soltanto.**
  - *Schermata principale* (Home, Teoria, Profilo, La tua patente): niente freccia; barra di navigazione in basso. In alto, padding `20 16`: a sinistra il contesto in `caption` 600 `muted` (se serve) e sotto il titolo 28/34; a destra al massimo un gruppo, centrato sul titolo: uno stato (serie, XP) oppure un controllo (interruttore, impostazioni). Il sottotitolo, se c'è, va sotto a 8.
  - *Schermata interna*: riga alta 44, padding `20 16 0`, freccia indietro 44×44 con margine sinistro −10 (icona 22, tratto 2,2) e, se serve, il contesto in `caption` 600 `muted` ("Passo 2 di 3", "Rinnovo patente B"). Sotto, il titolo. Se la schermata apre con un blocco `night` (intestazione scura compatta), la stessa riga sta dentro il blocco, con freccia `on-night`; poi, a 8 l'uno dall'altro: contesto 13/18 600 `night-muted`, titolo Figtree 28/34 (oppure il numero grande in `stat` 56 `brand`, se il numero è il protagonista: voto, XP) e una riga 15/22. Padding `20 16 24`, niente mezzeria.
  - *Schermata a tutto schermo* (quiz, ripasso, simulazione, scelte che si chiudono): X 44×44 al posto della freccia, contesto al centro, a destra il contatore in `stat` 28 (domanda, timer, serie). Sotto, la barra di avanzamento a trattini. Le schermate di esito (Risultato, EsitoSimulazione) si chiudono dai bottoni in basso.
  - Nessuna schermata resta senza uscita.
- **Barra di avanzamento**: sempre a trattini come la mezzeria. Trattini a pillola alti 6 (8 dentro i blocchi `night`), distanziati 4, larghi quanto lo spazio diviso per il numero di trattini.
  - Un trattino per elemento quando gli elementi si contano e sono al massimo 20 (domande, ore, punti, voti su 5). Oltre i 20, e per le percentuali, 10 trattini in proporzione (7 capitoli su 25 = 2,8 trattini). Un trattino a metà si riempie a metà.
  - Su fondo chiaro: fatto `night`, attuale `brand` con bordo 1 `ink`, da fare `line`.
  - Su `night`: fatto `brand`, da fare `night-line`.
  - Eccezione: la simulazione d'esame ha 30 domande e i trattini servono a vedere quali hai già risposto, quindi restano 30, su due righe da 15. Ha sempre `role="img"` e un'etichetta ("Domanda 4 di 10").
- **Titolo di schermata**: stile `display` (Figtree 28/34 800), uno per schermata, subito sotto la barra. Sottotitolo in `body` `muted`, 8 sotto il titolo.
- **Contenuto**: padding `8 16 16` (16 sopra, se c'è un'intestazione `night`); tra sezioni 24, tra righe di una lista 12. Se il contenuto non sta nei 844, scorre lui: barra in alto e barra in basso restano ferme.
- **Titolo di sezione**: `subtitle` 700 (17/24), sempre. Il maiuscoletto (13/18 700 `muted`, spaziatura .04em) solo per i gruppi della schermata Impostazioni. Sopra i blocchi d'impatto `night` (Home, risultati) l'occhiello in maiuscoletto 13/18 600 `night-muted`.
- **Big Shoulders**: solo per hero e onboarding (Benvenuto, Metodo, Obiettivo, Abbonamento), per i risultati (Risultato, EsitoSimulazione, ValutazioneGuida) e per i numeri grandi. Mai per il titolo di una schermata interna.
- **Card**: `surface-raised`, bordo 1 `line`, raggio 14, padding 16 (riga di lista compatta: padding `12 16`).
- **Card luogo** (autoscuole, offerte, posti dove fare la visita): padding 16, righe a 8. In alto a sinistra il tipo in `caption` 600 `muted` (se serve), il nome 17/24 700 e i dettagli in `caption` (voto con stella, recensioni, distanza); in alto a destra il numero che conta per quella lista in `stat` 28 (prezzo, voto o distanza). In fondo la riga con l'informazione secondaria a sinistra e l'azione o il badge a destra. Le azioni dentro la card sono bottoni secondari alti 44.
- **Riquadro evidenziato** (consiglio, promemoria, cosa sta per succedere): `brand-soft`, bordo 1 `ink`, raggio 14, padding 16, icona a 8 dal testo.
- **Bottone principale**: alto 52, raggio 14, `brand` con bordo 1 `ink`, testo `label` `ink`. Uno solo per schermata.
- **Bottone secondario**: alto 52, raggio 14, `surface-raised` con bordo 1 `muted`, testo `label` `ink`.
- **Badge di stato**: stile `badge` (12/16 700), padding 4 8, raggio 8, fondo `surface-raised` con bordo 1. Tre varianti, sempre con la parola:
  - *va bene* ("In regola", "Sicuro", "Promosso"): `success` per testo e bordo, con la spunta;
  - *va male* ("Da ripassare", "Da migliorare", "Bocciato"): `danger` per testo e bordo, con il triangolo;
  - *da fare o neutro* ("Da fissare", "Presto", "Quasi pronto"): testo `ink`, bordo `muted`, senza icona.
  - Il lime pieno non si usa per gli stati: resta per azioni e progresso.
- **Bordo tratteggiato**: solo per "non disponibile" (fascia piena, voce bloccata) e per l'area dove si carica un file. Una card che si può toccare ha sempre il bordo pieno.
- **Link isolato** (fuori da una frase): 14/20 700, `ink` sottolineato (`muted` per le uscite secondarie, `brand` su `night`), alto almeno 44.
- **Barra delle azioni in basso**: `surface-raised`, bordo superiore 1 `line`, padding `12 16 20`, bottoni a 12 l'uno dall'altro. Nelle schermate di primo avvio (da Obiettivo alla registrazione) i bottoni stanno direttamente sul fondo, con lo stesso padding e senza barra.
- **Barra di navigazione**: alta 76, voce attiva con pillola `brand` 56×30 dietro l'icona.
- **Opzione selezionata** (card di scelta, radio, fascia oraria, riga con spunta): `brand-soft` con bordo 2 `ink`. Non selezionata: `surface-raised` con bordo 1 `muted` (o `line` per le card grandi). Disabilitata: fondo trasparente con bordo 1 tratteggiato `night-muted`, testo `muted` e la parola "pieno", "non disponibile" o simile.
- **Opzione piccola** (fascia oraria, durata, "Tra 2 mesi", "30 min"): bottone alto 44, raggio 8, testo 14 700, in griglia con 8 tra un'opzione e l'altra. Stati come l'opzione selezionata qui sopra. È diversa dal filtro: il filtro cambia cosa vedi, l'opzione è una risposta che dai.
- **Filtro o segmento attivo** (ordina per, periodo, giorno, tema): pillola che si vede alta 36 ma si tocca su 44 (bordo trasparente di 4 sopra e sotto, fondo fermato al bordo, contorno come ombra interna), testo 14 700, a 8 l'una dall'altra; se la fila non sta in larghezza scorre in orizzontale fino al bordo dello schermo. Attivo: pieno `ink` con testo `on-night`. Non attivo: `surface-raised` con bordo 1 `muted`. Su `night` il segmento attivo diventa `brand` con testo `ink`.
- **Interruttore**: binario 52×32 con pallino 24, area di tocco alta almeno 44 (di solito tutta la riga). Acceso: `ink` con pallino bianco a destra. Spento: `surface-raised` con bordo 1 `muted` e pallino `muted` a sinistra. Sempre con `role="switch"` e `aria-checked`.
- **Casella di spunta**: 22×22, raggio 6, bordo 2. Spuntata: `brand` con bordo e spunta `ink`. Vuota: `surface-raised` con bordo `muted`. Nei moduli (consenso a termini e privacy) la riga con il testo è alta almeno 44 e la casella sta a 12 dal testo.
- **Campo di testo**: alto 52, raggio 8, `surface-raised` con bordo 1 `muted`, padding `0 16`, testo 16 (sul telefono evita lo zoom automatico). Etichetta sopra in 13/18 700 `ink`, a 8 dal campo; nota sotto in `caption` `muted`, a 8. Tra un campo e l'altro 16.
- **Data in un riquadro** (prossima guida, guida segnalata): 52×52, raggio 8, `brand-soft` con testo `ink`; giorno della settimana 11/14 700 in maiuscolo, numero in `stat` 24. Uguale ovunque, anche nelle schermate che hanno già un blocco `night`.
- **Icona di una card di scelta**: riquadro 44×44, raggio 8, bianco con bordo `line`, icona `ink`. Uguale per tutte le opzioni: è il bordo della card a dire quale è scelta, non il colore dell'icona.
- **Mezzeria**: la fila di trattini a pillola 40×8, distanziati 24, in `brand` su `night`. Solo nei blocchi d'impatto: in alto su Benvenuto e Risultato, in fondo all'hero di Abbonamento e di EsitoSimulazione (8 trattini, l'ultimo tagliato dal bordo, come una strada che continua). Le intestazioni scure compatte non la hanno. È decorativa: `aria-hidden`. Con trattini 22×8 a 4 diventa una scala di valutazione (es. 4 su 5), e allora ha la sua etichetta.

## Componenti del gestionale (desktop fluido)

Pagine fluide, controllate a 1440 e a 1024 di finestra. Le misure valgono per il titolare, la segreteria e l'istruttore.

- **Pagina**: menu laterale `night` (base 240, va sopra il contenuto quando lo spazio finisce) e contenuto con margine `clamp(16px, 3vw, 32px)`; tra sezioni 24.
- **Menu laterale**: `night`, padding `24 16`. In alto il nome in Big Shoulders 28 e sotto il contesto ("Gestionale · Autoscuola Mezzeria") in `caption` `night-muted`. Voci alte 44, raggio 8, testo 15 (600; 700 per la voce attiva). Voce attiva: pieno `brand`, testo `ink`. In fondo la persona collegata, con il ruolo, in un riquadro con bordo 1 `night-line`. I contatori sulle voci (es. "2" su Chat) sono pillole `brand` con testo `ink`. Le voci cambiano con il ruolo (titolare, segreteria, istruttore): l'ordine resta quello del ruolo.
- **Testata di pagina**, sempre nello stesso ordine:
  - (se serve) il link per tornare indietro, in alto a sinistra: "← Tutti gli allievi", 14/20 700 sottolineato, area alta 44 (margine −12 sopra e sotto, così il ritmo non cambia);
  - il contesto o la data in `caption` 600 `muted`;
  - il titolo `display` 28/34, con accanto il conteggio in `body` `muted` se serve ("86 attivi");
  - il sottotitolo in `body` `muted`, largo al massimo 720;
  - a destra, allineate in basso, le azioni della pagina e l'eventuale badge di stato della pagina; vanno a capo sotto il titolo quando manca spazio.
- **Numeri in evidenza** (la fila di card con i numeri grandi in cima a Panoramica e Segnalazioni): griglia di 4 colonne; diventano 2 quando il contenuto è più stretto di 640 e 1 sotto i 400, così non resta mai una card da sola sulla riga. Si misura il contenuto della pagina, non la finestra (container query): a 1024 di finestra restano 4. Numero in `stat` 40, etichetta in `caption`. Al massimo una card `night`, la prima.
- **Card**: `surface-raised`, bordo 1 `line`, raggio 14, padding 20. Titolo della card 20/26 700. Dentro una lista divisa per gruppi (es. Scadenze) il titolo del gruppo è 17/24 700.
- **Tabelle**: righe separate da un bordo `line` sopra; intestazione 13/18 600 `muted`; celle con padding `12 8` (la prima colonna senza padding a sinistra, allineata al titolo della card). Valori numerici e date allineati come il testo, a sinistra, tranne gli importi. Le barre nelle tabelle sono continue e sottili (6), con il numero accanto: in una tabella sono un dato da confrontare, non un percorso. A 1024 di finestra tutte le colonne devono stare nel riquadro: si stringono le colonne di testo, non si nascondono dati dietro lo scorrimento. La tabella sta in un contenitore con `overflow-x: auto` e una `min-width` (Allievi 680, Accessi 600): scorre in orizzontale solo sotto i 768, invece di rompere la pagina.
- **Badge di stato**: gli stessi dell'app (fondo bianco, bordo, parola; spunta per "va bene", triangolo per "va male", nessuna icona per "da fare / neutro"). Esempi: "Idoneo", "Attivo", "Chiusa" (va bene); "Scade il 02/11", "Da fare", "Bloccata", "Grave" (va male); "Non ancora", "Programmato", "Da preparare" (neutro).
- **Etichetta** (non è uno stato: "Minorenne", "Patente B", "Fase: teoria"): stile `badge` (12/16 700), padding `2 8`, raggio 8, bordo `muted`, testo `ink`. L'etichetta principale di una scheda (la patente) può essere piena `ink` con testo `brand`.
- **Elenco con dettaglio** (Segnalazioni, Report famiglie): a sinistra le righe, la riga aperta è `brand-soft` con bordo 2 `ink`; a destra, o sotto quando manca spazio, il dettaglio in una card.
- **Bottoni**: alti 44, padding `0 16`, raggio 14, testo 15 700. Principale `brand` con bordo `ink`, uno per schermata; le azioni ripetute su ogni riga (Gestita, Rispondi) sono sempre secondarie.
- **Filtri a pillola** (Allievi, Scadenze, Recensioni, Qualità): come il filtro dell'app, pillola che si vede alta 36 ma si tocca su 44, testo 13 700, bordo 1 `muted`. Attivo: pieno `ink` con testo `on-night`. Anche i bottoni piccoli in riga (Sospendi, Sicuro / Da migliorare) e i link brevi ("Aggiungi", "Password dimenticata?") hanno un'area di 44 senza cambiare aspetto.

## Componenti del sito (pagine fluide, da 360 a 1440)

Pagine fluide, controllate a 360, 768 e 1440. Le classi `s-*` stanno nello `<style>` di ogni pagina, uguali dappertutto.

- **Larghezza**: il contenuto è largo al massimo 1200 in tutte le pagine (contenitore 1248 con margine laterale `clamp(16px, 5vw, 24px)`). Logo, testate, sezioni e piè di pagina partono dalla stessa linea.
- **Sezioni**: padding verticale `clamp(56px, 8vw, 88px)`. Tra testata di sezione e contenuto 32. Le sezioni alternano `surface`, `surface-raised` con bordo `line`, `night` (impatto) e `brand` (chiusura con l'invito all'azione).
- **Testata di sezione** (`.s-head`):
  - trattino di mezzeria 40×8 a pillola, `ink` su fondo chiaro e `brand` su `night`;
  - sotto, l'occhiello (se c'è) in `eyebrow` (14/20 700 maiuscolo, spaziatura .06em), `muted`;
  - poi il titolo in `headline` (Figtree `clamp(32px, 4vw, 48px)` 800), oppure Big Shoulders sui blocchi `night` e `brand`;
  - larghezza massima 760. Tutti i titoli usano `text-wrap: balance`, così non resta una parola sola sull'ultima riga.
- **Griglie senza card orfane**:
  - 3 card: 3 colonne, una colonna sotto 860;
  - 4 passi: 4 colonne, 2 sotto 960, 1 sotto 520;
  - 6 funzioni: 3 colonne, 2 sotto 860, 1 sotto 520;
  - 2 prezzi: 2 colonne, una sotto 700.
- **Passo numerato** (`.s-step`, Studenti): numero in Big Shoulders sopra il titolo. Quando i passi sono in colonna su schermo medio (da 521 a 860) il numero va a sinistra, in una colonna di 72, con titolo e testo a destra.
- **Card**: padding 24 (le grandi `clamp(20px, 4vw, 28px)`), raggio 14. Prezzo in Big Shoulders `clamp(36px, 4vw, 48px)`.
- **Testata della pagina**:
  - sotto 900 il menu delle sezioni scende su una riga a sé, larga quanto la pagina, e scorre in orizzontale invece di andare a capo;
  - tutti i link della testata e del piè di pagina hanno un'area di 44.
- **Hero con video**:
  - sopra i 700 la mezzeria è verticale a destra e la didascalia del video le sta a sinistra;
  - sotto i 700 la mezzeria diventa una fila di trattini sul bordo basso dell'hero e la didascalia va a sinistra, sopra la mezzeria, con spazio riservato perché non copra i contenuti.
- **Domande frequenti**:
  - titolo a sinistra e domande a destra (1:2) sopra i 960;
  - una colonna sotto.
- **Indici laterali** (Regole, Legale): voci alte 44.
