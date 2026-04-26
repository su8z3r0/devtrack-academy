# Area 07: Redis Cache e Queue

## Obiettivi di Apprendimento

- Utilizzare Redis come cache driver
- Implementare code per job asincroni
- Gestire rate limiting
- Utilizzare Laravel Echo per real-time

## Configurazione

```env
REDIS_HOST=cache
REDIS_PORT=6379
REDIS_PASSWORD=null

CACHE_DRIVER=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
```

## Cache Patterns

```php
// Cache forever con tags
$skills = Cache::tags(['skills'])->remember('all_skills', function () {
    return Skill::with('lessons')->get();
});

// Cache con tempo
$progress = Cache::remember("user_progress_{$userId}", 3600, function () use ($userId) {
    return Progress::forUser($userId)->get();
});

// Invalidazione
Cache::tags(['skills'])->flush();
Cache::forget("user_progress_{$userId}");
```

## Queue Jobs

```php
// Genera riepilogo AI
class GenerateSummary implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable;

    public function handle(AIService $ai)
    {
        $summary = $ai->summarize($this->lesson->content);
        $this->lesson->update(['summary' => $summary]);
    }
}

// Dispatch
GenerateSummary::dispatch($lesson)->delay(now()->addMinutes(5));

// On specific queue
GenerateSummary::dispatch($lesson)->onQueue('ai-processing');
```

## Workers

```bash
# Worker di base
php artisan queue:work

# Specific queue
php artisan queue:work --queue=ai-processing

# Con retry
php artisan queue:work --tries=3 --backoff=30
```

## Esercizi Pratici

1. **Cache Response**: Cache risposte API
2. **Tagged Cache**: Cache invalidazione selettiva
3. **Queue Job**: Processamento AI in background
4. **Rate Limiting**: Limitare chiamate API
5. **Broadcasting**: Notifiche real-time con Redis

---

## Checklist Competenze

- [ ] Configurare Redis come cache/queue/session
- [ ] Implementare cache con tags
- [ ] Creare e dispatchare Job
- [ ] Configurare worker con supervisord
- [ ] Implementare rate limiting
- [ ] Usare cache per query complesse
- [ ] Configurare retry e dead letter queue
