# PDF_CONTEXT.md

## RUOLO
Context Adapter specializzato per PDF generation - fornisce knowledge specifico PDF per ottimizzare le raccomandazioni

## PDF LIBRARY DECISION MATRIX
```javascript
// Decision matrix automatica basata su requirements detection
const PDF_LIBRARY_SELECTOR = {
    'decision_factors': {
        'volume': {
            'low': '< 50 documents/day',
            'medium': '50-500 documents/day', 
            'high': '> 500 documents/day'
        },
        'complexity': {
            'simple': 'text + basic tables',
            'medium': 'CSS styling + images',
            'complex': 'advanced layouts + charts'
        },
        'performance': {
            'standard': '< 30 seconds generation',
            'fast': '< 10 seconds generation',
            'critical': '< 5 seconds generation'
        }
    },
    'recommendations': {
        'TCPDF': {
            'best_for': ['low_volume', 'simple_complexity', 'magento_native'],
            'avoid_if': ['high_volume', 'complex_styling', 'performance_critical'],
            'memory_profile': 'low_baseline_high_peak',
            'magento_integration': 'native_available'
        },
        'mPDF': {
            'best_for': ['medium_volume', 'complex_styling', 'html_templates'],
            'avoid_if': ['memory_constrained', 'very_high_volume'],
            'memory_profile': 'medium_consistent',
            'magento_integration': 'composer_install_required'
        },
        'DomPDF': {
            'best_for': ['prototyping', 'simple_html', 'quick_setup'],
            'avoid_if': ['production_use', 'high_volume', 'complex_layouts'],
            'memory_profile': 'unpredictable',
            'magento_integration': 'external_dependency'
        }
    }
};
```

## PDF OPTIMIZATION PATTERNS
```php
// Pattern di ottimizzazione context-aware
const OPTIMIZATION_PATTERNS = {
    'memory_optimization': {
        'chunked_processing': {
            'when': 'high_volume OR large_datasets',
            'implementation': 'process orders in batches of 10-20',
            'benefits': 'prevents memory exhaustion'
        },
        'streaming_generation': {
            'when': 'very_large_documents OR server_constraints',
            'implementation': 'progressive PDF writing to disk',
            'benefits': 'constant memory usage'
        },
        'garbage_collection': {
            'when': 'always_recommended',
            'implementation': 'explicit gc_collect_cycles() after chunks',
            'benefits': 'memory cleanup between generations'
        }
    },
    'performance_optimization': {
        'template_caching': {
            'when': 'repeated_similar_documents',
            'implementation': 'pre-compile templates with placeholders',
            'benefits': 'faster generation time'
        },
        'data_preprocessing': {
            'when': 'complex_calculations_required',
            'implementation': 'calculate totals/summaries before PDF generation',
            'benefits': 'cleaner templates + faster rendering'
        },
        'async_generation': {
            'when': 'user_experience_priority',
            'implementation': 'queue-based processing with status updates',
            'benefits': 'non-blocking UI'
        }
    }
};
```

## TEMPLATE DESIGN PATTERNS
```css
/* CSS patterns ottimizzati per PDF rendering */
const PDF_CSS_PATTERNS = {
    'layout_patterns': {
        'page_breaks': {
            'force_break': 'page-break-after: always;',
            'avoid_break': 'page-break-inside: avoid;',
            'conditional_break': 'page-break-before: auto;'
        },
        'print_optimization': {
            'margins': '@page { margin: 2cm 1cm; }',
            'font_sizing': 'use pt units, avoid px',
            'color_optimization': 'avoid pure black (#000) use #333'
        }
    },
    'responsive_pdf': {
        'table_handling': 'max-width: 100%; table-layout: fixed;',
        'image_scaling': 'max-width: 100%; height: auto;',
        'text_wrapping': 'word-wrap: break-word;'
    }
};
```

## MAGENTO PDF INTEGRATION POINTS
```php
// Integration con il sistema PDF esistente di Magento
const MAGENTO_PDF_INTEGRATION = {
    'existing_infrastructure': {
        'abstract_pdf': 'Magento\\Sales\\Model\\Order\\Pdf\\AbstractPdf',
        'pdf_config': 'Magento\\Sales\\Model\\Order\\Pdf\\Config',
        'template_system': 'uses PHP templates, not HTML',
        'customization_points': ['templates override', 'renderer customization']
    },
    'extension_strategies': {
        'extend_existing': {
            'when': 'similar to invoices/shipments',
            'approach': 'extend AbstractPdf class',
            'benefits': 'leverage existing infrastructure'
        },
        'standalone_implementation': {
            'when': 'completely different requirements',
            'approach': 'independent PDF service',
            'benefits': 'full control over generation process'
        },
        'hybrid_approach': {
            'when': 'best_of_both_worlds',
            'approach': 'use Magento config + external library',
            'benefits': 'configuration flexibility + advanced features'
        }
    }
};
```

