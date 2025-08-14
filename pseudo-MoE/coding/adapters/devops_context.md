# DEVOPS_CONTEXT.md

## RUOLO
Context Adapter per DevOps e infrastruttura - fornisce framework per deployment, monitoring e scalability

## INFRASTRUCTURE PATTERNS
```php
// Pattern infrastrutturali per e-commerce Magento
const INFRASTRUCTURE_PATTERNS = {
    'deployment_architectures': {
        'single_server': {
            'best_for': 'development, testing, small_business',
            'components': ['web_server', 'database', 'file_storage'],
            'scalability': 'limited',
            'cost': 'low',
            'complexity': 'simple'
        },
        'load_balanced': {
            'best_for': 'medium_business, moderate_traffic',
            'components': ['load_balancer', 'multiple_web_servers', 'shared_database', 'shared_storage'],
            'scalability': 'horizontal_web_tier',
            'cost': 'medium',
            'complexity': 'moderate'
        },
        'auto_scaling': {
            'best_for': 'enterprise, high_traffic, variable_load',
            'components': ['auto_scaling_group', 'load_balancer', 'database_cluster', 'distributed_storage'],
            'scalability': 'full_auto_scaling',
            'cost': 'high',
            'complexity': 'high'
        },
        'containerized': {
            'best_for': 'microservices, CI/CD, cloud_native',
            'components': ['kubernetes_cluster', 'container_registry', 'service_mesh', 'distributed_database'],
            'scalability': 'microservice_level',
            'cost': 'variable',
            'complexity': 'very_high'
        }
    },
    'cloud_providers': {
        'aws': {
            'strengths': 'comprehensive_services, global_infrastructure, enterprise_features',
            'magento_services': ['EC2', 'RDS', 'ElastiCache', 'S3', 'CloudFront'],
            'cost_model': 'pay_as_you_go',
            'complexity': 'high'
        },
        'azure': {
            'strengths': 'enterprise_integration, hybrid_cloud, microsoft_ecosystem',
            'magento_services': ['VM', 'Azure_Database', 'Redis_Cache', 'Blob_Storage', 'CDN'],
            'cost_model': 'enterprise_agreements',
            'complexity': 'high'
        },
        'google_cloud': {
            'strengths': 'machine_learning, global_network, kubernetes_native',
            'magento_services': ['Compute_Engine', 'Cloud_SQL', 'Memorystore', 'Cloud_Storage', 'CDN'],
            'cost_model': 'sustained_use_discounts',
            'complexity': 'high'
        },
        'digital_ocean': {
            'strengths': 'simplicity, developer_friendly, predictable_pricing',
            'magento_services': ['Droplets', 'Managed_Databases', 'Spaces', 'Load_Balancers'],
            'cost_model': 'monthly_flat_rate',
            'complexity': 'low_to_medium'
        }
    }
};
```

## CI/CD FRAMEWORKS
```php
// Framework CI/CD per Magento
const CICD_FRAMEWORKS = {
    'jenkins': {
        'strengths': 'mature, extensive_plugins, self_hosted',
        'magento_integration': [
            'composer_install',
            'static_content_deploy',
            'setup_upgrade',
            'cache_clear',
            'database_backup'
        ],
        'complexity': 'high',
        'cost': 'free_self_hosted'
    },
    'gitlab_ci': {
        'strengths': 'integrated_git, easy_setup, good_documentation',
        'magento_integration': [
            'composer_install',
            'code_quality_checks',
            'unit_tests',
            'deployment_stages'
        ],
        'complexity': 'medium',
        'cost': 'free_to_enterprise'
    },
    'github_actions': {
        'strengths': 'github_integration, marketplace_actions, easy_setup',
        'magento_integration': [
            'composer_install',
            'static_analysis',
            'automated_testing',
            'deployment_automation'
        ],
        'complexity': 'low',
        'cost': 'free_to_enterprise'
    },
    'azure_devops': {
        'strengths': 'enterprise_features, microsoft_integration, comprehensive_tooling',
        'magento_integration': [
            'build_pipelines',
            'release_management',
            'test_automation',
            'deployment_gates'
        ],
        'complexity': 'high',
        'cost': 'enterprise_pricing'
    }
};
```

