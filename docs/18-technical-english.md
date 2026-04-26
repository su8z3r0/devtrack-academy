# Area 18: Inglese Tecnico

## Obiettivi di Apprendimento

- Comprendere documentazione tecnica
- Scrivere codice e commenti in inglese
- Comunicare efficacemente in team internazionali
- Prepararsi per colloqui in inglese

## Glossario Tecnico Essenziale

### Development

| Termine | Significato | Esempio |
|---------|-------------|---------|
| implement | implementare | "We need to implement this feature" |
| refactor | ristrutturare codice | "Let's refactor this method" |
| debug | individuare errori | "I'm debugging an issue" |
| deploy | pubblicare/rilasciare | "The new version will deploy today" |
| deprecated | obsoleto | "This function is deprecated" |
| deprecated | da evitare in futuro | "Use the new API instead" |

### Architecture

```
Scalability - capacità di scalare
Resilience - resistenza ai failure
Latency - tempo di risposta
Throughput - quantità di richieste gestite
Bottleneck - collo di bottiglia
Single Point of Failure - punto singolo di fallimento
```

### Code Review

```
LGTM - Looks Good To Me (approvato)
Nit - piccolo appunto non bloccante
PTAL - Please Take A Look (richiesta revisione)
WIP - Work In Progress
RFC - Request For Comments
```

## Commenti e Documentazione

### Good Comments

```php
// Calculate the discount based on user tier
// Business rule: Premium users get 20%, Standard 10%
public function calculateDiscount(User $user, float $amount): float
{
    $rate = match($user->tier) {
        'premium' => 0.20,
        'standard' => 0.10,
        default => 0.0,
    };

    return $amount * $rate;
}
```

### Commit Messages

```
feat: add Redis cache for user progress

- Implement cache layer in ProgressService
- Add cache invalidation on lesson completion
- Include tests for cache hit/miss scenarios

Fixes #123
```

## Risposte Comuni

### In Code Review

```
"Good catch!" - Bella osservazione!
"Addressed in commit abc123" - Risolto nel commit
"I'll refactor this in a follow-up PR" - Ristrutturerò in un altro PR
"Out of scope for this PR" - Fuori scope
"Let's table this for now" - Rimandiamo a dopo
```

### In Daily Standup

```
"Yesterday I worked on..."
"Today I'm planning to..."
"I'm blocked by..."
"I need help with..."
"No blockers"
```

## Esercizi Pratici

1. **Documentation**: Scrivere README in inglese
2. **Code Comments**: Commentare codice in inglese
3. **Code Review**: Fare review in inglese
4. **Issue Writing**: Scrivere bug report/feature request
5. **Presentation**: Presentare feature in inglese

---

## Checklist Competenze

- [ ] Scrivere commenti in inglese
- [ ] Redigere README tecnico
- [ ] Partecipare a code review in inglese
- [ ] Scrivere commit message standard
- [ ] Comunicare in standup meeting
- [ ] Scrivere issue e PR description
- [ ] Presentare lavoro in inglese
