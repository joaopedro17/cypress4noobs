# 2.3 - Configurando no Linux

## Instalando o Node.js com nvm

O **nvm** é a forma recomendada de gerenciar o Node.js no Linux:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

Após a instalação, recarregue o perfil do shell:

```bash
source ~/.bashrc
# ou, se usar zsh:
source ~/.zshrc
```

Instale o Node.js LTS:

```bash
nvm install --lts
nvm use --lts
```

Verifique:

```bash
node -v
npm -v
```

## Dependências do sistema

O Cypress requer algumas dependências do sistema para rodar. Em distribuições **Debian/Ubuntu**:

```bash
sudo apt-get update
sudo apt-get install -y \
  libgtk2.0-0 \
  libgtk-3-0 \
  libgbm-dev \
  libnotify-dev \
  libnss3 \
  libxss1 \
  libasound2 \
  libxtst6 \
  xauth \
  xvfb
```

Em distribuições **Fedora/RHEL**:

```bash
sudo dnf install -y \
  xorg-x11-server-Xvfb \
  gtk2 \
  alsa-lib \
  libXScrnSaver \
  nss
```

> **Nota:** Em ambientes sem interface gráfica (servidores, CI), o Cypress roda em modo headless automaticamente com `npx cypress run`. As dependências acima são necessárias mesmo assim.

## Criando o projeto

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

## Rodando via linha de comando (headless)

```bash
npx cypress run
```

---

Ir para: [2.4 Estrutura do projeto](4-Estrutura-do-projeto.md)
