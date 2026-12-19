Stile urbano e pulito per un'app che accompagna ragazzi e famiglie verso la patente, e per il gestionale che le autoscuole usano ogni giorno. L'urbano viene dalla **strada vera** — segnaletica, asfalto, linee di mezzeria, numeri da cartello — non dai graffiti: deve piacere a un diciassettenne e sembrare serio a un titolare di autoscuola.

## Voce e testi

- Scrivi in italiano, dando del **tu** allo studente ("Hai completato il capitolo"). Nel gestionale per le autoscuole usa un tono neutro e operativo ("Visita medica in scadenza il 12/11").
- Niente slogan in inglese: "La strada è tua", non "The future is yours".
- Frasi brevi, verbi d'azione sui bottoni: "Inizia il quiz", "Apri il capitolo", "Prenota la guida". Mai "Clicca qui".
- Maiuscola solo all'inizio della frase, anche nei titoli grandi ("La strada è tua"). Il maiuscolo resta solo negli occhielli piccoli.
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

- Tre famiglie da Google Fonts, le stesse del sito: Inter Tight (`heading`) per tutti i titoli, Figtree (`sans`) per il testo, Big Shoulders Display (`numbers`) solo per numeri e prezzi. Su Android vanno incluse nel pacchetto dell'app.
- Titoli in Inter Tight 700 con le lettere un po' strette: -.035em per `hero`, -.03em per il titolo di schermata, -.02em per i titoli di sezione. Mai in maiuscolo.
- `hero` solo per benvenuto, onboarding e schermate di esito, massimo 4-5 parole. `stat` (Big Shoulders) per i numeri grandi (92%, 340 XP, 12 allievi in scadenza).
- Nelle schermate di studio: `display` per il titolo di schermata, `title` per le sezioni, `subtitle` per capitoli e testo delle domande, `body` per i contenuti, `label` per bottoni e tab, `caption` per i metadati.
- Aggiornato il 6/12/2026: prima i titoli d'impatto erano in Big Shoulders maiuscolo. L'app è già passata a Inter Tight, il gestionale non ancora.

## Spazi e forme

- Margine laterale dello schermo e padding delle card `space-4`; tra sezioni `space-6`; tra righe di una lista `space-3`; tra icona e testo `space-2`.
- Gli altri spazi hanno un uso solo: `space-1` (4) tra i trattini delle barre e tra icona e parola nei badge; `space-5` (20) per il padding delle card del gestionale; `space-8` (32) tra testata di sezione e contenuto nel sito.
- Card e bottoni `radius-md`; input, chip e badge `radius-sm`; nodi del percorso teoria e barre di progresso `radius-pill`; casella di spunta `radius-xs`.
- Profondità data da `surface-raised` + bordo `line`, non da ombre forti.
- Ogni elemento che si tocca ha un'area di almeno `touch` (44). Se deve sembrare più piccolo (pillole da 36, link brevi), l'area resta 44 e cambia solo l'aspetto: bordo trasparente sopra e sotto con `background-clip: padding-box` e contorno come ombra interna, oppure margine negativo sui link isolati.

## Motivi grafici

