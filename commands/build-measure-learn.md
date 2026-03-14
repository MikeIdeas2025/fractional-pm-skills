# Build-Measure-Learn Cycle

Struttura un ciclo Build-Measure-Learn completo per validare un'ipotesi.

## Input
$ARGUMENTS

## Istruzioni

Struttura un ciclo BML per l'ipotesi/feature/prodotto descritto. Se viene fornito `--client=X`, contestualizza. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Ipotesi**
   - Ipotesi da testare (formulazione chiara e falsificabile)
   - Formato: "Crediamo che [azione] per [segmento] produrrà [risultato] misurato da [metrica]"
   - Riskiest assumption: cosa è più incerto
   - Cosa cambia se l'ipotesi è vera vs. falsa

2. **Learn (partire dalla fine)**
   - Cosa dobbiamo imparare da questo ciclo
   - Quali dati ci servono per decidere
   - Criteri di successo / fallimento (numeri specifici)
   - Cosa faremo con i risultati:
     - Se successo → ...
     - Se fallimento → ...
     - Se inconcludente → ...

3. **Measure**
   - Metriche primarie da tracciare
   - Metriche secondarie / di contesto
   - Come raccogliamo i dati (tool, metodo)
   - Dimensione campione necessaria per significatività
   - Durata minima del test
   - Guardrail metrics (cosa non deve peggiorare)

4. **Build**
   - Cosa costruire (il minimo per testare l'ipotesi)
   - Cosa NON costruire (resistere alla tentazione)
   - Tool e approccio (Lovable, Cursor, manuale, ecc.)
   - Tempo stimato di build
   - Chi fa cosa

5. **Execution plan**
   | Fase | Attività | Durata | Output |
   |------|----------|--------|--------|
   | Build | ... | ... giorni | Esperimento pronto |
   | Launch | ... | 1 giorno | Test live |
   | Measure | ... | ... giorni/settimane | Dati raccolti |
   | Learn | ... | 1 giorno | Decisione presa |

6. **Rischi del test**
   - Cosa potrebbe invalidare i risultati (bias, campione sbagliato, durata insufficiente)
   - Come mitigarli
   - Quando fermare il test in anticipo

7. **Template decisionale**
   Al termine del ciclo, compilare:
   - Ipotesi: confermata / invalidata / inconcludente
   - Dati chiave a supporto
   - Sorprese o insight inaspettati
   - Decisione: procedere / pivotare / iterare / abbandonare
   - Prossimo ciclo BML (se applicabile)

8. **Next step concreti**
   - Primo passo per iniziare il build
   - Deadline per ogni fase
