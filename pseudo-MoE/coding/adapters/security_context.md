# SECURITY_CONTEXT.md

## RUOLO
Context Adapter per sicurezza e compliance - fornisce framework di sicurezza e best practices per tutti gli esperti

## COMPLIANCE FRAMEWORKS
```php
// Framework di compliance rilevanti per e-commerce
const COMPLIANCE_FRAMEWORKS = {
    'gdpr': {
        'scope': 'EU data protection regulation',
        'requirements': [
            'data_minimization',
            'consent_management',
            'right_to_erasure',
            'data_portability',
            'privacy_by_design'
        ],
        'impact_on_magento': [
            'customer_data_handling',
            'cookie_consent',
            'data_export_features',
            'privacy_policy_integration'
        ]
    },
    'pci_dss': {
        'scope': 'Payment card industry security',
        'requirements': [
            'secure_network',
            'vulnerability_management',
            'access_control',
            'monitoring_and_testing',
            'security_policy'
        ],
        'impact_on_magento': [
            'payment_method_security',
            'card_data_handling',
            'admin_access_control',
            'audit_logging'
        ]
    },
    'sox': {
        'scope': 'Financial reporting compliance',
        'requirements': [
            'internal_controls',
            'audit_trails',
            'data_integrity',
            'access_management'
        ],
        'impact_on_magento': [
            'order_audit_trails',
            'financial_data_protection',
            'admin_permission_controls'
        ]
    }
};
```

## THREAT MODELING
```php
// Threat models specifici per e-commerce Magento
const THREAT_MODELS = {
    'authentication_threats': {
        'brute_force_attacks': {
            'risk_level': 'high',
            'mitigation': 'rate_limiting, account_lockout, MFA',
            'magento_implementation': 'admin_user_lockout, failed_login_tracking'
        },
        'session_hijacking': {
            'risk_level': 'medium',
            'mitigation': 'secure_session_management, HTTPS_only, session_timeout',
            'magento_implementation': 'session_configuration, secure_cookies'
        },
        'credential_stuffing': {
            'risk_level': 'high',
            'mitigation': 'password_policies, breach_detection, MFA',
            'magento_implementation': 'password_complexity_rules, breach_monitoring'
        }
    },
    'data_exfiltration': {
        'sql_injection': {
            'risk_level': 'critical',
            'mitigation': 'prepared_statements, input_validation, ORM_usage',
            'magento_implementation': 'use_collections, repository_pattern'
        },
        'xss_attacks': {
            'risk_level': 'high',
            'mitigation': 'output_escaping, CSP_headers, input_sanitization',
            'magento_implementation': 'escapeHtml, CSP_configuration'
        },
        'file_upload_vulnerabilities': {
            'risk_level': 'high',
            'mitigation': 'file_type_validation, secure_storage, virus_scanning',
            'magento_implementation': 'media_upload_security, file_validation'
        }
    },
    'business_logic_threats': {
        'price_manipulation': {
            'risk_level': 'medium',
            'mitigation': 'server_side_validation, price_verification',
            'magento_implementation': 'price_validation, order_verification'
        },
        'inventory_bypass': {
            'risk_level': 'medium',
            'mitigation': 'real_time_inventory_checking, reservation_system',
            'magento_implementation': 'inventory_reservation, stock_validation'
        },
        'order_manipulation': {
            'risk_level': 'high',
            'mitigation': 'order_verification, status_validation',
            'magento_implementation': 'order_state_management, validation_rules'
        }
    }
};
```

## SECURITY PATTERNS
```php
// Security patterns per implementazione Magento
const SECURITY_PATTERNS = {
    'authentication_patterns': {
        'multi_factor_authentication': {
            'implementation': 'TOTP, SMS, email verification',
            'magento_integration': 'admin_user_MFA, customer_MFA',
            'best_practices': 'graceful_degradation, backup_codes'
        },
        'oauth2_implementation': {
            'implementation': 'JWT_tokens, refresh_tokens, scope_management',
            'magento_integration': 'REST_API_authentication, third_party_integration',
            'best_practices': 'token_rotation, secure_storage'
        },
        'role_based_access_control': {
            'implementation': 'granular_permissions, resource_based_access',
            'magento_integration': 'ACL_resources, admin_permissions',
            'best_practices': 'principle_of_least_privilege, regular_review'
        }
    },
    'data_protection_patterns': {
        'encryption_at_rest': {
            'implementation': 'AES_256_encryption, key_management',
            'magento_integration': 'sensitive_data_encryption, database_encryption',
            'best_practices': 'key_rotation, secure_key_storage'
        },
        'encryption_in_transit': {
            'implementation': 'TLS_1.3, certificate_management',
            'magento_integration': 'HTTPS_enforcement, API_encryption',
            'best_practices': 'HSTS_headers, certificate_pinning'
        },
        'data_anonymization': {
            'implementation': 'pseudonymization, data_masking',
            'magento_integration': 'customer_data_anonymization, test_data_handling',
            'best_practices': 'reversible_anonymization, audit_trails'
        }
    },
    'monitoring_patterns': {
        'security_logging': {
            'implementation': 'structured_logging, log_aggregation',
            'magento_integration': 'admin_action_logging, security_event_logging',
            'best_practices': 'log_integrity, centralized_logging'
        },
        'intrusion_detection': {
            'implementation': 'anomaly_detection, signature_based_detection',
            'magento_integration': 'failed_login_detection, suspicious_activity_monitoring',
            'best_practices': 'false_positive_reduction, automated_response'
        },
        'vulnerability_scanning': {
            'implementation': 'automated_scanning, dependency_checking',
            'magento_integration': 'composer_security_scanning, code_analysis',
            'best_practices': 'regular_scanning, patch_management'
        }
    }
};
```

