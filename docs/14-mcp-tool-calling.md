# Area 14: MCP Tool Calling

## Obiettivi di Apprendimento

- Comprendere Model Context Protocol (MCP)
- Implementare tool server
- Integrare tool con LLM
- Gestire tool execution

## Cos'è MCP

MCP è un protocollo aperto per connettere AI assistants a dati e tool esterni. Consente agli LLM di:
- Accedere a dati esterni (file, database, API)
- Eseguire azioni (calcoli, operazioni)
- Interagire con sistemi esterni

## Architettura

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│  MCP Server │────▶│    Tools    │
│   (AI)      │◀────│             │◀────│  (Function) │
└─────────────┘     └─────────────┘     └─────────────┘
```

## Implementazione Server MCP

```php
namespace App\MCP;

class SkillsMCPServer
{
    private $tools = [];

    public function __construct()
    {
        $this->registerTools();
    }

    private function registerTools(): void
    {
        // Tool: cerca skill
        $this->tools['search_skills'] = [
            'description' => 'Cerca skill per nome o categoria',
            'parameters' => [
                'type' => 'object',
                'properties' => [
                    'query' => [
                        'type' => 'string',
                        'description' => 'Termine di ricerca'
                    ],
                    'category' => [
                        'type' => 'string',
                        'enum' => ['frontend', 'backend', 'devops', 'ai']
                    ]
                ],
                'required' => ['query']
            ],
            'handler' => [$this, 'searchSkills']
        ];

        // Tool: ottieni progresso utente
        $this->tools['get_progress'] = [
            'description' => 'Ottieni progresso di un utente',
            'parameters' => [
                'type' => 'object',
                'properties' => [
                    'user_id' => ['type' => 'integer']
                ],
                'required' => ['user_id']
            ],
            'handler' => [$this, 'getProgress']
        ];
    }

    public function handleRequest(array $request): array
    {
        $toolName = $request['tool'] ?? null;
        $params = $request['parameters'] ?? [];

        if (!isset($this->tools[$toolName])) {
            return ['error' => 'Tool not found'];
        }

        $tool = $this->tools[$toolName];
        $result = call_user_func($tool['handler'], $params);

        return [
            'tool' => $toolName,
            'result' => $result
        ];
    }

    public function getToolsList(): array
    {
        return collect($this->tools)
            ->map(fn ($tool, $name) => [
                'name' => $name,
                'description' => $tool['description'],
                'parameters' => $tool['parameters']
            ])
            ->values()
            ->toArray();
    }

    private function searchSkills(array $params): array
    {
        $query = Skill::query();

        if (isset($params['category'])) {
            $query->where('category', $params['category']);
        }

        return $query->where('name', 'like', "%{$params['query']}%")
            ->limit(5)
            ->get()
            ->toArray();
    }

    private function getProgress(array $params): array
    {
        return Progress::where('user_id', $params['user_id'])
            ->with('skill')
            ->get()
            ->toArray();
    }
}
```

## Integration con OpenAI

```php
class MCPToolCaller
{
    public function __construct(
        private AIService $ai,
        private SkillsMCPServer $mcpServer
    ) {}

    public function chat(string $message): string
    {
        $tools = $this->mcpServer->getToolsList();

        $response = $this->ai->chat([
            ['role' => 'user', 'content' => $message]
        ], $tools);

        // Se l'AI vuole chiamare un tool
        if ($response->toolCalls) {
            $toolCall = $response->toolCalls[0];
            $result = $this->mcpServer->handleRequest([
                'tool' => $toolCall->name,
                'parameters' => json_decode($toolCall->arguments, true)
            ]);

            // Richiama AI con il risultato
            return $this->ai->chat([
                ['role' => 'user', 'content' => $message],
                ['role' => 'assistant', 'tool_calls' => [$toolCall]],
                ['role' => 'tool', 'content' => json_encode($result)]
            ]);
        }

        return $response->content;
    }
}
```

## Esercizi Pratici

1. **Tool Server**: Creare server MCP base
2. **Search Tool**: Tool ricerca skill
3. **Calculator Tool**: Tool calcolo/espressioni
4. **API Tool**: Tool chiamata API esterna
5. **Multi-tool**: Chain di tool calls

---

## Checklist Competenze

- [ ] Comprendere protocollo MCP
- [ ] Creare MCP server in PHP
- [ ] Definire schema tool con parameters
- [ ] Implementare tool handlers
- [ ] Integrare con OpenAI function calling
- [ ] Gestire tool call chain
- [ ] Documentare tool disponibili
