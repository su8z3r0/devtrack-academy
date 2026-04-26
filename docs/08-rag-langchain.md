# Area 08: RAG e LangChain

## Obiettivi di Apprendimento

- Comprendere Retrieval Augmented Generation
- Implementare pipeline RAG
- Usare LangChain per orchestrazione
- Gestire documenti e embedding

## Architettura RAG

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Documenti     │────▶│  Vector Store   │────▶│   Retrieval     │
│   (PDF, MD)     │     │  (ChromaDB)     │     │   (Similarity)  │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                          │
┌─────────────────┐     ┌─────────────────┐              │
│   Risposta      │◀────│      LLM        │◀─────────────┘
│  Generata       │     │  (GPT-4/etc)    │
└─────────────────┘     └─────────────────┘
```

## Pipeline Implementazione

```php
namespace App\Services\RAG;

class RAGPipeline
{
    public function __construct(
        private VectorStore $vectorStore,
        private Embeddings $embeddings,
        private LLMClient $llm
    ) {}

    public function query(string $question): string
    {
        // 1. Genera embedding della query
        $queryEmbedding = $this->embeddings->create($question);

        // 2. Recupera documenti rilevanti
        $context = $this->vectorStore->similaritySearch($queryEmbedding, k: 3);

        // 3. Costruisci prompt con contesto
        $prompt = $this->buildPrompt($question, $context);

        // 4. Genera risposta
        return $this->llm->complete($prompt);
    }

    private function buildPrompt(string $question, array $context): string
    {
        $contextText = collect($context)->map->content->join("\n\n");

        return <<<PROMPT
Basandoti sul seguente contesto, rispondi alla domanda.
Se non sai la risposta, dici "Non trovo informazioni rilevanti".

Contesto:
{$contextText}

Domanda: {$question}
Risposta:
PROMPT;
    }
}
```

## Indexing Documents

```php
class IndexDocumentation
{
    public function handle()
    {
        $files = Storage::files('docs');

        foreach ($files as $file) {
            $content = Storage::get($file);
            $chunks = $this->chunk($content, size: 500);

            foreach ($chunks as $chunk) {
                $embedding = $this->embeddings->create($chunk);
                $this->vectorStore->add([
                    'id' => uuid(),
                    'content' => $chunk,
                    'embedding' => $embedding,
                    'metadata' => ['source' => $file]
                ]);
            }
        }
    }
}
```

## Esercizi Pratici

1. **Document Loader**: Caricare e chunkare documenti
2. **Vector Search**: Implementare similarity search
3. **RAG Query**: Pipeline completa con LLM
4. **Chat with Docs**: Interfaccia chat con contesto
5. **Evaluation**: Valutare qualità risposte RAG

---

## Checklist Competenze

- [ ] Implementare document chunking
- [ ] Generare embeddings da testo
- [ ] Salvare vettori in ChromaDB
- [ ] Implementare similarity search
- [ ] Costruire pipeline RAG completa
- [ ] Ottimizzare prompt con contesto
- [ ] Valutare precisione retrieval
