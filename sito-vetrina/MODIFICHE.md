# MODIFICHE · rifinitura del sito vetrina

Data: 25/10/2026. Solo rifinitura: nessun testo, colore, carattere, icona o sezione cambiati, tranne le due eccezioni approvate da Andrea (chiusura di "Come funziona" su night e cursore della ricerca). I numeri tra parentesi sono quelli dell'elenco approvato.

Controllo finale: tutte le pagine fotografate nel browser a 360, 768 e 1440 px, prima e dopo. Le foto sono state fatte con un sostituto di `support.js` (il file vero non è nella cartella), quindi vanno riguardate una volta nel programma che apre i `.dc.html`.

## Tutte le pagine

- **(4) Testata sul telefono.** Logo e voci del menu non vanno più a capo a metà ("Patente / App", "Come / funziona"). Sotto i 700 px lo spazio tra le voci passa da 20 a 16 px; sotto i 420 px le quattro voci si distribuiscono su tutta la riga (spazio minimo 8 px), così stanno su una riga sola. "Accedi" resta fisso nella colonna di destra: prima, sul telefono, finiva nella colonna centrale e si sovrapponeva al logo.
- **(22) Altezze in `canvas.json`.** A ogni altezza ho aggiunto quanto la pagina è cresciuta a 1440 px, arrotondando ai 50 px sopra: Studenti da 6250 a 6400, Autoscuole da 6550 a 6750, Come funziona da 3050 a 3100, Contatti da 1600 a 1650. Home, Regole e Legale restano uguali (la Home è diventata più bassa di 43 px, quindi 6100 basta).
- **Verifica finale.** A 360, 768 e 1440 px nessuna pagina scorre di lato. Su nessuna pagina le parole delle chiusure si spezzano e i cartelli del titolo della Home restano sulla riga della loro parola. Formato `.dc.html` rispettato: `support.js` è ancora collegato, i `{{...}}` sono identici agli originali e la logica sta in `class Component`.

## Home (Main.dc.html)

