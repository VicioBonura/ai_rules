# MARKETING_ENTRYPOINT.md

## COME USARLO
1) Incolla il brief del cliente nel form sottostante
2) Avvia il Round 0 (Clarification) per raccogliere domande dagli esperti
3) Inserisci le tue risposte nella sezione «Operator Answers» e rilancia il flusso
4) Procedi con i Round 1‑3; al termine, genera il report con il Synthesizer

## PUBLIC REASONING POLICY
- Tutti i ragionamenti, domande incrociate e output sono PUBBLICI e persistono nel log del progetto

## PROMPT FORM (da compilare)
```yaml
client:
  company_name: 
  website: 
  industry: 
  geography: 
  business_model: [B2C|B2B|Marketplace|SaaS|DTC]
  price_positioning: [low|mid|premium]

objectives:
  primary: [revenue|leads|mql|trial|retention]
  secondary: 
  time_horizon: [30|60|90|180] days

constraints:
  budget_monthly: 
  resources: [in-house roles, agencies]
  assets_available: [creatives, landing pages, email lists]
  legal: [gdpr, regulated_industry]

audience:
  icp_description: 
  personas: 
  markets: [countries/languages]
  problems_jobs: 

brand:
  positioning: 
  tone_of_voice: 
  competitors: 

tracking:
  analytics_stack: [GA4, GTM, CDP, CRM]
  conversion_events: 
  current_kpis: 
```

## OPERATOR ANSWERS (compilare quando gli esperti pongono domande)
```yaml
round: 0|2
answers:
  - question_id: "SEO-1"
    answer: "..."
  - question_id: "PERF-2"
    answer: "..."
```

## COMANDI
- Start Round 0 (Clarifications)
- Start Round 1 (Divergent)
- Start Round 2 (Cross‑Examination)
- Start Round 3 (Convergent)
- Generate Final Report
