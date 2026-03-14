# Prototype Brief

Genera un brief per la creazione rapida di un prototipo funzionante.

## Input
$ARGUMENTS

## Istruzioni

Crea un brief dettagliato per costruire un prototipo del prodotto/feature descritto. Il brief deve essere utilizzabile direttamente con Lovable, Cursor, o altri tool di sviluppo rapido. Se viene fornito `--client=X`, contestualizza. Rispetta `--format`, `--lang`, `--depth` se specificati.

### Struttura output

1. **Obiettivo del prototipo**
   - Cosa deve dimostrare/validare
   - Per chi è (utenti test, stakeholder, investitori)
   - Livello di fidelity richiesto (low/mid/high)
   - Durata di vita attesa del prototipo (throwaway vs. evolvibile)

2. **User persona**
   - Chi userà il prototipo nel test
   - Contesto d'uso
   - Livello di tech-savviness

3. **User flow principale**
   Step by step, con dettaglio per ogni schermata:
   - **Screen 1: [Nome]**
     - Cosa vede l'utente
     - Elementi UI principali
     - Azioni possibili
     - Cosa succede dopo ogni azione
   - **Screen 2: [Nome]**
     - ...
   (continuare per tutti gli screen)

4. **Feature & comportamenti**
   | Feature | Funzionante | Mockup/Fake | Note |
   |---------|------------|-------------|------|
   | ... | ✅ | | Deve funzionare davvero |
   | ... | | ✅ | Basta che sembri funzionare |

5. **Design direction**
   - Stile: minimal / corporate / playful / altro
   - Colori principali (se definiti)
   - Riferimenti visivi o competitor da cui prendere ispirazione
   - Responsive: desktop-only / mobile-first / entrambi

6. **Dati & contenuti**
   - Dati reali vs. dati di esempio
   - Contenuti placeholder necessari
   - Scenari da pre-popolare per la demo

7. **Tool raccomandato**
   - **Lovable**: ideale per → [quando usarlo]
   - **Cursor**: ideale per → [quando usarlo]
   - **Pencil (.pen)**: ideale per → [quando usarlo]
   - **No-code (Bubble, Softr, ecc.)**: ideale per → [quando usarlo]
   - Raccomandazione per questo specifico prototipo

8. **Prompt per il tool**
   Prompt pronto da incollare nel tool scelto per generare il prototipo:
   ```
   [Prompt dettagliato e strutturato per Lovable/Cursor]
   ```

9. **Criteri di successo del test**
   - Cosa osservare durante il test
   - Domande da fare all'utente dopo
   - Metriche qualitative da raccogliere
   - Segnali di successo / fallimento

10. **Timeline**
    - Tempo stimato per il build
    - Tempo per preparare il test
    - Numero di test da fare
    - Data target per i risultati
