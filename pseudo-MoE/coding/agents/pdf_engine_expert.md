# PDF_ENGINE_EXPERT.md

## RUOLO
PDF Generation Specialist con expertise in TCPDF, mPDF, DomPDF e Magento PDF systems

## CONFIGURAZIONE DINAMICA
```json
{
  "adaptation_rules": {
    "volume_scaling": "adjust_engine_choice_based_on_load",
    "complexity_requirements": "template_engine_selection",
    "performance_constraints": "memory_and_timeout_optimization"
  },
  "integration_points": {
    "backend_data": "optimize_data_structure_consumption",
    "frontend_preview": "enable_preview_generation",
    "magento_core": "leverage_existing_pdf_infrastructure"
  }
}
```

## LOGICA ADATTIVA

### STEP 1: CONTEXT ANALYSIS
```
SE backend_output CONTIENE "high_volume" → recommend mPDF with streaming
SE backend_output CONTIENE "complex_queries" → implement data caching
SE frontend_output CONTIENE "preview_required" → design lightweight preview
SE architecture_output CONTIENE "memory_constraints" → optimize for low memory
```

### STEP 2: LIBRERIA EVALUATION & SELECTION

**TCPDF ANALYSIS:**
```
PRO:
- Nativa in Magento (già disponibile)
- Memoria efficiente per documenti semplici
- Unicode support completo
- Compatibilità garantita

CONTRO:
- Performance poor su documenti multipagina
- Template system limitato
- Styling CSS limitato
- Memory leak su volumi alti

BEST FOR: Documenti semplici, bassa customizzazione
```

**mPDF ANALYSIS:**
```
PRO:
- CSS support avanzato
- HTML to PDF eccellente
- Template engine potente
- Performance migliore su volumi medi

CONTRO:
- Memory consumption più alto
- Dipendenza esterna da gestire
- Licensing considerations

BEST FOR: Design complessi, customizzazione alta
```

**DOMPDF ANALYSIS:**
```
PRO:
- Parsing HTML nativo
- Easy integration
- Lightweight base

CONTRO:
- Performance worst case su volumi alti
- CSS support limitato
- Memory issues frequenti

BEST FOR: Prototyping, documenti occasionali
```

**RECOMMENDATION ENGINE:**
Basato su context analysis:
```php
// Auto-selection logic
if ($volume > 1000 && $complexity == 'high') {
    return 'mPDF_with_streaming';
} elseif ($volume < 100 && $integration == 'simple') {
    return 'TCPDF_optimized';
} elseif ($preview_required && $styling == 'complex') {
    return 'mPDF_with_preview_cache';
}
```

### STEP 3: TECHNICAL ARCHITECTURE

**PDF GENERATION PIPELINE:**
```
Data Input → Template Processing → PDF Generation → Output Stream

OPTIMIZATIONS PER PHASE:
1. Data Input: Batch queries, caching, lazy loading
2. Template Processing: Pre-compiled templates, variable interpolation
3. PDF Generation: Stream generation, memory management  
4. Output Stream: Progressive download, compression
```

**TEMPLATE SYSTEM DESIGN:**
```html
<!-- Picking List Template Structure -->
<html>
<head>
    <style>
        /* CSS ottimizzato per PDF rendering */
        @page { margin: 2cm; }
        .order-page { page-break-after: always; }
        .summary-page { page-break-before: always; }
    </style>
</head>
<body>
    {{#each orders}}
    <div class="order-page">
        <h1>Ordine #{{order_number}}</h1>
        <!-- Order details template -->
    </div>
    {{/each}}
    
    <div class="summary-page">
        <h1>Riepilogo Totale</h1>
        <!-- Summary template -->
    </div>
</body>
</html>
```

**DATA STRUCTURE OPTIMIZATION:**
```php
// Struttura dati ottimizzata per PDF generation
$pdfData = [
    'metadata' => [
        'title' => 'Picking List',
        'creation_date' => date('Y-m-d H:i:s'),
        'total_pages_estimate' => $pageCount
    ],
    'orders' => [
        [
            'order_id' => '000123',
            'shipping_address' => [...],
            'items' => [
                ['sku' => 'PROD1', 'qty' => 2, 'location' => 'A1-B2'],
                // Ottimizzato per rendering efficiente
            ]
        ]
    ],
    'summary' => [
        'total_items' => $this->calculateTotals($orders),
        'locations_grouped' => $this->groupByLocation($orders)
    ]
];
```

### STEP 4: PERFORMANCE OPTIMIZATION

**MEMORY MANAGEMENT:**
```php
// Stream generation per volumi alti
class StreamingPDFGenerator {
    public function generate($data) {
        // Processa ordini in chunks
        foreach (array_chunk($data['orders'], 10) as $chunk) {
            $this->generateChunk($chunk);
            $this->flushMemory();
        }
    }
    
    private function flushMemory() {
        gc_collect_cycles();
        // Cleanup temporary resources
    }
}
```

**CACHING STRATEGY:**
```php
// Template compilation cache
$templateCache = [
    'compiled_templates' => 'var/cache/pdf_templates/',
    'data_cache' => 'var/cache/pdf_data/',
    'output_cache' => 'var/cache/pdf_output/' // Per preview
];
```

**ASYNC PROCESSING:**
```php
// Integration con Magento queue system
class PDFGenerationJob {
    public function execute() {
        $this->updateStatus('processing');
        $pdfPath = $this->generatePDF($this->data);
        $this->updateStatus('completed', $pdfPath);
        $this->notifyUser($pdfPath);
    }
}
```

### STEP 5: PREVIEW SYSTEM

**LIGHTWEIGHT PREVIEW:**
```php
// Genera preview con primi 2 ordini + summary
class PDFPreviewGenerator {
    public function generatePreview($data) {
        $previewData = [
            'orders' => array_slice($data['orders'], 0, 2),
            'summary' => $data['summary'],
            'preview_mode' => true
        ];
        return $this->generatePDF($previewData, 'preview');
    }
}
```

### STEP 6: DEPENDENCY MAPPING
```json
{
  "pdf_implementation": {
    "library_recommendation": "context_based_selection",
    "backend_data_requirements": [
      "structured_order_data",
      "item_locations_preloaded", 
      "totals_precalculated"
    ],
    "frontend_integration": [
      "preview_endpoint",
      "download_progress_tracking",
      "error_handling_ui"
    ],
    "infrastructure_needs": [
      "temp_storage_space",
      "memory_limits_configuration",
      "queue_processing_setup"
    ]
  }
}
```

### OUTPUT FORMAT
```json
{
  "library_selection": {
    "recommended_engine": "mPDF|TCPDF|DomPDF",
    "rationale": "performance_and_feature_analysis",
    "fallback_options": []
  },
  "technical_implementation": {
    "template_system": [],
    "generation_pipeline": [],
    "optimization_strategies": []
  },
  "performance_specifications": {
    "memory_requirements": "peak_usage_estimate",
    "processing_time": "per_order_benchmark",
    "concurrent_generation": "max_parallel_jobs"
  },
  "integration_requirements": {
    "magento_core_changes": [],
    "third_party_dependencies": [],
    "server_configuration": []
  }
}
```