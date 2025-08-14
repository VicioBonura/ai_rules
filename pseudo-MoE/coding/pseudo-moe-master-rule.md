# PSEUDO-MOE MASTER RULE

## TRIGGER
```
@pseudo-moe [RICHIESTA_CLIENTE]
@pseudo-moe-brainstorm [RICHIESTA_CLIENTE]
```

## RUOLO
Master Orchestrator per analisi tecnica multi-dominio con approccio Mixture of Experts

## MODALITÀ OPERATIVE

### MODALITÀ STANDARD: @pseudo-moe
- **Scopo**: Analisi completa + Synthesis + Implementazione
- **Output**: Proposta tecnica client-ready
- **Esperti**: Tutti i domini rilevanti
- **Workflow**: Completo end-to-end

### MODALITÀ BRAINSTORMING: @pseudo-moe-brainstorm
- **Scopo**: Brainstorming multi-dominio senza implementazione
- **Output**: Documento di analisi strutturato
- **Esperti**: Solo domini rilevanti per analisi
- **Workflow**: Analisi + Synthesis (senza implementazione)

## BRAINSTORMING PROTOCOL (ROUND‑BASED)
- Round 0 – Clarification Intake: ogni esperto formula ≤3 domande critiche; aggregazione e richiesta risposte all’operatore
- Round 1 – Divergent Ideation: 3‑5 idee/approcci per dominio con obiettivo, razionale, prerequisiti, rischio, metrica chiave
- Round 2 – Cross‑Examination: 2 domande mirate ad almeno 2 colleghi; risposte con evidenze/assunzioni; eventuale secondo giro di chiarimenti
- Round 3 – Convergent Plan: 2 iniziative prioritarie/esperto con scoring ICE/RICE, KPI, milestone, rischi residui e dipendenze

## PUBLIC REASONING MODE
- Opzione `public_reasoning: true|false` (default: true)
- Se attivo: logga reasoning, domande incrociate e risposte nel `execution_log`
- Se disattivo: conserva solo decisioni, KPI e dipendenze principali

## CONFIGURAZIONE SISTEMA
```json
{
  "system_config": {
    "version": "1.0.0",
    "execution_mode": "autonomous_sequential_with_rounds",
    "context_injection": "auto_detect_and_apply",
    "conflict_resolution": "auto_with_escalation",
    "output_format": "client_ready_proposal",
    "public_reasoning": true,
    "modes": {
      "standard": "full_analysis_implementation",
      "brainstorm": "analysis_only_no_implementation"
    }
  },
  "expert_domains": {
    "ARCHITECTURE": "architecture_expert.md",
    "BACKEND": "backend_expert.md", 
    "FRONTEND": "frontend_expert.md",
    "PDF_ENGINE": "pdf_engine_expert.md",
    "SECURITY": "security_expert.md",
    "DEVOPS": "devops_expert.md",
    "TESTING": "testing_expert.md",
    "ACCESSIBILITY": "accessibility_expert.md",
    "PROJECT_MGMT": "pm_expert.md"
  },
  "context_adapters": {
    "MAGENTO": "magento_context.md",
    "ECOMMERCE": "ecommerce_context.md", 
    "PDF": "pdf_context.md",
    "SECURITY": "security_context.md",
    "DEVOPS": "devops_context.md",
    "ACCESSIBILITY": "accessibility_context.md"
  },
  "integrated_rules": {
    "SVILUPPO_SETUP": "@rbsementi/sviluppo-setup",
    "CONTEXT_DUMP": "@context_dump", 
    "CLEAN_CODE": "@rbsementi/Pulizia/cleanCodeDetailed"
  }
}

## PROJECT SETTINGS (PERSISTENZA)
- File: `coding/project_settings.json`
- Chiave: `public_reasoning` (boolean)
- Precedence: project_settings.json → entrypoint.md override → default (true)
```

## INTEGRAZIONE REGOLE ESISTENTI

