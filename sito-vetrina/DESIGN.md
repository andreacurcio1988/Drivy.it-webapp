---
name: DRIVY.IT · sito vetrina
description: Sito pubblico (7 pagine) per studenti, genitori e autoscuole. Stile minimal alla Vignelli, deciso e approvato. Solo rifinitura.
colors:
  night: "#0e1726"
  ink: "#16202e"
  surface: "#f7f6f2"
  surface-raised: "#ffffff"
  line: "#dcdad2"
  lime: "#c8f03c"
  lime-soft: "#eef9c8"
  muted: "#5a6474"
  night-muted: "#9aa6b8"
  night-line: "#2b3850"
  nome-dipinto: "#1b2638"
  schermata-viva: "#ecebe6"
  success: "#1e7b45"
  danger: "#c2410c"
  patente-am: "#ef7d1a"
  patente-a: "#d6322f"
  patente-b: "#c8f03c"
  patente-cd: "#2f62d0"
  cartello-rosso: "#c1121f"
  cartello-blu: "#1f4fa8"
typography:
  titolo:
    fontFamily: "'Inter Tight', 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: "clamp(32px, 4vw, 48px)"
    fontWeight: 700
    lineHeight: 1.1
  logo:
    fontFamily: "'Inter Tight', 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: "22px"
    fontWeight: 800
  testo:
    fontFamily: "'Figtree', system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: "22px"
  menu:
    fontFamily: "'Figtree', system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 600
  occhiello:
    fontFamily: "'Figtree', system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 700
    letterSpacing: "0.08em"
  numeri:
    fontFamily: "'Big Shoulders Display', 'Arial Narrow', sans-serif"
    fontWeight: 800
  prezzo:
    fontFamily: "'Big Shoulders Display', 'Arial Narrow', sans-serif"
    fontSize: "clamp(36px, 4vw, 48px)"
    fontWeight: 800
rounded:
  sm: "8px"
  md: "14px"
  pill: "999px"
spacing:
  s1: "8px"
  s2: "12px"
  s3: "16px"
  s4: "24px"
  testata-contenuto: "32px"
  margine-laterale: "clamp(16px, 5vw, 24px)"
  sezione: "clamp(56px, 8vw, 96px)"
components:
  bottone-principale:
    backgroundColor: "{colors.lime}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    height: "44px"
  card:
    backgroundColor: "{colors.surface-raised}"
    rounded: "{rounded.md}"
    padding: "24px"
  card-grande:
    backgroundColor: "{colors.surface-raised}"
    rounded: "{rounded.md}"
    padding: "clamp(20px, 4vw, 28px)"
  schermata-viva:
    backgroundColor: "{colors.schermata-viva}"
    rounded: "{rounded.md}"
---

# DESIGN.md · sito vetrina

Riferimento vincolante per la rifinitura del sito pubblico. Fonti, in ordine di importanza:
1. le **Decisioni** di Andrea (sezione sotto): non si cambiano e non si propongono alternative;
2. il PDF `Sito-vetrina-specifiche.pdf` (versione del 25/10/2026);
3. se il PDF non dice niente, **non** si usa il design system vecchio (`design-system/README.md`, `tokens.json`): si chiede ad Andrea.

## Overview

**Lavoro in corso: SOLO RIFINITURA.** Lo stile è deciso e approvato. Non è un redesign.
Si sistemano soltanto: spazi e margini incoerenti, allineamenti, dimensioni e gerarchia dei testi, elementi che si sovrappongono o escono dal riquadro, resa su telefono e tablet, contrasto e accessibilità.

Stile **minimal alla Vignelli**: segnaletica della metro di New York (Vignelli) e di Milano (Noorda), cartelli stradali italiani, segnaletica orizzontale. Griglia rigorosa, poche cose per sezione, **una sola cosa grande e forte per sezione**, niente ombre morbide né sfumature.

### Decisioni (vincolanti)

