# Stakeholder Status Update

Genera un report di stato per stakeholder, chiaro e azionabile.

## Input
$ARGUMENTS

## Istruzioni

Crea un report di stato basato sulle informazioni fornite. Se viene fornito `--client=X`, usa il profilo cliente per tono, formato e contesto. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Header**
   - Progetto/Prodotto
   - Periodo di riferimento
   - Autore
   - Status generale: 🟢 On Track / 🟡 At Risk / 🔴 Off Track

2. **Executive Summary** (3-5 righe max)
   - Cosa è stato fatto nel periodo
   - Risultato più importante
   - Rischio più critico (se presente)

3. **Progress vs. obiettivi**
   | Obiettivo | Target | Attuale | Status | Note |
   |-----------|--------|---------|--------|------|
   | ... | ... | ... | 🟢/🟡/🔴 | ... |

4. **Accomplishments**
   - Top 3-5 risultati del periodo
   - Impatto di ciascuno (collegamento a metriche)

5. **Metriche chiave**
   | Metrica | Periodo precedente | Periodo attuale | Trend | Target |
   |---------|-------------------|-----------------|-------|--------|
   | ... | ... | ... | ↑/↓/→ | ... |

6. **Rischi & blockers**
   | Rischio | Probabilità | Impatto | Mitigazione | Owner |
   |---------|------------|---------|-------------|-------|
   | ... | Alta/Media/Bassa | Alto/Medio/Basso | ... | ... |

7. **Decisioni necessarie**
   - Decisioni che richiedono input dagli stakeholder
   - Contesto e opzioni per ciascuna
   - Raccomandazione

8. **Piano prossimo periodo**
   - Top 3-5 priorità
   - Milestone attese
   - Risorse necessarie

9. **Appendice** (se `--depth=full`)
   - Dettaglio attività completate
   - Dettaglio metriche
   - Link a documenti di riferimento
