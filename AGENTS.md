# AGENTS.md — Progetto Riassunto "Corporate Governance" (LaTeX / Lattice)

## Obiettivo
Costruire un riassunto accademico dettagliato, rigoroso e ben strutturato in LaTeX del libro *Corporate Governance*, elaborando un blocco alla volta fino a raggiungere un totale di circa **60–70 pagine** (escluso l'indice).

## Riferimento budget pagine (obbligatorio)
Prima di iniziare qualsiasi blocco, consulta `budget_riassunto_capitoli-v2.yaml` nella root del progetto.
- Ogni blocco (`ch01`, `ch02a`, `ch02b`, ..., `ch08b`) ha un `target_riassunto` specifico in pagine.
- Rispetta il budget indicato per mantenere una densità uniforme su tutto il documento finale.
- Usa `texcount` (disponibile nell'ambiente) se ti serve stimare il volume di testo scritto rispetto al target.

## Struttura delle cartelle
Rispettare rigorosamente questa organizzazione:

- `AGENTS.md` — Istruzioni operative per l'agente.
- `budget_riassunto_capitoli-v2.yaml` — Suddivisione ufficiale in blocchi e budget di pagine.
- `chapters/` — PDF sorgente dei singoli blocchi (es. `ch01.pdf`, `ch02a.pdf`, ..., `ch08b.pdf`). **Sola lettura: non modificare mai questi file.**
- `docs/` — Sorgenti LaTeX del riassunto:
  - `main.tex` — Root document che gestisce preambolo, indice e `\input{}` dei capitoli.
  - `ch01.tex` ... `ch08.tex` — Un file `.tex` per ciascun capitolo (i blocchi `a`/`b` dello stesso capitolo vanno inseriti in sequenza nello stesso file `chXX.tex`).
- \- `output/` — Cartella opzionale riservata alle copie di esportazione finale del PDF (es. quando richiesto dall'utente). I file di build ausiliari (`.aux`, `.log`, `.toc`, `.out`, `.fls`, `.fdb_latexmk`, `.synctex.gz`) sono gestiti automaticamente da Lattice in `.research/build`, mentre `docs/main.pdf` rimane accanto al sorgente per l'anteprima integrata.

## Toolchain disponibile (Lattice / TeX doctor)
L'ambiente è già configurato con:
- **Motori e compilazione:** `latexmk`, `pdflatex`, `xelatex`, `lualatex`, `synctex`
- **Bibliografia:** `bibtex`, `biber`
- **Analisi e LSP:** `texlab`, `texcount`
- **Utility e versioning:** `git`, `uv`, `uvx`

Usa `latexmk` come strumento principale di compilazione (con `synctex` abilitato se utile all'anteprima in Lattice).

## Flusso di lavoro per ogni blocco
Quando l'utente indica un file in `chapters/` (es. `ch05a.pdf`):
1. **Controllo budget:** Leggi la voce corrispondente in `budget_riassunto_capitoli-v2.yaml`.
2. **Ispezione:** Analizza il PDF indicato senza alterare il file originale. Se ti servono script rapidi di supporto per estrarre testo o verificare pagine, usa `uv run`.
3. **Stesura/Aggiornamento:**
   - Crea o aggiorna il file del capitolo corrispondente in `docs/chXX.tex`.
   - Se stai lavorando su un secondo blocco di un capitolo (`ch02b`, `ch04b`, `ch05b`, `ch07b`, `ch08b`), **appendi o aggiorna solo la sezione richiesta** senza sovrascrivere o ricomprimere le parti già scritte.
   - Mantieni la numerazione originale del libro (`\chapter{...}`, `\section{...}`, `\subsection{...}`).
4. **Collegamento:** Assicurati che `docs/main.tex` includa il file tramite `\input{chXX.tex}`.
5. **Compilazione e verifica:**
   - Compila `docs/main.tex` indirizzando tutti i file di build in `output/`:
     ```bash
     latexmk -pdf -synctex=1 docs/main.tex
     ```
   - Verifica l'assenza di errori fatali o warning critici (riferimenti rotti, caratteri mancanti, overflow evidenti).
   - Se hai bisogno di verificare la lunghezza in parole del blocco corrente, usa:
     ```bash
     texcount docs/chXX.tex
     ```

## Linee guida di scrittura e qualità
- **Lingua:** Italiano accademico chiaro, preciso e scorrevole.
- **Livello di dettaglio:** Non fare riassunti telegrafici. Preserva:
  - definizioni teoriche e differenze tra approcci/scuole di pensiero;
  - autori, studi ed evidenze empiriche citate nel testo;
  - elenchi strutturati, pro/contro, classificazioni e modelli;
  - esempi chiave e specificità del contesto italiano.
- **Formattazione LaTeX:**
  - Usa `\section`, `\subsection`, elenchi (`itemize`/`enumerate`), tabelle (`booktabs`) per i confronti tra modelli o teorie, e box/ambienti dedicati per definizioni chiave o concetti critici.
  - Non inventare contenuti, formule o dati non presenti nel PDF analizzato.
  - Se un concetto, una tabella o un grafico nel PDF non è leggibile chiaramente, segnalalo esplicitamente nella risposta finale invece di tirare a indovinare.

## Vincoli
- Non modificare i file in `chapters/` né `budget_riassunto_capitoli-v2.yaml`.
- Non ristrutturare `docs/main.tex` o cambiare pacchetti del preambolo senza esplicita richiesta.
- Non comprimere o riscrivere capitoli già completati mentre si lavora sul blocco corrente.
- Non eseguire commit `git` automatici se non richiesti dall'utente.
- Al termine di ogni run, riporta brevemente: blocco completato, sezioni aggiunte, esito della compilazione (con pagine raggiunte nel PDF rispetto al target) ed eventuali parti del sorgente poco leggibili o da approfondire.