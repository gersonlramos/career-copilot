# Setup Guide

Como rodar o **Job Watch & Interview Briefing Agent** localmente.

## 1. Pré-requisitos

- Docker Desktop (Windows/Mac/Linux)
- Conta Google (para Sheets + Gmail)
- App do Telegram (para criar o bot)
- Chave de API da Anthropic (Claude)
- Chave de API da Tavily (pesquisa web — free 1.000/mês)

## 2. Subir o N8N

```bash
cp .env.example .env      # opcional; as credenciais também podem ir só pela UI
docker compose up -d
```

Abra `http://localhost:5678` e crie o usuário owner (fica só na sua máquina).

Comandos úteis:

| Ação | Comando |
|---|---|
| Ver logs | `docker compose logs -f n8n` |
| Parar (mantém dados) | `docker compose down` |
| Atualizar imagem | `docker compose pull && docker compose up -d` |
| Resetar tudo | `docker compose down -v` (apaga o volume `n8n_data`) |

## 3. Criar a planilha `vagas`

Crie um Google Sheet com uma aba `vagas` e o cabeçalho na linha 1:

```
data_encontrada | fonte | titulo | empresa | url | descricao | score | motivo | status | briefing_enviado
```

Copie o ID da planilha (o trecho entre `/d/` e `/edit` na URL) para `JOBS_SHEET_ID` no `.env`.

## 4. Cadastrar as credenciais no N8N

Em **Settings → Credentials → New**:

### 4.1 Anthropic
- Type: `Anthropic API`
- API Key: sua key do console Anthropic

### 4.2 Google Sheets / Gmail (OAuth2)
1. Google Cloud Console → novo projeto
2. Habilitar APIs: **Google Sheets API**, **Gmail API**, (opcional) **Google Docs API**
3. Tela de consentimento OAuth: tipo "External", adicionar seu e-mail como test user
4. Criar credencial → **OAuth client ID** → tipo "Web application"
5. Em "Authorized redirect URIs", colar a URI que o N8N mostra na tela da credencial
   (algo como `http://localhost:5678/rest/oauth2-credential/callback`)
6. Copiar Client ID + Client Secret para o N8N e clicar "Sign in with Google"

> Alternativa mais rápida para e-mail: credencial **SMTP** com um
> [App Password](https://myaccount.google.com/apppasswords) do Gmail (requer 2FA ativo).

### 4.3 Telegram
1. No Telegram, falar com `@BotFather` → `/newbot` → seguir os passos → copiar o **token**
2. Enviar qualquer mensagem para o novo bot
3. Abrir `https://api.telegram.org/bot<TOKEN>/getUpdates` no navegador e copiar o
   `chat.id` que aparece → esse é o `TELEGRAM_CHAT_ID`
4. No N8N: credencial `Telegram API` com o token

### 4.4 Tavily
Não tem node nativo — a key vai direto no node `HTTP Request` (header
`Authorization: Bearer <key>`) ou numa credencial genérica `Header Auth`.

## 5. Montar (ou importar) os workflows

Para **construir do zero** node por node, siga [`build-guide.md`](build-guide.md).

Para **importar** exports prontos:

**Workflows → Import from File** e selecionar:

- `workflows/interview-briefing.json`
- `workflows/job-monitoring.json`

Depois de importar:

1. Abrir cada node marcado com ⚠️ e reassociar a credencial correta
   (o import traz só a referência, não o segredo).
2. Substituir os placeholders pelos seus valores:
   - `YOUR_TELEGRAM_CHAT_ID` → seu chat ID (nodes Telegram, nos dois workflows)
   - `your-email@example.com` → seu e-mail (node Gmail do `interview-briefing`)
3. No `job-monitoring`, ajustar o `<PERFIL>` no system prompt do node de classificação
   (ver `workflows/perfil-filtro.md`).

## 6. Ordem de teste

1. **interview-briefing** primeiro: marque uma linha da planilha com `status = vou entrevistar`
   e rode "Test workflow". Confirme que chega alerta no Telegram + briefing no e-mail.
2. **job-monitoring** depois: rode "Test workflow" e confira as linhas novas na planilha.
3. Ative (`Active`) os dois workflows quando estiverem estáveis.

Veja `examples/` para amostras de output esperado.
