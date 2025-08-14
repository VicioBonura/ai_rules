# ECOMMERCE_CONTEXT.md

## RUOLO
Context Adapter per dominio e-commerce - fornisce business logic e workflow specifici del retail/commerce

## BUSINESS WORKFLOW PATTERNS
```javascript
// Workflow comuni nell'e-commerce che influenzano le decisioni tecniche
const ECOMMERCE_WORKFLOWS = {
    'order_management': {
        'states': ['pending', 'processing', 'shipped', 'delivered', 'canceled'],
        'picking_workflow': {
            'traditional': 'order-by-order picking',
            'wave_picking': 'batch multiple orders by location',
            'zone_picking': 'workers specialized by warehouse zone'
        },
        'impact_on_tech': {
            'traditional': 'simple PDF per order',
            'wave_picking': 'consolidated picking lists + individual packing slips',
            'zone_picking': 'location-optimized sorting + cross-zone coordination'
        }
    },
    'inventory_management': {
        'stock_strategies': {
            'single_warehouse': 'centralized stock tracking',
            'multi_warehouse': 'location-aware inventory + allocation',
            'dropshipping': 'virtual inventory + supplier integration'
        },
        'picking_optimization': {
            'fifo_lifo': 'first-in-first-out vs last-in-first-out',
            'location_optimization': 'minimize travel distance',
            'batch_optimization': 'group similar items'
        }
    }
};
```

## OPERATIONAL REQUIREMENTS
```php
// Requirements operativi tipici che impattano l'implementazione
const OPERATIONAL_PATTERNS = {
    'warehouse_operations': {
        'peak_times': {
            'seasonal_peaks': 'Black Friday, Christmas, Summer sales',
            'daily_patterns': 'morning order processing, afternoon shipping',
            'impact': 'scalability requirements + performance optimization'
        },
        'staff_workflows': {
            'pickers': 'need location info + item photos + quantities',
            'packers': 'need order details + shipping labels + special instructions',
            'managers': 'need performance metrics + exception reporting'
        },
        'equipment_constraints': {
            'handheld_scanners': 'PDF must be mobile-friendly',
            'thermal_printers': 'specific paper sizes + print optimization',
            'warehouse_lighting': 'high contrast design requirements'
        }
    },
    'business_rules': {
        'order_prioritization': {
            'vip_customers': 'priority processing',
            'shipping_method': 'express orders first',
            'order_value': 'high-value orders special handling',
            'geographic': 'local orders same-day processing'
        },
        'inventory_allocation': {
            'reserved_stock': 'hold inventory for processing orders',
            'backorder_handling': 'partial fulfillment vs wait for complete',
            'quality_control': 'damaged/returned items workflow'
        }
    }
};
```

## PERFORMANCE BENCHMARKS
```php
// Benchmarks realistici basati su volume e-commerce
const ECOMMERCE_BENCHMARKS = {
    'volume_profiles': {
        'small_business': {
            'daily_orders': '10-100',
            'peak_concurrent': '5-10',
            'pdf_generation': 'real-time acceptable',
            'infrastructure': 'shared hosting OK'
        },
        'medium_business': {
            'daily_orders': '100-1000', 
            'peak_concurrent': '10-50',
            'pdf_generation': 'queue recommended',
            'infrastructure': 'dedicated server recommended'
        },
        'enterprise': {
            'daily_orders': '1000+',
            'peak_concurrent': '50+',
            'pdf_generation': 'async mandatory',
            'infrastructure': 'load balancing + redis cluster'
        }
    },
    'performance_targets': {
        'order_processing_time': '< 5 minutes from order to picking list',
        'pdf_generation_time': '< 30 seconds per 50 orders',
        'system_response_time': '< 3 seconds for UI interactions',
        'concurrent_generation': 'support 10+ simultaneous PDF generations'
    }
};
```

## INTEGRATION ECOSYSTEMS
```php
// Integrazioni comuni nell'ecosistema e-commerce
const INTEGRATION_ECOSYSTEM = {
    'shipping_carriers': {
        'apis': ['UPS', 'FedEx', 'DHL', 'Poste Italiane'],
        'data_exchange': 'tracking numbers, shipping labels, delivery status',
        'impact_on_picking': 'carrier-specific packing requirements'
    },
    'warehouse_management': {
        'wms_systems': ['SAP WM', 'Manhattan', 'Blue Yonder'],
        'data_sync': 'location updates, stock adjustments, picking confirmations',
        'integration_patterns': 'API sync vs file-based vs real-time'
    },
    'erp_systems': {
        'common_erp': ['SAP', 'Oracle', 'NetSuite', 'Dynamics'],
        'data_flow': 'orders → picking → fulfillment → accounting',
        'sync_requirements': 'real-time vs batch processing'
    }
};
```

