# Area 13: Embeddings e ChromaDB

## Obiettivi di Apprendimento

- Generare embeddings da testo
- Memorizzare vettori in ChromaDB
- Eseguire similarity search
- Gestire collection e metadata

## Cos'è un Embedding

Vettore numerico che rappresenta semanticamente un testo:

```
"Docker Compose" → [0.023, -0.145, 0.892, ...] (1536 dimensioni)
"Container setup" → [0.031, -0.132, 0.885, ...] (simile!)
```

## Implementazione

```php
namespace App\Services;

use OpenAI\Laravel\Facades\OpenAI;

class EmbeddingService
{
    public function generate(string $text): array
    {
        $response = OpenAI::embeddings()->create([
            'model' => 'text-embedding-3-small',
            'input' => $text
        ]);

        return $response->embeddings[0]->embedding;
    }

    public function batch(array $texts): array
    {
        $response = OpenAI::embeddings()->create([
            'model' => 'text-embedding-3-small',
            'input' => $texts
        ]);

        return collect($response->embeddings)
            ->map(fn ($e) => $e->embedding)
            ->toArray();
    }
}
```

## ChromaDB Integration

```php
class ChromaService
{
    private $client;

    public function __construct()
    {
        $this->client = new \Client([
            'base_uri' => 'http://chromadb:8000'
        ]);
    }

    public function addDocument(string $collection, array $data): void
    {
        $this->client->post('/api/v1/collections/' . $collection . '/add', [
            'json' => [
                'ids' => [$data['id']],
                'embeddings' => [$data['embedding']],
                'documents' => [$data['content']],
                'metadatas' => [$data['metadata'] ?? []]
            ]
        ]);
    }

    public function query(string $collection, array $embedding, int $n = 5): array
    {
        $response = $this->client->post('/api/v1/collections/' . $collection . '/query', [
            'json' => [
                'query_embeddings' => [$embedding],
                'n_results' => $n
            ]
        ]);

        return json_decode($response->getBody(), true);
    }
}
```

## Document Chunking

```php
class DocumentChunker
{
    public function chunk(string $text, int $size = 500, int $overlap = 50): array
    {
        $chunks = [];
        $start = 0;

        while ($start < strlen($text)) {
            $chunk = substr($text, $start, $size);
            $chunks[] = $chunk;
            $start += ($size - $overlap);
        }

        return $chunks;
    }

    public function chunkByParagraph(string $text, int $maxSize = 1000): array
    {
        $paragraphs = preg_split('/\n\s*\n/', $text);
        $chunks = [];
        $current = '';

        foreach ($paragraphs as $paragraph) {
            if (strlen($current) + strlen($paragraph) > $maxSize) {
                $chunks[] = $current;
                $current = $paragraph;
            } else {
                $current .= "\n\n" . $paragraph;
            }
        }

        if ($current) {
            $chunks[] = $current;
        }

        return $chunks;
    }
}
```

## Esercizi Pratici

1. **Generate Embeddings**: Creare embeddings da documenti
2. **ChromaDB Setup**: Configurare e popolare database
3. **Similarity Search**: Ricerca semantica
4. **Document Indexing**: Pipeline indexing completa
5. **Hybrid Search**: Combinare keyword + semantic search

---

## Checklist Competenze

- [ ] Generare embeddings con OpenAI
- [ ] Configurare ChromaDB con Docker
- [ ] Creare collection e aggiungere documenti
- [ ] Implementare similarity search
- [ ] Usare metadata per filtraggio
- [ ] Implementare document chunking
- [ ] Ottimizzare dimensioni embedding