## DATA STRUCTURE OPTIMIZATION
```php
// Strutture dati ottimizzate per PDF generation
const PDF_DATA_PATTERNS = {
    'order_data_structure': {
        'flat_structure': {
            'when': 'simple_templates',
            'example': [
                'order_number' => '000123',
                'customer_name' => 'John Doe',
                'items_flat' => 'item1, item2, item3'
            ],
            'benefits': 'fastest template rendering'
        },
        'nested_structure': {
            'when': 'complex_layouts',
            'example': [
                'order' => ['number' => '000123', 'customer' => [...]],
                'items' => [['sku' => 'A', 'qty' => 2], [...]]
            ],
            'benefits': 'flexible template logic'
        },
        'pre_calculated': {
            'when': 'performance_critical',
            'example': [
                'totals_by_location' => ['A1' => 50, 'B2' => 30],
                'summary_text' => 'pre-formatted strings'
            ],
            'benefits': 'minimal template processing'
        }
    }
};
```

## ERROR HANDLING PATTERNS
```php
// Error handling specifico per PDF generation
const PDF_ERROR_PATTERNS = {
    'common_failures': {
        'memory_exhaustion': {
            'detection': 'Fatal error: Allowed memory size',
            'recovery': 'reduce batch size + implement chunking',
            'prevention': 'memory monitoring + limits'
        },
        'timeout_errors': {
            'detection': 'Maximum execution time exceeded',
            'recovery': 'implement async processing',
            'prevention': 'set_time_limit() + progress tracking'
        },
        'template_errors': {
            'detection': 'template parsing failures',
            'recovery': 'fallback to simplified template',
            'prevention': 'template validation + unit tests'
        }
    },
    'graceful_degradation': {
        'partial_generation': 'generate available orders, report failures',
        'simplified_fallback': 'switch to basic template on complex failures',
        'user_notification': 'clear error messages + retry options'
    }
};
```

## CONTEXT INJECTION RULES
```javascript
// Regole per injection automatico di context PDF
const PDF_CONTEXT_INJECTION = {
    'auto_detect_requirements': (request) => {
        let requirements = {};
        
        // Volume detection
        if (request.includes('tutti gli ordini') || request.includes('batch')) {
            requirements.volume = 'high';
        }
        
        // Complexity detection  
        if (request.includes('design') || request.includes('layout') || request.includes('styling')) {
            requirements.complexity = 'complex';
        }
        
        // Performance detection
        if (request.includes('veloce') || request.includes('real-time') || request.includes('immediato')) {
            requirements.performance = 'critical';
        }
        
        return requirements;
    },
    
    'recommend_library': (requirements) => {
        if (requirements.volume === 'high' && requirements.complexity === 'complex') {
            return 'mPDF_with_optimization';
        }
        if (requirements.performance === 'critical') {
            return 'TCPDF_with_caching';
        }
        return 'context_based_decision';
    },
    
    'suggest_optimizations': (requirements) => {
        let optimizations = [];
        
        if (requirements.volume === 'high') {
            optimizations.push('chunked_processing', 'async_generation');
        }
        
        if (requirements.performance === 'critical') {
            optimizations.push('template_caching', 'data_preprocessing');
        }
        
        return optimizations;
    }
};
```

## TESTING STRATEGIES
```php
// Testing patterns specifici per PDF
const PDF_TESTING_PATTERNS = {
    'unit_testing': {
        'data_preparation': 'test data structure generation',
        'template_rendering': 'test template compilation', 
        'output_validation': 'test PDF structure integrity'
    },
    'integration_testing': {
        'end_to_end_generation': 'full workflow testing',
        'performance_testing': 'load testing with realistic data',
        'memory_testing': 'memory leak detection'
    },
    'visual_testing': {
        'pdf_comparison': 'compare generated vs expected PDFs',
        'layout_validation': 'automated layout verification',
        'cross_browser_pdf_viewing': 'test PDF rendering in different viewers'
    }
};
```