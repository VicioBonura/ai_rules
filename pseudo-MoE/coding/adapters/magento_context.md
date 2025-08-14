# MAGENTO_CONTEXT.md

## RUOLO
Context Adapter per specializzazione Magento - fornisce context-aware information per tutti gli agenti

## MAGENTO VERSION DETECTION
```javascript
// Auto-detection logic basata su indicators nella richiesta
const detectMagentoVersion = (context) => {
    if (context.includes('GraphQL') || context.includes('PWA')) return '2.4.x';
    if (context.includes('MSI') || context.includes('Multi-Source')) return '2.3.x+';
    if (context.includes('B2B') || context.includes('Company')) return '2.x-commerce';
    return '2.x-open-source'; // fallback
};
```

## CORE ENTITIES MAPPING
```php
// Mapping automatico entità Magento per context injection
const MAGENTO_ENTITIES = {
    'orders': {
        'table': 'sales_order',
        'entity_class': 'Magento\\Sales\\Model\\Order',
        'repository': 'Magento\\Sales\\Api\\OrderRepositoryInterface',
        'common_attributes': ['increment_id', 'status', 'state', 'customer_id'],
        'related_entities': ['sales_order_item', 'sales_order_address']
    },
    'products': {
        'table': 'catalog_product_entity',
        'entity_class': 'Magento\\Catalog\\Model\\Product', 
        'repository': 'Magento\\Catalog\\Api\\ProductRepositoryInterface',
        'common_attributes': ['sku', 'name', 'price', 'status'],
        'related_entities': ['cataloginventory_stock_item', 'catalog_product_entity_varchar']
    },
    'inventory': {
        'table': 'cataloginventory_stock_item',
        'entity_class': 'Magento\\CatalogInventory\\Model\\Stock\\Item',
        'repository': 'Magento\\CatalogInventory\\Api\\StockRepositoryInterface',
        'common_attributes': ['qty', 'is_in_stock', 'manage_stock'],
        'msi_alternative': 'inventory_source_item' // Per Magento 2.3+
    }
};
```

## ARCHITECTURAL PATTERNS
```php
// Pattern comuni Magento da suggerire automaticamente
const MAGENTO_PATTERNS = {
    'data_access': {
        'repository_pattern': {
            'when_to_use': 'sempre per data access',
            'implementation': 'service_contracts_with_interfaces',
            'example_structure': 'Api/Data/EntityInterface + Api/EntityRepositoryInterface'
        },
        'factory_pattern': {
            'when_to_use': 'creazione oggetti complessi',
            'magento_usage': 'ObjectManager proxy tramite constructor injection'
        }
    },
    'frontend_patterns': {
        'ui_components': {
            'when_to_use': 'admin grids e forms',
            'structure': 'XML definition + PHP component classes',
            'customization': 'layout XML override + requirejs modules'
        },
        'knockout_viewmodels': {
            'when_to_use': 'dynamic frontend behavior',
            'integration': 'requirejs dependency injection'
        }
    }
};
```

## PERFORMANCE OPTIMIZATION GUIDELINES
```php
// Context-aware performance suggestions
const PERFORMANCE_PATTERNS = {
    'database': {
        'query_optimization': [
            'use_collections_over_raw_queries',
            'implement_proper_indexing',
            'avoid_n+1_queries_with_joins',
            'use_flat_catalog_when_appropriate'
        ],
        'caching': [
            'full_page_cache_compatibility',
            'block_cache_implementation', 
            'custom_cache_types_registration',
            'varnish_esi_integration'
        ]
    },
    'memory_management': [
        'unset_large_objects_explicitly',
        'use_generators_for_large_datasets',
        'implement_lazy_loading',
        'optimize_collection_loading'
    ]
};
```

