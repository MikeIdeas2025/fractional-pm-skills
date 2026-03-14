# User Story Writer

Scrivi user story complete con acceptance criteria, edge case e sizing indicativo.

## Input
$ARGUMENTS

## Istruzioni

Genera user story per la feature/funzionalità descritta nell'input. Se viene fornito `--client=X`, contestualizza rispetto al profilo cliente. Rispetta `--format`, `--lang`, `--depth` se specificati.

Se l'input descrive una feature ampia, scomponila in più user story atomiche. Ogni story deve essere indipendente e deliverabile.

### Struttura output (per ogni user story)

1. **Story**
   - **ID**: US-XXX
   - **Titolo**: breve e descrittivo
   - **Story**: "Come [persona], voglio [azione], così che [beneficio]"
   - **Priorità**: Must / Should / Could (MoSCoW)
   - **Epic**: a quale epic appartiene

2. **Contesto**
   - Perché questa story è importante
   - Collegamento a obiettivi/KPI
   - Dipendenze da altre story

3. **Acceptance Criteria**
   Formato Given-When-Then:
   ```
   GIVEN [precondizione]
   WHEN [azione]
   THEN [risultato atteso]
   ```
   - Almeno 3-5 criteri per story
   - Coprire happy path E unhappy path

4. **Edge case & scenari limite**
   - Casi limite identificati
   - Comportamento atteso per ogni caso
   - Scenari di errore e come gestirli

5. **Note di design/UX**
   - Comportamento UI atteso
   - Stato vuoto, stato di caricamento, stato di errore
   - Responsive behavior (se applicabile)

6. **Note tecniche** (se rilevanti)
   - Vincoli tecnici noti
   - API o integrazioni coinvolte
   - Considerazioni di performance

7. **Sizing indicativo**
   - T-shirt size: XS / S / M / L / XL
   - Razionale per il sizing
   - Complessità tecnica vs. complessità di dominio

8. **Definition of Done**
   - Criteri specifici per considerare la story completata
   - Test necessari
   - Documentazione richiesta

### Al termine
- Riepilogo tabellare di tutte le story con ID, titolo, priorità, sizing
- Suggerimento ordine di implementazione
- Dipendenze tra story (se presenti)
