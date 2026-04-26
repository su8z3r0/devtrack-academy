# Area 16: Laravel 11 Novità

## Obiettivi di Apprendimento

- Esplorare nuove feature Laravel 11
- Struttura semplificata
- Nuovo sistema config
- Health routing

## Novità Chiave

### Struttura Semplificata

```
Laravel 11:
├── app/
├── bootstrap/
├── config/          # Solo file necessari
├── database/
├── public/
├── resources/
├── routes/
│   └── web.php      # Default minimal
├── storage/
└── tests/
```

File rimossi di default:
- `config/cors.php` → in bootstrap/app.php
- `config/sanctum.php` → on-demand
- `config/view.php` → on-demand

### Bootstrap/Application

```php
// bootstrap/app.php - Nuovo file unificato
use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',           // Health check endpoint
    )
    ->withMiddleware(function (Middleware $middleware) {
        $middleware->web([
            \App\Http\Middleware\CustomWebMiddleware::class,
        ]);
    })
    ->withExceptions(function (Exceptions $exceptions) {
        // Gestione eccezioni
    })
    ->create();
```

### Configurazione On-Demand

```php
// Invece di modificare config/view.php:
// bootstrap/app.php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(...)
    ->withProviders([
        \App\Providers\AppServiceProvider::class,
    ])
    ->create()
    ->useConfigPath(base_path('config')); // Custom path
```

### Model Casts Semplificati

```php
class User extends Model
{
    // Nuovo modo - PHP 8.2+ syntax
    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
            'settings' => 'encrypted:array',
        ];
    }
}
```

### Health Endpoint

```php
// bootstrap/app.php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    health: '/up',  // Disponibile automaticamente
)

// Custom health check
// bootstrap/app.php
use Illuminate\Support\Facades\Route;

Route::get('/health', function () {
    return response()->json([
        'status' => 'ok',
        'database' => DB::check() ? 'connected' : 'error',
        'cache' => Cache::check() ? 'connected' : 'error',
    ]);
});
```

### Limite Rate Limiting Default

```php
// bootstrap/app.php
->withMiddleware(function (Middleware $middleware) {
    $middleware->throttleApi();
})
```

## Esercizi Pratici

1. **Migration**: Upgrade app a Laravel 11
2. **Health Check**: Implementare custom health endpoint
3. **Config On-Demand**: Aggiungere config personalizzato
4. **Middleware**: Configurazione nuova sintassi
5. **Casts**: Migrazione al nuovo sistema casts

---

## Checklist Competenze

- [ ] Creare progetto Laravel 11
- [ ] Usare nuovo bootstrap/app.php
- [ ] Configurare routing con health endpoint
- [ ] Implementare on-demand config
- [ ] Usare nuovo sistema casts
- [ ] Configurare middleware con nuova sintassi
- [ ] Implementare custom exceptions handling
