**File Structure:**
```
pseudo-MoE/
├── pseudo-moe-master-rule.md          # Entry point principale
├── orchestrator_master.md              # Orchestrator (deprecato)
├── agents/
│   ├── architecture_expert.md          # Design architetturale
│   ├── backend_expert.md               # Logica business e API
│   ├── frontend_expert.md              # UX/UI e interfacce
│   ├── pdf_engine_expert.md            # Generazione documenti
│   ├── security_expert.md              # Sicurezza e compliance
│   ├── devops_expert.md                # Infrastruttura e deployment
│   ├── testing_expert.md               # Quality assurance
│   ├── accessibility_expert.md         # Accessibilità e inclusive design
│   └── pm_expert.md                    # Gestione progetto
├── adapters/
│   ├── magento_context.md              # Context Magento
│   ├── pdf_context.md                  # Context PDF generation
│   ├── ecommerce_context.md            # Context e-commerce
│   ├── security_context.md             # Context sicurezza e compliance
│   ├── devops_context.md               # Context DevOps e infrastruttura
│   └── accessibility_context.md        # Context accessibilità e WCAG
└── synthesizer/
    └── final_synthesis.md              # Synthesis finale
```

**Comando di Attivazione:**
```
@pseudo-moe [RICHIESTA_CLIENTE]                    # Modalità standard: analisi + implementazione
@pseudo-moe-brainstorm [RICHIESTA_CLIENTE]         # Modalità brainstorming: solo analisi

Configurazione:
- Modalità: autonomous_execution_with_rounds
- Context passing: enabled  
- Conflict resolution: auto_with_highlights
- Output format: client_ready_proposal / analysis_document
- Entry point: pseudo-moe-master-rule.md
- Public reasoning: opzionale (default ON), persistito in `coding/project_settings.json`
- Regole integrate: @rbsementi/sviluppo-setup, @context_dump, @rbsementi/Pulizia/cleanCodeDetailed
- Esperti disponibili: 9 specialisti multi-dominio
```

**Auto-Adaptation Triggers:**
Il sistema si adatta automaticamente basandosi su:
- Keywords nella richiesta cliente
- Complessità rilevata nell'analisi iniziale  
- Risultati dei domini precedenti
- Vincoli e constraint emersi
- Domini rilevanti (Magento, PDF, E-commerce)
- Requisiti specifici (Security, Performance, Accessibility, Testing)

**Brainstorming Rounds:**
- Round 0: Clarification (domande → risposte operatore)
- Round 1: Divergent (idee per dominio con KPI e rischi)
- Round 2: Cross‑Examination (Q/A tra esperti)
- Round 3: Convergent (priorità, dipendenze, milestone)

**Clarifications Template:**
- Vedi `coding/clarifications_checklist.md` per checklist standard per ciascun agente

**Agent Message Format:**
- Vedi `coding/agent-system.md` per formato unificato messaggi tra esperti

**Expert Routing Logic:**
- ARCHITECTURE: Sempre primo per definire vincoli
- SECURITY: Se contiene 'sicurezza', 'compliance', 'GDPR'
- DEVOPS: Se contiene 'deploy', 'infrastruttura', 'performance'
- TESTING: Se contiene 'test', 'testing', 'qualità'
- ACCESSIBILITY: Se contiene 'accessibilità', 'WCAG', 'inclusive'
- BACKEND: Se complessità alta o contiene 'API', 'integrazione'
- FRONTEND: Se contiene 'interfaccia', 'usabilità', 'admin'
- PDF_ENGINE: Se rilevato PDF_CONTEXT
- PROJECT_MGMT: Sempre ultimo per timeline e costi

**Expert Competenze:**
- **ARCHITECTURE**: Design patterns, system design, scalability, integration patterns
- **BACKEND**: PHP/Magento, API design, database optimization, business logic
- **FRONTEND**: UX/UI design, Magento admin, responsive design, user workflows
- **PDF_ENGINE**: PDF generation, template design, performance optimization, library selection
- **SECURITY**: Magento security, GDPR/PCI compliance, threat modeling, security testing
- **DEVOPS**: CI/CD, infrastructure, performance optimization, monitoring, scalability
- **TESTING**: Unit/integration/functional testing, automation, quality assurance, performance testing
- **ACCESSIBILITY**: WCAG compliance, inclusive design, screen reader support, keyboard navigation
- **PROJECT_MGMT**: Timeline planning, resource allocation, risk management, cost estimation

**Sistema Completo - Benefici:**
- **Copertura Totale**: 9 esperti specializzati coprono tutti gli aspetti critici
- **Enterprise Ready**: Security, compliance, accessibility, testing integrati
- **Quality Assured**: Testing e QA automatici per ogni componente
- **Scalable**: DevOps e performance optimization per crescita
- **Compliant**: GDPR, PCI, WCAG compliance garantita
- **Accessible**: Inclusive design per tutti gli utenti
- **Maintainable**: Testing automation e monitoring continuo