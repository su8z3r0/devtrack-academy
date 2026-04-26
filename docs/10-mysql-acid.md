# Area 10: Transazioni MySQL ACID

## Obiettivi di Apprendimento

- Comprendere ACID properties
- Gestire transazioni in Laravel
- Implementare locking ottimistico e pessimistico
- Gestire race conditions

## ACID Properties

| Property | Descrizione | Implementazione |
|----------|-------------|-----------------|
| **A**tomicità | Tutto o niente | Transactions |
| **C**onsistenza | Stato valido | Constraints, FK |
| **I**solazione | Transazioni indipendenti | Isolation Levels |
| **D**urabilità | Persistenza | Write-ahead log |

## Isolation Levels

```sql
-- READ UNCOMMITTED (pericoloso, dirty reads)
-- READ COMMITTED (default in molti DB)
-- REPEATABLE READ (default MySQL InnoDB)
-- SERIALIZABLE (più sicuro, più lento)

SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

## Laravel Transactions

```php
use Illuminate\Support\Facades\DB;

class EnrollmentService
{
    public function enroll(User $user, Course $course): Enrollment
    {
        return DB::transaction(function () use ($user, $course) {
            // Verifica posti disponibili con lock
            $course->refresh();

            if ($course->seats_available <= 0) {
                throw new NoSeatsAvailableException();
            }

            // Decrementa atomico
            $course->decrement('seats_available');

            // Crea enrollment
            $enrollment = Enrollment::create([
                'user_id' => $user->id,
                'course_id' => $course->id,
                'enrolled_at' => now()
            ]);

            // Notifica (può fallire, transaction no)
            dispatch(new SendEnrollmentNotification($enrollment));

            return $enrollment;
        }, attempts: 3); // Retry su deadlock
    }
}
```

## Locking

```php
// Pessimistic Lock
$course = Course::where('id', $id)
    ->lockForUpdate()
    ->first();

// Optimistic Lock
// migration: $table->integer('lock_version')->default(0);
$course->update([
    'seats_available' => $course->seats_available - 1,
    'lock_version' => $course->lock_version + 1
]);
// Fallisce se lock_version cambiato nel frattempo
```

## Esercizi Pratici

1. **Enrollment System**: Iscrizione con controllo posti
2. **Wallet Transfer**: Trasferimento credito tra utenti
3. **Inventory**: Gestione stock ecommerce
4. **Booking**: Prenotazione slot temporali
5. **Deadlock**: Simulare e risolvere deadlock

---

## Checklist Competenze

- [ ] Usare DB::transaction() per operazioni atomiche
- [ ] Implementare retry su deadlock
- [ ] Usare lockForUpdate() per pessimistic locking
- [ ] Implementare optimistic locking con version
- [ ] Comprendere isolation levels
- [ ] Gestire rollback manuale
- [ ] Debuggare transazioni con query log
