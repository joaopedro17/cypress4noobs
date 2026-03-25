# 5.2 - Testes paralelos

À medida que a suíte de testes cresce, rodar todos os testes em sequência pode levar muito tempo. O Cypress oferece duas formas principais de paralelizar os testes.

## Cypress Cloud (antigo Cypress Dashboard)

O **Cypress Cloud** é o serviço oficial da Cypress para orquestração de testes paralelos. Ele distribui automaticamente os arquivos de spec entre múltiplas máquinas.

### Como funciona

1. Você registra seu projeto no [Cypress Cloud](https://cloud.cypress.io)
2. Obtém um `projectId` e um `recordKey`
3. Adiciona o `projectId` ao `cypress.config.js`
4. Roda os testes com `--record --parallel` e múltiplas máquinas

```javascript
// cypress.config.js
module.exports = defineConfig({
  projectId: 'abc123',
  e2e: {
    baseUrl: 'http://localhost:3000',
  },
})
```

### Rodando em paralelo (ex: GitHub Actions com 3 máquinas)

```yaml
# .github/workflows/cypress.yml
jobs:
  cypress:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        machine: [1, 2, 3] # 3 máquinas paralelas
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx cypress run --record --parallel --ci-build-id ${{ github.run_id }}
        env:
          CYPRESS_RECORD_KEY: ${{ secrets.CYPRESS_RECORD_KEY }}
```

O Cypress Cloud decide automaticamente quais specs cada máquina roda, balanceando a carga baseado no tempo histórico de execução.

## Paralelismo sem Cypress Cloud

Se você não quiser usar o Cypress Cloud, pode paralelizar manualmente dividindo os specs entre processos:

### Com cypress-split (open source)

O plugin [cypress-split](https://github.com/bahmutov/cypress-split) divide os specs automaticamente sem precisar de um serviço externo:

```bash
npm install cypress-split --save-dev
```

```javascript
// cypress.config.js
const { defineConfig } = require('cypress')
const cypressSplit = require('cypress-split')

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      cypressSplit(on, config)
      return config
    },
  },
})
```

**Rodando em paralelo (ex: 3 máquinas):**

```bash
# Máquina 1
SPLIT=3 SPLIT_INDEX=0 npx cypress run

# Máquina 2
SPLIT=3 SPLIT_INDEX=1 npx cypress run

# Máquina 3
SPLIT=3 SPLIT_INDEX=2 npx cypress run
```

### GitHub Actions com cypress-split

```yaml
jobs:
  cypress:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        index: [0, 1, 2]
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npx cypress run
        env:
          SPLIT: 3
          SPLIT_INDEX: ${{ matrix.index }}
```

## Paralelismo com múltiplos navegadores

Você também pode rodar os mesmos testes em navegadores diferentes em paralelo:

```yaml
strategy:
  matrix:
    browser: [chrome, firefox, edge]
steps:
  - run: npx cypress run --browser ${{ matrix.browser }}
```

## Dicas para bons testes paralelos

1. **Testes independentes** — cada spec deve poder rodar em qualquer ordem e em qualquer máquina
2. **Dados de teste isolados** — evite que testes compartilhem dados de banco que podem causar conflito
3. **Use IDs únicos** — ao criar dados via API no `before`, use `Date.now()` ou UUID para evitar colisões:
   ```javascript
   const email = `teste_${Date.now()}@exemplo.com`
   ```
4. **Limpe após os testes** — use `after()` para deletar dados criados durante o teste
5. **Evite hardcoded ports** — use variáveis de ambiente para URLs

## Verificando o tempo de execução

```bash
# Ver quais specs são mais lentos
npx cypress run --reporter spec

# Rodar apenas specs de uma pasta
npx cypress run --spec "cypress/e2e/checkout/**"
```

---

Ir para: [5.3 CI/CD](3-CI-CD.md)
