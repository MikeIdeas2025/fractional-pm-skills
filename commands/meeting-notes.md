# Meeting Notes

Struttura note di un meeting con decisioni, action items, owner e deadline.

## Input
$ARGUMENTS

## Istruzioni

Organizza le note del meeting fornite nell'input. Se il meeting proviene da Granola, usa i tool `mcp__claude_ai_Granola__*` per recuperare la trascrizione. Se viene fornito `--client=X`, contestualizza. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Header**
   - Titolo meeting
   - Data e ora
   - Partecipanti (presenti e assenti)
   - Durata
   - Facilitatore

2. **Obiettivo del meeting**
   - Perché ci siamo incontrati
   - Risultato atteso

3. **Agenda & discussione**
   Per ogni punto all'ordine del giorno:
   - **Tema**: titolo del punto
   - **Discussione**: sintesi della conversazione (punti chiave, non verbatim)
   - **Outcome**: cosa è emerso / deciso

4. **Decisioni prese**
   | # | Decisione | Contesto | Deciso da |
   |---|-----------|----------|-----------|
   | D1 | ... | ... | ... |

5. **Action items**
   | # | Azione | Owner | Deadline | Priorità |
   |---|--------|-------|----------|----------|
   | A1 | ... | ... | ... | Alta/Media |

6. **Parking lot**
   - Temi emersi ma non discussi
   - Da schedulare in meeting futuri

7. **Prossimo meeting**
   - Data (se definita)
   - Agenda preliminare

### Se da Granola
- Recupera la trascrizione con `mcp__claude_ai_Granola__list_meetings` e `mcp__claude_ai_Granola__get_meeting_transcript`
- Estrai automaticamente decisioni, action items e sentiment
- Evidenzia momenti di disaccordo o tensione con nota neutra
