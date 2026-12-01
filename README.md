# Computatorium Homunculi

Emulatore didattico del **Little Man Computer** (LMC), il computer immaginario in cui un omino esegue le istruzioni chiuso in una stanza con cento caselle, in un unico file HTML autosufficiente.
Parte della serie **OFFICINA DEGLI ENIGMI** – Machina N° 019 – VERSIONE 1.0.

Pensato per studenti di scuola media e superiore: storia, funzionamento interno animato, uso pratico, esercizi e uso libero.

[Puoi usarlo qui](https://tagtthespellcaster.github.io/Computatorium-Homunculi/)

## Contenuto

| Scheda | Descrizione |
|---|---|
| Storia | Cronologia (con i dati incerti segnalati come tali), l'omino in breve, fonti e scelte dell'emulatore |
| Dentro la macchina | Le parti della stanza, il ciclo prelievo/decodifica/esecuzione, le dieci istruzioni, codice e dati; animazione con modalità gesto per gesto |
| Come si usa | Tutorial guidato in otto passi |
| Esercizi | 14 esercizi con verifica automatica, suggerimento e soluzione |
| Laboratorio | Editor in assembly, ingresso e uscita, modifica diretta delle caselle |
| Macchine vere | Dall'omino a EDVAC, Manchester Baby e PDP-8; confronto |

## Modello della macchina

- 100 caselle (00–99); ogni casella e la calcolatrice (accumulatore) contengono un numero intero da −999 a 999.
- Istruzioni: LDA 5xx, STA 3xx, ADD 1xx, SUB 2xx, INP 901, OUT 902, BRA 6xx, BRZ 7xx, BRP 8xx, HLT 000. Nel testo si può usare anche DAT per riservare una casella con un valore.
- Assemblatore con etichette e commenti (`//`, `;`, `#`); messaggi d'errore in italiano con numero di riga.

Scelte dell'emulatore, che altri simulatori possono fare diversamente: i valori hanno il segno (gli originali usano di norma 000–999); BRP salta anche quando la calcolatrice mostra 0; un risultato fuori da −999…999 ferma il programma con un messaggio; un dato letto come istruzione ferma il programma con un messaggio; se la cassetta di ingresso è vuota l'omino attende un numero.

## Uso

Aprire `computatorium-homunculi.html` in un browser moderno. Non servono server, rete o installazioni: font, stili e script sono incorporati nel file, che può essere letto e modificato con un normale editor di testo. Può anche essere pubblicato così com'è, per esempio con GitHub Pages.

## Note sui contenuti

I testi storici sono sintesi da fonti secondarie elencate nella scheda «Storia» (Wikipedia, voci *Little man computer*, *First Draft of a Report on the EDVAC*, *PDP-8*; pagine dell'Università di Manchester). Dove le fonti non dicono abbastanza o non coincidono, il testo lo indica. Il nome «Computatorium Homunculi» e la numerazione sono della serie, non dell'LMC. Chi riutilizza i contenuti dovrebbe verificarli sulle fonti primarie.

## Licenza

Copyright © Alessandro Valli.

Questo programma è software libero: è distribuito secondo i termini della **GNU Affero General Public License, versione 3 o successiva** (AGPL-3.0-or-later). Chi lo modifica e lo rende disponibile agli utenti tramite una rete deve offrire loro anche i sorgenti modificati. Il testo completo è nel file `LICENSE` e su <https://www.gnu.org/licenses/agpl-3.0.html>.

Il programma è distribuito senza alcuna garanzia.

### Componenti di terzi

I font **Cinzel** e **Cormorant Garamond**, incorporati nel file, sono distribuiti con licenza SIL Open Font License 1.1 (pacchetti `@fontsource/cinzel` e `@fontsource/cormorant-garamond`).