## COMPLIANCE & REGULATIONS
```php
// Compliance requirements che impattano implementazione
const COMPLIANCE_REQUIREMENTS = {
    'data_protection': {
        'gdpr': {
            'customer_data_handling': 'minimize data in picking lists',
            'data_retention': 'automatic cleanup of generated PDFs',
            'consent_management': 'respect customer privacy preferences'
        },
        'pci_dss': {
            'payment_data': 'never include payment details in picking lists',
            'secure_storage': 'encrypted temporary file storage'
        }
    },
    'industry_specific': {
        'food_retail': {
            'traceability': 'lot numbers, expiry dates mandatory',
            'temperature_control': 'cold chain documentation',
            'allergen_info': 'allergen warnings on picking lists'
        },
        'pharmaceutical': {
            'batch_tracking': 'full batch traceability required',
            'controlled_substances': 'special handling documentation',
            'serialization': 'unit-level tracking'
        }
    }
};
```

## SEASONAL & TEMPORAL PATTERNS
```javascript
// Patterns temporali che impattano system design
const TEMPORAL_PATTERNS = {
    'seasonal_variations': {
        'peak_seasons': {
            'q4_holidays': 'volume increase 300-500%',
            'back_to_school': 'specific product categories spike',
            'summer_sales': 'clearance processing patterns'
        },
        'scaling_requirements': {
            'infrastructure': 'auto-scaling capabilities',
            'staff_augmentation': 'temporary worker onboarding',
            'process_optimization': 'simplified workflows during peaks'
        }
    },
    'daily_patterns': {
        'order_intake': 'peak 10am-2pm and 7pm-10pm',
        'fulfillment_windows': 'morning pick, afternoon pack, evening ship',
        'system_maintenance': 'low-activity windows for updates'
    }
};
```

## COST OPTIMIZATION PATTERNS
```php
// Pattern di ottimizzazione costi tipici e-commerce
const COST_OPTIMIZATION = {
    'operational_efficiency': {
        'pick_path_optimization': 'reduce warehouse travel time',
        'batch_processing': 'economies of scale in processing',
        'automation_opportunities': 'identify manual process bottlenecks'
    },
    'technology_costs': {
        'server_optimization': 'right-size infrastructure for usage patterns',
        'third_party_apis': 'optimize API calls to reduce costs',
        'storage_optimization': 'automatic cleanup of temporary files'
    },
    'staff_productivity': {
        'training_time': 'intuitive interfaces reduce training costs',
        'error_reduction': 'clear documentation reduces picking errors',
        'performance_tracking': 'identify training needs and bottlenecks'
    }
};
```

## CONTEXT ENRICHMENT RULES
```javascript
// Regole per arricchimento automatico context e-commerce
const ECOMMERCE_CONTEXT_ENRICHMENT = {
    'detect_business_model': (request) => {
        if (request.includes('B2B') || request.includes('aziend')) return 'b2b';
        if (request.includes('marketplace') || request.includes('seller')) return 'marketplace';
        if (request.includes('dropship')) return 'dropshipping';
        return 'b2c_standard';
    },
    
    'detect_volume_tier': (request) => {
        if (request.includes('enterprise') || request.includes('migliaia')) return 'enterprise';
        if (request.includes('crescita') || request.includes('scaling')) return 'growth';
        return 'standard';
    },
    
    'detect_operational_complexity': (request) => {
        let complexity = 'standard';
        if (request.includes('multi-magazzino') || request.includes('location')) complexity = 'multi_location';
        if (request.includes('integra') || request.includes('ERP') || request.includes('WMS')) complexity = 'integrated';
        if (request.includes('real-time') || request.includes('tempo reale')) complexity = 'real_time';
        return complexity;
    },
    
    'suggest_optimizations': (context) => {
        let suggestions = [];
        
        if (context.volume_tier === 'enterprise') {
            suggestions.push('async_processing', 'load_balancing', 'caching_strategy');
        }
        
        if (context.operational_complexity === 'multi_location') {
            suggestions.push('location_optimization', 'inventory_allocation', 'cross_dock_support');
        }
        
        if (context.business_model === 'b2b') {
            suggestions.push('bulk_processing', 'custom_workflows', 'approval_processes');
        }
        
        return suggestions;
    }
};
```

## SUCCESS METRICS
```php
// Metriche di successo specifiche e-commerce
const SUCCESS_METRICS = {
    'operational_kpis': {
        'picking_accuracy': 'target 99.5%+ accuracy',
        'pick_time_per_order': 'baseline measurement + improvement tracking',
        'order_cycle_time': 'from order to ship reduction',
        'staff_productivity': 'orders processed per hour per worker'
    },
    'technical_kpis': {
        'system_uptime': '99.9% availability during business hours',
        'pdf_generation_success_rate': '99%+ successful generations',
        'response_time': 'UI interactions < 3 seconds',
        'error_rate': 'technical errors < 0.1%'
    },
    'business_impact': {
        'cost_reduction': 'measurable reduction in operational costs',
        'error_reduction': 'fewer picking/shipping errors',
        'scalability_improvement': 'handle volume increases without proportional cost increase',
        'customer_satisfaction': 'faster order fulfillment'
    }
};
```