# Repository di regole per AI

Qui trovate una collezione delle regole che ho scritto nel tempo. Non tutte sono un "buon esempio", ma le ho comunque mantenute per tracciare l'evoluzione o recuperare alcune parti che funzionavano.

## Formato dei file

I documenti sono in formato Mark Down, ma alcuni possono prsentare l'estensione `.mdc`: sono dei comuni file .md che presentano un front matter in YAML con dei metadati per Cursor. Basta quindi ignorare l'intestazione e sono perfettamente digeribili da qualsiasi moello AI.

## Regole principali

Le regole più recenti e ottimizzate, o che hanno dato i migliori risultati sono:

1. sviluppo-setup.mdc: è un set di regole per l'inizializzazione di un flusso di lavoro, è focalizzato sullo sviluppo Magento, quindi ha l'obiettivo di fare un setup iniziale per un modulo, impostando le regole AI generali e il context iniziale.
2. rules_ai.mdc: è il set di regole generali per il progetto (nel caso specifico, NEW-GEN) e richiama parti del flusso di lavoro presente in sviluppo-setup.mdc
3. context_dump.mdc: sono le istruzioni per la generazione/aggiornamento del documemto di context al termine di una sessione di lavoro, con lo scopo di trasferire nel documento tutte le informazioni utili presenti nella finestra di contesto dell'AI
4. pulizia/*: set di regole per la pulizia del codice al termine delle sesisoni di sviluppo, con checklist delle operazioni da svolgere