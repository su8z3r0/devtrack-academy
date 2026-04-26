# Area 15: TypeScript Base

## Obiettivi di Apprendimento

- Tipizzazione statica
- Interface e Type
- Generics
- Integration Vue/Laravel

## Configurazione

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "preserve",
    "sourceMap": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "skipLibCheck": true,
    "noEmit": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["resources/js/*"]
    }
  },
  "include": ["resources/js/**/*.ts", "resources/js/**/*.vue"]
}
```

## Types Core

```typescript
// Domain types
interface Skill {
  id: string;
  name: string;
  category: 'frontend' | 'backend' | 'devops' | 'ai';
  description: string;
  completed: boolean;
  progress: number;
  lessons: Lesson[];
}

interface Lesson {
  id: string;
  title: string;
  content: string;
  estimatedTime: number; // minutes
  completed: boolean;
  resources: Resource[];
}

interface Resource {
  type: 'video' | 'article' | 'exercise' | 'quiz';
  url: string;
  title: string;
}

// API Response types
type ApiResponse<T> = {
  data: T;
  meta?: {
    total: number;
    page: number;
    perPage: number;
  };
};

type ApiError = {
  message: string;
  errors?: Record<string, string[]>;
};
```

## Generics

```typescript
// Repository pattern
class Repository<T extends { id: string }> {
  private items: T[] = [];

  find(id: string): T | undefined {
    return this.items.find(item => item.id === id);
  }

  findWhere(predicate: (item: T) => boolean): T[] {
    return this.items.filter(predicate);
  }

  save(item: T): void {
    const index = this.items.findIndex(i => i.id === item.id);
    if (index >= 0) {
      this.items[index] = item;
    } else {
      this.items.push(item);
    }
  }
}

// Usage
const skillRepo = new Repository<Skill>();
const lessonRepo = new Repository<Lesson>();
```

## Vue 3 + TypeScript

```vue
<script setup lang="ts">
import { ref, computed } from 'vue';
import type { Skill, Lesson } from '@/types';

// Reactive with types
const skills = ref<Skill[]>([]);
const selectedSkill = ref<Skill | null>(null);
const loading = ref<boolean>(false);

// Computed with return type
const completedLessons = computed<number>(() => {
  return selectedSkill.value?.lessons.filter(l => l.completed).length ?? 0;
});

// Typed function
async function loadSkill(skillId: string): Promise<void> {
  loading.value = true;
  const response = await fetch(`/api/skills/${skillId}`);
  selectedSkill.value = await response.json() as Skill;
  loading.value = false;
}

// Event handler
defineEmits<{
  (e: 'skill-completed', skillId: string): void;
  (e: 'lesson-started', lessonId: string): void;
}>();
</script>
```

## Esercizi Pratici

1. **Type Definition**: Definire types per l'app
2. **Generic Function**: Funzioni riutilizzabili con generics
3. **API Client**: Client HTTP tipizzato
4. **Store Pinia**: Store con TypeScript
5. **Component Library**: Componenti tipizzati

---

## Checklist Competenze

- [ ] Configurare tsconfig.json
- [ ] Definire interface per entità
- [ ] Usare union types e literal types
- [ ] Implementare generics
- [ ] Tipizzare componenti Vue
- [ ] Creare type-safe API client
- [ ] Usare utility types (Partial, Required, etc.)