## INTEGRATION POINTS
```php
// Punti di integrazione comuni nel context Magento
const INTEGRATION_PATTERNS = {
    'admin_integration': {
        'menu_structure': 'app/code/Vendor/Module/etc/adminhtml/menu.xml',
        'acl_permissions': 'app/code/Vendor/Module/etc/acl.xml',
        'grid_integration': 'Magento\\Backend\\Block\\Widget\\Grid\\Extended',
        'form_integration': 'Magento\\Backend\\Block\\Widget\\Form\\Generic'
    },
    'api_integration': {
        'rest_api': 'etc/webapi.xml + service contracts',
        'graphql_api': 'etc/schema.graphqls + resolver classes',
        'soap_api': 'automatic from service contracts'
    },
    'event_system': {
        'dispatch_events': 'eventManager->dispatch()',
        'observe_events': 'etc/events.xml + Observer classes',
        'plugin_system': 'etc/di.xml + Plugin classes'
    }
};
```

## VERSION-SPECIFIC ADAPTATIONS
```php
// Adattamenti basati su versione Magento
const VERSION_ADAPTATIONS = {
    '2.4.x': {
        'php_version': '7.4+',
        'new_features': ['GraphQL', 'PWA Studio compatibility', 'Adobe Commerce features'],
        'deprecated': ['old payment methods', 'legacy checkout'],
        'performance_improvements': ['improved indexing', 'better cache management']
    },
    '2.3.x': {
        'php_version': '7.2+', 
        'new_features': ['MSI (Multi-Source Inventory)', 'Declarative Schema', 'GraphQL'],
        'migration_considerations': ['inventory source migration', 'schema patch files']
    },
    'commerce_vs_opensource': {
        'commerce_features': ['B2B functionality', 'Advanced reporting', 'Customer segments'],
        'architecture_differences': ['additional modules', 'enterprise integrations']
    }
};
```

## AUTO-INJECTION RULES
```javascript
// Regole per injection automatico di context Magento
const INJECTION_RULES = {
    'for_backend_expert': {
        'always_include': ['entity_mapping', 'repository_patterns', 'service_contracts'],
        'conditional_include': {
            'if_high_volume': ['performance_patterns', 'caching_strategies'],
            'if_api_required': ['webapi_configuration', 'authentication_methods'],
            'if_custom_entities': ['declarative_schema', 'migration_scripts']
        }
    },
    'for_frontend_expert': {
        'always_include': ['ui_components', 'admin_integration', 'knockout_patterns'],
        'conditional_include': {
            'if_complex_ui': ['custom_ui_components', 'advanced_knockout'],
            'if_real_time': ['websocket_integration', 'event_handling']
        }
    },
    'for_pdf_expert': {
        'always_include': ['magento_pdf_existing', 'template_system_integration'],
        'conditional_include': {
            'if_high_performance': ['streaming_generation', 'memory_optimization'],
            'if_custom_design': ['css_pdf_compatibility', 'template_inheritance']
        }
    }
};
```

## COMMON GOTCHAS & SOLUTIONS
```php
// Problemi comuni e soluzioni pre-configurate
const COMMON_ISSUES = {
    'deployment': [
        'setup:di:compile failures → check constructor injection',
        'static content deploy issues → verify requirejs dependencies', 
        'cache invalidation → implement cache tag strategy'
    ],
    'performance': [
        'slow admin grids → implement proper indexing',
        'memory exhaustion → optimize collection loading',
        'slow page load → check block caching strategy'
    ],
    'development': [
        'plugin not working → verify di.xml configuration',
        'observer not triggered → check event name spelling',
        'API not accessible → verify webapi.xml and ACL'
    ]
};
```

## CONTEXT ENRICHMENT FUNCTIONS
```javascript
// Funzioni per arricchire automaticamente il context
const enrichContext = (userRequest, agentType) => {
    let enrichedContext = {
        'magento_version': detectMagentoVersion(userRequest),
        'entities_detected': detectEntities(userRequest),
        'patterns_suggested': suggestPatterns(userRequest, agentType),
        'performance_considerations': assessPerformanceNeeds(userRequest),
        'integration_points': identifyIntegrations(userRequest)
    };
    
    return enrichedContext;
};

const detectEntities = (request) => {
    let entities = [];
    if (request.includes('order')) entities.push('orders');
    if (request.includes('product') || request.includes('articol')) entities.push('products'); 
    if (request.includes('stock') || request.includes('inventar') || request.includes('magazzino')) entities.push('inventory');
    if (request.includes('customer') || request.includes('client')) entities.push('customers');
    return entities;
};

const suggestPatterns = (request, agentType) => {
    let patterns = [];
    
    if (agentType === 'BACKEND') {
        if (request.includes('API') || request.includes('integrazione')) {
            patterns.push('service_contracts', 'repository_pattern');
        }
        if (request.includes('performance') || request.includes('volume')) {
            patterns.push('caching_strategy', 'query_optimization');
        }
    }
    
    if (agentType === 'FRONTEND') {
        if (request.includes('admin') || request.includes('backend')) {
            patterns.push('ui_components', 'admin_integration');
        }
        if (request.includes('real-time') || request.includes('dinamico')) {
            patterns.push('knockout_viewmodels', 'websocket_integration');
        }
    }
    
    return patterns;
};
```

