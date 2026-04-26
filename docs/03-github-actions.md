# Area 03: GitHub Actions CI/CD

## Obiettivi di Apprendimento

- Automatizzare test su pull request
- Configurare deployment automatico
- Gestire secrets e variabili d'ambiente
- Ottimizzare workflow con caching

## Pipeline Proposta

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    Push     │───▶│    Lint     │───▶│    Test     │───▶│   Deploy    │
│             │    │             │    │             │    │   (main)    │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                        │                  │                   │
                   ┌────▼────┐        ┌────▼────┐        ┌────▼────┐
                   │ PHP CS  │        │ PHPUnit │        │  SSH    │
                   │ ESLint  │        │  Dusk   │        │ Docker  │
                   └─────────┘        └─────────┘        └─────────┘
```

## Workflow Files

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: secret
          MYSQL_DATABASE: testing
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
      - run: composer install
      - run: php artisan test
```

## Esercizi Pratici

1. **Basic CI**: Test su ogni push
2. **Matrix Build**: Test su multiple versioni PHP
3. **Security Scan**: Trivy o Snyk nel workflow
4. **Auto Deploy**: Deploy su VPS dopo merge
5. **Notification**: Slack/Discord notifications

---

## Checklist Competenze

- [ ] Creare workflow CI con test
- [ ] Configurare matrix testing
- [ ] Implementare caching per composer/npm
- [ ] Gestire secrets con GitHub Secrets
- [ ] Configurare deployment automatico
- [ ] Aggiungere status checks branch protection
- [ ] Implementare notifiche
