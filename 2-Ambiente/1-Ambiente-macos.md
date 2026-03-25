# 2.1 - Configurando no macOS

Para rodar o Cypress no macOS você precisa ter o **Node.js** instalado. A forma recomendada é usar o **nvm** (Node Version Manager), que permite instalar e trocar entre versões do Node facilmente.

## Instalando o Node.js com nvm

Abra o Terminal e execute:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

Depois, feche e reabra o terminal (ou execute `source ~/.zshrc`), e instale o Node:

```bash
nvm install --lts
nvm use --lts
```

Verifique a instalação:

```bash
node -v
npm -v
```

> **Nota:** O Cypress requer Node.js 16 ou superior.

## Criando o projeto

Crie uma pasta para o seu projeto e inicialize o npm:

```bash
mkdir meu-projeto-cypress
cd meu-projeto-cypress
npm init -y
```

## Instalando o Cypress

```bash
npm install cypress --save-dev
```

A primeira instalação pode levar alguns minutos pois o Cypress baixa seus binários.

## Abrindo o Cypress

```bash
npx cypress open
```

O Cypress vai abrir o **Launchpad**, seu assistente de configuração inicial. Na primeira vez, ele vai pedir para você escolher o tipo de teste:

- **E2E Testing** — testes que simulam o uso real do browser
- **Component Testing** — testes de componentes isolados (React, Vue, Angular)

Para este guia, selecione **E2E Testing**.

O Cypress vai criar automaticamente a estrutura de arquivos do projeto.

## Rodando via linha de comando (headless)

```bash
npx cypress run
```

Este comando roda todos os testes sem abrir a interface gráfica, ideal para CI/CD.

---

Ir para: [2.2 Configurando no Windows](2-Ambiente-windows.md)