- Nell'app il richiamo alla strada viene dai **cartelli veri**: nei titoli d'impatto e nel titolo della Teoria un cartello cambia ogni pochi secondi (come nell'hero del sito), e ogni capitolo della Teoria ha il suo cartello. Dove un cartello vero non c'è (assicurazione, primo soccorso, ambiente) si usa un'icona a linea su un tondo bianco. I cartelli animati si fermano con "riduci movimento" e con il video in pausa.
- Dal 13/12/2026 nell'app niente tratteggi decorativi a pillola (la vecchia mezzeria lime): restano solo le barre di avanzamento e la scala di valutazione, che danno un'informazione. Il sito per ora li tiene.
- Eccezione (dal 19/12/2026): la strada disegnata nel Percorso della teoria. La sua mezzeria è bianca, non lime, e serve a far capire che è una strada. Anche i cartelli lungo la strada hanno i loro colori veri (rosso, blu, verde).
- Niente graffiti, colature o scritte spray nell'app e nel gestionale; si possono usare occasionalmente nei contenuti social.
- Foto: persone vere su strada, luce naturale, mai come sfondo dietro a testo lungo.

## Iconografia

- Icone a linea, tratto uniforme, angoli arrotondati (es. Material Symbols Rounded, coerenti con l'app Android attuale), in `ink` o `muted`; in `on-night` su `night`.
- Ogni stato (bloccato, disponibile, completato, corretta, sbagliata) ha la sua icona oltre al colore.

## Logo

- Il nome è provvisorio e non c'è ancora un logo: scrivi il nome in Inter Tight 800 con spaziatura -.02em, come nell'intestazione del sito, colore `ink` (o `on-night` su `night`), senza simboli disegnati.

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
- **Titolo di schermata**: stile `display` (Inter Tight 28/34 700, spaziatura -.03em), uno per schermata, subito sotto la barra. Sottotitolo in `body` `muted`, 8 sotto il titolo.
- **Contenuto**: padding `8 16 16` (16 sopra, se c'è un'intestazione `night`); tra sezioni 24, tra righe di una lista 12. Se il contenuto non sta nei 844, scorre lui: barra in alto e barra in basso restano ferme.
- **Titolo di sezione**: `title` (Inter Tight 18/24 700, spaziatura -.02em), sempre. Il maiuscoletto (13/18 700 `muted`, spaziatura .04em) solo per i gruppi della schermata Impostazioni. Sopra i blocchi d'impatto `night` (Home, risultati) l'occhiello in maiuscoletto 13/18 600 `night-muted`.
- **Titoli d'impatto** (`hero`, Inter Tight 700): solo per benvenuto e onboarding (Benvenuto, Metodo, Obiettivo, Abbonamento) e per gli esiti (Risultato, EsitoSimulazione, ValutazioneGuida). Misura tra 40 e 60 secondo la lunghezza, interlinea pari alla misura.
- **Big Shoulders**: solo per numeri grandi e prezzi. Mai per parole o titoli.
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
- **Barra di navigazione** (dal 19/12/2026): una pillola `ink` alta 68, padding della barra `28 16 20`. Cinque voci: Teoria, Quiz, Home al centro, Esame, Profilo. La Home è un cerchio da 64 che esce sopra la pillola, con un anello `surface` da 5: lime con bordo `ink` quando sei nella Home, bianco con bordo `ink` altrove. Le altre voci hanno l'icona e sotto la scritta 12. Voce attiva: icona lime e scritta bianca. Nella Home, quando l'assistente ha qualcosa da dirti, la casa si gira e diventa il casco (per ora provvisorio); tenendo premuto la Home per un secondo si apre il suo fumetto.
- **Percorso della teoria** (dal 19/12/2026): i 25 capitoli stanno lungo una strada che scende a curve, alternati a sinistra e a destra. Il tratto fatto è `ink`, quello da fare `line`, e quando finisci un capitolo il tratto successivo si colora. Ogni cartello lungo la strada sta dove serve secondo la teoria (stop con la sua linea di arresto all'incrocio, dare precedenza dove entra una strada secondaria, semafori accanto alle strisce pedonali). Il bordo del capitolo dice il livello: oro, argento o bronzo se è fatto, lime sul capitolo di adesso, grigio scuro se è bloccato. Il cartello del capitolo dondola quando lo tocchi.
- **Opzione selezionata** (card di scelta, radio, fascia oraria, riga con spunta): `brand-soft` con bordo 2 `ink`. Non selezionata: `surface-raised` con bordo 1 `muted` (o `line` per le card grandi). Disabilitata: fondo trasparente con bordo 1 tratteggiato `night-muted`, testo `muted` e la parola "pieno", "non disponibile" o simile.
- **Opzione piccola** (fascia oraria, durata, "Tra 2 mesi", "30 min"): bottone alto 44, raggio 8, testo 14 700, in griglia con 8 tra un'opzione e l'altra. Stati come l'opzione selezionata qui sopra. È diversa dal filtro: il filtro cambia cosa vedi, l'opzione è una risposta che dai.
- **Filtro o segmento attivo** (ordina per, periodo, giorno, tema): pillola che si vede alta 36 ma si tocca su 44 (bordo trasparente di 4 sopra e sotto, fondo fermato al bordo, contorno come ombra interna), testo 14 700, a 8 l'una dall'altra; se la fila non sta in larghezza scorre in orizzontale fino al bordo dello schermo. Attivo: pieno `ink` con testo `on-night`. Non attivo: `surface-raised` con bordo 1 `muted`. Su `night` il segmento attivo diventa `brand` con testo `ink`.
- **Interruttore**: binario 52×32 con pallino 24, area di tocco alta almeno 44 (di solito tutta la riga). Acceso: `ink` con pallino bianco a destra. Spento: `surface-raised` con bordo 1 `muted` e pallino `muted` a sinistra. Sempre con `role="switch"` e `aria-checked`.
- **Casella di spunta**: 22×22, raggio 6, bordo 2. Spuntata: `brand` con bordo e spunta `ink`. Vuota: `surface-raised` con bordo `muted`. Nei moduli (consenso a termini e privacy) la riga con il testo è alta almeno 44 e la casella sta a 12 dal testo.
- **Campo di testo**: alto 52, raggio 8, `surface-raised` con bordo 1 `muted`, padding `0 16`, testo 16 (sul telefono evita lo zoom automatico). Etichetta sopra in 13/18 700 `ink`, a 8 dal campo; nota sotto in `caption` `muted`, a 8. Tra un campo e l'altro 16.
- **Data in un riquadro** (prossima guida, guida segnalata): 52×52, raggio 8, `brand-soft` con testo `ink`; giorno della settimana 11/14 700 in maiuscolo, numero in `stat` 24. Uguale ovunque, anche nelle schermate che hanno già un blocco `night`.
- **Icona di una card di scelta**: riquadro 44×44, raggio 8, bianco con bordo `line`, icona `ink`. Uguale per tutte le opzioni: è il bordo della card a dire quale è scelta, non il colore dell'icona.
- **Scala di valutazione**: trattini 22×8 a 4, in `brand` su `night` (es. 4 su 5), sempre con la sua etichetta. La fila decorativa di trattini 40×8 (mezzeria) non si usa più nell'app.
- **Video a tutto schermo** (Benvenuto): il video riempie lo schermo; sopra, una sfumatura `night` in alto per il nome e una più forte in basso per titolo, sottotitolo e bottoni. In alto a destra il bottone pausa 44×44. Con "riduci movimento" resta un fotogramma fermo.
- **Mascotte**: Freccia (nome e disegno provvisori, da rifare), una macchinina lime con tratto `ink` 4, gli occhi nel parabrezza e le ruote bianche, come i pittogrammi dei veicoli. Compare quando parla: l'introduzione alla teoria (IntroTeoria), la riga "Come funziona lo studio" in Teoria e le schermate di fine parte (ParteFatta, FineTeoria). Mentre parla saltella piano; il testo di quello che dice è sempre scritto nel fumetto. Nelle schermate di fine parte il fumetto sta sopra, centrato, con la punta verso Freccia, e Freccia sotto.

### Il capitolo della teoria (dal 15/12/2026)

Un capitolo è diviso in parti (di solito 3). Ogni parte è una pagina che si scorre: Capitolo (parte 1) e CapitoloParte2 sono gli esempi.

- **Riga in alto, fissa**: freccia indietro a sinistra (disegno 24, area 44), "Capitolo n · Titolo" al centro in 15/20 700 `ink`, a destra uno spazio vuoto largo come la freccia. Sotto, le tappe delle parti: pallino con il numero (lime per la parte in corso, `ink` con la spunta per quelle finite, bianco con bordo `line` per le prossime) e una barretta di avanzamento.
- **Riquadro `night` in cima alla parte**: "Parte 1 di 3 · circa 8 minuti", il titolo della parte in Inter Tight 34 con il cartello che cambia, il sottotitolo, poi il bottone a pillola "Ascolta · circa n minuti", bianco. Mentre l'audio va diventa "Stai ascoltando" su `brand-soft` con bordo lime e pulsa piano (si ferma con "riduci movimento" e in pausa).
- **Pillola d'ascolto**: compare quando premi "Ascolta". È una pillola `ink` centrata, non larga quanto lo schermo, con una leggera ombra perché galleggia sul testo. Dentro: 10 secondi indietro, play/pausa in un tondo chiaro, 10 avanti, il tempo in numeri grandi ("2:40 / 8:00"), chiudi. Scende con la pagina restando in alto e si ferma dove finisce il testo della parte.
- **Testo**: 17/27, parole d'esame in grassetto, frasi chiave evidenziate con il lime sotto il testo.
- **Riquadri** (raggio 14, padding 16, testo 16/24), con l'icona a forma di cartello:
  - "All'esame": fondo `#fbe9e6`, bordo `#efc3bb`, triangolo di pericolo;
  - "Te lo ricordi così": fondo `#e7eefa`, bordo `#c3d3ef`, quadrato blu con la i;
  - "Proviamo insieme": bianco con bordo 2 `ink`, chiuso mostra solo la prima frase e si apre con "Apri l'esempio svolto".
- **Figure**: le illustrazioni a tutta larghezza senza cornice; gli schemi su fondo `#ecebe6` con raggio 14; i cartelli in una scheda bianca larga 220 con nome e numero di figura.
- **Fine della parte**: una riga sottile `line`, poi "Hai finito la parte n · 5 domande, vero o falso" e il bottone lime "Mettiti alla prova". Tutto sul fondo `surface`, senza barra bianca.
- **Intermezzo "Mettiti alla prova"** (Intermezzo, IntermezzoErrore): una domanda per schermata, come il quiz. X per uscire, 5 trattini che diventano verdi o arancioni, "Domanda n di 5", la domanda in Inter Tight 24, Vero e Falso alti 64. La risposta arriva subito con una riga di spiegazione; se sbagli, sotto c'è "Rileggi: nome del paragrafo" e la domanda finisce nel ripasso errori. "Avanti" si attiva dopo la risposta. La barra in basso è sul fondo `surface`.
- **Parte fatta** (ParteFatta): il punteggio in numeri grandi ("4 su 5"), Freccia con una frase, il bottone "Vai alla parte n: titolo" e il link "Faccio una pausa". Niente riquadri in più.
- **Dopo l'ultima parte** (FineTeoria): niente intermezzo corto. Si va dritti alle 30 domande del capitolo (Prova) con "Inizia le 30 domande".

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
  - poi il titolo in `headline` (Inter Tight `clamp(32px, 4vw, 48px)` 700, spaziatura -.02em), anche sui blocchi `night` e `brand`;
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
