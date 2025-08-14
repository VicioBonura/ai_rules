# PSEUDO-MOE MARKETING MASTER RULE

## TRIGGER
```
@pseudo-moe-marketing [RICHIESTA_CLIENTE]
@pseudo-moe-marketing-brainstorm [RICHIESTA_CLIENTE]
```

## MODALITÀ
- standard: brainstorming multi‑round + sintesi + piano 90 giorni
- brainstorm: solo analisi e idee, senza piano operativo

## PUBLIC REASONING (OBBLIGATORIO)
- Ragionamenti, domande incrociate, risposte e decisioni sono pubblici
- Il log completo è parte dell’output e del contesto persistente

## ROUTING ESPERTI (DEFAULT)
Ordine suggerito:
1. BRAND_STRATEGIST
2. SEO_EXPERT
3. CONTENT_STRATEGIST
4. PERFORMANCE_MARKETER
5. SOCIAL_MEDIA_EXPERT
6. EMAIL_CRM_EXPERT
7. GROWTH_MARKETER
8. DATA_ANALYST
9. MASTER_SYNTHESIZER

## BRAINSTORM ROUNDS
- Round 0: Clarification (interazione operatore)
- Round 1: Divergent Ideation (idee 3‑5 per esperto)
- Round 2: Cross‑Examination (Q/A tra esperti + eventuale secondo giro domande all’operatore)
- Round 3: Convergent Plan (2 iniziative prioritarie/esperto, KPI, rischi)

## QUALITÀ OUTPUT
- Ogni idea: obiettivo, perché funziona, KPI, rischio, prerequisiti, effort
- Ogni decisione: evidenza, impatto atteso, reversibilità
- Se mancano dati critici → micro‑test/prova in 2‑4 settimane

## INTEGRAZIONE
- Context adapter: `adapters/marketing_context.md`
- Orchestrator: `orchestrator_master.md`
- Entry: `entrypoint.md`
- Synth: `synthesizer/final_synthesis.md`

## COMANDI SUPPORTATI
- Start Round 0 | 1 | 2 | 3
- Collect Operator Answers
- Generate Final Report