- **(2)** "La strada è tua." sul telefono non va più a capo dentro una parola: le lettere di ogni parola stanno insieme. L'effetto delle lettere lime è uguale.
- **(3)** Titolo con i cartelli: ogni cartello è unito alla parola che lo precede, quindi non resta mai da solo su una riga. Effetto collaterale voluto: ora le parole sono 6 elementi in fila, come prevedeva il codice della frenata, e ognuna parte con il suo ritardo. Prima "è tua" non aveva ritardo e il cartello restava fermo mentre la parola scendeva.
- **(5)** Il cartello della domanda "Vero o falso?" resta di 72 px e non si schiaccia più a circa 20 px.
- **(8)** "Provala qui": 3 colonne, una sola colonna sotto gli 860 px (prima a 768 c'erano 2 schermate più 1 da sola). Numeri dell'esame: 3 colonne, una sola sotto i 700 px (prima a 768 c'erano 2 più 1).
- **(9)** Schermate vive sotto i 520 px: margine interno da 28 a 16 px ai lati e in basso, 24 px in alto (per lasciare spazio al cartello che sporge).
- **(11)** Titoli di sezione: massimo da 56 a 48 px, interlinea da 1,02 a 1,1, come nelle altre pagine. Le fasce scure d'impatto ("Perché lo facciamo", chiusura) restano grandi.
- **(13)** Spazio tra titolo di sezione e contenuto: 32 px ("Guarda cosa trovi dentro", "Ogni patente ha il suo percorso", "I numeri dell'esame"). In "Provala qui" restano 48 px perché i cartelli sporgono dalle schermate.
- **(15)** Porte: la riga "Cruscotto" è alta 44 px come i pittogrammi, così "Prendo la patente" e "Gestisco una scuola" partono alla stessa altezza.
- **(16)** Hero sul telefono (sotto 700 px): spazio sopra da 120 a 72 px, altezza minima da 720 a 560 px.
- **(17)** L'occhiello dell'hero va a capo in modo bilanciato (non resta più la "D" da sola).
- **(19)** Sotto i 520 px i cartelli delle schermate vive sporgono di 6 px invece di 12, così non arrivano quasi al bordo dello schermo.
- **(22)** Corretto uno stile senza parentesi di chiusura (sottolineatura della pagina corrente nel menu).
- **Cursore della ricerca (approvato a parte).** Il cursore lampeggia, come previsto. Il codice aveva un errore (`.moving .moving .caret`). Lampeggia solo con le animazioni attive: con "riduci movimento" resta fermo.

## Studenti e genitori (Studenti.dc.html)

- **(1)** La testata ora si vede: prima era coperta dal video di sfondo (il video e il velo sono livelli "posizionati", la testata no, quindi finiva sotto; si vede anche nello screenshot del PDF a pagina 8). La testata è stata messa sopra. La didascalia del video scende da 20 a 88 px dall'alto, sotto la testata; sul telefono resta in basso nello spazio già riservato.
- **(2)** "Inizia gratis oggi" non può più andare a capo dentro una parola.
- **(9)** Schermate vive sotto i 520 px: margine come nella Home.
- **(10)** Spazio sopra e sotto le sezioni: da `clamp(56px, 8vw, 88px)` a `clamp(56px, 8vw, 96px)`.
- **(12)** Occhielli: da 14 a 13 px, spaziatura da 0,06 a 0,08 em.
- **(14)** Piè di pagina come nella Home: margine sopra da 40 a 48 px, righe di link più vicine (da 12 a 4 px, l'area di tocco resta 44 px), nome gigante a 24 px dai link invece di 32.
- **(19)** Cartelli delle schermate vive: sporgenza di 6 px sotto i 520 px.

## Autoscuole (Autoscuole.dc.html)

- **(1)** Testata sopra il video e didascalia sotto la testata, come in Studenti.
- **(2)** "Provatelo sulla vostra scuola" non può più andare a capo dentro una parola.
- **(6)** Filtri per patente: area di tocco da 36 a 44 px. Il disegno resta quello di prima (pillola alta 36 px), come le linguette della pagina Legale.
- **(7)** Casella "Accetto di essere ricontattato": tutta la riga è cliccabile, alta 44 px.
- **(9)** Lista allievi sotto i 520 px: margine del riquadro da 28 a 16 px e colonna "Teoria %" da 110 a 88 px. La riga sotto il nome passa da 3 a 2 righe.
- **(10)**, **(12)**, **(14)**, **(19)** Come in Studenti.
- **(20)** Titoli delle card "Ruoli e privacy": spessore da 800 a 700, come gli altri titoli.

## Come funziona (ComeFunziona.dc.html)

- **Chiusura su night (approvata a parte).** Il blocco "Nell'app ogni passo ha la sua scadenza" passa da fondo bianco a fondo night, con le lettere che si accendono di lime al passaggio, con lo stesso codice delle altre chiusure. Testo uguale. Titolo da `clamp(32px, 4vw, 48px)` a `clamp(40px, 5vw, 64px)`, come le chiusure di Studenti e Autoscuole. Testo secondario in night-muted (#9aa6b8, 7:1). Il bordo del pulsante lime ora è lime invece che ink, come il pulsante "Scarica per Android" in Studenti.
- **(13)** Spazio tra "Patente B" e i passi: da 40 a 32 px.
- **(21)** "Scarica l'app gratis" ora porta al blocco di chiusura (prima puntava a una parte della pagina che non esisteva).

## Regole delle recensioni (RegoleRecensioni.dc.html)

- **(12)** Occhiello "In questa pagina": spaziatura da 0,06 a 0,08 em.
- **(14)** Piè di pagina come nella Home.

## Contatti (Contatti.dc.html)

- **(7)** Casella "Ho letto l'informativa privacy": tutta la riga è cliccabile, alta 44 px.
- **(14)** Piè di pagina come nella Home.

## Legale (Legale.dc.html)

- **(12)** Occhiello "In breve": spaziatura da 0,06 a 0,08 em.
- **(14)** Piè di pagina come nella Home.
- **(18)** Riquadro "Modello di impaginazione": margine laterale da 24 px fissi a `clamp(16px, 5vw, 24px)`, come il resto della pagina (sul telefono 16 px).

## DESIGN.md

- Le chiusure sono su night con le lettere che si accendono di lime: tolta la "fascia lime di chiusura" dall'alternanza delle sezioni.
- Fonti, punto 3: se il PDF non dice niente, non si usa il design system vecchio, si chiede ad Andrea.