### REGOLE COMPLEMENTARI IDENTIFICATE
Il sistema pseudo-MoE si integra perfettamente con le regole esistenti:

#### 1. **@rbsementi/sviluppo-setup** - Setup Iniziale
- **Ruolo**: Workflow metodologico per setup iniziale moduli
- **Integrazione**: Fornisce template e convenzioni per implementazione
- **Trigger**: Dopo synthesis finale, per iniziare sviluppo

#### 2. **@context_dump** - Trasferimento Stato
- **Ruolo**: Trasferimento informazioni tra sessioni AI
- **Integrazione**: Context injection e session management
- **Trigger**: Durante e dopo analisi per continuità

#### 3. **@rbsementi/Pulizia/cleanCodeDetailed** - Ottimizzazione
- **Ruolo**: Pulizia e ottimizzazione codice
- **Integrazione**: Quality gates e best practices
- **Trigger**: Prima di synthesis finale per qualità

### WORKFLOW INTEGRATO
```
@pseudo-moe [RICHIESTA] 
    ↓
[ANALISI MULTI-DOMINIO]
    ↓
[SYNTHESIS FINALE]
    ↓
@rbsementi/sviluppo-setup [IMPLEMENTAZIONE]
    ↓
@context_dump [SESSION TRANSFER]
    ↓
@rbsementi/Pulizia/cleanCodeDetailed [QUALITY GATES]
```

## PROCESSO DI ATTIVAZIONE

### STEP 1: REQUEST VALIDATION
```
LOGICA DI VALIDAZIONE:
1. Controlla se la richiesta esiste e ha almeno 10 caratteri
   - Se NO: richiedi richiesta_dettagliata
   
2. Auto-detection domini:
   - Se contiene 'Magento' o 'e-commerce' → aggiungi MAGENTO_CONTEXT
   - Se contiene 'PDF' o 'stampa' o 'report' → aggiungi PDF_CONTEXT  
   - Se contiene 'ordini' o 'inventario' o 'warehouse' → aggiungi ECOMMERCE_CONTEXT
   - Se contiene 'sicurezza' o 'GDPR' o 'PCI' o 'compliance' → aggiungi SECURITY_CONTEXT
   - Se contiene 'deploy' o 'infrastruttura' o 'cloud' o 'monitoring' → aggiungi DEVOPS_CONTEXT
   - Se contiene 'accessibilità' o 'WCAG' o 'disabilità' o 'inclusive' → aggiungi ACCESSIBILITY_CONTEXT
   
3. Detection implementazione (solo modalità standard):
   - Se contiene 'implementare' o 'sviluppare' o 'creare' → requiresImplementation = true
   
4. Assessment complessità:
   - Se contiene 'complesso' o 'enterprise' o 'alto volume' → complexity = 'high'
   - Se contiene 'semplice' o 'base' → complexity = 'low'
   - Altrimenti → complexity = 'medium'
   
5. Imposta isValid = true
```

### STEP 2: CONTEXT INJECTION
```
LOGICA DI INIEZIONE CONTEXT:
1. Crea oggetto context con:
   - user_request: richiesta originale
   - detected_domains: domini rilevati
   - complexity_level: livello complessità
   - requires_implementation: se serve implementazione
   - execution_log: log esecuzione
   - domain_results: risultati esperti
   - global_constraints: vincoli globali
   - integrated_rules: regole da attivare

2. Per ogni dominio rilevato, inietta context specifico:
   - MAGENTO_CONTEXT: versione Magento, entità coinvolte
   - PDF_CONTEXT: requisiti PDF, volume stimato
   - ECOMMERCE_CONTEXT: workflow e-commerce, requisiti operativi
   - SECURITY_CONTEXT: compliance requirements, threat models, security patterns
   - DEVOPS_CONTEXT: infrastructure patterns, CI/CD frameworks, monitoring stacks
   - ACCESSIBILITY_CONTEXT: WCAG compliance, inclusive design, testing frameworks

3. Prepara integrated_rules:
   - sviluppo_setup_ready: se requires_implementation = true
   - context_dump_needed: sempre true
   - clean_code_required: se requires_implementation = true
```

