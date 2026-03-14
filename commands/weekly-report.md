# Weekly Report

Report settimanale per il cliente: cosa è stato fatto, cosa verrà fatto, blockers.

## Input
$ARGUMENTS

## Istruzioni

Genera un report settimanale basato sulle informazioni fornite. Se viene fornito `--client=X`, usa il profilo cliente per tono, formato e contesto. Rispetta `--format`, `--lang`, `--depth` se specificati.

Se non vengono fornite informazioni dettagliate, usa i tool Granola per recuperare i meeting della settimana e sintetizzare le attività.

### Struttura output

1. **Header**
   - Cliente / Progetto
   - Settimana: [data inizio] — [data fine]
   - Status generale: 🟢 On Track / 🟡 At Risk / 🔴 Off Track

2. **TL;DR** (3 righe max)
   - Il risultato più importante della settimana
   - Il focus della prossima settimana
   - Il blocker più critico (se presente)

3. **Cosa è stato fatto questa settimana**
   - [ ] Attività 1 — risultato/output
   - [ ] Attività 2 — risultato/output
   - [ ] Attività 3 — risultato/output
   (ordinare per importanza, non cronologicamente)

4. **Metriche settimanali** (se applicabile)
   | Metrica | Settimana scorsa | Questa settimana | Trend |
   |---------|-----------------|------------------|-------|
   | ... | ... | ... | ↑/↓/→ |

5. **Cosa faremo la prossima settimana**
   - Priorità 1: ...
   - Priorità 2: ...
   - Priorità 3: ...

6. **Blockers & rischi**
   | Blocker | Impatto | Azione richiesta | Da chi |
   |---------|---------|-----------------|--------|
   | ... | ... | ... | ... |

7. **Decisioni prese questa settimana**
   - Decisione e razionale (breve)

8. **Decisioni in attesa**
   - Cosa serve decidere e da chi

9. **Note**
   - Osservazioni, feedback ricevuti, segnali da monitorare
