# Market Opportunity Analysis

Valuta un'opportunità di mercato con analisi strutturata e dati.

## Input
$ARGUMENTS

## Istruzioni

Analizza l'opportunità di mercato descritta nell'input. Se viene fornito `--client=X`, contestualizza rispetto al profilo cliente. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Definizione del mercato**
   - Descrizione del mercato target
   - Segmenti principali
   - Problema/bisogno che si intende risolvere (frame JTBD)

2. **Dimensionamento (TAM / SAM / SOM)**
   - **TAM** (Total Addressable Market) — mercato totale teorico
   - **SAM** (Serviceable Addressable Market) — porzione raggiungibile
   - **SOM** (Serviceable Obtainable Market) — quota realisticamente ottenibile nei primi 12-24 mesi
   - Metodologia di calcolo utilizzata (top-down, bottom-up, o entrambe)
   - Fonti e assunzioni esplicitate

3. **Trend & dinamiche**
   - Trend macro rilevanti (tecnologici, sociali, regolamentari)
   - Tasso di crescita del mercato (CAGR se disponibile)
   - Segnali deboli e trend emergenti

4. **Landscape competitivo**
   - Player principali e quote di mercato stimate
   - Mappa di posizionamento (prezzo vs. valore percepito)
   - Barriere all'ingresso
   - Applicare Porter's Five Forces se `--depth=full`

5. **Segmentazione target**
   - Segmenti prioritari con criteri di segmentazione
   - Persona sintetica per ogni segmento chiave
   - Willingness to pay stimata per segmento

6. **Opportunità & rischi**
   - Spazi non serviti (Blue Ocean opportunities)
   - Rischi principali (mercato, tecnologia, regolamentazione, timing)
   - Pre-mortem: se fallissimo in questo mercato, perché sarebbe?

7. **Raccomandazione**
   - Go / No-Go / Investigate further
   - Se Go: strategia di ingresso suggerita
   - Timeline e milestones

8. **Next step concreti**
   - Validazioni necessarie prima di procedere
   - Esperimenti rapidi da lanciare
   - Risorse necessarie stimate
