# Projeto: Agente de IA na Google Cloud com Integração ao Telegram

## Sobre o projeto

Esse projeto foi desenvolvido com foco em criar um agente de Inteligência Artificial rodando em nuvem, utilizando a Google Cloud Platform (GCP), Docker, Google AI Studio (Gemini) e integração com Telegram.

A ideia principal foi montar um ambiente isolado, estável e simples de manter, permitindo que o agente funcionasse 24 horas por dia dentro de uma máquina virtual na nuvem.

---

# Estrutura utilizada

- Google Cloud Platform (GCP)
- Máquina Virtual Ubuntu 22.04 LTS
- Docker
- OpenClaw
- Google AI Studio (Gemini API)
- Telegram Bot API
- FFmpeg
- yt-dlp

---

# 1. Criando a VM na Google Cloud

O primeiro passo foi criar uma VM dentro da Google Cloud Platform.

## Configurações utilizadas

- Série E2
- Ubuntu 22.04 LTS
- Disco de 30GB
- Liberação de portas HTTP/HTTPS
- Firewall liberado para comunicação externa

A escolha do Ubuntu 22.04 foi feita pela estabilidade e compatibilidade com Docker e Node.js.

---

# 2. Atualizando o servidor

Depois de acessar a VM via SSH, foram executados os comandos básicos de atualização:

```bash
sudo apt update && sudo apt upgrade -y
```

---

# 3. Instalando Node.js

O OpenClaw depende do Node.js para funcionar corretamente.

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
sudo apt install -y nodejs
```

Verificando instalação:

```bash
node -v
npm -v
```

---

# 4. Instalando Docker

Para manter o ambiente isolado e organizado, o projeto foi executado dentro de um container Docker.

## Instalação

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Adicionando o usuário ao grupo Docker:

```bash
sudo usermod -aG docker $USER
```

---

# 5. Criando a estrutura do projeto

Foi criada uma pasta principal para armazenar os arquivos do agente.

```bash
mkdir bot_ia
cd bot_ia
mkdir dados
```

A pasta `dados` foi utilizada para manter as configurações persistentes do OpenClaw.

---

# 6. Configurando o Docker Compose

O container foi gerenciado utilizando Docker Compose.

## docker-compose.yml

```yaml
version: '3.8'

services:
  openclaw:
    image: ghcr.io/openclaw/openclaw:latest
    container_name: bot_do_kaic
    restart: unless-stopped

    ports:
      - "18790:1****"

    volumes:
      - ./dados:/home/node/.openclaw
```

Subindo o container:

```bash
docker compose up -d
```

---

# 7. Ajustando permissões

Para garantir que o container tivesse acesso correto à pasta de dados:

```bash
sudo chown -R 1000:1000 dados/
```

---

# 8. Configurando o OpenClaw

Acessando o ambiente do OpenClaw:

```bash
docker exec -it bot_do_kaic openclaw
```

Depois foi executado:

```bash
setup
```

Esse comando cria os arquivos internos de configuração do agente.

---

# 9. Criando a API no Google AI Studio

O próximo passo foi configurar o Gemini.

## Passos

1. Acessar o Google AI Studio
2. Criar uma API Key
3. Copiar a chave gerada

Site oficial:

https://aistudio.google.com/

---

# 10. Vinculando o Gemini ao OpenClaw

Dentro do OpenClaw:

```bash
config set provider.gemini.apiKey SUA_API_KEY
```

Depois foi realizado o teste de conexão do provider.

---

# 11. Configurando Gateway e Telegram

Para configurar o módulo do Telegram, gateway e integração do aplicativo, foi utilizado o modo de configuração interna do OpenClaw:

```bash
docker exec -it bot_do_kaic openclaw configure
```

Dentro da interface de configuração foram definidos:

- Provider Gemini
- Gateway
- Aplicativo Telegram
- Token do bot
- Configurações de acesso

O bot utilizado no Telegram foi criado através do `@BotFather`.

---

# 12. Sistema de pareamento

O OpenClaw possui um sistema de autorização para liberar o acesso ao agente.

Quando um usuário envia mensagem pela primeira vez no Telegram, o sistema gera um código de pareamento.

## Aprovação do usuário

```bash
openclaw pairing approve telegram CODIGO
```

Depois disso o usuário passa a conseguir conversar normalmente com o agente.

---

# 13. Instalando ferramentas extras

Para expandir as funcionalidades do ambiente foram instaladas algumas ferramentas adicionais.

## FFmpeg

```bash
sudo apt install ffmpeg -y
```

Utilizado para processamento de vídeos e áudios.

---

## yt-dlp

```bash
pip install yt-dlp
```

Utilizado para download de vídeos.

---

# Resultado final

No final do projeto o ambiente ficou funcionando da seguinte forma:

- VM rodando na Google Cloud
- Container Docker isolado
- OpenClaw configurado
- Gemini conectado
- Telegram integrado
- Persistência de dados funcionando
- Ferramentas extras instaladas

O sistema ficou estável e preparado para futuras automações.

---

# Considerações finais

Esse projeto ajudou bastante no entendimento sobre:

- Infraestrutura em nuvem
- Containers
- APIs
- Integração entre serviços
- Segurança básica
- Automação com IA

Além da parte técnica, também serviu para entender melhor como estruturar um ambiente real utilizando ferramentas usadas no mercado.

