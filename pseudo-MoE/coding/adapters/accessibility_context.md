# ACCESSIBILITY_CONTEXT.md

## RUOLO
Context Adapter per accessibilità e inclusive design - fornisce framework WCAG e best practices per tutti gli esperti

## WCAG COMPLIANCE FRAMEWORKS
```php
// Framework di compliance per accessibilità
const WCAG_FRAMEWORKS = {
    'wcag_2.1': {
        'level_a': {
            'scope': 'Basic accessibility requirements',
            'requirements': [
                'non_text_content_alt_text',
                'audio_video_alternatives',
                'adaptable_content',
                'distinguishable_content',
                'keyboard_accessible',
                'enough_time',
                'seizures_physical_reactions',
                'navigable',
                'input_modalities',
                'readable',
                'predictable',
                'input_assistance',
                'compatible'
            ],
            'magento_implementation': [
                'image_alt_text',
                'form_labels',
                'keyboard_navigation',
                'color_contrast',
                'semantic_html'
            ]
        },
        'level_aa': {
            'scope': 'Enhanced accessibility (most common standard)',
            'additional_requirements': [
                'live_audio_captions',
                'audio_description',
                'visual_presentation',
                'images_of_text',
                'contrast_minimum',
                'resize_text',
                'images_of_text_no_exception',
                'keyboard_no_exception',
                'no_timing',
                'interruptions',
                're_authentication',
                'three_flashes',
                'page_titled',
                'focus_order',
                'link_purpose',
                'multiple_ways',
                'headings_labels',
                'focus_visible',
                'language_of_page',
                'language_of_parts',
                'on_input',
                'error_identification',
                'labels_instructions',
                'error_suggestion',
                'error_prevention_legal',
                'help',
                'parsing',
                'name_role_value'
            ],
            'magento_implementation': [
                'WCAG_AA_compliance',
                'screen_reader_support',
                'keyboard_navigation_complete',
                'color_contrast_4.5_1',
                'form_validation_accessible'
            ]
        },
        'level_aaa': {
            'scope': 'Maximum accessibility (highest standard)',
            'additional_requirements': [
                'sign_language',
                'extended_audio_description',
                'media_alternative',
                'visual_presentation_enhanced',
                'contrast_enhanced',
                'low_background_audio',
                'visual_presentation_enhanced',
                'images_of_text_no_exception',
                'keyboard_no_exception',
                'no_timing',
                'interruptions',
                're_authentication',
                'three_flashes',
                'page_titled',
                'focus_order',
                'link_purpose',
                'multiple_ways',
                'headings_labels',
                'focus_visible',
                'language_of_page',
                'language_of_parts',
                'on_input',
                'error_identification',
                'error_suggestion',
                'error_prevention_all',
                'help',
                'parsing',
                'name_role_value'
            ],
            'magento_implementation': [
                'WCAG_AAA_compliance',
                'maximum_accessibility',
                'comprehensive_screen_reader_support',
                'advanced_keyboard_navigation',
                'enhanced_color_contrast'
            ]
        }
    }
};
```

## LEGAL COMPLIANCE REQUIREMENTS
```php
// Requisiti legali per accessibilità
const LEGAL_COMPLIANCE = {
    'european_accessibility_act': {
        'scope': 'EU regulation for digital accessibility',
        'deadline': {
            'public_sector': '2025',
            'private_sector': '2030'
        },
        'requirements': [
            'WCAG_2.1_AA_compliance',
            'accessibility_statement',
            'feedback_mechanism',
            'compliance_monitoring'
        ],
        'magento_impact': [
            'admin_interface_accessibility',
            'customer_interface_accessibility',
            'mobile_accessibility',
            'document_accessibility'
        ]
    },
    'americans_with_disabilities_act': {
        'scope': 'US regulation for accessibility',
        'requirements': [
            'effective_communication',
            'reasonable_modifications',
            'auxiliary_aids_services'
        ],
        'magento_impact': [
            'website_accessibility',
            'mobile_app_accessibility',
            'customer_service_accessibility'
        ]
    },
    'section_508': {
        'scope': 'US federal government accessibility',
        'requirements': [
            'WCAG_2.1_AA_compliance',
            'technical_standards',
            'functional_performance_criteria'
        ],
        'magento_impact': [
            'government_contract_compliance',
            'federal_agency_websites'
        ]
    },
    'legge_stanca': {
        'scope': 'Italian accessibility law',
        'requirements': [
            'WCAG_2.1_AA_compliance',
            'accessibility_statement',
            'compliance_verification'
        ],
        'magento_impact': [
            'italian_public_sector',
            'italian_private_sector_contracts'
        ]
    }
};
```

