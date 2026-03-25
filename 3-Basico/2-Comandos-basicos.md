# 3.2 - Comandos básicos

Os comandos do Cypress sempre seguem a mesma estrutura: `cy.comando()`. Eles são **assíncronos** e se encadeiam automaticamente, mas você não precisa usar `async/await` — o Cypress gerencia a fila de execução internamente.

## Navegação

```javascript
// Acessar uma URL
cy.visit('https://exemplo.com')
cy.visit('/login') // funciona com baseUrl configurado

// Voltar e avançar no histórico
cy.go('back')
cy.go('forward')

// Recarregar a página
cy.reload()
```

## Digitando texto

```javascript
cy.get('[data-cy="email"]').type('user@example.com')

// Digitar com teclas especiais
cy.get('[data-cy="busca"]').type('cypress{enter}')

// Limpar antes de digitar
cy.get('[data-cy="campo"]').clear().type('novo valor')

// Opções de digitação
cy.get('[data-cy="campo"]').type('texto', { delay: 100 }) // simula digitação lenta
```

**Teclas especiais disponíveis:**

| Tecla | Código |
|---|---|
| Enter | `{enter}` |
| Tab | `{tab}` |
| Escape | `{esc}` |
| Backspace | `{backspace}` |
| Delete | `{del}` |
| Seta para cima | `{uparrow}` |
| Seta para baixo | `{downarrow}` |

## Cliques

```javascript
// Clique simples
cy.get('[data-cy="botao"]').click()

// Clique duplo
cy.get('[data-cy="item"]').dblclick()

// Clique com botão direito
cy.get('[data-cy="menu"]').rightclick()

// Clique em coordenadas específicas
cy.get('[data-cy="mapa"]').click(200, 100)

// Forçar clique (mesmo se o elemento estiver "coberto")
cy.get('[data-cy="botao"]').click({ force: true })
```

## Seleção de opções

```javascript
// Select (dropdown)
cy.get('select').select('Opção 1')
cy.get('select').select('valor') // pelo value
cy.get('select').select(2)       // pelo índice

// Checkbox
cy.get('[data-cy="aceitar-termos"]').check()
cy.get('[data-cy="aceitar-termos"]').uncheck()

// Radio button
cy.get('[value="masculino"]').check()
```

## Lendo valores e texto

```javascript
// Verificar o texto de um elemento
cy.get('[data-cy="titulo"]').invoke('text').then((texto) => {
  expect(texto.trim()).to.equal('Bem-vindo!')
})

// Ler o valor de um input
cy.get('[data-cy="email"]').invoke('val').then((valor) => {
  cy.log(valor)
})
```

## Scroll

```javascript
// Rolar para um elemento
cy.get('[data-cy="rodape"]').scrollIntoView()

// Rolar a página
cy.scrollTo('bottom')
cy.scrollTo('top')
cy.scrollTo(0, 500) // x, y em pixels
```

## Hover (passar o mouse)

O Cypress não tem um `hover()` nativo (pois não existe evento real de hover). Para testar elementos que aparecem no hover:

```javascript
// Dispara o evento mouseenter
cy.get('[data-cy="menu"]').trigger('mouseenter')

// Para tooltips via CSS :hover, use invoke
cy.get('[data-cy="tooltip-trigger"]').invoke('show')
```

## Aguardando elementos

O Cypress já tem espera automática — ele tenta encontrar o elemento repetidamente até o `defaultCommandTimeout`. Mas você pode aguardar explicitamente:

```javascript
// Aguardar um elemento aparecer
cy.get('[data-cy="loading"]').should('not.exist')
cy.get('[data-cy="resultado"]').should('be.visible')

// Aguardar um tempo fixo (evite quando possível)
cy.wait(2000)

// Aguardar uma requisição de rede (veremos em detalhes no módulo 4)
cy.intercept('GET', '/api/users').as('getUsers')
cy.wait('@getUsers')
```

---

Ir para: [3.3 Assertions](3-Assertions.md)
