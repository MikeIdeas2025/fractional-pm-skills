# KPI Framework

Definisci metriche e KPI per una feature, prodotto o iniziativa.

## Input
$ARGUMENTS

## Istruzioni

Struttura un framework di metriche per il prodotto/feature descritto. Se viene fornito `--client=X`, usa la North Star Metric e il contesto dal profilo cliente. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Contesto**
   - Prodotto/feature di riferimento
   - Fase del prodotto (pre-launch, post-launch, growth, maturity)
   - Obiettivo di business collegato

2. **North Star Metric**
   - Metrica guida unica
   - Perché questa metrica rappresenta il valore per l'utente
   - Target attuale e target obiettivo
   - Frequenza di misurazione

3. **Input Metrics**
   Metriche che alimentano la North Star:

   | Input Metric | Descrizione | Target | Owner | Come misurarla |
   |-------------|-------------|--------|-------|----------------|
   | ... | ... | ... | ... | ... |

   - 3-5 input metrics max
   - Ognuna deve avere un collegamento causale con la North Star

4. **Framework AARRR (Pirate Metrics)**
   | Fase | Metrica | Attuale | Target | Priorità |
   |------|---------|---------|--------|----------|
   | **Acquisition** | ... | ... | ... | ... |
   | **Activation** | ... | ... | ... | ... |
   | **Retention** | ... | ... | ... | ... |
   | **Revenue** | ... | ... | ... | ... |
   | **Referral** | ... | ... | ... | ... |

5. **Guardrail Metrics**
   - Metriche che NON devono peggiorare
   - Soglie di allarme
   - Cosa fare se vengono superate

6. **Leading vs. Lagging indicators**
   | Tipo | Metrica | Perché è utile |
   |------|---------|----------------|
   | Leading | ... | Anticipa il trend |
   | Lagging | ... | Conferma il risultato |

7. **Dashboard design**
   - Metriche da includere nella dashboard principale
   - Frequenza di aggiornamento
   - Visualizzazioni suggerite (chart type)
   - Chi deve vederla (audience)

8. **Processo di review**
   - Cadenza review metriche
   - Chi partecipa
   - Template per la review (cosa discutere)
   - Trigger per azioni correttive

9. **Next step concreti**
   - Strumenti di tracking da configurare
   - Baseline da misurare prima del lancio
   - Primo check-in pianificato