## DEPLOYMENT PATTERNS
```php
// Pattern di deployment specifici Magento
const DEPLOYMENT_PATTERNS = {
    'module_structure': {
        'registration_php': 'app/code/Vendor/Module/registration.php',
        'module_xml': 'app/code/Vendor/Module/etc/module.xml',
        'composer_json': 'app/code/Vendor/Module/composer.json (optional)',
        'setup_scripts': 'app/code/Vendor/Module/Setup/ (for DB changes)'
    },
    'configuration_files': {
        'di_xml': 'dependency injection configuration',
        'webapi_xml': 'REST/SOAP API endpoints',
        'adminhtml_menu_xml': 'admin menu integration',
        'acl_xml': 'admin permissions',
        'events_xml': 'event observers registration'
    },
    'deployment_commands': [
        'bin/magento setup:upgrade',
        'bin/magento setup:di:compile', 
        'bin/magento setup:static-content:deploy',
        'bin/magento cache:flush'
    ]
};
```

## SECURITY PATTERNS
```php
// Security best practices Magento
const SECURITY_PATTERNS = {
    'admin_security': {
        'acl_implementation': {
            'define_resources': 'etc/acl.xml with granular permissions',
            'check_permissions': '$this->_authorization->isAllowed("Resource::identifier")',
            'admin_routes': 'inherit from \\Magento\\Backend\\App\\Action'
        },
        'csrf_protection': {
            'forms': 'automatic CSRF token in admin forms',
            'ajax': 'include form_key in AJAX requests',
            'validation': 'automatic validation in admin controllers'
        }
    },
    'api_security': {
        'authentication': 'token-based or OAuth for REST API',
        'authorization': 'ACL-based resource access control',
        'rate_limiting': 'built-in rate limiting available',
        'input_validation': 'automatic input validation via service contracts'
    },
    'data_protection': {
        'sql_injection': 'use collections and repositories, avoid raw SQL',
        'xss_protection': 'automatic output escaping in templates',
        'file_upload': 'validate file types and sizes',
        'sensitive_data': 'never log sensitive information'
    }
};
```

## TESTING PATTERNS
```php
// Testing strategies specifiche Magento
const TESTING_PATTERNS = {
    'unit_testing': {
        'framework': 'PHPUnit with Magento test framework',
        'mock_objects': 'use Magento ObjectManager for dependency injection',
        'test_structure': 'Test/Unit/ directory structure',
        'coverage': 'aim for 70%+ code coverage'
    },
    'integration_testing': {
        'framework': 'Magento Integration Test Framework',
        'database': 'test database with fixtures',
        'test_structure': 'Test/Integration/ directory',
        'fixtures': 'use data fixtures for consistent test data'
    },
    'functional_testing': {
        'mftf': 'Magento Functional Testing Framework',
        'selenium': 'browser automation testing',
        'api_testing': 'REST/GraphQL API endpoint testing',
        'performance_testing': 'load testing with realistic data'
    }
};
```