- Stile minimal alla Vignelli: griglia rigorosa, una cosa forte per sezione, niente ombre morbide né sfumature.
- Colori: night #0e1726, ink #16202e, surface #f7f6f2, lime #c8f03c (mai come testo su fondo chiaro), muted #5a6474. Non aggiungere colori.
- Colori delle patenti solo dove si parla di patenti: AM #ef7d1a, A #d6322f, B #c8f03c, C·D #2f62d0. Cartelli stradali con i colori ufficiali.
- Caratteri: Inter Tight per i titoli, Figtree per il testo, Big Shoulders Display solo per i numeri. Non cambiare i caratteri.
- Menu: logo a sinistra senza puntini, voci centrate, Accedi a destra. In home solo le due porte grandi.
- Gestionale = "Cruscotto". Mai la parola "fermata".
- Animazioni: restano esattamente quelle che ci sono (frenata del titolo, cartelli che cambiano, lettere lime, schermate vive, tessere a ventaglio, contachilometri). Non aggiungerne, non toglierne, non cambiarne l'effetto.
- Non aggiungere né togliere sezioni. Non cambiare testi, colori, icone, ordine delle sezioni.

### Le 7 pagine (cartella `pagine/`)

| Pagina | File | Sezioni in ordine |
|---|---|---|
| Home | Main.dc.html | testata · hero con titolo a cartelli · due porte · "Guarda cosa trovi dentro" (interruttore Studenti / Autoscuole) · "Ogni patente ha il suo percorso" (tessere e linea) · "Provala qui" (Bussola, Quiz, Ricerca) · "Perché lo facciamo" (dato MIT 2025, numeri dell'esame, storie vere: spazio vuoto) · "La strada è tua." · piè di pagina |
| Studenti e genitori | Studenti.dc.html | hero "Dalla teoria alla strada" ("Inizia gratis", "Faccio da privatista") · come funziona (3 passi) e patenti · "Cosa sa fare l'app" · privatisti con Bussola e 8 passi della B · recensioni · genitori · prezzi (gratis, Premium, ISEE) · domande · "Inizia gratis oggi" |
| Autoscuole | Autoscuole.dc.html | hero "Meno carte, più allievi" ("Richiedi una demo") · cosa vi fa perdere tempo · tutta la scuola in un posto · "Il Cruscotto al lavoro" · nuovi allievi · ruoli e privacy · prezzi · domande · demo con modulo |
| Come funziona | ComeFunziona.dc.html | scelta della patente (B, AM, A, C·D) e passi numerati (B 8, AM 5, A 7, C·D "arriva presto") · chiusura con download |
| Regole delle recensioni | RegoleRecensioni.dc.html | chi può recensire, cosa possono fare le scuole, moderazione |
| Contatti | Contatti.dc.html | risposte veloci e modulo con argomenti per studente, genitore, autoscuola |
| Legale | Legale.dc.html | modello di impaginazione di privacy, cookie e termini |

I testi tra parentesi quadre (DATA, PREZZO, EMAIL…) sono segnaposto: si lasciano così.

## Colors

### Primary
- **night** `#0e1726`: fasce d'impatto, testata, piè di pagina, hero.
- **lime** `#c8f03c`: azione principale e progresso. **Mai testo su fondo chiaro.** Su night può essere testo (13:1). Sopra il lime il testo è sempre ink.

### Neutral
- **surface** `#f7f6f2`: sfondo pagina.
- **surface-raised** `#ffffff`: card e fasce alternate.
- **ink** `#16202e`: testo principale (link su chiaro: ink sottolineato).
- **muted** `#5a6474`: testo secondario (5,5:1 su chiaro).
- **night-muted** `#9aa6b8`: testo secondario su night (7:1).
- **line** `#dcdad2`: bordi sottili e separatori. **night-line** `#2b3850`: linee e bordi su night, mai testo.

### Colori già presenti con un uso solo (non sono colori nuovi)
- **lime-soft** `#eef9c8`: elemento selezionato o attivo.
- **nome-dipinto** `#1b2638`: solo il nome gigante nel piè di pagina.
- **schermata-viva** `#ecebe6`: solo il riquadro delle schermate vive.
- **success** `#1e7b45` / **danger** `#c2410c`: esiti e scadenze, sempre con parola o icona.
- Rosa delle tessere patente (`#e8a6b2`, `#f6d3d9`, `#f2c4cc`) e colori dei disegni (`#3a4556`, `#e4e2da`, `#7fbcf5`): solo dentro le tessere e le illustrazioni.

### Colori delle patenti (solo dove si parla di patenti)
Scelta della patente, percorsi, allievi, agenda. Sempre con la sigla dentro: il colore aiuta, la sigla decide.
- AM `#ef7d1a` testo ink · A `#d6322f` testo bianco · B `#c8f03c` testo ink · C·D `#2f62d0` testo bianco.

### Cartelli stradali
Forma e colori ufficiali del Codice, fuori dalla palette: rosso `#c1121f`, blu `#1f4fa8`.

### Named Rules
- **Nessun colore nuovo.** Si usano solo i colori elencati qui.
- **Lime mai come testo su fondo chiaro.**
- **Contrasto minimo 4,5:1** per ogni testo.

## Typography

- **Titoli: Inter Tight 700** (tipo Helvetica), frasi normali, **mai tutto maiuscolo**, interlinea 1,1, spaziatura stretta (nel codice −0,02/−0,03 em), `text-wrap: balance` così non resta una parola sola sull'ultima riga. Titolo di sezione `clamp(32px, 4vw, 48px)`.
- **Logo: Inter Tight 800, 22 px**, senza simboli né puntini.
- **Testo: Figtree 400–700.** Menu Figtree 600, 15 px.
- **Numeri grandi: Big Shoulders Display 800**, solo per numeri (contachilometri, numeri dei passi, prezzi, orari). Prezzo `clamp(36px, 4vw, 48px)`.
- **Occhielli: 13 px, 700, maiuscolo, spaziatura 0,08 em**, in muted (night-muted su night; lime nell'hero).
- **Nome gigante nel piè di pagina**: Inter Tight 800, allungato in verticale 1,7, colore nome-dipinto, tagliato dal bordo basso.

### Named Rules
- **Non cambiare i caratteri.** Si correggono solo dimensioni, interlinea e gerarchia.

## Layout

- **Larghezza**: contenuto largo al massimo **1200 px**, margini laterali `clamp(16px, 5vw, 24px)`. Logo, testate, sezioni e piè di pagina partono dalla stessa linea.
- **Spazi**: 8 / 12 / 16 / 24. Tra testata di sezione e contenuto **32**.
- **Sezioni**: padding verticale `clamp(56px, 8vw, 96px)`. Si alternano surface, surface-raised con bordo line e night (impatto e chiusura). Non esistono fasce lime di chiusura: le chiusure sono su night con le lettere che si accendono di lime.
- **Testata di sezione** (`.s-head`): trattino di mezzeria 40×8 a pillola (ink su chiaro, lime su night), sotto l'occhiello, poi il titolo; larghezza massima 760.
- **Griglie senza card orfane**:
  - 3 card: 3 colonne, 1 sotto 860;
  - 4 passi: 4 colonne, 2 sotto 960, 1 sotto 520;
  - 6 funzioni: 3 colonne, 2 sotto 860, 1 sotto 520;
  - 2 prezzi: 2 colonne, 1 sotto 700.
- **Schermate vive**: due per riga sopra i 920 px.
- **Percorso / passi**: orizzontale; sotto i 700 px diventa verticale. Passo numerato (Studenti): numero sopra il titolo; da 521 a 860 il numero va a sinistra in una colonna di 72.
- **Domande frequenti**: titolo a sinistra e domande a destra (1:2) sopra i 960, una colonna sotto.
- **Hero con video**: sopra i 700 la mezzeria è verticale a destra e la didascalia del video le sta a sinistra; sotto i 700 la mezzeria è una fila di trattini sul bordo basso e la didascalia sta sopra, con spazio riservato perché non copra i contenuti.
- **Larghezze da controllare: 360, 768 e 1440 px.**

## Elevation & Depth

Piatto. **Niente ombre morbide né sfumature.** La profondità viene da surface-raised + bordo line. Uniche eccezioni già presenti: il velo night al 66% sopra il video dell'hero, la sfocatura della frase "Perché lo facciamo" (animazione esistente) e l'alzata di 4 px delle porte al passaggio.

## Shapes

Raggi: **8** campi e chip · **14** card e bottoni · **pillola** per pallini, trattini e barre. Il motivo del marchio è la segnaletica orizzontale: trattini a pillola come la mezzeria.

## Components

### Navigation (testata)
Fascia night, griglia a 3 colonne: **logo a sinistra** (Inter Tight 800, 22 px, senza simboli) · **voci al centro** (Studenti, Autoscuole, Come funziona, Contatti; Figtree 600, 15 px) · **"Accedi" bordato a destra**. La pagina corrente è sottolineata. Sotto i 700 px il menu va su una seconda riga centrata. Tutti i link di testata e piè di pagina hanno un'area di 44 px.

### Hero
Fondo night con video di sfondo in loop (segnaposto) e velo night al 66%. Occhiello lime, titolo e testo centrati. In home il titolo contiene 3 cartelli che cambiano ogni 2,6 s.

### Porte (solo Home)
Due tessere grandi affiancate: lime con i pittogrammi dei veicoli ("Prendo la patente" → Studenti), chiara con il nome "Cruscotto" ("Gestisco una scuola" → Autoscuole). Al passaggio si alzano di 4 px. **In home nessun altro pulsante di download o contatto.** Sul telefono una sotto l'altra.

### Cards / Containers
surface-raised, raggio 14, padding 24 (le grandi `clamp(20px, 4vw, 28px)`).

### Schermate vive
Riquadro `#ecebe6`, raggio 14, con una schermata dell'app o del Cruscotto che si usa davvero, e un cartello stradale in un riquadro bianco che sporge dall'angolo in alto a sinistra.

### Tessere delle patenti
Tre tessere rosa sovrapposte AM, B, C che si aprono a ventaglio al passaggio del mouse.

### Chiusura
Fascia night con una frase grande; al passaggio le lettere si accendono di lime una alla volta e si spengono piano.

### Piè di pagina
Fascia night con dati e link (Privacy, Termini d'uso, Regole delle recensioni, Contatti), poi il nome del prodotto gigante tagliato dal bordo basso, come una scritta dipinta sull'asfalto.

### Simbolo della Bussola
Disco blu del cartello d'obbligo con ago di bussola, punta nord lime (`icone/bussola.svg`). Leggibile anche a 40 px.

### Indici laterali (Regole, Legale)
Voci alte 44 px.

### Animazioni esistenti (non si aggiungono, non si tolgono, non si cambiano)
Tutte dentro `prefers-reduced-motion: no-preference`; con "riduci movimento" la pagina funziona ferma e tutto è visibile.

| Effetto | Dove | Come |
|---|---|---|
| Cartelli che cambiano | Titolo della Home | 3 posti, ognuno ruota tra 3 cartelli ogni 2,6 s sull'asse verticale |
| Frenata | Titolo in cima a ogni pagina (tranne Legale) | provando a salire già in cima, le parole scendono di 16 px e risalgono una dopo l'altra |
| Linea che si accende | Home, percorso | la linea si riempie e i passi si accendono scorrendo |
| Frase che si mette a fuoco | Home, "Perché lo facciamo" | ogni riga da sfocata (8 px) a nitida |
| Ricerca che si scrive da sola | Home, Studenti | "precedenza a destra" lettera per lettera, poi lo schema dell'incrocio |
| Spunte in sequenza | Bussola, Ripasso errori | passi spuntati uno dopo l'altro (0,12 s) |
| Contachilometri | Home | cifre che scorrono fino al valore in 1,6 s (30 · 3 · 25) |
| Lettere lime | Chiusure su night | ogni lettera si accende subito e si spegne in 1,4 s |
| Tessere a ventaglio | Percorso | si aprono al passaggio |
| Interazioni delle schermate vive | Schermate vive | quiz V/F con spiegazione, scadenze "Gestita", filtri per patente, firma del verbale, interruttore Studenti/Autoscuole, scelta della patente |

## Do's and Don'ts

### Do:
- Correggere spazi, margini, allineamenti, dimensioni e gerarchia dei testi, sovrapposizioni, resa a 360 / 768 / 1440, contrasto e accessibilità.
- Aree cliccabili alte almeno **44 px**, contrasto almeno **4,5:1**, stati con parola o icona oltre al colore.
- Rispettare `prefers-reduced-motion`.
- Rispettare il formato `.dc.html`: lasciare `<script src="./support.js">`; `{{...}}` è solo lettura di un valore, mai un calcolo, e negli attributi è il valore intero; cicli con `<sc-for>`, condizioni con `<sc-if>`; la logica sta in `class Component extends DCLogic` con `renderVals()`; niente librerie, niente build, niente Tailwind; se cambia l'altezza di una pagina, aggiornare `h` in `pagine/canvas.json`.

### Don't:
- Niente redesign. Non aggiungere né togliere sezioni; non cambiare testi, colori, icone, ordine delle sezioni.
- Non aggiungere colori. Lime mai come testo su fondo chiaro.
- Non cambiare i caratteri. Titoli mai tutti in maiuscolo.
- Niente ombre morbide né sfumature.
- Non aggiungere, togliere o cambiare animazioni.
- Mai la parola "fermata". Il gestionale si chiama "Cruscotto".
- In home niente pulsanti oltre alle due porte.
