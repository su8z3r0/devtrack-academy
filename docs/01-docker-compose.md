# Area 01: Docker Compose

## Obiettivi di Apprendimento

- Comprendere l'architettura container
- Configurare un ambiente di sviluppo completo
- Gestire multi-container con Docker Compose
- Ottimizzare build e volumi

## Configurazione del Progetto

### File Structure

```
├── docker-compose.yml          # Orchestrazione principale
├── docker/
│   ├── php/                   # Configurazione PHP-FPM
│   │   └── Dockerfile
│   ├── nginx/                 # Web server
│   │   └── default.conf
│   └── mysql/                 # Init scripts
│       └── init.sql
├── .env                       # Variabili d'ambiente
└── .dockerignore              # Esclusioni build
```

### Servizi Configurati

| Servizio | Immagine | Porta | Descrizione |
|----------|----------|-------|-------------|
| app | php:8.3-fpm | - | Application server |
| web | nginx:alpine | 8000 | Reverse proxy |
| db | mysql:8.0 | 3306 | Database |
| cache | redis:alpine | 6379 | Cache & Queue |
| mail | mailhog/mailhog | 8025 | SMTP testing |

### Comandi Essenziali

```bash
# Avvio
docker-compose up -d

# Ricostruzione
docker-compose up -d --build

# Logs specifici
docker-compose logs -f [service]

# Esecuzione comandi
docker-compose exec [service] [command]

# Pulizia
docker-compose down -v
```

## Esercizi Pratici

1. **Setup Iniziale**: Avvia l'ambiente completo
2. **Debug**: Configura Xdebug per debugging PHP
3. **Persistenza**: Configura volumi per dati MySQL
4. **Multi-stage**: Ottimizza Dockerfile con build multi-stage
5. **Network**: Comunicazione tra container personalizzati

## Risorse

- [Docker Compose Docs](https://docs.docker.com/compose/)
- [Laravel Sail](https://laravel.com/docs/sail)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)

---

## Checklist Competenze

- [ ] Configurare docker-compose.yml con 3+ servizi
- [ ] Gestire variabili d'ambiente con .env
- [ ] Creare Dockerfile custom per PHP
- [ ] Configurare volumi persistenti
- [ ] Implementare healthcheck
- [ ] Configurare network isolati
- [ ] Ottimizzare per sviluppo vs produzione
