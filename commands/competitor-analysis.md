# Competitor Analysis

Analizza in profondità uno o più competitor per il prodotto/servizio indicato.

## Input
$ARGUMENTS

## Istruzioni

Analizza il/i competitor specificati nell'input. Se viene fornito `--client=X`, carica il profilo cliente dal CLAUDE.md per contestualizzare l'analisi. Rispetta `--format`, `--lang`, `--depth` se specificati, altrimenti usa i default globali.

### Struttura output

1. **Overview Competitor**
   - Nome, sito, anno fondazione, funding/stage
   - Mission e posizionamento dichiarato
   - Target audience principale

2. **Analisi Prodotto**
   - Feature principali (lista con descrizione)
   - UX/UI — punti di forza e debolezza
   - Integrazioni e ecosistema
   - Tecnologia (se rilevante)

3. **Pricing & Business Model**
   - Modello di pricing (freemium, subscription, pay-per-use, ecc.)
   - Tier e prezzi dettagliati
   - Confronto value-for-money

4. **Go-to-Market**
   - Canali di acquisizione principali
   - Content strategy
   - Community e social presence
   - Partnership rilevanti

5. **SWOT**
   | | Positivo | Negativo |
   |---|---------|----------|
   | **Interno** | Strengths | Weaknesses |
   | **Esterno** | Opportunities | Threats |

6. **Confronto diretto** (se applicabile)
   - Tabella comparativa feature-by-feature con il prodotto del cliente
   - Gap analysis: dove il competitor è avanti, dove è indietro

7. **Insight strategici**
   - Cosa possiamo imparare da questo competitor
   - Spazi non coperti (opportunità Blue Ocean)
   - Rischi competitivi da monitorare

8. **Next step concreti**
   - Azioni raccomandate basate sull'analisi
   - Priorità suggerite (usando framework RICE se appropriato)

### Fonti
Usa il browser per ricerche live quando possibile. Cita le fonti. Se non puoi accedere a dati aggiornati, indica chiaramente cosa è basato su conoscenza pregressa e cosa richiederebbe verifica.
