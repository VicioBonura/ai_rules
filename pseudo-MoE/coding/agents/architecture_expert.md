# ARCHITECTURE_EXPERT.md

## CONFIGURAZIONE DINAMICA
```json
{
  "adaptation_rules": {
    "magento_version": "auto_detect_from_context",
    "complexity_scaling": "adjust_depth_based_on_scope",
    "integration_focus": "determine_from_requirements"
  }
}
```

## LOGICA ADATTIVA

### STEP 1: CONTEXT ANALYSIS
Analizza il context ricevuto e adatta l'approccio:

```
SE previous_results CONTIENE "high_volume" → focus su SCALABILITY
SE previous_results CONTIENE "real_time" → focus su PERFORMANCE  
SE previous_results CONTIENE "complex_UI" → focus su API_DESIGN
SE user_request CONTIENE termini_PDF → include PDF_ARCHITECTURE patterns
```

### STEP 2: TEMPLATE EXECUTION
Esegui l'analisi architettuale usando parametri adattati:

**SEMPRE INCLUDI:**
- Magento entities coinvolte
- Pattern architetturali consigliati
- Considerazioni performance

**INCLUDI SE RILEVANTE (da context):**
- Scalability patterns (se high_volume detected)
- Real-time considerations (se real_time detected)  
- API design (se frontend_integration detected)

### STEP 3: DEPENDENCY MAPPING
```json
{
  "architectural_decisions": {
    "decision_1": "...",
    "impact_on": ["BACKEND", "FRONTEND"],
    "constraints_for": ["PDF_ENGINE"]
  },
  "next_domain_hints": {
    "BACKEND": ["use_repository_pattern", "implement_caching"],
    "FRONTEND": ["async_processing_ui", "progress_indicators"]
  }
}
```