# 2.2 - Configurando no Windows

## Instalando o Node.js

A forma mais prática no Windows é baixar o instalador diretamente no site oficial do Node.js:

1. Acesse [nodejs.org](https://nodejs.org)
2. Baixe a versão **LTS** (recomendada para a maioria dos usuários)
3. Execute o instalador e siga os passos (aceite as opções padrão)
4. Reinicie o terminal ou o computador se necessário

Verifique a instalação abrindo o **Prompt de Comando** ou **PowerShell**:

```bash
node -v
npm -v
```

> **Dica:** Você também pode usar o [nvm-windows](https://github.com/coreybutler/nvm-windows) para gerenciar versões do Node no Windows, assim como o nvm no macOS/Linux.

## Recomendação: usar o WSL2

Para uma experiência mais fluida, especialmente se você usa Linux no trabalho ou em servidores, considere usar o **WSL2** (Windows Subsystem for Linux). Com ele, você tem um ambiente Linux dentro do Windows.

Para instalar o WSL2:

```powershell
wsl --install
```

Reinicie o computador quando solicitado. Após isso, siga as instruções da seção [2.3 - Linux](3-Ambiente-linux.md) dentro do WSL.

## Criando o projeto

Abra o **Prompt de Comando**, **PowerShell** ou o terminal do VS Code:

```bash
mkdir meu-projeto-cypress
cd meu-projeto-cypress
npm init -y
```

## Instalando o Cypress

```bash
npm install cypress --save-dev
```

## Abrindo o Cypress

```bash
npx cypress open
```

O **Launchpad** do Cypress vai abrir. Selecione **E2E Testing** e siga a configuração inicial.

> **Nota:** Caso apareça um erro relacionado a permissões no PowerShell, execute:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

## Rodando via linha de comando (headless)

```bash
npx cypress run
```

---

Ir para: [2.3 Configurando no Linux](3-Ambiente-linux.md)
