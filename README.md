# Quiz patente – dati per il widget

Le 7.020 domande del listato patente A-B (fonte: Portale dell'Automobilista, MIT, PDF del 2026-09-17), prese dal repository pubblico [Pando8765/quiz-patente-api](https://github.com/Pando8765/quiz-patente-api).

Testi e risposte sono identici all'originale. Le domande sono in ordine casuale e divise in 5 file sotto i 200 KB, così un widget le scarica senza superare il limite di 512 KB.

- `dati/indice.json`: numero di domande e di parti, titoli dei capitoli, indirizzo delle immagini.
- `dati/parte-1.json` … `dati/parte-5.json`: ogni domanda è `[id, testo, risposta vero/falso, capitolo, immagine]`. L'immagine è vuota se non c'è, altrimenti è il nome del file nel repository originale (`images/<nome>.jpg`).
