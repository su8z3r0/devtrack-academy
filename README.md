# DevTrack Academy

Piattaforma di apprendimento interattiva per padroneggiare lo stack moderno full-stack, DevOps e AI Engineering.

## Tecnologie Utilizzate

| Area | Tecnologia |
|------|-----------|
| Backend | Laravel 11 |
| Frontend Components | Livewire 3 |
| Frontend SPA | Vue.js 3 + TypeScript |
| Styling | Tailwind CSS |
| Database | MySQL 8.0 |
| Cache/Queue | Redis |
| AI Integration | OpenAI SDK, LangChain |
| Container | Docker Compose |
| CI/CD | GitHub Actions |
| Testing | PHPUnit |

## Requisiti

- Docker Desktop
- Git
- (Opzionale) PHP 8.2+ e Composer per sviluppo locale
- (Opzionale) Node.js 20+ per sviluppo frontend

## Avvio Rapido

```bash
# Clona il repository
git clone <repo-url>
cd devtrack-academy

# Avvia con Docker Compose
docker-compose up -d

# Installa dipendenze PHP
docker-compose exec app composer install

# Copia env ed genera key
docker-compose exec app cp .env.example .env
docker-compose exec app php artisan key:generate

# Esegui migrazioni
docker-compose exec app php artisan migrate

# Installa dipendenze Node e compila asset
npm install
npm run dev
```

L'applicazione sarà disponibile su http://localhost:8000

## Componenti

| Componente | URL | Descrizione |
|-----------|-----|-------------|
| DevTrack Tracker | http://localhost:8000/ | Moduli formazione full-stack |
| English AI Coach | http://localhost:8000/english-coach/ | Allenamento inglese parlato |
| Terminal API | ws://localhost:8000/ws/ | Terminale interattivo Docker |
| English API | http://localhost:8000/api/ | Proxy OpenAI (Whisper + GPT) |

## English AI Coach

App separata per allenare ascolto e parlato in inglese:
- **Shadowing**: ripeti frasi e confronta la pronuncia
- **Role Play**: conversazioni simulate con AI
- **TTS**: sintesi vocale gratuita nel browser
- **Progressi**: salvati localmente in IndexedDB

Repository: [github.com/su8z3r0/english-ai-coach](https://github.com/su8z3r0/english-ai-coach)

## Struttura delle Area di Apprendimento

Il progetto è organizzato in 19 moduli di apprendimento:

1. **Docker Compose** - Containerizzazione e orchestrazione locale
2. **PHPUnit e TDD** - Testing guidato dal comportamento
3. **GitHub Actions CI/CD** - Pipeline di integrazione e deployment
4. **Livewire 3** - Componenti dinamici senza JS
5. **Tailwind CSS** - Styling utility-first
6. **Vue.js 3** - Interattività frontend
7. **Redis Cache e Queue** - Performance e background jobs
8. **RAG e LangChain** - Retrieval Augmented Generation
9. **AI in PHP con OpenAI SDK** - Integrazione IA nel backend
10. **Transazioni MySQL ACID** - Gestione dati robusta
11. **AWS S3 EC2 RDS** - Cloud infrastructure
12. **Symfony Basi** - Componenti fondamentali
13. **Embeddings e ChromaDB** - Vector database per AI
14. **MCP Tool Calling** - Model Context Protocol
15. **TypeScript Base** - Type safety frontend
16. **Laravel 11 Novità** - Features moderne del framework
17. **Prompt Engineering** - Ottimizzazione LLM
18. **Inglese Tecnico** - Lessico professionale
19. **Revisione Progetti GitHub** - Portfolio e code review

## Comandi Utili

```bash
# Test
docker-compose exec app php artisan test

# Queue worker
docker-compose exec app php artisan queue:work

# Tinker
docker-compose exec app php artisan tinker

# Logs
docker-compose logs -f app
```

## Licenza

Progetto personale di formazione.
