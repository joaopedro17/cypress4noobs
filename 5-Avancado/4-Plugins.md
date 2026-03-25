# 5.4 - Plugins e configurações avançadas

O ecossistema de plugins do Cypress é muito rico. Nesta seção veremos os mais úteis e como configurar cenários avançados.

## Plugins populares

### @testing-library/cypress

Adiciona queries do Testing Library ao Cypress, permitindo selecionar elementos da forma que o usuário os vê:

```bash
npm install @testing-library/cypress --save-dev
```

```javascript
// cypress/support/commands.js
import '@testing-library/cypress/add-commands'
```

```javascript
// Uso nos testes
cy.findByRole('button', { name: /enviar/i }).click()
cy.findByLabelText('E-mail').type('user@example.com')
cy.findByText('Bem-vindo!').should('be.visible')
```

### cypress-axe (acessibilidade)

Verifica violações de acessibilidade (WCAG) durante os testes:

```bash
npm install cypress-axe axe-core --save-dev
```

```javascript
// cypress/support/e2e.js
import 'cypress-axe'
```

```javascript
it('página de login deve ser acessível', () => {
  cy.visit('/login')
  cy.injectAxe()
  cy.checkA11y()
})

// Verificar apenas uma parte da página
it('formulário deve ser acessível', () => {
  cy.visit('/cadastro')
  cy.injectAxe()
  cy.checkA11y('form', {
    runOnly: {
      type: 'tag',
      values: ['wcag2a', 'wcag2aa']
    }
  })
})
```

### cypress-file-upload

Facilita o upload de arquivos nos testes:

```bash
npm install cypress-file-upload --save-dev
```

```javascript
// cypress/support/commands.js
import 'cypress-file-upload'
```

```javascript
it('deve fazer upload de uma imagem', () => {
  cy.get('[data-cy="input-arquivo"]').attachFile('imagem.jpg')
  cy.get('[data-cy="preview"]').should('be.visible')
})

// Upload de múltiplos arquivos
cy.get('[data-cy="input-arquivo"]').attachFile(['doc1.pdf', 'doc2.pdf'])
```

### @cypress/code-coverage

Coleta cobertura de código durante os testes:

```bash
npm install @cypress/code-coverage --save-dev
npm install babel-plugin-istanbul --save-dev
```

```javascript
// cypress/support/e2e.js
import '@cypress/code-coverage/support'

// cypress.config.js
const codeCoverage = require('@cypress/code-coverage/task')
module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      codeCoverage(on, config)
      return config
    },
  },
})
```

Após os testes, um relatório HTML de cobertura é gerado em `coverage/`.

## Tarefas Node (cy.task)

O `cy.task()` permite executar código Node.js a partir dos testes — útil para acessar banco de dados, ler arquivos do sistema ou executar scripts:

```javascript
// cypress.config.js
const { Pool } = require('pg')

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      on('task', {
        // Consulta o banco de dados
        async queryDb(query) {
          const pool = new Pool({ connectionString: process.env.DATABASE_URL })
          const result = await pool.query(query)
          await pool.end()
          return result.rows
        },

        // Apaga usuários de teste do banco
        async limparUsuariosDeTeste() {
          const pool = new Pool({ connectionString: process.env.DATABASE_URL })
          await pool.query("DELETE FROM users WHERE email LIKE '%@teste.com'")
          await pool.end()
          return null
        },

        // Loga no terminal do Cypress (útil para depuração)
        log(message) {
          console.log(message)
          return null
        }
      })
      return config
    },
  },
})
```

**Usando nos testes:**

```javascript
afterEach(() => {
  cy.task('limparUsuariosDeTeste')
})

it('deve criar um usuário', () => {
  cy.visit('/cadastro')
  cy.get('[data-cy="email"]').type('novo@teste.com')
  cy.get('[data-cy="submit"]').click()

  // Verifica diretamente no banco
  cy.task('queryDb', "SELECT * FROM users WHERE email = 'novo@teste.com'")
    .then((rows) => {
      expect(rows).to.have.length(1)
      expect(rows[0].ativo).to.be.true
    })
})
```

## Testando componentes React/Vue/Angular

O Cypress tem suporte nativo a **testes de componentes**, permitindo montar e testar componentes isoladamente (sem precisar de uma aplicação rodando):

```bash
# Ao abrir o Cypress, selecione "Component Testing"
npx cypress open
```

```javascript
// cypress/component/Botao.cy.jsx
import Botao from '../../src/components/Botao'

describe('Botao', () => {
  it('deve renderizar com o texto correto', () => {
    cy.mount(<Botao>Clique aqui</Botao>)
    cy.contains('Clique aqui').should('be.visible')
  })

  it('deve chamar onClick ao ser clicado', () => {
    const onClick = cy.stub().as('onClick')
    cy.mount(<Botao onClick={onClick}>Clique aqui</Botao>)
    cy.get('button').click()
    cy.get('@onClick').should('have.been.calledOnce')
  })

  it('deve estar desabilitado quando prop disabled', () => {
    cy.mount(<Botao disabled>Clique aqui</Botao>)
    cy.get('button').should('be.disabled')
  })
})
```

## Configurações avançadas do cypress.config.js

```javascript
// cypress.config.js
const { defineConfig } = require('cypress')

module.exports = defineConfig({
  e2e: {
    baseUrl: 'http://localhost:3000',
    specPattern: 'cypress/e2e/**/*.cy.{js,jsx,ts,tsx}',
    supportFile: 'cypress/support/e2e.js',
    fixturesFolder: 'cypress/fixtures',
    screenshotsFolder: 'cypress/screenshots',
    videosFolder: 'cypress/videos',

    // Timeouts
    defaultCommandTimeout: 6000,
    requestTimeout: 10000,
    responseTimeout: 30000,
    pageLoadTimeout: 60000,

    // Comportamento
    video: false,
    screenshotOnRunFailure: true,
    watchForFileChanges: true,
    chromeWebSecurity: false, // necessário para testes cross-origin

    // Viewport
    viewportWidth: 1280,
    viewportHeight: 720,

    // Retentativas
    retries: {
      runMode: 1,
      openMode: 0,
    },

    // Excluir padrões
    excludeSpecPattern: ['**/__snapshots__/*', '**/*.snap'],

    setupNodeEvents(on, config) {
      // plugins aqui
      return config
    },
  },
})
```

## Próximos passos

Você concluiu o guia! Aqui estão recursos para continuar aprendendo:

- [Documentação oficial do Cypress](https://docs.cypress.io)
- [Cypress Real World App](https://github.com/cypress-io/cypress-realworld-app) — aplicação completa para praticar
- [Cypress Blog](https://www.cypress.io/blog) — artigos sobre boas práticas
- [Awesome Cypress](https://github.com/cypress-io/awesome-cypress) — lista curada de recursos

Contribua com este guia no [GitHub](https://github.com/jluz1/cypress4noobs)!