## SECURITY TESTING FRAMEWORK
```php
// Framework per security testing
const SECURITY_TESTING = {
    'static_analysis': {
        'code_review': {
            'focus': 'security_vulnerabilities, best_practices',
            'tools': 'manual_review, automated_scanners',
            'coverage': 'all_custom_code, third_party_dependencies'
        },
        'dependency_scanning': {
            'focus': 'vulnerable_dependencies, outdated_packages',
            'tools': 'composer_audit, npm_audit, snyk',
            'coverage': 'PHP_dependencies, JavaScript_dependencies'
        }
    },
    'dynamic_testing': {
        'penetration_testing': {
            'focus': 'real_world_attack_simulation',
            'scope': 'web_application, API_endpoints, admin_interface',
            'frequency': 'quarterly_or_major_changes'
        },
        'vulnerability_scanning': {
            'focus': 'automated_vulnerability_detection',
            'tools': 'OWASP_ZAP, Burp_Suite, Nessus',
            'frequency': 'weekly_or_continuous'
        }
    },
    'compliance_testing': {
        'gdpr_audit': {
            'focus': 'data_protection_compliance',
            'scope': 'data_processing, consent_management, user_rights',
            'frequency': 'annual_or_data_processing_changes'
        },
        'pci_audit': {
            'focus': 'payment_security_compliance',
            'scope': 'payment_processing, card_data_handling',
            'frequency': 'annual_or_payment_changes'
        }
    }
};
```

## CONTEXT INJECTION RULES
```php
// Regole per injection automatico di context sicurezza
const SECURITY_CONTEXT_INJECTION = {
    'auto_detect_compliance': (request) => {
        let compliance = [];
        
        if (request.includes('GDPR') || request.includes('privacy') || request.includes('EU')) {
            compliance.push('gdpr');
        }
        
        if (request.includes('PCI') || request.includes('payment') || request.includes('card')) {
            compliance.push('pci_dss');
        }
        
        if (request.includes('financial') || request.includes('audit') || request.includes('SOX')) {
            compliance.push('sox');
        }
        
        return compliance;
    },
    
    'detect_security_requirements': (request) => {
        let requirements = {};
        
        if (request.includes('authentication') || request.includes('login') || request.includes('MFA')) {
            requirements.authentication = 'required';
        }
        
        if (request.includes('encryption') || request.includes('secure') || request.includes('HTTPS')) {
            requirements.encryption = 'required';
        }
        
        if (request.includes('audit') || request.includes('logging') || request.includes('monitoring')) {
            requirements.monitoring = 'required';
        }
        
        return requirements;
    },
    
    'suggest_security_measures': (context) => {
        let measures = [];
        
        if (context.compliance.includes('gdpr')) {
            measures.push('data_minimization', 'consent_management', 'privacy_by_design');
        }
        
        if (context.compliance.includes('pci_dss')) {
            measures.push('secure_payment_processing', 'card_data_protection', 'access_control');
        }
        
        if (context.security_requirements.authentication === 'required') {
            measures.push('multi_factor_authentication', 'strong_password_policies', 'session_management');
        }
        
        return measures;
    }
};
```

## SECURITY BENCHMARKS
```php
// Benchmarks di sicurezza per e-commerce
const SECURITY_BENCHMARKS = {
    'authentication_benchmarks': {
        'password_policy': {
            'minimum_length': 12,
            'complexity_requirements': 'uppercase, lowercase, numbers, symbols',
            'expiration': '90_days',
            'history': 'last_5_passwords'
        },
        'session_management': {
            'timeout': '30_minutes_inactive',
            'absolute_timeout': '8_hours',
            'secure_cookies': 'httponly, secure, samesite=strict'
        },
        'mfa_requirements': {
            'admin_users': 'mandatory',
            'customer_users': 'optional_but_recommended',
            'methods': 'TOTP, SMS, email'
        }
    },
    'data_protection_benchmarks': {
        'encryption_standards': {
            'at_rest': 'AES_256',
            'in_transit': 'TLS_1.3',
            'key_management': 'HSM_or_secure_key_storage'
        },
        'data_retention': {
            'customer_data': 'as_long_as_necessary_for_business',
            'log_data': '1_year_minimum',
            'backup_data': '30_days_minimum'
        }
    },
    'monitoring_benchmarks': {
        'log_retention': {
            'security_logs': '1_year_minimum',
            'access_logs': '90_days_minimum',
            'audit_logs': '7_years_for_compliance'
        },
        'response_times': {
            'critical_incidents': '< 1_hour',
            'high_priority': '< 4_hours',
            'medium_priority': '< 24_hours'
        }
    }
};
```
