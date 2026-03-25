# 5.1 - Testes de API

O Cypress não é apenas para testes end-to-end de interface — com o `cy.request()` você pode fazer requisições HTTP diretamente, tornando-o uma ferramenta completa para testes de API REST.

## cy.request()

```javascript
// GET simples
cy.request('GET', 'https://jsonplaceholder.typicode.com/users')
  .then((response) => {
    expect(response.status).to.eq(200)
    expect(response.body).to.have.length.greaterThan(0)
  })

// Forma abreviada para GET
cy.request('https://jsonplaceholder.typicode.com/users')
```

## Verificando a resposta

```javascript
cy.request('GET', '/api/usuarios/1').then((response) => {
  // Status HTTP
  expect(response.status).to.eq(200)

  // Headers
  expect(response.headers['content-type']).to.include('application/json')

  // Body
  expect(response.body).to.have.property('id', 1)
  expect(response.body).to.have.property('email')
  expect(response.body.nome).to.eq('João Silva')

  // Duração (opcional)
  expect(response.duration).to.be.lessThan(1000)
})
```

## POST — criando recursos

```javascript
cy.request({
  method: 'POST',
  url: '/api/usuarios',
  body: {
    nome: 'Maria Santos',
    email: 'maria@exemplo.com',
    senha: 'Senha@123'
  },
  headers: {
    'Content-Type': 'application/json'
  }
}).then((response) => {
  expect(response.status).to.eq(201)
  expect(response.body).to.have.property('id')
  expect(response.body.email).to.eq('maria@exemplo.com')
})
```

## PUT e PATCH — atualizando recursos

```javascript
// PUT — substitui o recurso completo
cy.request({
  method: 'PUT',
  url: '/api/usuarios/1',
  body: {
    nome: 'João Pedro',
    email: 'joao@exemplo.com'
  }
}).its('status').should('eq', 200)

// PATCH — atualiza parcialmente
cy.request({
  method: 'PATCH',
  url: '/api/usuarios/1',
  body: { nome: 'João Pedro' }
}).its('status').should('eq', 200)
```

## DELETE

```javascript
cy.request({
  method: 'DELETE',
  url: '/api/usuarios/1'
}).then((response) => {
  expect(response.status).to.eq(204)
})
```

## Requisições autenticadas

```javascript
// Bearer token
cy.request({
  method: 'GET',
  url: '/api/perfil',
  headers: {
    'Authorization': `Bearer ${Cypress.env('TOKEN')}`
  }
}).then((response) => {
  expect(response.status).to.eq(200)
})

// Obtendo token via login antes do teste
cy.request('POST', '/api/auth/login', {
  email: 'user@exemplo.com',
  senha: 'senha123'
}).then((response) => {
  const token = response.body.token
  Cypress.env('TOKEN', token)
})
```

## Usando cy.request() para setup de testes

Uma prática poderosa é usar `cy.request()` no `before`/`beforeEach` para preparar dados sem passar pela UI:

```javascript
describe('Perfil do usuário', () => {
  let userId

  before(() => {
    // Cria um usuário via API antes dos testes (mais rápido que pela UI)
    cy.request('POST', '/api/usuarios', {
      nome: 'Teste User',
      email: `teste_${Date.now()}@exemplo.com`,
      senha: 'Senha@123'
    }).then((response) => {
      userId = response.body.id
    })
  })

  after(() => {
    // Limpa o usuário criado
    cy.request('DELETE', `/api/usuarios/${userId}`)
  })

  it('deve exibir o perfil do usuário', () => {
    cy.visit(`/perfil/${userId}`)
    cy.get('[data-cy="nome-usuario"]').should('be.visible')
  })
})
```

## Encadeando assertivas com .its()

O `.its()` é útil para acessar propriedades diretamente na cadeia do Cypress:

```javascript
cy.request('/api/usuarios')
  .its('status')
  .should('eq', 200)

cy.request('/api/usuarios')
  .its('body')
  .should('have.length.greaterThan', 0)

cy.request('/api/usuarios/1')
  .its('body.email')
  .should('include', '@')
```

## Exemplo completo: suite de testes de API

```javascript
// cypress/e2e/api/usuarios.cy.js
const API_URL = Cypress.env('apiUrl') || '/api'

describe('API - Usuários', () => {
  let token
  let usuarioCriado

  before(() => {
    cy.request('POST', `${API_URL}/auth/login`, {
      email: 'admin@exemplo.com',
      senha: 'Admin@123'
    }).then((response) => {
      token = response.body.token
    })
  })

  it('GET /usuarios — deve retornar lista de usuários', () => {
    cy.request({
      method: 'GET',
      url: `${API_URL}/usuarios`,
      headers: { Authorization: `Bearer ${token}` }
    }).then((response) => {
      expect(response.status).to.eq(200)
      expect(response.body).to.be.an('array')
      expect(response.body[0]).to.have.keys(['id', 'nome', 'email'])
    })
  })

  it('POST /usuarios — deve criar novo usuário', () => {
    cy.request({
      method: 'POST',
      url: `${API_URL}/usuarios`,
      headers: { Authorization: `Bearer ${token}` },
      body: {
        nome: 'Novo Usuário',
        email: `novo_${Date.now()}@exemplo.com`,
        senha: 'Senha@123'
      }
    }).then((response) => {
      expect(response.status).to.eq(201)
      expect(response.body).to.have.property('id')
      usuarioCriado = response.body
    })
  })

  it('GET /usuarios/:id — deve retornar usuário por ID', () => {
    cy.request({
      method: 'GET',
      url: `${API_URL}/usuarios/${usuarioCriado.id}`,
      headers: { Authorization: `Bearer ${token}` }
    }).then((response) => {
      expect(response.status).to.eq(200)
      expect(response.body.email).to.eq(usuarioCriado.email)
    })
  })

  it('DELETE /usuarios/:id — deve deletar o usuário', () => {
    cy.request({
      method: 'DELETE',
      url: `${API_URL}/usuarios/${usuarioCriado.id}`,
      headers: { Authorization: `Bearer ${token}` }
    }).its('status').should('eq', 204)
  })
})
```

---

Ir para: [5.2 Testes paralelos](2-Testes-paralelos.md)
