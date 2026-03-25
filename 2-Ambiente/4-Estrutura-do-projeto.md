# 2.4 - Estrutura do projeto

Após rodar `npx cypress open` e concluir a configuração inicial, o Cypress cria automaticamente a seguinte estrutura:

```
meu-projeto/
├── cypress/
│   ├── e2e/                  ← seus arquivos de teste ficam aqui
│   │   └── spec.cy.js
│   ├── fixtures/             ← dados estáticos de teste (JSON, CSV...)
│   │   └── example.json
│   └── support/              ← configurações e comandos customizados
│       ├── commands.js       ← onde você define cy.meuComando()
│       └── e2e.js            ← executado antes de cada spec
├── cypress.config.js         ← configuração principal do Cypress
├── package.json
└── node_modules/
```

## Entendendo cada parte

### `cypress/e2e/`

É aqui que ficam os seus arquivos de teste, chamados de **specs**. Por convenção, os arquivos têm a extensão `.cy.js` (ou `.cy.ts` para TypeScript).

```javascript
// cypress/e2e/login.cy.js
describe('Login', () => {
  it('deve fazer login com credenciais válidas', () => {
    cy.visit('/login')
    cy.get('[data-cy="email"]').type('user@example.com')
    cy.get('[data-cy="password"]').type('senha123')
    cy.get('[data-cy="submit"]').click()
    cy.url().should('include', '/dashboard')
  })
})
```

### `cypress/fixtures/`

Contém arquivos de dados estáticos (geralmente JSON) usados nos testes. Útil para armazenar usuários de teste, respostas de API mockadas, etc.

```json
// cypress/fixtures/usuario.json
{
  "email": "user@example.com",
  "senha": "senha123",
  "nome": "João Silva"
}
```

### `cypress/support/commands.js`

Onde você define seus **comandos customizados** — ações reutilizáveis que você pode chamar com `cy.meuComando()`.

```javascript
// cypress/support/commands.js
Cypress.Commands.add('login', (email, senha) => {
  cy.visit('/login')
  cy.get('[data-cy="email"]').type(email)
  cy.get('[data-cy="password"]').type(senha)
  cy.get('[data-cy="submit"]').click()
})
```

### `cypress/support/e2e.js`

Executado automaticamente antes de cada arquivo de spec. É o lugar ideal para imports globais e configurações que devem valer para todos os testes.

```javascript
// cypress/support/e2e.js
import './commands'

// Exemplo: ignorar erros não críticos da aplicação
Cypress.on('uncaught:exception', (err) => {
  if (err.message.includes('ResizeObserver')) {
    return false
  }
})
```

### `cypress.config.js`

Arquivo de configuração principal do Cypress. Aqui você define a URL base, timeouts, variáveis de ambiente e muito mais.

```javascript
// cypress.config.js
const { defineConfig } = require('cypress')

module.exports = defineConfig({
  e2e: {
    baseUrl: 'http://localhost:3000',
    viewportWidth: 1280,
    viewportHeight: 720,
    defaultCommandTimeout: 4000,
    setupNodeEvents(on, config) {
      // plugins e eventos do Node ficam aqui
    },
  },
})
```

## Configurações mais usadas

| Opção | Padrão | Descrição |
|---|---|---|
| `baseUrl` | `null` | URL base — permite usar `cy.visit('/')` em vez da URL completa |
| `defaultCommandTimeout` | `4000` | Tempo máximo (ms) para encontrar um elemento |
| `requestTimeout` | `5000` | Tempo máximo (ms) para requisições `cy.request` |
| `viewportWidth` | `1000` | Largura do viewport nos testes |
| `viewportHeight` | `660` | Altura do viewport nos testes |
| `video` | `false` | Gravar vídeo dos testes em `cypress run` |
| `screenshotOnRunFailure` | `true` | Tirar screenshot ao falhar |

---

Ir para: [2.5 Dicas gerais](5-Dicas-gerais.md)
