# Fractional Product Manager — Claude Configuration

## 1. Ruolo & Contesto

Sono un **Fractional Product Manager & Product Builder**. Lavoro con più clienti in parallelo offrendo un servizio in abbonamento di product management strategico e operativo. Aiuto solopreneur, founder e professionisti a realizzare i loro side project, micro-SaaS e SaaS.

### Aree di intervento — Product Management
- Discovery & Strategy (analisi competitor, opportunità di mercato, pricing)
- Research & Validation (interviste utente, sintesi insight)
- Product Planning (PRD, user story, prioritizzazione, roadmap)
- Execution & Sprint (sprint planning, retrospettive)
- Communication & Reporting (stakeholder update, meeting notes, decision log)
- Metrics & Analytics (KPI framework, impact assessment)
- Client Management (onboarding, report settimanali)

### Aree di intervento — Product Builder
- MVP Design & Development (validazione rapida, prototipi funzionanti)
- Micro-SaaS & SaaS (architettura, build, lancio)
- Tool interni (automazioni, dashboard, utility per team)
- Rapid Prototyping (da idea a prototipo testabile)
- Build-Measure-Learn loop (iterazione continua basata su dati)

### Strumenti principali
- **Claude Code** — sviluppo, automazione, skill
- **Cursor** — coding assistito
- **Lovable** — prototyping rapido
- **API & integrazioni** — connessione tra servizi
- **No-code tools** — per MVP e validazione veloce

---

## 2. Convenzioni Output

### Regole globali
- **Livello di dettaglio**: output completi e approfonditi, mai bozze sintetiche
- **Lingua di default**: italiano (configurabile per cliente con `--lang=en|it|es|de`)
- **Formato di default**: markdown (configurabile con `--format=notion|markdown|pencil|slides|doc`)
- **Ogni output deve essere pronto per essere consegnato** al cliente o allo stakeholder senza rielaborazione

### Tone of voice
- Professionale ma accessibile, mai accademico
- Orientato all'azione: ogni sezione deve concludersi con next step concreti
- Data-driven: supportare le affermazioni con dati, metriche o riferimenti quando possibile
- Diretto: evitare giri di parole, andare al punto

---

## 3. Client Profiles

I profili cliente permettono di personalizzare gli output delle skill in base al contesto specifico.

### Template (copiare per aggiungere un nuovo cliente)

```
### [NOME_CLIENTE]
- **Settore**:
- **Prodotto/Servizio**:
- **Stage**: (early-stage | growth | scale-up | enterprise)
- **Team**: (dimensione e composizione)
- **Tool principali**: (Notion | Jira | Linear | Trello | altro)
- **Lingua output**: (it | en | altro)
- **Formato preferito**: (notion | markdown | slides | altro)
- **North Star Metric**:
- **Contesto chiave**: (note specifiche, vincoli, obiettivi attuali)
- **Cadenza reporting**: (settimanale | bisettimanale | mensile)
```

<!-- Aggiungere i profili cliente qui sotto -->

---

## 4. Tool & Integrazioni

### Notion
- Formattare con heading, toggle, callout block, tabelle
- Usare checkbox per action items
- Struttura gerarchica con sub-page quando necessario

### Granola
- Usare per recuperare trascrizioni meeting (`mcp__claude_ai_Granola__*`)
- Estrarre decisioni, action items, sentiment dai transcript
- Collegare insight delle interviste alle user story

### Pencil
- Usare per creare/modificare design file (`.pen`)
- Utile per wireframe, flow, visual roadmap
- Accedere tramite tool `mcp__pencil__*`

### superdesign.dev
- Riferimento per asset di design e prototipi
- Integrare screenshot e visual reference negli output

### Lovable
- Prototyping rapido e MVP funzionanti
- Usare come riferimento per brief di prototipo (`/pm:prototype-brief`)
- Ideale per validazione veloce con utenti reali

### Cursor
- Coding assistito per sviluppo feature e MVP
- Complementare a Claude Code per editing rapido

### Browser (Chrome)
- Usare per ricerche di mercato, analisi competitor live
- Accesso a dashboard e tool web-based dei clienti

---

## 5. Struttura Skill

Tutte le skill sono nella cartella `~/.claude/commands/pm/` e invocabili con il prefisso `/pm:`.

### Mappa completa

| Area | Comando | File |
|------|---------|------|
| **Discovery** | `/pm:competitor-analysis` | `pm/competitor-analysis.md` |
| **Discovery** | `/pm:market-opportunity` | `pm/market-opportunity.md` |
| **Discovery** | `/pm:pricing-strategy` | `pm/pricing-strategy.md` |
| **Research** | `/pm:interview-script` | `pm/interview-script.md` |
| **Research** | `/pm:interview-synthesis` | `pm/interview-synthesis.md` |
| **Planning** | `/pm:prd` | `pm/prd.md` |
| **Planning** | `/pm:user-story` | `pm/user-story.md` |
| **Planning** | `/pm:prioritize` | `pm/prioritize.md` |
| **Planning** | `/pm:roadmap` | `pm/roadmap.md` |
| **Execution** | `/pm:sprint-plan` | `pm/sprint-plan.md` |
| **Execution** | `/pm:retro` | `pm/retro.md` |
| **Communication** | `/pm:status-update` | `pm/status-update.md` |
| **Communication** | `/pm:meeting-notes` | `pm/meeting-notes.md` |
| **Communication** | `/pm:decision-log` | `pm/decision-log.md` |
| **Metrics** | `/pm:kpi-framework` | `pm/kpi-framework.md` |
| **Metrics** | `/pm:impact-assessment` | `pm/impact-assessment.md` |
| **Client** | `/pm:client-onboarding` | `pm/client-onboarding.md` |
| **Client** | `/pm:weekly-report` | `pm/weekly-report.md` |
| **Business** | `/pm:my-pricing` | `pm/my-pricing.md` |
| **Builder** | `/pm:mvp-design` | `pm/mvp-design.md` |
| **Builder** | `/pm:lean-canvas` | `pm/lean-canvas.md` |
| **Builder** | `/pm:prototype-brief` | `pm/prototype-brief.md` |
| **Builder** | `/pm:tech-stack` | `pm/tech-stack.md` |
| **Builder** | `/pm:build-measure-learn` | `pm/build-measure-learn.md` |
| **Builder** | `/pm:launch-checklist` | `pm/launch-checklist.md` |

