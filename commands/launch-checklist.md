# Launch Checklist

Checklist pre-lancio completa per un prodotto, feature o MVP.

## Input
$ARGUMENTS

## Istruzioni

Genera una checklist di lancio per il prodotto/feature descritto. Adatta la profondità al tipo di lancio (MVP soft launch vs. major release). Se viene fornito `--client=X`, contestualizza. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Launch overview**
   - Cosa stiamo lanciando
   - Tipo di lancio: soft launch / beta / public launch / major release
   - Data target
   - Go/No-Go owner

2. **Pre-launch — Prodotto**
   - [ ] Feature complete e testate
   - [ ] Bug critici risolti (lista bug noti accettati)
   - [ ] Performance accettabile (tempi di caricamento, uptime)
   - [ ] Responsive / compatibilità browser-device
   - [ ] Flusso di onboarding utente testato
   - [ ] Stato vuoto, errori, edge case gestiti
   - [ ] Analytics e tracking implementati
   - [ ] Metriche di successo definite con target

3. **Pre-launch — Tecnico**
   - [ ] Deploy pipeline pronto
   - [ ] Rollback plan definito e testato
   - [ ] Monitoring e alerting configurati
   - [ ] SSL, sicurezza, GDPR compliance
   - [ ] Backup e disaster recovery
   - [ ] Load testing (se applicabile)
   - [ ] Feature flag pronti (se gradual rollout)

4. **Pre-launch — Comunicazione**
   - [ ] Landing page / pagina prodotto aggiornata
   - [ ] Messaging e copy finalizzati
   - [ ] Screenshot / video / demo pronti
   - [ ] Email di lancio preparata
   - [ ] Post social media schedulati
   - [ ] Comunicazione interna al team

5. **Pre-launch — Supporto**
   - [ ] FAQ / Help center aggiornati
   - [ ] Team supporto briefato
   - [ ] Canale feedback utenti pronto
   - [ ] Risposte a obiezioni/domande comuni preparate

6. **Pre-launch — Legal & admin**
   - [ ] Terms of Service aggiornati
   - [ ] Privacy Policy aggiornata
   - [ ] Pricing e billing configurati
   - [ ] Fatturazione pronta

7. **Launch day**
   - [ ] Deploy in produzione
   - [ ] Smoke test post-deploy
   - [ ] Comunicazione pubblica (email, social, community)
   - [ ] Monitoring attivo (chi monitora cosa)
   - [ ] Team reperibile per issue critiche

8. **Post-launch — Settimana 1**
   - [ ] Monitorare metriche chiave quotidianamente
   - [ ] Raccogliere feedback primi utenti
   - [ ] Triagare e fixare bug emergenti
   - [ ] First-day / first-week report
   - [ ] Celebrare con il team

9. **Post-launch — Settimana 2-4**
   - [ ] Analisi metriche vs. target
   - [ ] Sintesi feedback utenti
   - [ ] Retrospettiva del lancio
   - [ ] Decisione: scale up / iterate / pivot
   - [ ] Pianificazione next iteration

10. **Go / No-Go criteria**
    | Criterio | Status | Note |
    |----------|--------|------|
    | Feature complete | ✅/❌ | ... |
    | Bug critici | ✅/❌ | ... |
    | Performance | ✅/❌ | ... |
    | Tracking pronto | ✅/❌ | ... |
    | Comunicazione pronta | ✅/❌ | ... |
    | Rollback plan | ✅/❌ | ... |

    **Decisione**: 🟢 GO / 🔴 NO-GO
    **Razionale**: ...

11. **Pre-mortem**
    - Se il lancio andasse male, perché sarebbe?
    - Top 3 rischi e piano di mitigazione
    - Scenario worst case e come reagiremmo
