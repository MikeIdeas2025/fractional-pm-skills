# Interview Synthesis

Sintetizza trascrizioni di interviste utente in insight azionabili.

## Input
$ARGUMENTS

## Istruzioni

Sintetizza le interviste fornite (trascrizioni, note, o dati da Granola). Se viene fornito `--client=X`, contestualizza rispetto al profilo cliente. Rispetta `--format`, `--lang`, `--depth` se specificati.

Se le trascrizioni provengono da Granola, usa i tool `mcp__claude_ai_Granola__*` per recuperarle.

### Struttura output

1. **Panoramica ricerca**
   - Obiettivo delle interviste
   - Numero di interviste analizzate
   - Profilo degli intervistati (ruoli, segmenti, contesto)
   - Periodo delle interviste

2. **Pattern principali**
   Per ogni pattern identificato:
   - **Pattern**: descrizione chiara del tema ricorrente
   - **Frequenza**: in quante interviste emerge (es. 7/10)
   - **Citazioni chiave**: 2-3 quote dirette rappresentative
   - **Intensità**: quanto è sentito il problema (scala 1-5 con spiegazione)

3. **Mappa dei bisogni**
   - Bisogni espliciti (dichiarati direttamente)
   - Bisogni impliciti (emersi dal comportamento, non dalle parole)
   - Bisogni latenti (non ancora espressi ma intuibili)
   - Prioritizzazione dei bisogni per frequenza × intensità

4. **Soluzioni attuali & workaround**
   - Come risolvono oggi il problema
   - Quanto spendono (tempo, denaro, energia) per le soluzioni attuali
   - Cosa hanno provato e abbandonato
   - Livello di soddisfazione con le soluzioni attuali

5. **Segmentazione emergente**
   - Cluster di utenti emersi dalle interviste
   - Differenze chiave tra segmenti
   - Segmento con maggiore urgenza/disponibilità a pagare

6. **Sorprese & controintuitivo**
   - Insight inaspettati
   - Assunzioni smentite
   - Opportunità non previste

7. **Validazione ipotesi**
   Per ogni ipotesi iniziale:
   - ✅ Confermata / ❌ Invalidata / ⚠️ Da approfondire
   - Evidenze a supporto
   - Livello di confidenza

8. **Raccomandazioni**
   - Decisioni che possiamo prendere ora con confidenza
   - Cosa richiede ulteriore ricerca
   - Feature/soluzioni suggerite dai dati
   - Priorità (framework RICE applicato alle opportunità emerse)

9. **Next step concreti**
   - Azioni immediate
   - Ulteriori interviste necessarie (e su cosa)
   - Esperimenti da lanciare per validare
