# Area 06: Vue.js 3

## Obiettivi di Apprendimento

- Composition API vs Options API
- Reactive state management
- Component composition
- Integration con Laravel

## Struttura Componenti

```
resources/js/
├── components/           # Componenti riutilizzabili
│   ├── CodeEditor.vue
│   ├── MarkdownPreview.vue
│   └── SkillChart.vue
├── composables/          # Logic riutilizzabile
│   ├── useAI.ts
│   └── useProgress.ts
├── stores/              # Pinia state management
│   └── skillStore.ts
├── views/               # Page-level components
│   ├── Playground.vue
│   └── Dashboard.vue
└── app.ts              # Entry point
```

## Composition API Pattern

```vue
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useSkillStore } from '@/stores/skillStore'

// Reactive state
const loading = ref(false)
const skills = ref([])

// Store
const store = useSkillStore()

// Computed
const completedSkills = computed(() =>
  skills.value.filter(s => s.completed)
)

// Methods
async function fetchSkills() {
  loading.value = true
  skills.value = await store.fetchSkills()
  loading.value = false
}

// Lifecycle
onMounted(fetchSkills)
</script>

<template>
  <div v-if="loading">Loading...</div>
  <ul v-else>
    <li v-for="skill in skills" :key="skill.id">
      {{ skill.name }}
    </li>
  </ul>
</template>
```

## Integration Laravel

```php
// routes/web.php
Route::get('/playground/{lesson}', [LessonController::class, 'playground']);

// Blade template con Vue
@extends('layouts.app')

@section('content')
  <div id="playground" data-lesson-id="{{ $lesson->id }}"></div>
@endsection

@push('scripts')
  <script type="module">
    import { createApp } from 'vue'
    import Playground from './views/Playground.vue'

    const el = document.getElementById('playground')
    createApp(Playground, {
      lessonId: el.dataset.lessonId
    }).mount(el)
  </script>
@endpush
```

## Esercizi Pratici

1. **Todo List**: CRUD completo con Composition API
2. **AI Chat**: Componente chat con streaming response
3. **Code Editor**: Editor con syntax highlighting
4. **Progress Chart**: Grafico progressi con Chart.js
5. **Drag & Drop**: Riordinamento skill con DnD

---

## Checklist Competenze

- [ ] Scrivere componente con <script setup>
- [ ] Usare ref() e reactive() correttamente
- [ ] Creare composable personalizzato
- [ ] Implementare Pinia store
- [ ] Usare computed e watchers
- [ ] Integrare Vue in applicazione Laravel
- [ ] Implementare lifecycle hooks
