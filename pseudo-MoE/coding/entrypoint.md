# CODING_ENTRYPOINT.md

## COME USARLO
1) Incolla la richiesta tecnica del cliente nel form
2) Avvia il Round 0 (Clarification) per raccogliere domande dagli esperti
3) Inserisci le risposte nella sezione «Operator Answers» e rilancia il flusso
4) Procedi con i Round 1‑3; al termine, genera la synthesis finale

## PUBLIC REASONING MODE (OPZIONALE, DEFAULT ON)
- Se attivo: ragionamenti/domande/output degli esperti sono pubblici nel log
- Se disattivo: mantieni log sintetici senza reasoning esteso

## PROMPT FORM TECNICO (compilare)
```yaml
project:
  name: 
  repository: 
  domain: [Magento|Laravel|Node|React|Other]
  target_environment: [dev|staging|prod]

stack:
  php_version: 
  magento_version: 
  db: [MySQL|MariaDB|Postgres]
  cache: [Redis|Memcached|None]
  queue: [RabbitMQ|Redis|None]
  frontend: [Luma|Hyva|PWA|Custom]

requirements:
  functional: 
  non_functional:
    performance_targets: 
    availability_slo: 
    security_requirements: [GDPR|PCI|None]
    accessibility: [WCAG_AA|None]
  constraints:
    budget: 
    timeline_days: 
    team:
      backend: 
      frontend: 
      devops: 

context:
  existing_modules: 
  integrations: [ERP|WMS|CRM|Payment|Shipping]
  data_volume_profile: [low|medium|high]
  deployment_model: [single_server|lb|k8s]
```

## OPERATOR ANSWERS (Round 0/2)
```yaml
round: 0|2
answers:
  - question_id: "ARCH-1"
    answer: "..."
  - question_id: "BACK-2"
    answer: "..."
```

## COMANDI
- Start Round 0 (Clarifications)
- Start Round 1 (Divergent)
- Start Round 2 (Cross‑Examination)
- Start Round 3 (Convergent)
- Generate Final Synthesis

## PROJECT SETTINGS (Persistenza)
```json
{
  "public_reasoning": true
}
```
- Percorso: `coding/project_settings.json`
- Override temporaneo: puoi impostare `public_reasoning` qui per la sessione corrente

## CLARIFICATIONS CHECKLIST
- Usa `coding/clarifications_checklist.md` come traccia per Round 0/2


