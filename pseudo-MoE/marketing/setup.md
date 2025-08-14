# SETUP.md

## STRUTTURA
- orchestrator_master.md: regole e flusso
- entrypoint.md: form per operatore e comandi
- adapters/: contesti e framework
- agents/: esperti di dominio
- synthesizer/: template report finale

## USO TIPICO
1) L’operatore compila `entrypoint.md` → PROMPT FORM
2) Avvio Round 0 → l’orchestratore raccoglie le domande dagli agenti
3) L’operatore inserisce le risposte in «Operator Answers»
4) Avvio Round 1 → idee divergenti per canali e iniziative
5) Avvio Round 2 → domande incrociate + risposte
6) Avvio Round 3 → piano convergente con priorità e KPI
7) Generazione report finale (`synthesizer/final_synthesis.md`)

## REGOLE CRITICHE
- Public Reasoning obbligatorio (ragionamenti e domande pubbliche)
- GDPR & trasparenza by default
- KISS e YAGNI nelle proposte: testare prima, scalare poi
