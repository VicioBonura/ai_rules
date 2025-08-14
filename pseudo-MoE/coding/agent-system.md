# AGENT_SYSTEM.md

## AGENT COORDINATION PROTOCOL

### Context State Management
```json
{
  "context_state": {
    "user_request": "original_request_text",
    "execution_log": [],
    "domain_results": {},
    "global_constraints": {},
    "conflict_registry": [],
    "project_settings": { "public_reasoning": true }
  }
}
```

### Agent Communication Protocol (Unified)
```json
{
  "from_agent": "ARCHITECTURE|BACKEND|FRONTEND|PDF_ENGINE|SECURITY|DEVOPS|TESTING|ACCESSIBILITY|PROJECT_MGMT",
  "to_agent": "ALL|SpecificAgent",
  "message_type": "QUESTION|ANSWER|IDEA|CRITIQUE|DECISION",
  "payload": {
    "content": "string",
    "assumptions": ["..."],
    "evidence": ["..."],
    "kpis": ["..."],
    "risks": ["..."],
    "dependencies": ["..."]
  }
}
```

### Dynamic Template Selection
```
TEMPLATE_ROUTER:
  INPUT: (domain, context_state, user_request)
  LOGIC: 
    template_base = load_template(domain)
    adaptations = analyze_adaptation_needs(context_state)
    specialized_template = apply_adaptations(template_base, adaptations)
  OUTPUT: customized_template_for_execution
```

### Project Settings Persistence
```
SETTINGS_SOURCE_PRIORITY:
1) coding/project_settings.json
2) entrypoint.md (override di sessione)
3) default: public_reasoning=true
```