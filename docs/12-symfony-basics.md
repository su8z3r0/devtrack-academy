# Area 12: Symfony Basi

## Obiettivi di Apprendimento

- Comprendere componenti Symfony
- Usare Dependency Injection
- Implementare Event Dispatcher
- Validazione e Serializer

## Componenti Utilizzati in Laravel

| Componente | Uso in Laravel |
|------------|----------------|
| Console | Artisan commands |
| HTTP Foundation | Request/Response |
| Routing | Router |
| Event Dispatcher | Events |
| Dependency Injection | Container |
| Validator | Validation |
| Serializer | Eloquent casts |

## Dependency Injection

```php
use Symfony\Component\DependencyInjection\ContainerBuilder;

$container = new ContainerBuilder();

// Registrazione servizio
$container->register('ai.service', AIService::class)
    ->addArgument('%openai.api_key%');

// Uso
$aiService = $container->get('ai.service');
```

## Event Dispatcher

```php
use Symfony\Component\EventDispatcher\EventDispatcher;
use Symfony\Contracts\EventDispatcher\Event;

class LessonCompletedEvent extends Event
{
    public const NAME = 'lesson.completed';

    public function __construct(public Lesson $lesson) {}
}

// Dispatch
$dispatcher = new EventDispatcher();
$dispatcher->dispatch(new LessonCompletedEvent($lesson), LessonCompletedEvent::NAME);

// Listen
$dispatcher->addListener(LessonCompletedEvent::NAME, function ($event) {
    // Logica
});
```

## Validator

```php
use Symfony\Component\Validator\Validation;
use Symfony\Component\Validator\Constraints as Assert;

$validator = Validation::createValidator();

$constraints = new Assert\Collection([
    'email' => [
        new Assert\NotBlank(),
        new Assert\Email()
    ],
    'password' => [
        new Assert\NotBlank(),
        new Assert\Length(['min' => 8]),
        new Assert\Regex('/^(?=.*[A-Z]).+$/')
    ]
]);

$violations = $validator->validate($input, $constraints);
```

## Esercizi Pratici

1. **DI Container**: Configurare servizi manualmente
2. **Event System**: Sistema eventi custom
3. **Validation**: Validatore standalone
4. **Serializer**: DTO serialization
5. **Command**: Console command custom

---

## Checklist Competenze

- [ ] Configurare DI container Symfony
- [ ] Implementare event dispatcher
- [ ] Usare validator component
- [ ] Serializzare oggetti con serializer
- [ ] Creare console command
- [ ] Comprendere service container
- [ ] Implementare event subscribers