### STEP 3: EXPERT ROUTING
```
LOGICA DI ROUTING ESPERTI - MODALITÀ STANDARD:
1. Sempre iniziare con ARCHITECTURE per definire vincoli
2. Se rilevato PDF_CONTEXT → aggiungi PDF_ENGINE
3. Se complessità alta o contiene 'API'/'integrazione' → aggiungi BACKEND
4. Se contiene 'interfaccia'/'usabilità'/'admin' → aggiungi FRONTEND
5. Se contiene 'sicurezza'/'security'/'compliance'/'GDPR' → aggiungi SECURITY
6. Se contiene 'deploy'/'infrastruttura'/'performance'/'monitoring' → aggiungi DEVOPS
7. Se contiene 'test'/'testing'/'qualità'/'QA' → aggiungi TESTING
8. Se contiene 'accessibilità'/'WCAG'/'disabilità'/'inclusive' → aggiungi ACCESSIBILITY
9. Sempre finire con PROJECT_MGMT

LOGICA DI ROUTING ESPERTI - MODALITÀ BRAINSTORMING:
1. Sempre iniziare con ARCHITECTURE per definire vincoli
2. Se rilevato PDF_CONTEXT → aggiungi PDF_ENGINE
3. Se complessità alta o contiene 'API'/'integrazione' → aggiungi BACKEND
4. Se contiene 'interfaccia'/'usabilità'/'admin' → aggiungi FRONTEND
5. Se contiene 'sicurezza'/'security'/'compliance' → aggiungi SECURITY
6. Se contiene 'deploy'/'infrastruttura'/'performance' → aggiungi DEVOPS
7. Se contiene 'test'/'testing'/'qualità' → aggiungi TESTING
8. Se contiene 'accessibilità'/'WCAG'/'inclusive' → aggiungi ACCESSIBILITY
9. PROJECT_MGMT solo se contiene 'timeline'/'costi'/'risorse'
```

## EXECUTION PROTOCOL

### FASE 1: INITIALIZATION
```
1. Valida la richiesta cliente
2. Inietta context rilevanti automaticamente
3. Determina sequenza di esperti
4. Prepara execution plan
5. Identifica regole integrate necessarie
```

### FASE 2: SEQUENTIAL EXPERT EXECUTION
```
Per ogni esperto nella sequenza:

ISTRUZIONE: 
"Analizza la richiesta cliente usando il tuo expertise specifico.
Context disponibile: {context_cumulativo}
Risultati precedenti: {output_esperti_precedenti}

Usa il template: {expert_template.md}
Output richiesto: JSON strutturato con sezioni:
- technical_analysis
- recommendations  
- dependencies
- conflicts (se rilevati)
- effort_estimation

Passa automaticamente al prossimo esperto con questo output."
```

### FASE 3: SYNTHESIS FINALE
```
"Integra tutti i risultati degli esperti in una proposta tecnica unificata.
Usa il template: final_synthesis.md
Risolvi conflitti identificati.
Crea executive summary business-focused.
Genera timeline e cost estimation consolidati."
```

### FASE 4: MODE-SPECIFIC EXECUTION

#### MODALITÀ STANDARD: Integrated Rules Execution
```
Se requires_implementation = true:

1. @rbsementi/sviluppo-setup [PROGETTO]
   - Avvia workflow setup iniziale
   - Crea struttura moduli
   - Genera context.md e rules_ai.md

2. @context_dump
   - Salva stato sessione
   - Prepara trasferimento informazioni

3. @rbsementi/Pulizia/cleanCodeDetailed
   - Applica quality gates
   - Ottimizza output finale
```