## CACHING STRATEGIES
```php
// Caching specifico Magento
const CACHING_STRATEGIES = {
    'built_in_caches': {
        'configuration': 'config cache for system configuration',
        'layout': 'layout cache for XML layouts',
        'block_html': 'block cache for individual blocks',
        'collections': 'collections cache for database queries',
        'reflection': 'reflection cache for class metadata',
        'db_ddl': 'DDL cache for database structure'
    },
    'custom_caching': {
        'cache_types': 'register custom cache types in etc/cache.xml',
        'cache_implementation': 'use \\Magento\\Framework\\Cache\\FrontendInterface',
        'cache_tags': 'implement proper cache tag strategy',
        'cache_invalidation': 'programmatic cache invalidation when needed'
    },
    'full_page_cache': {
        'fpc_compatibility': 'ensure blocks are FPC compatible',
        'esi_blocks': 'use ESI for dynamic content in cached pages',
        'cache_variation': 'handle cache variations properly',
        'varnish_integration': 'optimize for Varnish when applicable'
    }
};
```

## EXTENSION COMPATIBILITY
```php
// Compatibility considerations
const COMPATIBILITY_PATTERNS = {
    'third_party_extensions': {
        'conflict_detection': 'check for class rewrites and conflicts',
        'plugin_compatibility': 'ensure plugins don\'t conflict',
        'observer_priority': 'set observer priorities appropriately',
        'layout_conflicts': 'handle layout XML conflicts'
    },
    'magento_updates': {
        'core_modifications': 'avoid modifying core files',
        'backward_compatibility': 'maintain API compatibility',
        'deprecation_handling': 'handle deprecated methods gracefully',
        'version_constraints': 'specify proper version constraints in composer.json'
    }
};
```

## MONITORING & DEBUGGING
```php
// Monitoring e debugging tools
const MONITORING_PATTERNS = {
    'logging': {
        'system_log': '\\Psr\\Log\\LoggerInterface for standard logging',
        'custom_log_files': 'create custom log files for modules',
        'log_levels': 'appropriate log levels (debug, info, warning, error)',
        'performance_logging': 'log slow operations and performance metrics'
    },
    'debugging': {
        'developer_mode': 'enable developer mode for debugging',
        'profiler': 'use built-in profiler for performance analysis',
        'xdebug_integration': 'Xdebug configuration for step debugging',
        'error_reporting': 'comprehensive error reporting configuration'
    },
    'performance_monitoring': {
        'new_relic': 'New Relic integration for APM',
        'custom_metrics': 'implement custom performance metrics',
        'database_monitoring': 'monitor slow queries and database performance',
        'cache_hit_ratios': 'monitor cache effectiveness'
    }
};
```

## INTERNATIONALIZATION
```php
// I18n e L10n patterns
const I18N_PATTERNS = {
    'translation': {
        'csv_files': 'i18n/en_US.csv for translations',
        'inline_translation': '__("Translatable string") function',
        'javascript_translation': 'mage/translate for JS translations',
        'admin_translations': 'separate translations for admin vs frontend'
    },
    'localization': {
        'currency': 'proper currency handling and formatting',
        'dates': 'localized date and time formatting',
        'numbers': 'proper number formatting for locales',
        'addresses': 'address format localization'
    }
};
```

## CONTEXT INJECTION COMPLETE
```javascript
// Injection completo per tutti gli agenti
const completeContextInjection = (userRequest, agentType, previousResults) => {
    let context = {
        'magento_version': detectMagentoVersion(userRequest),
        'entities_detected': detectEntities(userRequest),
        'patterns_suggested': suggestPatterns(userRequest, agentType),
        'security_requirements': assessSecurityNeeds(userRequest),
        'performance_considerations': assessPerformanceNeeds(userRequest),
        'testing_strategy': suggestTestingApproach(userRequest),
        'deployment_requirements': assessDeploymentNeeds(userRequest),
        'compatibility_constraints': checkCompatibilityRequirements(userRequest),
        'previous_decisions': extractRelevantDecisions(previousResults, agentType)
    };
    
    return enrichWithMagentoSpecifics(context);
};

const enrichWithMagentoSpecifics = (context) => {
    // Add Magento-specific best practices based on detected requirements
    if (context.entities_detected.includes('orders')) {
        context.suggested_modules = ['Sales', 'Quote'];
        context.security_considerations = ['admin_acl', 'customer_data_protection'];
    }
    
    if (context.patterns_suggested.includes('api_integration')) {
        context.webapi_requirements = ['service_contracts', 'authentication', 'rate_limiting'];
    }
    
    return context;
};
```