# Sprint Planning

Prepara uno sprint planning completo: obiettivi, capacity, selezione ticket.

## Input
$ARGUMENTS

## Istruzioni

Struttura lo sprint planning per il team/progetto indicato. Se viene fornito `--client=X`, usa il profilo cliente per contesto e tool. Rispetta `--format`, `--lang`, `--depth` se specificati.

Adatta il formato al framework di esecuzione: Scrum (sprint 2 settimane) o Shape Up (ciclo 6 settimane) in base a quanto specificato o al profilo cliente.

### Struttura output

1. **Sprint overview**
   - Sprint #, date inizio-fine
   - Framework: Scrum / Shape Up
   - Tema/obiettivo dello sprint (1 frase)

2. **Sprint goal**
   - Obiettivo principale (collegato alla roadmap)
   - Come sapremo che lo sprint è riuscito
   - Metrica di successo dello sprint

3. **Capacity planning**
   - Team disponibile (chi, quanti giorni)
   - Assenze, cerimonie, overhead stimato
   - Capacity effettiva in story points / ore / giornate
   - Buffer consigliato (tipicamente 20%)

4. **Sprint backlog**

   | # | Ticket | Story points | Priorità | Owner | Dipendenze |
   |---|--------|-------------|----------|-------|------------|
   | 1 | ... | ... | Must | ... | ... |

   - Totale story points vs. capacity
   - Load balancing per team member
   - % Must vs. Should vs. Could

5. **Rischi dello sprint**
   - Cosa potrebbe andare storto
   - Dipendenze esterne critiche
   - Piano B se qualcosa slitta

6. **Carry-over** (se applicabile)
   - Ticket non completati dallo sprint precedente
   - Razionale per inclusione/esclusione

7. **Cerimonie**
   - Daily standup: orario, formato
   - Mid-sprint check: quando, cosa verificare
   - Sprint review: data, chi invitare
   - Sprint retro: data, formato

8. **Definition of Done** dello sprint
   - Criteri per considerare lo sprint completato
   - Demo/review requirements
   - Documentazione necessaria

### Per Shape Up
Sostituire sprint backlog con:
- **Pitch** approvato con appetite
- **Scope hammering**: cosa è in scope e cosa tagliamo
- **Hill chart** iniziale: uphill (da capire) vs. downhill (da fare)