## ACCESSIBILITY PATTERNS
```php
// Pattern di accessibilità per Magento
const ACCESSIBILITY_PATTERNS = {
    'semantic_html': {
        'structure': {
            'headings': 'Proper heading hierarchy (H1-H6)',
            'landmarks': 'Main, nav, section, article, aside',
            'lists': 'Ordered and unordered lists',
            'tables': 'Proper table headers and data cells'
        },
        'magento_implementation': [
            'template_semantic_structure',
            'admin_interface_landmarks',
            'product_listing_tables',
            'navigation_semantic_markup'
        ]
    },
    'keyboard_navigation': {
        'requirements': {
            'tab_order': 'Logical tab order through all interactive elements',
            'skip_links': 'Skip to main content and navigation',
            'focus_indicators': 'Visible focus indicators for all elements',
            'keyboard_shortcuts': 'Keyboard shortcuts for power users'
        },
        'magento_implementation': [
            'admin_keyboard_navigation',
            'customer_keyboard_navigation',
            'modal_dialog_keyboard_trap',
            'dropdown_keyboard_support'
        ]
    },
    'screen_reader_support': {
        'aria_attributes': {
            'aria_label': 'Descriptive labels for elements',
            'aria_describedby': 'Additional descriptions',
            'aria_live': 'Dynamic content announcements',
            'aria_expanded': 'Expandable/collapsible content',
            'aria_selected': 'Selection state indication'
        },
        'magento_implementation': [
            'admin_aria_attributes',
            'customer_aria_attributes',
            'dynamic_content_announcements',
            'form_validation_announcements'
        ]
    },
    'visual_accessibility': {
        'color_contrast': {
            'normal_text': '4.5:1 contrast ratio (AA)',
            'large_text': '3:1 contrast ratio (AA)',
            'enhanced_text': '7:1 contrast ratio (AAA)',
            'ui_components': '3:1 contrast ratio (AA)'
        },
        'text_scaling': {
            'zoom_support': '200% zoom without horizontal scrolling',
            'text_resizing': 'Text resizable up to 200%',
            'line_spacing': '1.5 line spacing option'
        },
        'magento_implementation': [
            'color_contrast_compliance',
            'responsive_text_scaling',
            'high_contrast_mode_support',
            'customizable_font_sizes'
        ]
    }
};
```

## TESTING FRAMEWORKS
```php
// Framework per testing accessibilità
const ACCESSIBILITY_TESTING = {
    'automated_testing': {
        'axe_core': {
            'scope': 'Automated accessibility testing',
            'rules': [
                'color_contrast',
                'document_title',
                'form_field_multiple_labels',
                'heading_order',
                'image_alt',
                'label',
                'link_name',
                'list',
                'listitem',
                'page_has_heading_one'
            ],
            'magento_integration': 'CI_CD_pipeline_integration'
        },
        'lighthouse': {
            'scope': 'Google accessibility audits',
            'metrics': [
                'accessibility_score',
                'best_practices',
                'performance',
                'SEO'
            ],
            'magento_integration': 'Automated_auditing'
        },
        'pa11y': {
            'scope': 'Command line accessibility testing',
            'features': [
                'multiple_standards_support',
                'CI_integration',
                'detailed_reporting'
            ],
            'magento_integration': 'Automated_testing_pipeline'
        }
    },
    'manual_testing': {
        'keyboard_testing': {
            'requirements': [
                'all_interactive_elements_reachable',
                'logical_tab_order',
                'visible_focus_indicators',
                'no_keyboard_traps'
            ],
            'tools': 'Keyboard_only_navigation'
        },
        'screen_reader_testing': {
            'screen_readers': [
                'nvda': 'Windows NVDA',
                'jaws': 'Windows JAWS',
                'voiceover': 'macOS VoiceOver',
                'narrator': 'Windows Narrator'
            ],
            'testing_scenarios': [
                'navigation_testing',
                'form_interaction',
                'content_reading',
                'dynamic_content'
            ]
        },
        'visual_testing': {
            'color_contrast': 'Contrast ratio testing tools',
            'text_scaling': 'Zoom testing at 200%',
            'high_contrast': 'High contrast mode testing',
            'color_blindness': 'Color blindness simulation'
        }
    }
};
```

