# Area 05: Tailwind CSS

## Obiettivi di Apprendimento

- Padronanza delle utility classes
- Responsive design con breakpoints
- Customizzazione tema
- Component patterns con @apply vs componenti

## Configurazione

```js
// tailwind.config.js
module.exports = {
  content: [
    "./resources/**/*.blade.php",
    "./resources/**/*.js",
    "./app/Livewire/**/*.php"
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          500: '#3b82f6',
          900: '#1e3a8a',
        }
      }
    }
  }
}
```

## Component Pattern

```html
<!-- Card Component -->
<div class="bg-white rounded-lg shadow-md p-6 
            hover:shadow-lg transition-shadow duration-200
            border border-gray-200">
  <h3 class="text-lg font-semibold text-gray-900 mb-2">
    {{ $title }}
  </h3>
  <p class="text-gray-600">{{ $description }}</p>
</div>
```

## Breakpoints

| Breakpoint | Width | Usage |
|------------|-------|-------|
| sm | 640px | Mobile landscape |
| md | 768px | Tablet |
| lg | 1024px | Laptop |
| xl | 1280px | Desktop |

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  <!-- Responsive grid -->
</div>
```

## Esercizi Pratici

1. **Dashboard Layout**: Grid responsive con sidebar
2. **Form Styling**: Form accessibile e bello
3. **Animation**: Hover effects e transitions
4. **Dark Mode**: Implementare tema scuro
5. **Custom Plugin**: Creare plugin Tailwind

---

## Checklist Competenze

- [ ] Configurare tailwind.config.js
- [ ] Usare tutti i breakpoint responsive
- [ ] Implementare dark mode
- [ ] Creare utilities custom
- [ ] Ottimizzare con purge
- [ ] Usare @layer per componenti
- [ ] Implementare variabili CSS
