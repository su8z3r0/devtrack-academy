# Area 02: PHPUnit e TDD

## Obiettivi di Apprendimento

- Scrivere test unitari e di integrazione
- Applicare il ciclo Red-Green-Refactor
- Mockare dipendenze esterne
- Ottenere coverage significativo

## Struttura dei Test

```
tests/
├── Feature/              # Test di integrazione
│   ├── Http/
│   ├── Console/
│   └── Integration/
├── Unit/                 # Test unitari
│   ├── Services/
│   ├── Repositories/
│   └── Models/
├── TestCase.php         # Base class
└── CreatesApplication.php
```

## Ciclo TDD

```
1. RED   → Scrivi test che fallisce
2. GREEN → Implementa codice minimo
3. REFACTOR → Migliora codice, test rimane verde
```

## Pattern: Arrange-Act-Assert

```php
public function test_user_can_complete_lesson()
{
    // ARRANGE
    $user = User::factory()->create();
    $lesson = Lesson::factory()->create();

    // ACT
    $result = $user->complete($lesson);

    // ASSERT
    $this->assertTrue($result);
    $this->assertDatabaseHas('completions', [
        'user_id' => $user->id,
        'lesson_id' => $lesson->id
    ]);
}
```

## Mocking

```php
// Mock di dependency injection
$this->mock(AIService::class, function ($mock) {
    $mock->shouldReceive('generateResponse')
         ->once()
         ->andReturn('Risposta di test');
});

// Mock di facade
Queue::fake();
Mail::fake();
Event::fake();
```

## Esercizi Pratici

1. **Model Test**: Testare relazioni e scopes
2. **Controller Test**: Testare endpoints HTTP
3. **Service Test**: Testare logica di business
4. **Mock External**: Testare con API esterne mockate
5. **TDD Feature**: Sviluppare feature completa con TDD

---

## Checklist Competenze

- [ ] Configurare PHPUnit.xml
- [ ] Scrivere test unitari con Mock
- [ ] Scrivere test di integrazione HTTP
- [ ] Testare database con assertDatabaseHas
- [ ] Implementare TDD per una feature
- [ ] Raggiungere 80%+ coverage
- [ ] Configurare test paralleli con Parallel
