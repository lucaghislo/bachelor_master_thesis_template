# Template di tesi triennale e magistrale in LaTeX

Template per tesi triennali e magistrali all'Università degli Studi di Bergamo, pensato anche come guida per chi usa LaTeX per la prima volta. Il PDF compilato (`thesis.pdf`) è una tesi completa e, insieme, un manuale: ogni capitolo mostra un elemento tipico di una tesi con il codice che lo produce.

## Cosa contiene la guida

- **Primi passi**: Overleaf o installazione locale, file del progetto, dati del frontespizio, compilazione, regole di base
- **Testo**: capitoli e sezioni, paragrafi, stili, elenchi, note a piè di pagina, caratteri speciali, note `\todo`
- **Figure e grafici**: figure singole, sottofigure, immagini PNG, grafici da Python, grafici `pgfplots` da file CSV, schemi a blocchi TikZ, schemi elettrici `circuitikz`
- **Tabelle**: `booktabs`, numeri allineati con `siunitx`, celle unite, `tabularx`, `longtable`
- **Matematica**: formule nel testo e numerate, `align`, sistemi, matrici, unità di misura, formule chimiche
- **Riferimenti e altro**: `\cref`, bibliografia BibTeX, acronimi, collegamenti, codice sorgente
- **Appendice**: tabella riassuntiva dei comandi ed errori frequenti

## Struttura

```text
├── thesis.tex        # file principale: dati della tesi e ordine dei capitoli
├── settings.tex      # pacchetti e impaginazione
├── references.bib    # bibliografia
├── .latexmkrc        # impostazioni di compilazione per latexmk
├── chapters/         # un file per capitolo, sommario, acronimi, appendice
├── images/           # figure e logo UniBG (images/extra/)
├── data/             # dati CSV per i grafici pgfplots
└── titlepage/        # frontespizio, frontespizio ufficiale UniBG, ultima pagina con il logo del Microlab
```

## Come si usa

1. **Overleaf**: nuovo progetto, carica lo zip del repository, compila. **In locale**: TeX Live o MiKTeX, poi `latexmk thesis.tex` (VS Code con LaTeX Workshop e TeXstudio lo fanno con un pulsante).
2. Scrivi i dati della tesi in cima a `thesis.tex`: lingua, titolo, candidato, matricola, relatore, correlatore, dipartimento, corso di laurea, classe, anno accademico. Il frontespizio e le proprietà del PDF li leggono da lì.
3. Sostituisci i capitoli della guida con i tuoi, un file per capitolo in `chapters/`, e aggiornane l'elenco in `thesis.tex`.
4. Quando non servono più gli esempi, cancella in fondo a `settings.tex` la parte marcata "SOLO PER LA GUIDA".

## Italiano o inglese

La lingua si sceglie con una riga in `thesis.tex`:

```latex
\newcommand{\Lingua}{italiano}  % italiano oppure inglese
```

Cambiano la sillabazione, i nomi automatici (Figura/Figure, Indice/Contents, Capitolo/Chapter), i riferimenti di `\cref`, il separatore decimale dei numeri, le voci del frontespizio e i titoli di introduzione, conclusioni, sommario e acronimi.

## Autore

Template realizzato da Luca Ghislotti (Microlab, Università degli Studi di Bergamo, luca.ghislotti@unibg.it). L'ultima pagina di ogni tesi riporta il logo del Microlab e questo riferimento.
