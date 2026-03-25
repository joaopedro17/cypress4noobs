# 4.4 - Interceptação de requisições

O `cy.intercept()` é um dos recursos mais poderosos do Cypress. Com ele você pode:

- **Aguardar** por uma requisição antes de continuar o teste
- **Mockar** respostas de API (simular o que o servidor retornaria)
- **Espionar** requisições para verificar o que foi enviado
- **Modificar** requisições e respostas em tempo real

## Aguardando uma requisição

```javascript
// 1. Intercepta e dá um nome (alias) à requisição
cy.intercept('GET', '/api/usuarios').as('getUsuarios')

// 2. Faz a ação que dispara a requisição
cy.visit('/usuarios')

// 3. Aguarda a requisição ser concluída
cy.wait('@getUsuarios')

// 4. Continua o teste com dados reais do servidor
cy.get('[data-cy="lista-usuarios"]').should('have.length.greaterThan', 0)
```

## Mockando uma resposta

```javascript
cy.intercept('GET', '/api/produtos', {
  statusCode: 200,
  body: [
    { id: 1, nome: 'Notebook', preco: 4999 },
    { id: 2, nome: 'Mouse', preco: 199 },
  ]
}).as('getProdutos')

cy.visit('/produtos')
cy.wait('@getProdutos')

cy.get('[data-cy="produto"]').should('have.length', 2)
```

## Mockando com fixture

```javascript
cy.intercept('GET', '/api/produtos', { fixture: 'produtos' }).as('getProdutos')
```

## Simulando erro

```javascript
cy.intercept('POST', '/api/pedidos', {
  statusCode: 500,
  body: { mensagem: 'Erro interno do servidor' }
}).as('criarPedido')

cy.get('[data-cy="confirmar-compra"]').click()
cy.wait('@criarPedido')

cy.get('[data-cy="mensagem-erro"]')
  .should('be.visible')
  .and('contain.text', 'Algo deu errado')
```

## Simulando rede lenta

```javascript
cy.intercept('GET', '/api/dados', (req) => {
  req.on('response', (res) => {
    res.setDelay(3000) // atrasa 3 segundos
  })
}).as('getDadosLento')

cy.visit('/dashboard')

// Verifica se o loading aparece enquanto aguarda
cy.get('[data-cy="loading"]').should('be.visible')
cy.wait('@getDadosLento')
cy.get('[data-cy="loading"]').should('not.exist')
```

## Verificando o que foi enviado

```javascript
cy.intercept('POST', '/api/login').as('postLogin')

cy.get('[data-cy="email"]').type('user@example.com')
cy.get('[data-cy="senha"]').type('senha123')
cy.get('[data-cy="submit"]').click()

cy.wait('@postLogin').then((interception) => {
  expect(interception.request.body).to.deep.equal({
    email: 'user@example.com',
    senha: 'senha123'
  })
  expect(interception.response.statusCode).to.eq(200)
})
```

## Padrões de URL com wildcards

```javascript
// Qualquer método para qualquer URL com /api/
cy.intercept('/api/**')

// Apenas GET para URLs com /usuarios/
cy.intercept('GET', '**/usuarios/**').as('getUsuario')

// Usando regex
cy.intercept('GET', /\/api\/produtos\/\d+/).as('getProduto')

// Parâmetros de query
cy.intercept('GET', '/api/busca?*').as('busca')
```

## Modificando a requisição antes de enviar

```javascript
cy.intercept('POST', '/api/pedidos', (req) => {
  // Adiciona um header em todas as requisições
  req.headers['Authorization'] = 'Bearer meu-token'

  // Modifica o body
  req.body.origem = 'cypress-test'

  // Continua com a requisição modificada
  req.continue()
}).as('criarPedido')
```

## Exemplo completo: testando fluxo com API

```javascript
describe('Listagem de usuários', () => {
  it('deve exibir usuários da API', () => {
    cy.intercept('GET', '/api/usuarios', { fixture: 'usuarios/lista' }).as('getUsuarios')

    cy.visit('/admin/usuarios')
    cy.wait('@getUsuarios')

    cy.get('[data-cy="usuario"]').should('have.length', 3)
  })

  it('deve exibir estado vazio quando não há usuários', () => {
    cy.intercept('GET', '/api/usuarios', { body: [] }).as('getVazio')

    cy.visit('/admin/usuarios')
    cy.wait('@getVazio')

    cy.get('[data-cy="sem-usuarios"]').should('be.visible')
  })

  it('deve exibir erro quando a API falha', () => {
    cy.intercept('GET', '/api/usuarios', {
      statusCode: 503,
      body: { erro: 'Serviço indisponível' }
    }).as('getErro')

    cy.visit('/admin/usuarios')
    cy.wait('@getErro')

    cy.get('[data-cy="erro-api"]')
      .should('be.visible')
      .and('contain.text', 'Não foi possível carregar')
  })
})
```

---

Ir para: [4.5 Page Object Pattern](5-Page-object.md)