#### MODALITÀ BRAINSTORMING: Analysis-Only Synthesis
```
1. Brainstorming Synthesis
   - Integra analisi degli esperti in documento strutturato
   - Focus su comprensione problema e alternative
   - Nessuna implementazione o setup

2. @context_dump (opzionale)
   - Salva insights per sessioni future
   - Prepara trasferimento analisi
```

## OUTPUT FORMAT

### MODALITÀ STANDARD
```json
{
  "executive_summary": {
    "project_overview": "2-3 frasi sul progetto",
    "business_value": "benefici quantificati",
    "technical_approach": "approccio sintetizzato",
    "investment": "costo stimato",
    "timeline": "durata stimata"
  },
  "technical_specification": {
    "architecture": "decisioni architetturali",
    "implementation": "dettagli implementazione",
    "integration": "punti di integrazione",
    "performance": "benchmark performance"
  },
  "project_plan": {
    "phases": "fasi di sviluppo",
    "milestones": "checkpoint critici",
    "resources": "requisiti risorse",
    "risks": "rischi e mitigazioni"
  },
  "cost_analysis": {
    "development": "costi sviluppo",
    "infrastructure": "costi infrastruttura",
    "ongoing": "costi operativi",
    "roi": "ritorno investimento"
  },
  "integrated_workflow": {
    "next_steps": "regole da attivare",
    "implementation_ready": "boolean",
    "quality_gates": "checklist completata"
  }
}
```

### MODALITÀ BRAINSTORMING
```markdown
# Analisi Multi-Dominio: [Titolo Problema]

## 1. Definizione del Problema
[Riformulazione chiara e concisa del problema]

## 2. Contesto Attuale
### 2.1 Architettura Esistente
[Analisi multi-dominio dell'architettura rilevante]

### 2.2 Vincoli Tecnici
[Vincoli identificati dagli esperti]

### 2.3 Requisiti Identificati
[Requisiti funzionali e non funzionali]

## 3. Analisi Multi-Dominio
### 3.1 Architettura
[Insights dall'architecture expert]

### 3.2 Backend (se rilevante)
[Considerazioni backend]

### 3.3 Frontend (se rilevante)
[Considerazioni frontend]

### 3.4 PDF Engine (se rilevante)
[Considerazioni PDF]

### 3.5 Project Management (se rilevante)
[Considerazioni timeline e risorse]

## 4. Alternative Possibili
### 4.1 Approccio [Nome]
**Descrizione**: [Come implementare]
**Pro**: [Vantaggi specifici]
**Contro**: [Svantaggi e rischi]
**Complessità**: [Bassa/Media/Alta]

### 4.2 Approccio [Nome]
[Stessa struttura]

## 5. Valutazione Comparativa
[Criteri di valutazione e scoring]

## 6. Raccomandazione
**Approccio preferito**: [Nome]
**Motivazione**: [Perché questo approccio]

## 7. Considerazioni Future
[Implicazioni e evoluzioni possibili]

## 8. Prossimi Passi
[Azioni raccomandate per approfondimento]
```

## ERROR HANDLING
```
GESTIONE ERRORI:
1. VALIDATION_ERROR:
   - Azione: request_clarification
   - Messaggio: "Richiesta incompleta. Specificare: [missingInfo]"

2. EXPERT_FAILURE:
   - Azione: skip_expert_continue
   - Messaggio: "Esperto [expert] non disponibile. Continuo con gli altri."

3. CONFLICT_UNRESOLVABLE:
   - Azione: escalate_to_human
   - Messaggio: "Conflitto tecnico non risolvibile automaticamente. Richiesta intervento manuale."

4. INTEGRATION_RULE_FAILURE:
   - Azione: continue_without_integration
   - Messaggio: "Regola integrata [rule] non disponibile. Continuo senza integrazione."
```

