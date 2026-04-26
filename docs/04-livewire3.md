# Area 04: Livewire 3

## Obiettivi di Apprendimento

- Creare componenti reactive senza JavaScript
- Gestire stato e form
- Implementare polling e lazy loading
- Usare wire transitions

## Componenti del Progetto

| Componente | Descrizione | Features |
|-------------|-------------|----------|
| `SkillProgress` | Progress bar skill | Reactive updates |
| `LessonList` | Lista lezioni filtrabile | Search, sort, pagination |
| `NoteTaker` | Editor note markdown | Auto-save, preview |
| `CodePlayground` | Esercitazioni codice | Live preview |

## Pattern: Full Page Component

```php
// routes/web.php
Route::get('/dashboard', Dashboard::class)->name('dashboard');

// app/Livewire/Dashboard.php
class Dashboard extends Component
{
    public $skills = [];

    public function mount()
    {
        $this->skills = Skill::with('progress')->get();
    }

    public function render()
    {
        return view('livewire.dashboard');
    }
}
```

## Reactive Forms

```php
class LessonForm extends Component
{
    #[Validate('required|min:3')]
    public $title = '';

    #[Validate('required')]
    public $content = '';

    public function save()
    {
        $this->validate();
        Lesson::create($this->only(['title', 'content']));
        $this->reset();
        $this->dispatch('lesson-created');
    }
}
```

## Esercizi Pratici

1. **CRUD Component**: Form con validazione live
2. **Real-time Search**: Ricerca con debounce
3. **Infinite Scroll**: Caricamento pagine scroll
4. **Polling**: Aggiornamento automatico dati
5. **Nested Components**: Componenti padre-figlio

---

## Checklist Competenze

- [ ] Creare componente full-page
- [ ] Implementare reactive forms con validation
- [ ] Usare wire:loading per stati di caricamento
- [ ] Implementare polling per dati live
- [ ] Usare dispatch per eventi tra componenti
- [ ] Configurare wire transitions
- [ ] Implementare lazy loading