## INCLUSIVE DESIGN PRINCIPLES
```php
// Principi di inclusive design
const INCLUSIVE_DESIGN = {
    'universal_design': {
        'principles': [
            'equitable_use': 'Design useful to people with diverse abilities',
            'flexibility_in_use': 'Accommodate wide range of preferences',
            'simple_intuitive': 'Easy to understand regardless of experience',
            'perceptible_information': 'Communicate necessary information effectively',
            'tolerance_for_error': 'Minimize hazards and adverse consequences',
            'low_physical_effort': 'Efficient and comfortable to use',
            'size_space_approach': 'Appropriate size and space for approach'
        ],
        'magento_application': [
            'customer_interface_design',
            'admin_interface_design',
            'mobile_experience_design',
            'checkout_process_design'
        ]
    },
    'user_experience': {
        'cognitive_accessibility': {
            'clear_navigation': 'Simple and predictable navigation',
            'consistent_interface': 'Consistent design patterns',
            'error_prevention': 'Prevent errors and provide clear feedback',
            'help_support': 'Contextual help and support'
        },
        'motor_accessibility': {
            'large_target_areas': 'Sufficiently large click targets',
            'gesture_alternatives': 'Alternative to complex gestures',
            'timing_adjustments': 'Adjustable time limits',
            'input_flexibility': 'Multiple input methods'
        },
        'sensory_accessibility': {
            'visual_alternatives': 'Text alternatives for visual content',
            'audio_alternatives': 'Captions and transcripts for audio',
            'tactile_feedback': 'Haptic feedback where appropriate'
        }
    }
};
```

## CONTEXT INJECTION RULES
```php
// Regole per injection automatico di context accessibilità
const ACCESSIBILITY_CONTEXT_INJECTION = {
    'auto_detect_compliance': (request) => {
        let compliance = {};
        
        if (request.includes('WCAG') || request.includes('accessibility')) {
            compliance.wcag_required = true;
        }
        
        if (request.includes('EU') || request.includes('European')) {
            compliance.eaa_required = true;
        }
        
        if (request.includes('ADA') || request.includes('Section 508')) {
            compliance.us_required = true;
        }
        
        if (request.includes('disabilità') || request.includes('inclusive')) {
            compliance.inclusive_design = true;
        }
        
        return compliance;
    },
    
    'detect_accessibility_level': (request) => {
        let level = 'AA'; // Default level
        
        if (request.includes('WCAG AAA') || request.includes('maximum')) {
            level = 'AAA';
        } else if (request.includes('WCAG A') || request.includes('basic')) {
            level = 'A';
        }
        
        return level;
    },
    
    'suggest_accessibility_measures': (context) => {
        let measures = [];
        
        if (context.compliance.wcag_required) {
            measures.push('semantic_html', 'keyboard_navigation', 'screen_reader_support');
        }
        
        if (context.compliance.eaa_required) {
            measures.push('WCAG_2.1_AA_compliance', 'accessibility_statement', 'feedback_mechanism');
        }
        
        if (context.compliance.inclusive_design) {
            measures.push('universal_design_principles', 'cognitive_accessibility', 'motor_accessibility');
        }
        
        return measures;
    }
};
```

## ACCESSIBILITY BENCHMARKS
```php
// Benchmarks di accessibilità per e-commerce
const ACCESSIBILITY_BENCHMARKS = {
    'compliance_benchmarks': {
        'wcag_aa_compliance': {
            'target': '100%_WCAG_2.1_AA_compliance',
            'testing': 'Automated_and_manual_testing',
            'documentation': 'Accessibility_statement_and_reports'
        },
        'screen_reader_compatibility': {
            'target': '100%_screen_reader_compatibility',
            'testing': 'Multiple_screen_reader_testing',
            'scenarios': 'Navigation, forms, dynamic_content'
        },
        'keyboard_navigation': {
            'target': '100%_keyboard_accessibility',
            'testing': 'Keyboard_only_navigation',
            'requirements': 'No_mouse_required_functionality'
        }
    },
    'user_experience_benchmarks': {
        'cognitive_accessibility': {
            'navigation_simplicity': '3_clicks_max_to_any_content',
            'error_prevention': 'Clear_error_messages_and_help',
            'consistency': 'Consistent_interface_patterns'
        },
        'visual_accessibility': {
            'color_contrast': '4.5:1_minimum_contrast_ratio',
            'text_scaling': '200%_zoom_without_horizontal_scroll',
            'focus_visibility': 'Clear_focus_indicators_on_all_elements'
        },
        'motor_accessibility': {
            'target_size': '44px_minimum_touch_targets',
            'gesture_alternatives': 'Keyboard_alternatives_for_all_gestures',
            'timing_adjustments': 'Adjustable_time_limits_for_all_actions'
        }
    },
    'testing_benchmarks': {
        'automated_testing': {
            'coverage': '100%_automated_accessibility_testing',
            'frequency': 'Every_build_and_deployment',
            'tools': 'Axe_core, Lighthouse, Pa11y'
        },
        'manual_testing': {
            'screen_reader_testing': 'Monthly_comprehensive_testing',
            'keyboard_testing': 'Weekly_keyboard_navigation_testing',
            'user_testing': 'Quarterly_user_testing_with_disabilities'
        },
        'compliance_auditing': {
            'frequency': 'Annual_third_party_accessibility_audit',
            'scope': 'Full_website_accessibility_evaluation',
            'documentation': 'Detailed_audit_report_and_remediation_plan'
        }
    }
};
```