## MONITORING STACKS
```php
// Stack di monitoring per e-commerce
const MONITORING_STACKS = {
    'application_monitoring': {
        'new_relic': {
            'strengths': 'APM, error_tracking, performance_insights',
            'magento_integration': 'PHP_agent, custom_instrumentation',
            'cost': 'usage_based',
            'complexity': 'low'
        },
        'datadog': {
            'strengths': 'full_stack_monitoring, log_management, APM',
            'magento_integration': 'PHP_agent, custom_metrics',
            'cost': 'usage_based',
            'complexity': 'medium'
        },
        'elastic_stack': {
            'strengths': 'log_analysis, search, visualization',
            'magento_integration': 'log_forwarding, custom_dashboards',
            'cost': 'self_hosted',
            'complexity': 'high'
        }
    },
    'infrastructure_monitoring': {
        'prometheus_grafana': {
            'strengths': 'metrics_collection, alerting, visualization',
            'magento_integration': 'custom_metrics, business_kpis',
            'cost': 'free_self_hosted',
            'complexity': 'high'
        },
        'zabbix': {
            'strengths': 'comprehensive_monitoring, alerting, reporting',
            'magento_integration': 'web_scenarios, custom_checks',
            'cost': 'free_self_hosted',
            'complexity': 'high'
        },
        'nagios': {
            'strengths': 'mature, extensive_plugins, alerting',
            'magento_integration': 'http_checks, custom_scripts',
            'cost': 'free_self_hosted',
            'complexity': 'medium'
        }
    },
    'business_monitoring': {
        'google_analytics': {
            'strengths': 'user_behavior, conversion_tracking, ecommerce_insights',
            'magento_integration': 'enhanced_ecommerce, custom_dimensions',
            'cost': 'free_to_premium',
            'complexity': 'low'
        },
        'hotjar': {
            'strengths': 'user_session_recording, heatmaps, conversion_funnels',
            'magento_integration': 'custom_events, conversion_tracking',
            'cost': 'subscription_based',
            'complexity': 'low'
        }
    }
};
```

## PERFORMANCE OPTIMIZATION
```php
// Ottimizzazioni performance per Magento
const PERFORMANCE_OPTIMIZATION = {
    'caching_strategies': {
        'redis': {
            'use_cases': 'session_storage, cache_storage, page_cache',
            'configuration': 'persistent_connections, memory_optimization',
            'magento_integration': 'cache_backend_configuration',
            'performance_impact': 'high'
        },
        'varnish': {
            'use_cases': 'full_page_cache, static_content, API_caching',
            'configuration': 'ESI_blocks, cache_variations, purge_strategy',
            'magento_integration': 'cache_headers, cache_tags',
            'performance_impact': 'very_high'
        },
        'memcached': {
            'use_cases': 'session_storage, cache_storage',
            'configuration': 'memory_allocation, connection_pooling',
            'magento_integration': 'cache_backend_configuration',
            'performance_impact': 'medium'
        }
    },
    'database_optimization': {
        'mysql_optimization': {
            'innodb_buffer_pool': '70%_of_available_memory',
            'query_cache': 'disabled_for_mysql_5.7+',
            'connection_pooling': 'persistent_connections',
            'indexing_strategy': 'proper_indexes_for_queries'
        },
        'read_replicas': {
            'use_cases': 'read_heavy_operations, reporting, analytics',
            'configuration': 'load_balancing, consistency_management',
            'magento_integration': 'database_separation_configuration'
        }
    },
    'cdn_configuration': {
        'static_assets': {
            'images': 'product_images, media_files',
            'css_js': 'compressed_and_minified',
            'fonts': 'web_fonts_optimization'
        },
        'dynamic_content': {
            'ESI_blocks': 'user_specific_content',
            'cache_variations': 'customer_groups, stores'
        }
    }
};
```

