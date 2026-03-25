# 3.3 - Assertions

Assertions (asserções) são verificações que validam se a aplicação está se comportando como esperado. No Cypress, você as escreve com o `.should()` ou com a sintaxe Chai via `expect`.

## .should()

É a forma mais comum de fazer assertions no Cypress. O `.should()` fica encadeado no elemento e **aguarda automaticamente** até que a condição seja verdadeira (ou o timeout seja atingido).

```javascript
// Visibilidade
cy.get('[data-cy="mensagem"]').should('be.visible')
cy.get('[data-cy="loader"]').should('not.be.visible')

// Existência no DOM
cy.get('[data-cy="alerta"]').should('exist')
cy.get('[data-cy="erro"]').should('not.exist')

// Texto
cy.get('[data-cy="titulo"]').should('have.text', 'Bem-vindo!')
cy.get('[data-cy="subtitulo"]').should('contain.text', 'Olá')

// Atributos
cy.get('[data-cy="link"]').should('have.attr', 'href', '/sobre')
cy.get('[data-cy="imagem"]').should('have.attr', 'src').and('include', 'logo')

// Classes CSS
cy.get('[data-cy="botao"]').should('have.class', 'ativo')
cy.get('[data-cy="botao"]').should('not.have.class', 'desabilitado')

// Valor de inputs
cy.get('[data-cy="email"]').should('have.value', 'user@example.com')

// Estado de checkbox/radio
cy.get('[data-cy="checkbox"]').should('be.checked')
cy.get('[data-cy="campo"]').should('be.disabled')
cy.get('[data-cy="campo"]').should('be.enabled')

// URL
cy.url().should('include', '/dashboard')
cy.url().should('eq', 'http://localhost:3000/dashboard')

// Título da página
cy.title().should('contain', 'Meu App')

// Quantidade de elementos
cy.get('li').should('have.length', 5)
cy.get('li').should('have.length.greaterThan', 3)
cy.get('li').should('have.length.lessThan', 10)
```

## Múltiplas assertions com .and()

```javascript
cy.get('[data-cy="campo-email"]')
  .should('be.visible')
  .and('not.be.disabled')
  .and('have.attr', 'type', 'email')
```

## expect() — sintaxe Chai

Para assertions mais complexas dentro de callbacks `.then()`:

```javascript
cy.get('[data-cy="preco"]').invoke('text').then((texto) => {
  const valor = parseFloat(texto.replace('R$ ', '').replace(',', '.'))
  expect(valor).to.be.greaterThan(0)
  expect(valor).to.be.lessThan(1000)
})

cy.window().then((win) => {
  expect(win.localStorage.getItem('token')).to.not.be.null
})
```

## Assertions negativas

Quase toda assertion tem uma versão negativa com `not`:

```javascript
cy.get('[data-cy="erro"]').should('not.exist')
cy.get('[data-cy="botao"]').should('not.be.disabled')
cy.url().should('not.include', '/erro')
```

## Assertions em requisições

```javascript
cy.request('GET', '/api/users').then((response) => {
  expect(response.status).to.eq(200)
  expect(response.body).to.have.length.greaterThan(0)
  expect(response.body[0]).to.have.property('email')
})
```

## Referência rápida

| Assertion | Uso |
|---|---|
| `be.visible` | Elemento visível na tela |
| `not.exist` | Elemento não está no DOM |
| `have.text` | Texto exato |
| `contain.text` | Contém o texto |
| `have.value` | Valor de input |
| `have.class` | Tem a classe CSS |
| `have.attr` | Tem o atributo |
| `be.checked` | Checkbox marcado |
| `be.disabled` | Elemento desabilitado |
| `have.length` | Número de elementos |
| `include` | String contém o valor |
| `eq` | Igual a |
| `be.greaterThan` | Maior que |
| `be.lessThan` | Menor que |

---

Ir para: [3.4 Escrevendo o primeiro teste](4-Primeiro-teste.md)
