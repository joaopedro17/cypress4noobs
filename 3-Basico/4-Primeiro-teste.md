# 3.4 - Escrevendo o primeiro teste

Agora que você conhece os principais comandos e assertions, vamos escrever um teste completo do zero.

## Estrutura de um teste Cypress

Todo arquivo de teste Cypress segue esta estrutura:

```javascript
describe('Nome do grupo de testes', () => {
  it('deve fazer alguma coisa específica', () => {
    // comandos e assertions aqui
  })

  it('deve fazer outra coisa', () => {
    // outro teste
  })
})
```

- `describe` — agrupa testes relacionados (equivalente a uma "suíte de testes")
- `it` — define um teste individual (o "it" representa uma ação esperada: "deve fazer login", "deve exibir erro", etc.)

## Exemplo prático: testando um formulário de login

Vamos testar um formulário de login típico. Crie o arquivo `cypress/e2e/login.cy.js`:

```javascript
describe('Login', () => {
  beforeEach(() => {
    cy.visit('/login')
  })

  it('deve exibir o formulário de login', () => {
    cy.get('[data-cy="email"]').should('be.visible')
    cy.get('[data-cy="password"]').should('be.visible')
    cy.get('[data-cy="submit"]').should('be.visible')
  })

  it('deve fazer login com credenciais válidas', () => {
    cy.get('[data-cy="email"]').type('usuario@exemplo.com')
    cy.get('[data-cy="password"]').type('senha123')
    cy.get('[data-cy="submit"]').click()

    cy.url().should('include', '/dashboard')
    cy.get('[data-cy="boas-vindas"]').should('contain.text', 'Bem-vindo')
  })

  it('deve exibir erro com credenciais inválidas', () => {
    cy.get('[data-cy="email"]').type('naoexiste@exemplo.com')
    cy.get('[data-cy="password"]').type('senhaerrada')
    cy.get('[data-cy="submit"]').click()

    cy.get('[data-cy="mensagem-erro"]')
      .should('be.visible')
      .and('contain.text', 'Credenciais inválidas')

    cy.url().should('include', '/login')
  })

  it('deve exibir erro quando email estiver vazio', () => {
    cy.get('[data-cy="submit"]').click()

    cy.get('[data-cy="erro-email"]').should('be.visible')
  })
})
```

## Praticando com uma aplicação pública

Se você ainda não tem uma aplicação local, use a **Cypress Real World App** ou qualquer site de prática:

```javascript
// cypress/e2e/exemplo.cy.js
describe('Pesquisa no Google', () => {
  it('deve pesquisar e retornar resultados', () => {
    cy.visit('https://google.com')
    cy.get('[name="q"]').type('Cypress automação de testes{enter}')
    cy.get('#search').should('be.visible')
    cy.get('h3').should('have.length.greaterThan', 0)
  })
})
```

> **Nota:** Para sites externos pode haver restrições de CORS. Para praticar localmente, use a [Cypress Real World App](https://github.com/cypress-io/cypress-realworld-app).

## Rodando o teste

**Interface gráfica (recomendado para desenvolvimento):**

```bash
npx cypress open
```

Clique no arquivo de teste na interface e veja ele rodar em tempo real.

**Linha de comando:**

```bash
npx cypress run
```

**Rodando um arquivo específico:**

```bash
npx cypress run --spec "cypress/e2e/login.cy.js"
```

## Boas práticas

1. **Um teste, uma responsabilidade** — cada `it` deve testar apenas uma coisa
2. **Nomes descritivos** — use "deve [ação] quando [condição]" como padrão
3. **Independência entre testes** — cada teste deve funcionar sozinho, sem depender do estado de outro
4. **Evite `cy.wait(número)`** — prefira aguardar por elementos ou requisições específicas
5. **Use `beforeEach`** para setup repetitivo (navegar para a página, fazer login, etc.)

---

Ir para: [4.1 Hooks](../4-Intermediario/1-Hooks.md)
