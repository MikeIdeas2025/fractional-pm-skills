# Impact Assessment

Valuta l'impatto atteso di una feature o cambiamento su metriche chiave.

## Input
$ARGUMENTS

## Istruzioni

Analizza l'impatto della feature/cambiamento descritto. Se viene fornito `--client=X`, usa le metriche dal profilo cliente. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Overview**
   - Feature/cambiamento in analisi
   - Ipotesi di impatto principale
   - Metriche potenzialmente impattate

2. **Impatto su metriche chiave**
   Per ogni metrica impattata:
   | Metrica | Valore attuale | Impatto atteso | Confidence | Rationale |
   |---------|---------------|----------------|------------|-----------|
   | ... | ... | +X% / -X% | Alta/Media/Bassa | ... |

3. **Analisi per dimensione**
   - **Utenti**: chi è impattato, quanti, come cambia la loro esperienza
   - **Revenue**: impatto su ARPU, conversion, churn, LTV
   - **Effort**: costo di sviluppo, manutenzione, supporto
   - **Rischio**: cosa può andare storto, irreversibilità

4. **Score RICE**
   - Reach: ...
   - Impact: ...
   - Confidence: ...
   - Effort: ...
   - **Score**: ...

5. **Scenari**
   | Scenario | Probabilità | Impatto su North Star | Descrizione |
   |----------|------------|----------------------|-------------|
   | Best case | ...% | +...% | ... |
   | Base case | ...% | +...% | ... |
   | Worst case | ...% | -...% | ... |

6. **Come validare prima del full rollout**
   - Esperimento/test suggerito
   - Dimensione campione necessaria
   - Durata minima del test
   - Criteri go/no-go

7. **Pre-mortem**
   - Se l'impatto fosse negativo, perché sarebbe?
   - Effetti collaterali possibili
   - Cannibalization di feature esistenti

8. **Raccomandazione**
   - Procedere / Non procedere / Testare prima
   - Razionale
   - Condizioni per cambiare idea

9. **Next step concreti**
