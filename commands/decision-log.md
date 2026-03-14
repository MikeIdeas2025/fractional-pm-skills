# Decision Log

Documenta una decisione prodotto con contesto, opzioni valutate e rationale.

## Input
$ARGUMENTS

## Istruzioni

Documenta la decisione descritta nell'input in modo strutturato e riutilizzabile. Se viene fornito `--client=X`, contestualizza. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Header**
   - ID decisione: DEC-XXX
   - Titolo: breve e descrittivo
   - Data
   - Decision maker(s)
   - Status: Proposed / Decided / Superseded

2. **Contesto**
   - Situazione che ha portato alla necessità di decidere
   - Vincoli noti (tempo, budget, tecnici, organizzativi)
   - Stakeholder impattati
   - Urgenza e reversibilità della decisione

3. **Problema / domanda**
   - La domanda precisa a cui stiamo rispondendo
   - Cosa succede se non decidiamo (costo del ritardo)

4. **Opzioni valutate**

   Per ogni opzione:
   | Criterio | Opzione A | Opzione B | Opzione C |
   |----------|-----------|-----------|-----------|
   | Descrizione | ... | ... | ... |
   | Pro | ... | ... | ... |
   | Contro | ... | ... | ... |
   | Effort | ... | ... | ... |
   | Rischio | ... | ... | ... |
   | Reversibilità | Alta/Media/Bassa | ... | ... |

5. **Decisione**
   - Opzione scelta
   - Razionale dettagliato (perché questa e non le altre)
   - Trade-off accettati consapevolmente
   - Condizioni per riconsiderare la decisione

6. **Impatto atteso**
   - Su prodotto
   - Su team/organizzazione
   - Su metriche
   - Su utenti

7. **Pre-mortem**
   - Se questa decisione si rivelasse sbagliata, perché sarebbe?
   - Segnali da monitorare che indicano che dobbiamo cambiare rotta
   - Piano B

8. **Follow-up**
   | Azione | Owner | Deadline |
   |--------|-------|----------|
   | ... | ... | ... |
