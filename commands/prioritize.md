# Prioritization Framework

Applica framework di prioritizzazione a una lista di feature, iniziative o task.

## Input
$ARGUMENTS

## Istruzioni

Prioritizza gli item descritti nell'input. Se viene fornito `--client=X`, usa il contesto del profilo cliente (North Star Metric, obiettivi) per calibrare la valutazione. Rispetta `--format`, `--lang`, `--depth` se specificati.

Framework default: **RICE**. Se l'input specifica un framework diverso (ICE, MoSCoW), usa quello.

### Struttura output

1. **Contesto**
   - Obiettivo strategico di riferimento
   - North Star Metric (se disponibile dal profilo cliente)
   - Vincoli noti (budget, tempo, team)
   - Periodo di riferimento

2. **Framework applicato: RICE**

   Per ogni item:
   - **Reach**: quanti utenti/clienti impattati nel periodo (numero)
   - **Impact**: effetto su ciascun utente (3=massive, 2=high, 1=medium, 0.5=low, 0.25=minimal)
   - **Confidence**: quanto siamo sicuri delle stime (100%=high, 80%=medium, 50%=low)
   - **Effort**: person-months di lavoro stimato
   - **Score RICE**: (Reach × Impact × Confidence) / Effort
   - **Razionale**: breve spiegazione dei valori assegnati

3. **Ranking finale**

   | # | Item | Reach | Impact | Confidence | Effort | Score | Priorità |
   |---|------|-------|--------|------------|--------|-------|----------|
   | 1 | ...  | ...   | ...    | ...        | ...    | ...   | Must     |

4. **Analisi del ranking**
   - Perché i top 3 sono in cima
   - Eventuali sorprese nel ranking
   - Item con alta incertezza (confidence bassa) che necessitano validazione
   - Quick win: alto impatto, basso effort

5. **Dipendenze & sequencing**
   - Dipendenze tra item che influenzano l'ordine
   - Ordine di implementazione raccomandato (che può differire dal ranking puro)
   - Raggruppamenti logici (cosa fare insieme)

6. **Raccomandazione**
   - Cosa fare ora (questo sprint/ciclo)
   - Cosa schedulare per dopo
   - Cosa scartare o rimandare indefinitamente
   - Cosa richiede più ricerca prima di decidere

7. **Next step concreti**
   - Decisioni da prendere
   - Validazioni da fare per gli item a bassa confidence
   - Chi coinvolgere

### Se richiesto framework alternativo

**ICE**: Impact (1-10) × Confidence (1-10) × Ease (1-10)
**MoSCoW**: Categorizzazione Must/Should/Could/Won't con razionale per ogni assegnazione
