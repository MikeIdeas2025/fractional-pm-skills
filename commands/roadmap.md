# Roadmap

Crea o aggiorna una roadmap prodotto trimestrale o semestrale.

## Input
$ARGUMENTS

## Istruzioni

Genera una roadmap per il prodotto/progetto descritto. Se viene fornito `--client=X`, usa il profilo cliente per contesto, obiettivi e North Star Metric. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Vision & strategia**
   - Vision del prodotto (1 frase)
   - Obiettivi strategici per il periodo
   - North Star Metric e target
   - Tema/i strategici del periodo (es. "Growth", "Retention", "Platform")

2. **Roadmap per orizzonte temporale**

   #### Now (questo mese/sprint)
   | Iniziativa | Obiettivo | Metrica target | Owner | Status |
   |-----------|-----------|----------------|-------|--------|
   | ... | ... | ... | ... | 🟢/🟡/🔴 |

   #### Next (prossimo mese/quarter)
   | Iniziativa | Obiettivo | Metrica target | Confidence | Dipendenze |
   |-----------|-----------|----------------|------------|------------|
   | ... | ... | ... | Alta/Media/Bassa | ... |

   #### Later (2-6 mesi)
   | Iniziativa | Obiettivo | Razionale | Da validare |
   |-----------|-----------|-----------|-------------|
   | ... | ... | ... | ... |

3. **Dettaglio iniziative Now**
   Per ogni iniziativa nella colonna "Now":
   - Scope sintetico
   - Milestone chiave
   - Rischi e mitigazioni
   - Criteri di successo

4. **Temi strategici**
   - Come le iniziative si mappano sui temi strategici
   - Bilanciamento: new feature vs. tech debt vs. bug fix vs. research
   - % effort allocato per tema

5. **Dipendenze & rischi**
   - Dipendenze cross-team o esterne
   - Rischi che potrebbero far slittare la roadmap
   - Piano di contingenza

6. **Cosa NON faremo** (e perché)
   - Iniziative considerate e scartate
   - Razionale per lo scarto
   - Condizioni per riconsiderarle

7. **Comunicazione**
   - Versione executive (3-5 bullet per stakeholder C-level)
   - Versione team (dettaglio operativo)

8. **Review cadence**
   - Quando la roadmap verrà rivista
   - Trigger per revisione straordinaria
   - Metriche che monitoreremo per decidere pivot

### Se `--format=pencil`
Crea una visual roadmap nel file .pen attivo usando i tool Pencil.

### Se `--format=notion`
Formatta con heading, toggle per i dettagli, e tabelle Notion-friendly.
