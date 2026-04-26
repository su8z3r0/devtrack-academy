# Area 09: AI in PHP con OpenAI SDK

## Obiettivi di Apprendimento

- Integrare API OpenAI in PHP
- Gestire chat completions
- Implementare streaming response
- Usare function calling

## Setup

```bash
composer require openai-php/client
```

```php
// config/services.php
'openai' => [
    'api_key' => env('OPENAI_API_KEY'),
    'organization' => env('OPENAI_ORG_ID'),
],
```

## Chat Completion

```php
use OpenAI\Laravel\Facades\OpenAI;

class AIService
{
    public function ask(string $prompt): string
    {
        $response = OpenAI::chat()->create([
            'model' => 'gpt-4',
            'messages' => [
                ['role' => 'system', 'content' => 'Sei un tutor tecnico.'],
                ['role' => 'user', 'content' => $prompt]
            ],
            'temperature' => 0.7,
            'max_tokens' => 1000
        ]);

        return $response->choices[0]->message->content;
    }
}
```

## Streaming Response

```php
public function stream(string $prompt): Generator
{
    $stream = OpenAI::chat()->createStreamed([
        'model' => 'gpt-4',
        'messages' => [['role' => 'user', 'content' => $prompt]]
    ]);

    foreach ($stream as $response) {
        yield $response->choices[0]->delta->content ?? '';
    }
}

// In controller
public function ask(Request $request)
{
    return response()-&gt;stream(function () use ($request) {
        foreach ($this-&gt;ai-&gt;stream($request-&gt;prompt) as $chunk) {
            echo "data: " . json_encode(['text' =&gt; $chunk]) . "\n\n";
            ob_flush();
            flush();
        }
    }, 200, [
        'Content-Type' =&gt; 'text/event-stream',
        'Cache-Control' =&gt; 'no-cache'
    ]);
}
```

## Function Calling

```php
$response = OpenAI::chat()-&gt;create([
    'model' =&gt; 'gpt-4',
    'messages' =&gt; [['role' =&gt; 'user', 'content' =&gt; $prompt]],
    'tools' =&gt; [
        [
            'type' =&gt; 'function',
            'function' =&gt; [
                'name' =&gt; 'search_skills',
                'description' =&gt; 'Cerca skill per nome',
                'parameters' =&gt; [
                    'type' =&gt; 'object',
                    'properties' =&gt; [
                        'query' =&gt; ['type' =&gt; 'string']
                    ],
                    'required' =&gt; ['query']
                ]
            ]
        ]
    ]
]);
```

## Esercizi Pratici

1. **Tutor AI**: Risposte a domande sugli argomenti
2. **Code Review**: Analisi codice caricato
3. **Summary**: Riepilogo lezioni
4. **Quiz Generator**: Generazione domande quiz
5. **Streaming Chat**: Chat in tempo reale

---

## Checklist Competenze

- [ ] Configurare OpenAI SDK
- [ ] Implementare chat completion
- [ ] Gestire streaming response
- [ ] Usare function calling
- [ ] Implementare retry logic
- [ ] Gestire rate limiting API
- [ ] Salvare conversation history
