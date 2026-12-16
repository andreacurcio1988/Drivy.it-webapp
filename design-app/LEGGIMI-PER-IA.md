# Design dell'app Drivy: cosa c'è in questo ramo

Questo file è per chi lavora sulle schermate dell'app e del gestionale, e per l'IA che lo aiuta. Leggilo prima di toccare qualcosa.

## Il ramo

`feature/design-app` contiene solo il design di app e gestionale. Il sito vetrina sta in un ramo suo, `feature/sito-vetrina`. I due rami sono stati separati il 16/12/2026.

Il ramo parte da `main`, quindi dentro trovi anche il codice della webapp (`src/`, `public/`). Quello non l'abbiamo toccato. Non unire questo ramo a `main` senza averne parlato con Andrea: ogni push su `main` fa partire la pubblicazione su Firebase.

## Come lavoriamo in due (regola di Andrea e Pietro)

Su `feature/design-app` entra solo quello che hanno visto e approvato tutti e due. Per questo nessuno carica direttamente sul ramo, nemmeno per una modifica piccola.

1. Chi fa una modifica la mette in un ramo a parte, che parte da `feature/design-app` e ha un nome tipo `proposta/esito-simulazione`.
2. Apre una richiesta di unione (pull request) verso `feature/design-app` e scrive in due righe cosa cambia.
3. La modifica resta in attesa finché l'altro non la guarda. Se non riesce a vederla in giornata, aspetta: non passa da sola.
4. L'altro la approva, oppure lascia un commento su cosa non va.
5. Solo dopo l'approvazione si unisce, e da lì la modifica è definitiva. A unire è una persona, mai l'IA.

Se una modifica cambia una regola del design (colori, caratteri, bottoni, regole del capitolo), va scritta chiaramente nella richiesta e va aggiornato anche `design-system/README.md`, nella stessa richiesta.

Prima di cominciare una modifica nuova, scarica l'ultima versione di `feature/design-app`, così parti da quello che è già stato approvato.

## Le cartelle

- `design-app/`: 50 schermate dell'app per gli studenti, a misura di telefono (390 × 844).
- `design-gestionale/`: 15 schermate del gestionale per le autoscuole, a misura di computer (1440 px). `FineGuida` è l'unica da telefono: la usa l'istruttore in macchina.

`canvas.json` dice dove sta ogni tavola nello strumento di design e in che ordine. Per la webapp non serve.

## Come sono fatti i file `.dc.html`

Sono file di uno strumento di design a tavole, non codice pronto. In testa hanno `<script src="./support.js">`, ma `support.js` non c'è: è il motore dello strumento. Senza, aperti nel browser non funzionano bene.

Dentro trovi lo stile (in `<helmet>`), l'HTML con i segnaposto `{{...}}` e in fondo `class Component extends DCLogic` con dati finti e piccole interazioni. I link tra schermate (`href="Main.dc.html"`) diventano rotte.

## Lo stile

Titoli in Inter Tight, testo in Figtree, numeri grandi in Big Shoulders Display. Colori principali: blu notte `#0e1726`, lime `#c8f03c`, fondo `#f7f6f2`. Un solo bottone lime per schermata.

Il gestionale ha ancora i titoli in Big Shoulders maiuscolo: è da aggiornare, ma lo decide Andrea.

Tutte le regole stanno in `design-system/`, alla radice del ramo. `README.md` spiega colori, caratteri, componenti di app, gestionale e sito, e nella parte "Il capitolo della teoria" come sono fatte le schermate del capitolo. `tokens.json` ha i valori. Questa copia è più nuova di quella in `sito-vetrina/design-system/` sull'altro ramo: per l'app vale questa.

## Il capitolo della teoria

Le schermate rifatte a dicembre 2026 seguono questo giro:

1. `Percorso`: l'elenco dei capitoli.
2. `IntroTeoria`: la mascotte Freccia spiega come funziona lo studio (il disegno è provvisorio).
3. `Capitolo`: la parte 1, da leggere o da ascoltare. Il bottone "Ascolta" apre una pillola con i comandi che scende con la pagina.
4. `Intermezzo`: "Mettiti alla prova", 5 domande. `IntermezzoErrore` è la schermata dopo una risposta sbagliata.
5. `ParteFatta`, poi `CapitoloParte2`, e così via per le tre parti.
6. `FineTeoria`: dopo la terza parte porta al quiz del capitolo. Per ora nessuna schermata ci arriva.

I testi sono approvati da Andrea. Se qualcosa non ti torna, chiedi prima di cambiarlo.
