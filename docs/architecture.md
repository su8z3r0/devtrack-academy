# Architettura del Progetto

## Visione d'Insieme

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │   Browser   │  │  Livewire   │  │   Vue SPA   │              │
│  │             │  │ Components  │  │  (Playground)│             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘              │
└─────────┼────────────────┼────────────────┼──────────────────┘
          │                │                │
          └────────────────┴────────────────┘
                           │
                    ┌──────▼──────┐
                    │    Nginx    │
                    └──────┬──────┘
                           │
┌──────────────────────────┼──────────────────────────────────────┐
│                    LARAVEL BACKEND                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │   Routes    │  │ Controllers │  │   Models    │              │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘              │
│         │                │                │                       │
│  ┌──────▼────────────────▼────────────────▼──────┐              │
│  │           Services / Business Logic            │              │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐        │              │
│  │  │   AI    │ │  Cache  │ │  Queue  │        │              │
│  │  │ Service │ │ Service │ │ Service │        │              │
│  │  └────┬────┘ └────┬────┘ └────┬────┘        │              │
│  └───────┼───────────┼───────────┼─────────────┘              │
└──────────┼───────────┼───────────┼────────────────────────────────┘
           │           │           │
    ┌──────▼────┐ ┌────▼────┐ ┌───▼────────┐
    │   MySQL   │ │  Redis  │ │   ChromaDB   │
    │  (Data)   │ │ (Cache) │ │  (Vectors)   │
    └───────────┘ └─────────┘ └──────────────┘
           │                              │
           └──────────────┬─────────────────┘
                          │
                   ┌──────▼──────┐
                   │   OpenAI    │
                   │     API     │
                   └─────────────┘
```

## Moduli Principali

### 1. Learning Management System

```
┌─────────────────────────────────────────┐
│           Skill Module                  │
├─────────────────────────────────────────┤
│  - 19 aree di apprendimento             │
│  - Progress tracking                    │
│  - Achievement system                   │
│  - Certificate generation               │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│           Lesson Module                 │
├─────────────────────────────────────────┤
│  - Markdown content                     │
│  - Video embeds                         │
│  - Code exercises                       │
│  - Quiz interattivi                     │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│           Playground Module             │
├─────────────────────────────────────────┤
│  - Code editor (Vue.js)                 │
│  - Live preview                         │
│  - Sandbox execution                    │
│  - AI feedback                          │
└─────────────────────────────────────────┘
```

### 2. AI Tutor System

```
┌─────────────────────────────────────────┐
│           RAG Pipeline                  │
├─────────────────────────────────────────┤
│  Document Indexer                       │
│    ↓                                    │
│  Chunking & Embeddings                  │
│    ↓                                    │
│  ChromaDB Storage                       │
│    ↓                                    │
│  Similarity Search                      │
│    ↓                                    │
│  Context + Prompt → LLM                 │
│    ↓                                    │
│  Response                               │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│           MCP Server                    │
├─────────────────────────────────────────┤
│  - search_skills                        │
│  - get_user_progress                    │
│  - complete_lesson                      │
│  - query_documentation                  │
└─────────────────────────────────────────┘
```

### 3. Real-time Features

```
Client           Redis             Server
  │                 │                 │
  │── subscribe ───▶│                 │
  │                 │                 │
  │                 │◀── publish ─────│
  │◀── broadcast ───┤                 │
  │                 │                 │
```

## Database Schema

```sql
-- Core Tables
tables:
  users:
    - id
    - name
    - email
    - password
    - preferences (json)
    - timestamps

  skills:
    - id
    - name
    - category (enum)
    - description
    - icon
    - order
    - timestamps

  lessons:
    - id
    - skill_id (fk)
    - title
    - slug
    - content (markdown)
    - estimated_time (int)
    - order
    - timestamps

  user_progress:
    - id
    - user_id (fk)
    - lesson_id (fk)
    - status (started|completed)
    - started_at
    - completed_at
    - notes (text)

  achievements:
    - id
    - user_id (fk)
    - type
    - title
    - earned_at

  ai_conversations:
    - id
    - user_id (fk)
    - messages (json)
    - context (json)
    - created_at
```

## API Endpoints

```
GET    /api/skills                    # Lista skills
GET    /api/skills/{id}               # Dettaglio skill
GET    /api/skills/{id}/lessons       # Lezioni della skill

GET    /api/lessons/{id}              # Dettaglio lezione
POST   /api/lessons/{id}/complete     # Completa lezione

GET    /api/user/progress             # Progresso utente
GET    /api/user/achievements         # Achievement sbloccati

POST   /api/ai/ask                    # Chiedi al tutor
POST   /api/ai/stream                 # Streaming response

POST   /api/playground/run            # Esegui codice
POST   /api/playground/validate       # Valida esercizio
```

## Flussi Utente

### Flow: Completa Lezione

```
Utente
  │
  ▼
Visualizza Lezione
  │
  ▼
Legge Contenuto
  │
  ▼
Esercitazione (opzionale)
  │
  ▼
Clicca "Completa"
  │
  ▼
┌─────────────────────────────────────┐
│  Backend:                          │
│  1. Valida esercizio (se presente) │
│  2. Crea record progress           │
│  3. Calcola achievement           │
│  4. Dispatch eventi               │
│  5. Invalida cache               │
└─────────────────────────────────────┘
  │
  ▼
Aggiorna UI (Livewire event)
  │
  ▼
Notifica Achievement (se sbloccato)
```

### Flow: AI Tutor

```
Utente
  │
  ▼
Scrivi Domanda
  │
  ▼
┌─────────────────────────────────────┐
│  1. Genera embedding query          │
│  2. Search ChromaDB (top 3)       │
│  3. Build context                   │
│  4. Call OpenAI with context      │
│  5. Stream response               │
└─────────────────────────────────────┘
  │
  ▼
Visualizza Risposta
  │
  ▼
Salva Conversazione
```

## Sicurezza

```
┌─────────────────────────────────────────┐
│         Security Layers                 │
├─────────────────────────────────────────┤
│  1. HTTPS/TLS                         │
│  2. CSRF Protection                   │
│  3. Input Validation (FormRequest)      │
│  4. SQL Injection (Eloquent/Params)     │
│  5. XSS Protection (Blade escaping)   │
│  6. Rate Limiting                       │
│  7. Content Security Policy           │
└─────────────────────────────────────────┘
```

## Performance

```
┌─────────────────────────────────────────┐
│         Optimization                    │
├─────────────────────────────────────────┤
│  Caching:                               │
│    - Response Cache (Redis)             │
│    - Query Cache                         │
│    - View Cache                          │
│                                         │
│  Queue:                                 │
│    - AI operations                       │
│    - Email sending                       │
│    - Report generation                   │
│                                         │
│  Database:                              │
│    - Indexes                            │
│    - Eager loading                       │
│    - Query optimization                  │
└─────────────────────────────────────────┘
```

## Deployment

```
Development                    Production
    │                              │
    ▼                              ▼
┌──────────┐              ┌──────────────┐
│  Local   │              │   AWS EC2    │
│ Docker   │──────────────│   Nginx      │
│ Redis    │   Git Push   │   PHP-FPM    │
│ MySQL    │────────────▶ │   RDS        │
│ ChromaDB │              │   ElastiCache│
│          │              │   S3         │
└──────────┘              └──────────────┘
```
