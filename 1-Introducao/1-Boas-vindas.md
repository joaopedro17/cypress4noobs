## 1.1 Boas-vindas

Seja bem-vindo ao **Cypress4Noobs**!

Este guia foi criado para quem quer aprender automação de testes com Cypress do zero. Não importa se você nunca escreveu um teste automatizado antes — aqui você vai aprender desde os conceitos fundamentais até técnicas avançadas usadas no dia a dia de times de QA.

### O que é o Cypress?

O **Cypress** é uma ferramenta de automação de testes moderna, criada especificamente para aplicações web. Lançado em 2015 e com sua versão open source disponível desde 2017, o Cypress foi construído do zero para resolver as principais dores dos desenvolvedores e engenheiros de QA ao escrever testes end-to-end.

Diferente de ferramentas mais antigas como o Selenium, o Cypress **roda diretamente no navegador**, junto com a sua aplicação. Isso significa que ele tem acesso nativo ao DOM, às requisições de rede e ao estado da aplicação em tempo real.

### Por que usar o Cypress?

- **Configuração simples**: um único comando (`npm install cypress`) já coloca tudo funcionando
- **Depuração visual**: interface gráfica com time travel — você vê exatamente o que aconteceu em cada passo do teste
- **Esperas automáticas**: o Cypress espera automaticamente por elementos, animações e requisições, sem precisar de `sleep` ou esperas manuais
- **Feedback rápido**: recarregamento automático ao salvar um arquivo de teste
- **Tudo em JavaScript**: sem precisar aprender outras linguagens, o Cypress usa JavaScript/TypeScript nativo
- **Comunidade ativa**: vasta documentação, plugins e suporte da comunidade

### Cypress vs Selenium

| Característica | Cypress | Selenium |
|---|---|---|
| Linguagem | JavaScript/TypeScript | Java, Python, C#, Ruby... |
| Arquitetura | Roda dentro do navegador | WebDriver externo ao navegador |
| Configuração | Simples (`npm install`) | Requer drivers por navegador |
| Esperas | Automáticas | Manuais (implícita/explícita) |
| Depuração | Visual (time travel) | Via logs e screenshots |
| Suporte multi-browser | Chrome, Firefox, Edge, Electron | Todos os principais navegadores |
| Testes de API | Nativo (`cy.request`) | Requer biblioteca adicional |

### O que você vai aprender

Ao longo deste guia, você vai aprender:

1. Como configurar o ambiente em qualquer sistema operacional
2. Como encontrar elementos na página e interagir com eles
3. Como escrever e organizar seus testes
4. Técnicas intermediárias: fixtures, comandos customizados, interceptação de requisições
5. Técnicas avançadas: testes de API, paralelismo, integração com CI/CD

Vamos começar!

---

Ir para: [1.2 Comunicação](2-Comunicacao.md)
