# 4.5 - Page Object Pattern

O **Page Object Pattern** é um padrão de design que organiza os testes separando a lógica de interação com a página dos cenários de teste. Cada página (ou componente) da aplicação é representada por uma classe que encapsula seus seletores e ações.

## Por que usar?

Sem Page Object, os seletores espalhados nos testes se tornam difíceis de manter:

```javascript
// Sem Page Object — seletor repetido em vários testes
it('teste 1', () => {
  cy.get('[data-cy="email"]').type('user@example.com')
  cy.get('[data-cy="password"]').type('senha123')
  cy.get('[data-cy="submit"]').click()
})

it('teste 2', () => {
  cy.get('[data-cy="email"]').type('admin@example.com') // repetição
  cy.get('[data-cy="password"]').type('admin456')       // repetição
  cy.get('[data-cy="submit"]').click()                  // repetição
})
```

Se o seletor `[data-cy="email"]` mudar, você precisa atualizar em todos os lugares. Com Page Object, você muda em um único lugar.

## Criando um Page Object

Crie uma pasta `cypress/pages/` para organizar seus page objects:

```javascript
// cypress/pages/LoginPage.js

class LoginPage {
  // Seletores centralizados
  get campoEmail() { return cy.get('[data-cy="email"]') }
  get campoSenha() { return cy.get('[data-cy="password"]') }
  get botaoSubmit() { return cy.get('[data-cy="submit"]') }
  get mensagemErro() { return cy.get('[data-cy="mensagem-erro"]') }

  // Ações da página
  visitar() {
    cy.visit('/login')
    return this
  }

  preencherEmail(email) {
    this.campoEmail.type(email)
    return this
  }

  preencherSenha(senha) {
    this.campoSenha.type(senha)
    return this
  }

  clicarSubmit() {
    this.botaoSubmit.click()
    return this
  }

  login(email, senha) {
    this.preencherEmail(email)
    this.preencherSenha(senha)
    this.clicarSubmit()
    return this
  }
}

export default new LoginPage()
```

## Usando o Page Object nos testes

```javascript
// cypress/e2e/login.cy.js
import LoginPage from '../pages/LoginPage'

describe('Login', () => {
  beforeEach(() => {
    LoginPage.visitar()
  })

  it('deve fazer login com credenciais válidas', () => {
    LoginPage.login('user@example.com', 'senha123')

    cy.url().should('include', '/dashboard')
  })

  it('deve exibir erro com credenciais inválidas', () => {
    LoginPage.login('errado@example.com', 'senhaerrada')

    LoginPage.mensagemErro
      .should('be.visible')
      .and('contain.text', 'Credenciais inválidas')
  })
})
```

## Exemplo com múltiplas páginas

```javascript
// cypress/pages/DashboardPage.js
class DashboardPage {
  get menuUsuarios() { return cy.get('[data-cy="menu-usuarios"]') }
  get botaoNovoPedido() { return cy.get('[data-cy="novo-pedido"]') }
  get contadorCarrinho() { return cy.get('[data-cy="contador-carrinho"]') }

  navegarParaUsuarios() {
    this.menuUsuarios.click()
    return this
  }
}

export default new DashboardPage()
```

```javascript
// cypress/pages/ProdutosPage.js
class ProdutosPage {
  get listaProdutos() { return cy.get('[data-cy="produto"]') }

  adicionarProduto(nome) {
    cy.contains('[data-cy="produto"]', nome)
      .find('[data-cy="adicionar"]')
      .click()
    return this
  }
}

export default new ProdutosPage()
```

```javascript
// cypress/e2e/compra.cy.js
import LoginPage from '../pages/LoginPage'
import DashboardPage from '../pages/DashboardPage'
import ProdutosPage from '../pages/ProdutosPage'

describe('Fluxo de compra', () => {
  before(() => {
    LoginPage.visitar().login('user@example.com', 'senha123')
  })

  it('deve adicionar produto ao carrinho', () => {
    cy.visit('/produtos')
    ProdutosPage.adicionarProduto('Notebook Pro')

    DashboardPage.contadorCarrinho.should('contain.text', '1')
  })
})
```

## Boas práticas com Page Objects no Cypress

1. **Retorne `this`** nas ações para permitir encadeamento: `LoginPage.visitar().login(...)`
2. **Não faça assertions nos Page Objects** — deixe as verificações nos testes, os POs só encapsulam ações
3. **Use getters** para seletores, não métodos (getter não exige parênteses na chamada)
4. **Uma classe por página** ou componente principal
5. **Exporte como singleton** (`export default new LoginPage()`) para não precisar instanciar nos testes

---

Ir para: [5.1 Testes de API](../5-Avancado/1-Testes-de-API.md)