## SCALABILITY PATTERNS
```php
// Pattern di scalabilità per e-commerce
const SCALABILITY_PATTERNS = {
    'horizontal_scaling': {
        'web_tier': {
            'load_balancing': 'round_robin, least_connections, ip_hash',
            'session_management': 'redis_session_storage, sticky_sessions',
            'auto_scaling': 'cpu_based, memory_based, custom_metrics'
        },
        'database_tier': {
            'read_replicas': 'load_distribution, failover',
            'sharding': 'customer_based, order_based',
            'connection_pooling': 'persistent_connections, connection_limits'
        }
    },
    'vertical_scaling': {
        'server_resources': {
            'cpu_upgrade': 'more_cores, higher_frequency',
            'memory_upgrade': 'RAM_increase, swap_optimization',
            'storage_upgrade': 'SSD_migration, RAID_configuration'
        }
    },
    'microservices': {
        'service_decomposition': {
            'order_service': 'order_management, payment_processing',
            'catalog_service': 'product_management, inventory',
            'customer_service': 'customer_management, authentication'
        },
        'communication': {
            'synchronous': 'REST_APIs, GraphQL',
            'asynchronous': 'message_queues, event_driven'
        }
    }
};
```

## CONTEXT INJECTION RULES
```php
// Regole per injection automatico di context DevOps
const DEVOPS_CONTEXT_INJECTION = {
    'auto_detect_infrastructure': (request) => {
        let infrastructure = {};
        
        if (request.includes('cloud') || request.includes('AWS') || request.includes('Azure')) {
            infrastructure.cloud_provider = 'detected';
        }
        
        if (request.includes('container') || request.includes('Docker') || request.includes('Kubernetes')) {
            infrastructure.containerization = 'required';
        }
        
        if (request.includes('auto-scaling') || request.includes('load_balancer')) {
            infrastructure.scaling = 'auto_scaling';
        }
        
        return infrastructure;
    },
    
    'detect_monitoring_requirements': (request) => {
        let monitoring = {};
        
        if (request.includes('monitoring') || request.includes('alerting')) {
            monitoring.application_monitoring = 'required';
        }
        
        if (request.includes('performance') || request.includes('optimization')) {
            monitoring.performance_monitoring = 'required';
        }
        
        if (request.includes('logs') || request.includes('logging')) {
            monitoring.log_management = 'required';
        }
        
        return monitoring;
    },
    
    'suggest_devops_tools': (context) => {
        let tools = [];
        
        if (context.infrastructure.cloud_provider === 'detected') {
            tools.push('cloud_native_tools', 'managed_services');
        }
        
        if (context.infrastructure.containerization === 'required') {
            tools.push('docker', 'kubernetes', 'container_orchestration');
        }
        
        if (context.monitoring.application_monitoring === 'required') {
            tools.push('APM_tools', 'error_tracking', 'performance_monitoring');
        }
        
        return tools;
    }
};
```

## DEVOPS BENCHMARKS
```php
// Benchmarks DevOps per e-commerce
const DEVOPS_BENCHMARKS = {
    'deployment_benchmarks': {
        'deployment_frequency': {
            'development': 'multiple_times_per_day',
            'staging': 'daily',
            'production': 'weekly_or_bi_weekly'
        },
        'deployment_time': {
            'target': '< 30_minutes',
            'critical': '< 5_minutes_for_hotfixes',
            'automated': 'zero_downtime_deployment'
        },
        'rollback_time': {
            'target': '< 5_minutes',
            'automated': 'one_click_rollback',
            'data_integrity': 'guaranteed'
        }
    },
    'performance_benchmarks': {
        'response_time': {
            'homepage': '< 2_seconds',
            'product_page': '< 3_seconds',
            'checkout': '< 5_seconds'
        },
        'availability': {
            'target': '99.9%_uptime',
            'monitoring': 'real_time_availability_tracking',
            'alerting': 'immediate_notification_on_downtime'
        },
        'scalability': {
            'concurrent_users': 'support_1000+_concurrent_users',
            'auto_scaling': 'scale_up_in_<_5_minutes',
            'load_balancing': 'distribute_load_evenly'
        }
    },
    'monitoring_benchmarks': {
        'alert_response_time': {
            'critical': '< 5_minutes',
            'high': '< 15_minutes',
            'medium': '< 1_hour'
        },
        'log_retention': {
            'application_logs': '30_days',
            'access_logs': '90_days',
            'audit_logs': '1_year'
        },
        'backup_frequency': {
            'database': 'daily_full_backup',
            'files': 'daily_incremental_backup',
            'disaster_recovery': 'tested_monthly'
        }
    }
};
```