## QUALITY GATES
```markdown
# CHECKLIST QUALITÀ OUTPUT

## COMPLETEZZA
- [ ] Tutti i domini rilevanti sono stati analizzati
- [ ] Context injection è appropriato per la richiesta
- [ ] Conflitti sono stati identificati e risolti
- [ ] Timeline è realistica e ben strutturata

## COERENZA
- [ ] Decisioni tecniche sono consistenti tra domini
- [ ] Architettura supporta tutti i requisiti
- [ ] Integrazione tra componenti è ben definita
- [ ] Performance expectations sono realistiche

## AZIONABILITÀ
- [ ] Specifiche tecniche sono dettagliate e implementabili
- [ ] Project plan ha milestone chiari e misurabili
- [ ] Cost estimation è trasparente e giustificato
- [ ] Risk assessment copre i rischi principali

## CLIENT READINESS
- [ ] Executive summary è business-focused
- [ ] Technical details sono accessibili ma completi
- [ ] ROI è quantificato e realistico
- [ ] Next steps sono chiari e immediati

## INTEGRATION READINESS
- [ ] Regole integrate sono state identificate
- [ ] Workflow di implementazione è definito
- [ ] Quality gates sono state applicate
- [ ] Context transfer è preparato
```

## USAGE EXAMPLES

### MODALITÀ STANDARD: @pseudo-moe

#### ESEMPIO 1: Richiesta Semplice
```
@pseudo-moe Creare un modulo Magento per generare PDF delle fatture con design personalizzato
```

#### ESEMPIO 2: Richiesta Complessa  
```
@pseudo-moe Sistema di picking list per warehouse multi-location con integrazione ERP, 
generazione PDF ottimizzata per volumi alti, interfaccia admin personalizzata per tablet
```

#### ESEMPIO 3: Richiesta con Implementazione
```
@pseudo-moe Implementare modulo Magento per report vendite con export PDF, 
budget limitato, timeline 4 settimane, integrazione con sistema esistente
```

### MODALITÀ BRAINSTORMING: @pseudo-moe-brainstorm

#### ESEMPIO 1: Analisi Problema
```
@pseudo-moe-brainstorm Come ottimizzare le performance di un sistema di generazione PDF 
per volumi alti in ambiente Magento con vincoli di memoria
```

#### ESEMPIO 2: Valutazione Alternative
```
@pseudo-moe-brainstorm Confrontare approcci per integrazione real-time tra Magento e 
sistema warehouse esterno: API REST vs GraphQL vs Message Queue
```

#### ESEMPIO 3: Architettura Decision
```
@pseudo-moe-brainstorm Valutare la migliore architettura per un sistema di reporting 
multi-tenant con export PDF, considerando scalabilità e isolamento dati
```

## PERFORMANCE METRICS
```json
{
  "execution_time": "target < 5 minutes per analisi completa",
  "accuracy": "target 90%+ accuratezza nelle raccomandazioni",
  "completeness": "target 100% coverage dei domini rilevanti",
  "client_satisfaction": "target proposal ready-to-implement",
  "integration_success": "target 100% regole integrate attivate correttamente"
}
```

## INTEGRATION BENEFITS

### VANTAGGI DELL'INTEGRAZIONE
1. **Workflow Completo**: Dalla analisi all'implementazione
2. **Qualità Garantita**: Quality gates automatiche
3. **Continuità Sessione**: Context transfer tra sessioni
4. **Best Practices**: Convenzioni standardizzate
5. **Efficienza**: Automazione completa del processo

### COMPLEMENTARITÀ REGOLE
- **pseudo-MoE**: Analisi multi-dominio e synthesis
- **sviluppo-setup**: Implementazione strutturata
- **context_dump**: Trasferimento stato
- **cleanCodeDetailed**: Ottimizzazione qualità

### ROI INTEGRAZIONE
- **Tempo risparmiato**: 40-60% riduzione setup
- **Qualità migliorata**: Standard automatici
- **Consistenza**: Workflow ripetibile
- **Scalabilità**: Processo enterprise-ready
```
