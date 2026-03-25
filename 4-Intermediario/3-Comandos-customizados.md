# 4.3 - Comandos customizados

Comandos customizados permitem criar seus próprios comandos `cy.meuComando()`, encapsulando ações repetitivas em funções reutilizáveis. Isso torna os testes mais legíveis e fáceis de manter.

## Criando um comando customizado

Os comandos são definidos em `cypress/support/commands.js`:

```javascript
// cypress/support/commands.js

Cypress.Commands.add('login', (email, senha) => {
  cy.visit('/login')
  cy.get('[data-cy="email"]').type(email)
  cy.get('[data-cy="password"]').type(senha)
  cy.get('[data-cy="submit"]').click()
  cy.url().should('include', '/dashboard')
})
```

**Usando nos testes:**

```javascript
// cypress/e2e/dashboard.cy.js
describe('Dashboard', () => {
  beforeEach(() => {
    cy.login('user@example.com', 'senha123')
  })

  it('deve exibir o painel do usuário', () => {
    cy.get('[data-cy="painel"]').should('be.visible')
  })
})
```

## Comando com valores padrão

```javascript
Cypress.Commands.add('login', (email = 'user@example.com', senha = 'senha123') => {
  cy.visit('/login')
  cy.get('[data-cy="email"]').type(email)
  cy.get('[data-cy="password"]').type(senha)
  cy.get('[data-cy="submit"]').click()
})

// Usando o padrão
cy.login()

// Sobrescrevendo
cy.login('admin@example.com', 'admin456')
```

## Comandos com fixtures

```javascript
Cypress.Commands.add('loginComoAdmin', () => {
  cy.fixture('usuarios/admin').then((admin) => {
    cy.login(admin.email, admin.senha)
  })
})

// Uso
cy.loginComoAdmin()
```

## Comandos que encadeiam em elementos (parent commands)

Você pode criar comandos que recebem o elemento anterior na cadeia:

```javascript
// Comando que seleciona dentro de um formulário pelo label
Cypress.Commands.add('getCampo', { prevSubject: 'optional' }, (subject, label) => {
  const selector = subject ? cy.wrap(subject) : cy
  return selector.contains('label', label).siblings('input, select, textarea').first()
})

// Uso
cy.getCampo('E-mail').type('user@example.com')
cy.getCampo('Senha').type('senha123')
```

## Exemplo completo: suite de e-commerce

```javascript
// cypress/support/commands.js

Cypress.Commands.add('login', (email, senha) => {
  cy.session([email, senha], () => {
    cy.visit('/login')
    cy.get('[data-cy="email"]').type(email)
    cy.get('[data-cy="password"]').type(senha)
    cy.get('[data-cy="submit"]').click()
    cy.url().should('include', '/home')
  })
})

Cypress.Commands.add('adicionarAoCarrinho', (nomeProduto) => {
  cy.contains('[data-cy="produto"]', nomeProduto)
    .find('[data-cy="adicionar-carrinho"]')
    .click()
})

Cypress.Commands.add('preencherEndereco', (endereco) => {
  cy.get('[data-cy="cep"]').type(endereco.cep)
  cy.get('[data-cy="rua"]').type(endereco.rua)
  cy.get('[data-cy="numero"]').type(endereco.numero)
  cy.get('[data-cy="cidade"]').type(endereco.cidade)
})

Cypress.Commands.add('verificarItemNoCarrinho', (nome, quantidade) => {
  cy.get('[data-cy="item-carrinho"]')
    .contains(nome)
    .parents('[data-cy="item-carrinho"]')
    .find('[data-cy="quantidade"]')
    .should('have.value', String(quantidade))
})
```

**Testes usando os comandos:**

```javascript
describe('Fluxo de compra', () => {
  beforeEach(() => {
    cy.login('user@example.com', 'senha123')
    cy.visit('/produtos')
  })

  it('deve completar uma compra', () => {
    cy.adicionarAoCarrinho('Notebook Pro')
    cy.visit('/carrinho')
    cy.verificarItemNoCarrinho('Notebook Pro', 1)
    cy.get('[data-cy="finalizar-compra"]').click()
    cy.preencherEndereco({
      cep: '01310-100',
      rua: 'Av. Paulista',
      numero: '1000',
      cidade: 'São Paulo'
    })
    cy.get('[data-cy="confirmar-pedido"]').click()
    cy.get('[data-cy="confirmacao"]').should('contain.text', 'Pedido realizado')
  })
})
```

## TypeScript: tipando os comandos

Se estiver usando TypeScript, declare os tipos dos comandos em `cypress/support/index.d.ts`:

```typescript
// cypress/support/index.d.ts
declare namespace Cypress {
  interface Chainable {
    login(email?: string, senha?: string): Chainable<void>
    adicionarAoCarrinho(nomeProduto: string): Chainable<void>
    loginComoAdmin(): Chainable<void>
  }
}
```

---

Ir para: [4.4 Interceptação de requisições](4-Intercept.md)
