# Product Requirements Document (PRD)

Genera un PRD completo e pronto per la condivisione con il team.

## Input
$ARGUMENTS

## Istruzioni

Crea un PRD per la feature/prodotto descritto nell'input. Se viene fornito `--client=X`, carica il profilo cliente dal CLAUDE.md. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Header**
   - Titolo feature/prodotto
   - Autore, data, versione
   - Status: Draft / In Review / Approved
   - Stakeholder e reviewer

2. **Problema & opportunità**
   - Problema che stiamo risolvendo (frame JTBD)
   - Evidenze: dati, interviste, feedback, metriche che supportano il problema
   - Costo del non-fare: cosa succede se non lo facciamo
   - Opportunità: dimensione dell'impatto atteso

3. **Obiettivi & metriche di successo**
   - Obiettivo primario (legato alla North Star Metric del cliente se disponibile)
   - KPI specifici con target numerico
   - Guardrail metrics: cosa NON deve peggiorare
   - Come misureremo il successo (strumenti, timeline)

4. **Target users**
   - Persona principale
   - Persona secondaria (se applicabile)
   - Utenti esplicitamente esclusi dal target

5. **Soluzione proposta**
   - Descrizione ad alto livello
   - User flow principale (step by step)
   - Wireframe o mockup description (se utile, generare con Pencil)
   - Varianti considerate e perché scartate

6. **Requisiti funzionali**
   Per ogni requisito:
   - ID (es. FR-001)
   - Descrizione
   - Priorità (Must / Should / Could)
   - Acceptance criteria
   - Edge case noti

7. **Requisiti non-funzionali**
   - Performance
   - Sicurezza
   - Accessibilità
   - Scalabilità
   - Compatibilità

8. **Scope & out of scope**
   - Cosa è incluso in questa versione
   - Cosa è esplicitamente escluso (e perché)
   - Cosa è previsto per versioni future

9. **Dipendenze & rischi**
   - Dipendenze tecniche, di team, o esterne
   - Rischi identificati con probabilità e impatto
   - Pre-mortem: se questa feature fallisce, perché sarà?
   - Piano di mitigazione per ogni rischio

10. **Timeline & milestones**
    - Fasi di sviluppo
    - Milestone chiave
    - Date target (se note)

11. **Rollout plan**
    - Strategia di rilascio (big bang, feature flag, graduale, beta)
    - Criteri go/no-go
    - Piano di comunicazione

12. **Open questions**
    - Decisioni ancora da prendere
    - Informazioni mancanti
    - Chi deve rispondere e entro quando

13. **Appendice**
    - Link a ricerche, interviste, competitor analysis
    - Dati di supporto
    - Riferimenti tecnici
