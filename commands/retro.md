# Retrospective Facilitator

Struttura e facilita una retrospettiva di sprint/ciclo.

## Input
$ARGUMENTS

## Istruzioni

Prepara una retrospettiva per il team/sprint indicato. Se viene fornito `--client=X`, contestualizza. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Setup retro**
   - Sprint/ciclo di riferimento
   - Durata suggerita (tipicamente 60-90 min)
   - Partecipanti
   - Formato scelto (vedi opzioni sotto)

2. **Recap dello sprint** (5 minuti)
   - Sprint goal: raggiunto? parzialmente? mancato?
   - Metriche chiave vs. target
   - Ticket completati vs. pianificati
   - Carry-over

3. **Formato retrospettiva**

   Formato default: **Start / Stop / Continue**

   #### Start (cosa dovremmo iniziare a fare)
   - Domande guida per il team
   - Spazio per 3-5 item

   #### Stop (cosa dovremmo smettere di fare)
   - Domande guida per il team
   - Spazio per 3-5 item

   #### Continue (cosa sta funzionando e va mantenuto)
   - Domande guida per il team
   - Spazio per 3-5 item

4. **Formati alternativi** (usare se specificato nell'input)

   **4L**: Liked / Learned / Lacked / Longed for
   **Mad Sad Glad**: categorizzazione emotiva
   **Sailboat**: Vento (cosa ci spinge), Ancora (cosa ci frena), Rocce (rischi), Isola (obiettivo)
   **Timeline**: eventi chiave dello sprint su timeline con sentiment

5. **Discussione & prioritizzazione** (20 minuti)
   - Raggruppare i temi simili
   - Votazione (dot voting: 3 voti a testa)
   - Discussione top 3 temi votati

6. **Action items**
   | Azione | Owner | Deadline | Come verificheremo |
   |--------|-------|----------|-------------------|
   | ... | ... | ... | ... |

   - Massimo 3 action item (per renderli realizzabili)
   - Ogni action item deve avere owner e deadline
   - Collegamento a metriche dove possibile

7. **Follow-up su action item precedenti**
   - Stato degli action item dalla retro precedente
   - ✅ Completati / ⚠️ In corso / ❌ Non fatti
   - Riflessione: perché quelli non fatti non sono stati completati?

8. **Pulse check**
   - Team health: come sta il team? (scala 1-5 o sentiment)
   - Energia e motivazione
   - Segnali da monitorare
