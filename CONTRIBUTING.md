# Como contribuir

Obrigado por querer contribuir com o Cypress4Noobs! Este guia explica como participar do projeto.

## Antes de começar

- Para mudanças pequenas (correções de texto, typos), pode abrir um Pull Request diretamente.
- Para mudanças maiores (novos módulos, reestruturação), abra uma **Issue** primeiro para alinharmos.

## Fluxo de trabalho

1. Faça um **fork** do repositório
2. Crie uma **branch** com um nome descritivo:
   - `fix/corrige-typo-hooks`
   - `feat/adiciona-secao-api`
   - `update/atualiza-cypress-v13`
   - `docs/melhora-readme`
3. Faça suas alterações
4. Commit seguindo o padrão: `tipo: descrição breve`
   - `fix: corrige exemplo de cy.intercept`
   - `feat: adiciona seção sobre testes de componentes`
   - `docs: atualiza links do README`
   - `refactor: reorganiza exemplos do módulo básico`
5. Abra um **Pull Request** descrevendo o que foi feito

## Padrões de conteúdo

### Código

- Use JavaScript moderno (ES6+) ou TypeScript nos exemplos
- Sempre inclua todos os imports necessários
- Use `cy.` para comandos Cypress e `describe`/`it` para estrutura de testes
- Adicione comentários explicativos quando a lógica não for óbvia

```javascript
// Correto — exemplo completo e claro
describe('Login', () => {
  it('deve fazer login com sucesso', () => {
    cy.visit('/login')
    cy.get('[data-cy="email"]').type('usuario@exemplo.com')
    cy.get('[data-cy="password"]').type('senha123')
    cy.get('[data-cy="submit"]').click()
    cy.url().should('include', '/dashboard')
  })
})
```

### Seletores

- Prefira atributos `data-cy` nos exemplos para demonstrar boas práticas
- Explique alternativas quando relevante (ID, classe, etc.)

### Estrutura dos arquivos

- Arquivos nomeados com numeração sequencial: `1-`, `2-`, `3-`...
- Cada arquivo deve terminar com link para o próximo: `Ir para: [X.Y Título](arquivo.md)`
- Use cabeçalhos `## X.Y Título` no topo de cada arquivo

### Versão do Cypress

- O guia é baseado no **Cypress 13+**
- Se mencionar algo específico de uma versão, indique claramente

## Dúvidas?

Abra uma [Issue](https://github.com/jluz1/cypress4noobs/issues) ou entre em contato pelo GitHub.
