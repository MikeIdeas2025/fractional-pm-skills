# Tech Stack Recommendation

Raccomanda lo stack tecnologico ottimale per un progetto.

## Input
$ARGUMENTS

## Istruzioni

Analizza i requisiti del progetto descritto e raccomanda lo stack tecnologico. Considera il contesto: MVP rapido vs. prodotto scalabile, competenze del team, budget. Se viene fornito `--client=X`, contestualizza. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Requisiti del progetto**
   - Tipo: web app / mobile app / SaaS / API / tool interno / altro
   - Scale attesa: utenti, richieste, dati
   - Requisiti specifici: real-time, offline, multi-tenant, ecc.
   - Budget e vincoli
   - Competenze del team

2. **Stack raccomandato**

   | Layer | Tecnologia | Razionale |
   |-------|-----------|-----------|
   | **Frontend** | ... | ... |
   | **Backend** | ... | ... |
   | **Database** | ... | ... |
   | **Auth** | ... | ... |
   | **Hosting** | ... | ... |
   | **CI/CD** | ... | ... |
   | **Monitoring** | ... | ... |
   | **Analytics** | ... | ... |
   | **Pagamenti** | ... | ... |
   | **Email** | ... | ... |

3. **Alternative considerate**
   Per ogni layer:
   - Opzione scelta vs. alternative
   - Perché questa e non le altre
   - Quando riconsiderare

4. **Architettura ad alto livello**
   - Diagramma testuale dell'architettura
   - Flusso dati principale
   - Integrazioni esterne

5. **Per MVP vs. Scale**
   | Aspetto | MVP (ora) | Scale (dopo) | Quando migrare |
   |---------|-----------|-------------|----------------|
   | ... | ... | ... | Quando [trigger] |

   - Cosa va bene per l'MVP ma andrà cambiato
   - Decisioni irreversibili da prendere bene subito

6. **Costi stimati**
   | Servizio | Free tier | Costo a scale | Note |
   |----------|-----------|---------------|------|
   | ... | ... | .../mese | ... |

   - Costo mensile totale stimato per MVP
   - Costo mensile a 1K, 10K, 100K utenti

7. **Velocità di sviluppo**
   - Tempo stimato per setup iniziale
   - Tool di sviluppo rapido applicabili (Lovable, Cursor)
   - Boilerplate o starter kit consigliati

8. **Rischi tecnici**
   - Vendor lock-in
   - Scalabilità
   - Sicurezza
   - Manutenibilità

9. **Next step concreti**
   - Setup repository e ambiente
   - Primo milestone tecnico
   - Ordine di implementazione