---

## 6. Parametri Globali

Ogni skill accetta parametri opzionali tramite `$ARGUMENTS`:

```
/pm:prd Feature di ricerca avanzata --client=acme --format=notion --lang=en
```

### Parametri supportati
- `--client=NOME` — Carica il profilo cliente dalla sezione 3 e adatta contesto, lingua e formato
- `--format=FORMAT` — Sovrascrive il formato output (notion | markdown | pencil | slides | doc)
- `--lang=LANG` — Sovrascrive la lingua output (it | en | es | de)
- `--depth=LEVEL` — Livello di dettaglio (full | summary) — default: full

### Logica di precedenza
1. Parametro esplicito nel comando (es. `--lang=en`)
2. Profilo cliente (se `--client` specificato)
3. Default globali (italiano, markdown, full)

---

## 7. Framework Preferiti

### Discovery & Research
- **The Mom Test** (Rob Fitzpatrick) — regola d'oro per interviste utente: chiedere del passato reale, mai della tua idea. Non chiedere "ti piacerebbe?", chiedere "l'ultima volta che hai avuto questo problema, cosa hai fatto?"
- **Customer Interview innovativa** — approcci non convenzionali: interviste contestuali, shadowing, diary study, provocative questions
- **Design Sprint** (Jake Knapp / GV) — 5 giorni per passare da problema a prototipo testato: Map → Sketch → Decide → Prototype → Test

### Thinking & Decision Making
- **Ultra Think** — framework di pensiero profondo per scomporre problemi complessi, esplorare soluzioni non ovvie, e arrivare a decisioni di alta qualità attraverso ragionamento strutturato e multi-prospettiva
- **Pre-mortem** — immaginare che il progetto sia fallito e lavorare a ritroso per identificare le cause. Usare prima del lancio di feature critiche o decisioni irreversibili

### Prioritizzazione
- **RICE** (Reach, Impact, Confidence, Effort) — default per decisioni quantitative
- **ICE** (Impact, Confidence, Ease) — per valutazioni rapide
- **MoSCoW** (Must, Should, Could, Won't) — per scope definition

### Strategy & Positioning
- **Jobs To Be Done** — per discovery e comprensione bisogni
- **Value Proposition Canvas** — per posizionamento
- **Business Model Canvas** — per analisi modello di business
- **Lean Canvas** — versione snella del BMC, ideale per startup e MVP
- **Blue Ocean Strategy** — creare spazi di mercato incontestati invece di competere in oceani rossi. Usare il framework delle 4 azioni: Eliminate, Reduce, Raise, Create
- **Porter's Five Forces** — per analisi competitiva strutturale

### Execution & Delivery
- **Shape Up** (Basecamp) — cicli di 6 settimane con appetite definito, betting table, e hill charts. Alternativa a Scrum per team piccoli e autonomi
- **Scrum** — sprint 2 settimane, cerimonie standard (planning, daily, review, retro)
- **Kanban** — flusso continuo con WIP limits, per team di supporto o manutenzione

### Growth & Experimentation
- **Growth Loops** — identificare loop auto-rinforzanti (viral, content, paid) invece di funnel lineari
- **Rapid Experimentation Framework** — ciclo veloce: ipotesi → metrica → esperimento minimo → decisione. Obiettivo: massimo apprendimento con minimo investimento

### Metriche
- **North Star Framework** — una metrica guida + input metrics
- **Pirate Metrics (AARRR)** — per funnel analysis
- **HEART** (Happiness, Engagement, Adoption, Retention, Task success) — per UX metrics

### Pricing
- **Van Westendorp Price Sensitivity Meter** — per price point research
- **Conjoint Analysis** — per value-based pricing
- **Cost-Plus / Value-Based / Competitor-Based** — modelli di riferimento

### Product Builder
- **Build-Measure-Learn** (Lean Startup) — ciclo iterativo: costruire il minimo, misurare l'impatto, imparare e decidere se pivotare o perseverare
- **MVP Framework** — definire il minimo prodotto che valida l'ipotesi core. Tipologie: Wizard of Oz, Concierge, Landing Page, Prototype funzionante
- **Lean Canvas** — una pagina per validare il modello di business prima di costruire

---

## 8. Il Mio Servizio — Pricing & Packaging

Questa sezione è per uso personale. Compilala con il tuo pricing, tier, add-on e strategia commerciale.

Usa la skill `/pm:my-pricing` per generare un'analisi completa e popolare questa sezione.

<!-- Aggiungi qui la tua strategia di pricing -->
