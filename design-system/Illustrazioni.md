# Illustrazioni

Gli schemi e le animazioni della teoria (incroci, manovre, motore, freni) parlano la stessa lingua del sito e dell'app. Sembrano disegnati dalla stessa mano perché lo sono: si costruiscono **sempre** con il kit di pezzi qui sotto, mai da zero e mai con un generatore di immagini.

## Due tipi di disegno

- **Schemi tecnici** (circa l'80%): incroci, corsie, distanze, segnali, parti del veicolo. Vettoriali, costruiti con i componenti `KitStrada` e `KitMotore`. Correggibili in un attimo.
- **Illustrazioni d'atmosfera** (circa il 20%): copertine di capitolo, momenti di vita ("primo giorno di guida"). Si possono generare con un'AI, ma solo con uno strumento, una frase di stile fissa e 3 immagini di riferimento; stile piatto, niente volti dettagliati, colori di questo sistema. Mai segnali, scritte o regole dentro queste immagini.

## Regole del disegno

- **Contorno**: ogni forma ha bordo `illu-stroke` (2px) in `ink`. Stesso spessore in tutti i disegni.
- **Vista**: incroci e manovre sempre **dall'alto**; parti del veicolo sempre **in sezione**, di lato.
- **Poco dettaglio**: niente riflessi, ombre, texture o prospettive. Se un dettaglio non serve a capire la regola, non c'è.
- **Asfalto** `illu-asphalt`, strisce `illu-marking`, marciapiedi e parti fisse `illu-block`.
- **Il veicolo dello studente** è sempre `brand` con la scritta **TU** in `ink`. Gli altri sono `illu-vehicle-a` e `illu-vehicle-b` e hanno **sempre una lettera** (A, B, C…), come nei quiz: il colore aiuta, la lettera decide.
- **Percorsi e traiettorie**: frecce `brand` di spessore `illu-stroke-path` con punta piena; su fondo chiaro bordale di `ink`.
- **Fluidi ed energia** nei disegni tecnici: miscela e olio `illu-fresh`, calore e scoppio `illu-hot`, scarico `illu-exhaust`, scintilla `illu-spark`. Sempre con un'etichetta: il colore da solo non basta.
- **Metallo**: parti mobili `illu-metal`, parti secondarie `illu-metal-dark`.
- **Etichette** nel disegno in Figtree 12px 700, colore `muted`. Numeri di fase o passo in Big Shoulders Display.

## Pittogrammi dei veicoli

Un set fisso di icone per indicare il tipo di patente o di veicolo: **motorino** (AM), **moto** (A1, A2, A), **auto** (B), **camion** (C), **autobus** (D), **volante** (CQC, professionale) e **bici**. Vengono dalla segnaletica: vista di lato, forme piene, niente dettagli.

- Disegnati su una griglia di 48, contorno 2,6 in `ink`, angoli arrotondati; riempimento `brand` sulla carrozzeria, ruote e vetri in bianco.
- Su fondo `brand` il lime diventa bianco, altrimenti l'icona sparisce.
- Sempre accanto al codice della patente (AM, B, CQC…): l'icona aiuta a riconoscere, la sigla dice cos'è.
- Misure: 48 nelle carte di scelta, 26–30 nei chip e nelle tabelle, 44 come fila decorativa negli hero.
- Si usano nell'app, nel sito e nel gestionale delle autoscuole: componente `Pittogrammi`.

## Segnali stradali

I segnali si disegnano **identici a quelli ufficiali** (forma, colori, simboli del Regolamento del Codice della strada). È l'unica parte dei disegni che non prende i colori di questo sistema: lo studente deve riconoscerli per strada e all'esame.

## Animazioni

- Si animano solo le cose che si muovono davvero (pistone, valvole, pedale, ruote). Niente rimbalzi o effetti decorativi.
- Ogni animazione ha **pausa**, **rallentatore** e la scelta della **fase** da toccare; con "riduci movimento" attivo parte ferma.
- La fase attiva si segnala con il chip `brand`; lo stato (aperta/chiusa, frena/rilascia) con parola + icona.
- Esempio completo: la carta "Il motore a 4 tempi".

## Da non fare

- Partire da un disegno di un libro di testo e modificarlo: si parte sempre dalla situazione reale.
- Mescolare stili: niente 3D, fotorealismo o clipart accanto agli schemi.
- Usare colori fuori da questo sistema, tranne i segnali ufficiali.
