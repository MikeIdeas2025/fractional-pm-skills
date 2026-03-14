# MVP Design

Progetta un MVP: scope minimo, feature core, cosa includere e cosa tagliare.

## Input
$ARGUMENTS

## Istruzioni

Progetta l'MVP per il prodotto/idea descritto nell'input. Applica il framework Build-Measure-Learn. Se viene fornito `--client=X`, contestualizza. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Ipotesi da validare**
   - Ipotesi core del prodotto (max 3)
   - Per ogni ipotesi: cosa deve essere vero perché il prodotto funzioni
   - Riskiest assumption: qual è l'ipotesi più rischiosa da validare per prima

2. **Target user dell'MVP**
   - Early adopter ideale (non il mercato totale, il primo segmento)
   - Perché questo segmento per primo
   - Come raggiungerli

3. **Value proposition core**
   - Una frase: "Aiutiamo [chi] a [fare cosa] eliminando [problema]"
   - Job To Be Done principale
   - Alternativa attuale dell'utente

4. **Tipo di MVP**
   Raccomandazione tra:
   - **Landing page** — per validare domanda
   - **Wizard of Oz** — servizio manuale dietro le quinte
   - **Concierge** — servizio personalizzato 1:1
   - **Prototipo funzionante** — app/tool minimale
   - **Video/demo** — per validare interesse
   - Razionale per la scelta

5. **Feature map**

   | Feature | In MVP | Razionale |
   |---------|--------|-----------|
   | ... | ✅ Must | Necessaria per validare ipotesi core |
   | ... | ⚠️ Nice to have | Migliora UX ma non critica |
   | ... | ❌ Fuori scope | V2 — non serve per validare |

   - Regola: se una feature non valida un'ipotesi core, è fuori dall'MVP
   - Max 3-5 feature nell'MVP

6. **User flow MVP**
   - Flow principale step by step (il più breve possibile)
   - Cosa vede l'utente ad ogni step
   - Dove misuriamo (punti di tracking)

7. **Stack & strumenti suggeriti**
   - Tool raccomandati per costruire l'MVP rapidamente
   - Lovable / Cursor / no-code / API
   - Razionale per ogni scelta
   - Tempo stimato di build

8. **Metriche di successo dell'MVP**
   - Cosa misuriamo per decidere se l'MVP ha validato le ipotesi
   - Target numerici per ogni metrica
   - Criteri go/no-go per procedere alla V2
   - Durata del test

9. **Cosa fare dopo il test**
   - Se le ipotesi sono validate → next step verso V2
   - Se le ipotesi sono invalidate → pivot options
   - Se i dati sono inconcludenti → come iterare

10. **Timeline**
    - Tempo stimato per build MVP
    - Tempo stimato per test/validazione
    - Decision point
