# Sito vetrina Drivy: cosa c'è in questa cartella

Questo file è per chi deve convertire il sito vetrina dentro la webapp (Vue 3 + Vite + Tailwind 4, Firebase Hosting), e per l'IA che lo aiuta. Leggilo prima di toccare qualsiasi file qui dentro.

## In breve

`sito-vetrina/` è il sito pubblico di Drivy: 7 pagine per studenti, genitori e autoscuole. È un progetto di design, non codice pronto per la produzione. Le pagine sono file `.dc.html` fatti con uno strumento di design a tavole (canvas) e vanno riscritte come pagine Vue della webapp.

Lo stile è deciso e approvato da Andrea: minimal alla Vignelli, blu notte e lime. Nella conversione non vanno cambiati testi, colori, caratteri, icone o sezioni. Se qualcosa non torna, chiedi ad Andrea prima di "migliorarlo".

La cartella è stata caricata il 28/11/2026 sul ramo `feature/sito-vetrina`, separata dal codice della webapp. Nessun file della webapp è stato modificato. Il ramo non è ancora unito a `main`: occhio che ogni push su `main` fa partire la pubblicazione su Firebase (`.github/workflows/firebase-hosting-merge.yml`).

## Le schermate di app e gestionale

Dall'1/12/2026 nello stesso ramo, accanto a `sito-vetrina/`, ci sono anche le schermate di design degli altri due prodotti:

- `design-app/`: le 44 schermate dell'app per gli studenti, a misura di telefono (390 × 844).
- `design-gestionale/`: le 15 schermate del gestionale per le autoscuole, a misura di computer (1440 px). `FineGuida` è l'unica da telefono: la usa l'istruttore in macchina.

Sono fatte come le pagine del sito, quindi vale tutto quello che c'è scritto sotto sui `.dc.html` (anche il `support.js` che manca).

Occhio allo stile: app e gestionale hanno ancora i titoli in Big Shoulders maiuscolo, mentre il sito è già passato a Inter Tight. Lo stile comune lo deve ancora decidere Andrea. Fino ad allora da queste schermate prendi la struttura e i testi, non i caratteri dei titoli.

## Le pagine (`pagine/`)

| File | Pagina |
|---|---|
| `Main.dc.html` | Home |
| `Studenti.dc.html` | Studenti e genitori |
| `Autoscuole.dc.html` | Autoscuole (il gestionale "Cruscotto") |
| `ComeFunziona.dc.html` | Come funziona |
| `RegoleRecensioni.dc.html` | Regole delle recensioni |
| `Contatti.dc.html` | Contatti e assistenza |
| `Legale.dc.html` | Modello per le pagine legali (privacy) |

`canvas.json` dice solo dove sta ogni tavola nello strumento di design e quanto è alta a 1440 px. Per la webapp non serve.

### Come sono fatti i `.dc.html`

Ogni file ha la stessa struttura:

- `<script src="./support.js">` in testa. **`support.js` non è nella cartella**: è il motore dello strumento di design. Senza, le pagine aperte nel browser non funzionano bene, quindi non usarle come anteprima affidabile.
- `<helmet>` con i link a Google Fonts e un blocco `<style>` con tutto il CSS della pagina (variabili colore in `.bv`, griglia a 12 colonne, media query a 860, 700, 520 e 420 px).
- L'HTML della pagina, con segnaposto `{{...}}` (per esempio `{{deadlines}}`, `{{d.name}}`) che vengono riempiti dai dati.
- In fondo uno script con `class Component extends DCLogic`: dati finti (scadenze, allievi, domande del quiz) e piccole interazioni, come la demo del quiz, la ricerca con cursore che lampeggia e l'animazione "frenata" del titolo.

Per la conversione, in pratica: il CSS diventa stile del componente Vue o classi Tailwind, i `{{...}}` diventano binding Vue, i dati di `class Component` diventano `ref`/`reactive` nello `<script setup>`. I link tra pagine (`href="Studenti.dc.html"` ecc.) vanno trasformati in rotte di `vue-router`.

### Segnaposto da riempire

Nei testi ci sono valori lasciati apposta da compilare: `P.IVA [NUMERO]`, `[EMAIL]`, `[EMAIL PRIVACY]`, e `nome@email.it` come esempio nei campi. Non sono dimenticanze. I dati veri li dà Andrea.

## Lo stile

- `DESIGN.md`: le regole del sito vetrina. Colori, caratteri (Inter Tight per i titoli, Figtree per il testo, Big Shoulders Display per numeri e prezzi), spazi, angoli. È il riferimento principale.
- `design-system/`: il design system comune di app, gestionale e sito. `tokens.json` ha i valori, `README.md` le regole d'uso (tono dei testi, quando usare il lime, contrasto). In `components/` ci sono anteprime HTML di copertina, pittogrammi e dei kit grafici "Strada" e "Motore". `Illustrazioni.md` spiega come vanno fatte le illustrazioni.
- `icone/`: 8 icone SVG dei mezzi e della guida (auto, bici, bus, bussola, camion, moto, motorino, volante).

Attenzione a una differenza: il `README.md` del design system parla di Big Shoulders per i titoli d'impatto, mentre il sito vetrina usa Inter Tight per i titoli. Per il sito vale `DESIGN.md`.

Due regole che si rompono facilmente nella conversione:

- il lime (`#c8f03c`) non si usa mai come colore del testo su fondo chiaro;
- verde e arancio per esiti e scadenze vanno sempre con un'icona o una parola, perché da soli chi è daltonico non li distingue.

## Le modifiche già fatte

`MODIFICHE.md` elenca la rifinitura del 25/10/2026: testata sul telefono, titoli che non vanno a capo a metà parola, colonne a 860 e 700 px, aree da toccare di almeno 44 px. Sono state controllate a 360, 768 e 1440 px. Quando la versione Vue è pronta, conviene ricontrollare le stesse larghezze.

## File zip e PDF

Sono qui per archivio. Le pagine "sciolte" nella cartella sono già la versione più nuova, quindi non serve aprire gli zip per lavorare.

- `sito-vetrina-corretto.zip`: pagine e design system dopo la rifinitura del 25/10. Uguale ai file sciolti.
- `sito-vetrina-drivy.zip`: la versione di partenza, prima della rifinitura.
- `da-condividere/sito-vetrina-con-DESIGN.zip`: versione di partenza con il design system, preparata per essere girata ad altri.
- `da-condividere/sito-vetrina-anteprima.pdf`: le pagine stampate, utile per vedere com'è il sito senza `support.js`.
- `Sito-vetrina-specifiche.pdf`: le specifiche del sito.

## Cosa resta da fare

1. Decidere dove vive il sito nella webapp: rotte pubbliche (`/`, `/studenti`, `/autoscuole`...) prima del login, o un progetto separato. Oggi la webapp manda ogni indirizzo a `index.html` (vedi `firebase.json`).
2. Convertire le 7 pagine in componenti Vue, tenendo identici testi e stile.
3. Riempire i segnaposto con i dati veri.
4. Unire il ramo a `main` solo quando la conversione funziona, perché da lì parte la pubblicazione.
