# PLC//LAB Academy

Sito statico multipagina per un corso introduttivo PLC di 5 ore, con simulatore Structured Text eseguibile direttamente nel browser.

## Pagine

- `index.html` — home
- `corso.html` — programma completo
- `modulo-1.html` … `modulo-5.html` — cinque moduli da circa 60 minuti
- `simulatore.html` — PLC virtuale didattico
- `quiz-finale.html` — quiz conclusivo

## Pubblicazione su GitHub Pages

1. Crea un nuovo repository GitHub.
2. Carica **tutto il contenuto di questa cartella** nella root del repository.
3. Fai commit e push sul branch `main`.
4. In GitHub apri **Settings → Pages**.
5. In **Build and deployment** scegli **Deploy from a branch**.
6. Seleziona `main` e cartella `/ (root)`, poi **Save**.

Non sono richiesti build step, Node.js o backend.

## Simulatore

Il simulatore implementa un sottoinsieme didattico di Structured Text: assegnazioni, operatori booleani e aritmetici, confronti, IF/ELSE, TON e CTU. Gli ingressi I0–I3 sono commutabili dal browser; le uscite Q0–Q3 e le variabili interne sono visualizzate in tempo reale.

**Importante:** non è un runtime IEC 61131-3 certificato e non deve essere usato per comandare macchine o funzioni di sicurezza reali.

## Dati locali

Progressi, risultato quiz e codice salvato nel simulatore vengono conservati solo nel `localStorage` del browser.
