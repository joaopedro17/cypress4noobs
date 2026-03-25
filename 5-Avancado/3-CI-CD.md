# 5.3 - CI/CD

Integrar os testes Cypress ao seu pipeline de CI/CD garante que nenhuma mudança quebra funcionalidades existentes antes de chegar à produção. Aqui veremos as configurações mais comuns.

## GitHub Actions

### Configuração básica

```yaml
# .github/workflows/cypress.yml
name: Cypress Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  cypress:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Start application
        run: npm start &
        # Aguarda a aplicação subir antes de rodar os testes

      - name: Wait for app
        run: npx wait-on http://localhost:3000 --timeout 60000

      - name: Run Cypress
        run: npx cypress run
        env:
          CYPRESS_BASE_URL: http://localhost:3000

      - name: Upload screenshots on failure
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: cypress-screenshots
          path: cypress/screenshots

      - name: Upload videos
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: cypress-videos
          path: cypress/videos
```

### Usando a Action oficial do Cypress

```yaml
- name: Cypress run
  uses: cypress-io/github-action@v6
  with:
    start: npm start
    wait-on: 'http://localhost:3000'
    browser: chrome
  env:
    CYPRESS_RECORD_KEY: ${{ secrets.CYPRESS_RECORD_KEY }}
```

A [cypress-io/github-action](https://github.com/cypress-io/github-action) é mantida pela equipe do Cypress e cuida de instalar dependências, cache de binários e outras configurações automaticamente.

## GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - test

cypress:
  stage: test
  image: cypress/browsers:node20-chrome120
  script:
    - npm ci
    - npm start &
    - npx wait-on http://localhost:3000
    - npx cypress run --browser chrome
  artifacts:
    when: always
    paths:
      - cypress/screenshots
      - cypress/videos
    expire_in: 7 days
  only:
    - main
    - merge_requests
```

## Variáveis de ambiente no CI

Nunca coloque credenciais diretamente no código. Use os secrets do CI:

**GitHub Actions:**
```yaml
env:
  CYPRESS_USER_EMAIL: ${{ secrets.TEST_USER_EMAIL }}
  CYPRESS_USER_PASSWORD: ${{ secrets.TEST_USER_PASSWORD }}
  CYPRESS_API_KEY: ${{ secrets.API_KEY }}
```

**Nos testes:**
```javascript
cy.get('[data-cy="email"]').type(Cypress.env('USER_EMAIL'))
cy.get('[data-cy="password"]').type(Cypress.env('USER_PASSWORD'))
```

> **Convenção:** Variáveis de ambiente do Cypress no CI devem ter o prefixo `CYPRESS_`. O Cypress remove o prefixo automaticamente, então `CYPRESS_USER_EMAIL` fica disponível como `Cypress.env('USER_EMAIL')`.

## Rodando em múltiplos ambientes

```yaml
strategy:
  matrix:
    ambiente: [staging, homologacao]

steps:
  - run: npx cypress run
    env:
      CYPRESS_BASE_URL: ${{ matrix.ambiente == 'staging' && 'https://staging.meusite.com' || 'https://hml.meusite.com' }}
```

## Docker

```dockerfile
# Dockerfile.cypress
FROM cypress/included:13.6.0

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .

CMD ["cypress", "run"]
```

```bash
docker run -v $PWD:/app -w /app cypress/included:13.6.0 cypress run
```

## Configurações recomendadas para CI

```javascript
// cypress.config.js
module.exports = defineConfig({
  e2e: {
    baseUrl: process.env.CYPRESS_BASE_URL || 'http://localhost:3000',
    video: false,                    // desabilite vídeo se não usar
    screenshotOnRunFailure: true,    // screenshots ao falhar
    defaultCommandTimeout: 10000,   // timeout maior no CI (pode ser mais lento)
    retries: {
      runMode: 2,     // tenta 2x no CI antes de falhar
      openMode: 0,    // não retenta na interface gráfica
    },
  },
})
```

## Retentativas (retries)

O Cypress suporta retentar testes falhos automaticamente, o que ajuda a lidar com flakiness em ambientes de CI:

```javascript
// cypress.config.js
retries: {
  runMode: 2,   // npx cypress run — retenta 2x
  openMode: 0   // npx cypress open — não retenta
}

// Ou por teste individual
it('teste flaky', { retries: 3 }, () => {
  // ...
})
```

> **Cuidado:** Retentativas mascaram problemas reais. Use-as com moderação e investigue a causa raiz do flakiness.

---

Ir para: [5.4 Plugins e configurações avançadas](4-Plugins.md)
