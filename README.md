# n8n Telegram Weather Chatbot

Chatbot para Telegram criado no n8n que recebe uma cidade informada pelo usuário e retorna a temperatura atual usando a API do OpenWeather.

O workflow espera mensagens no formato:

```text
Cidade,UF,BR
```

Exemplo:

```text
Sao Paulo,SP,BR
```

## Arquivos principais

- `workflow-chatbot-telegram.json`: workflow exportado do n8n.
- `docker-compose.yml`: ambiente local com n8n, Postgres, Redis e ngrok.
- `.env`: arquivo local de variáveis de ambiente. Nao deve ser versionado.

## Links úteis

- [BotFather](https://t.me/BotFather): criação do bot e geração do `TELEGRAM_BOT_TOKEN`.
- [OpenWeather API Keys](https://home.openweathermap.org/api_keys): criação e consulta da `OPENWEATHER_API_KEY`.
- [ngrok Dashboard](https://dashboard.ngrok.com/): consulta do `NGROK_AUTHTOKEN` e configuração de domínio público.
- [Google AI Studio](https://aistudio.google.com/app/apikey): criação da chave de API usada na credencial do Google Gemini.

## Comandos Docker

Este projeto usa Docker Compose para executar n8n, Postgres, Redis e ngrok.

Para subir os containers em segundo plano:

```bash
docker compose up -d
```

Para parar e remover os containers:

```bash
docker compose down
```

## Variáveis esperadas

Configure as seguintes variáveis no arquivo `.env` antes de subir os containers:

```env
N8N_ENCRYPTION_KEY=uma_chave_longa_e_segura
WEBHOOK_URL=https://sua-url-publica
NGROK_AUTHTOKEN=seu_token_do_ngrok
OPENWEATHER_API_KEY=sua_chave_openweather
TELEGRAM_BOT_TOKEN=seu_token_do_bot_telegram
GEMINI_API_KEY=sua_chave_gemini
```

Descrição:

- `N8N_ENCRYPTION_KEY`: chave fixa usada pelo n8n para criptografar credenciais. Defina um valor longo e seguro antes de criar credenciais; se mudar depois, credenciais existentes podem deixar de funcionar.
- `WEBHOOK_URL`: URL pública usada pelo n8n para registrar webhooks, normalmente a URL HTTPS exposta pelo ngrok.
- `NGROK_AUTHTOKEN`: token de autenticação do ngrok usado pelo serviço `ngrok` do `docker-compose.yml`.
- `OPENWEATHER_API_KEY`: chave da API do OpenWeather usada pelo node HTTP Request.
- `TELEGRAM_BOT_TOKEN`: token do bot criado no Telegram pelo BotFather.
- `GEMINI_API_KEY`: chave da API do Google Gemini usada na credencial do node `Message a model`.

## Como configurar as credenciais

### OpenWeather

Não é necessário criar uma credencial do OpenWeather no n8n para este workflow.

O node HTTP Request usa diretamente a variável de ambiente:

```text
{{ $env.OPENWEATHER_API_KEY }}
```

Adicione a variável no arquivo `.env`:

```env
OPENWEATHER_API_KEY=sua_chave_openweather
```

### Telegram

Para o Telegram, é necessário criar uma credencial no n8n do tipo `Telegram API`.

1. Crie um bot no Telegram usando o BotFather.
2. Copie o token gerado pelo BotFather.
3. No n8n, acesse `Credentials`.
4. Crie uma credencial do tipo `Telegram API`.
5. No campo `Access Token`, use a variável de ambiente:

```text
{{ $env.TELEGRAM_BOT_TOKEN }}
```

6. Salve a credencial.
7. Selecione essa credencial nos nodes Telegram do workflow:
   - `Telegram Trigger`
   - `Send a text message`
   - `Send a text message erro`

> O n8n pode exibir a mensagem `[ERROR: access to env vars denied]` no campo da credencial mesmo com a variável configurada. Neste projeto, mantenha `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` no `.env`; mesmo que o aviso apareça na tela, a credencial pode funcionar corretamente durante a execução do workflow.

Adicione ao `.env`:

```env
TELEGRAM_BOT_TOKEN=seu_token_do_bot_telegram
```

### Ngrok

O ngrok expõe o n8n em uma URL pública HTTPS para que o Telegram consiga chamar o webhook do workflow.

1. Crie uma conta no ngrok.
2. Copie o authtoken no painel do ngrok.
3. Defina o token no ambiente como `NGROK_AUTHTOKEN`.
4. Configure `WEBHOOK_URL` com a URL pública do ngrok.
5. Garanta que a URL usada no `WEBHOOK_URL` seja a mesma configurada no serviço `ngrok` do `docker-compose.yml`.
6. Reinicie os containers depois de alterar o `.env`.

Adicione ao `.env`:

```env
NGROK_AUTHTOKEN=seu_token_do_ngrok
WEBHOOK_URL=https://sua-url-publica
```

### Google Gemini opcional

O workflow inclui um node `Message a model` com Google Gemini depois da etapa `formatação dos dados` e antes do envio da mensagem no Telegram.

Ele é usado apenas para melhorar o texto final da resposta, mantendo a cidade e a temperatura retornadas pelo OpenWeather.

Configuração recomendada:

- Modelo: `gemini-2.5-flash`.
- Temperatura: `0.2`.
- Resposta em português brasileiro.
- Saída em JSON simples no formato `{"message":"...","ok":true}`.

Para ativar:

1. Gere uma chave no [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Adicione a chave ao `.env` como `GEMINI_API_KEY`.
3. No n8n, crie uma credencial para o Google Gemini.
4. Na credencial, use a variável de ambiente:

```text
{{ $env.GEMINI_API_KEY }}
```

5. Selecione essa credencial no node `Message a model`.
6. Não inclua a chave do Gemini no repositório.

Adicione ao `.env`:

```env
GEMINI_API_KEY=sua_chave_gemini
```

O workflow também possui o node `fallback da mensagem`. Se o Gemini falhar, não tiver credencial configurada ou retornar uma resposta inválida, esse node usa a mensagem base gerada em `formatação dos dados`, garantindo que o chatbot continue funcionando.

## Como importar o workflow

1. Abra o n8n.
2. Clique em `Create Workflow`.
3. Clique nos três pontos no canto superior direito.
4. Clique em `Import from File`.
5. Selecione o arquivo `workflow-chatbot-telegram.json`.
6. Confirme a importação.
7. Configure as credenciais do Telegram nos nodes Telegram importados.
8. Ative o workflow quando as credenciais e variáveis de ambiente estiverem configuradas.

## Como executar e testar o chatbot

1. Configure o arquivo `.env` com as variáveis esperadas.
2. Suba os containers:

```bash
docker compose up -d
```

3. Importe o workflow `workflow-chatbot-telegram.json` no n8n.
4. Configure a credencial `Telegram API` nos nodes Telegram.
5. Ative o workflow.
6. Envie uma mensagem para o bot no Telegram no formato `Cidade,UF,BR`.

Exemplo de teste com sucesso:

```text
Belo Horizonte,MG,BR
```

Resposta esperada:

```text
🌤️ A temperatura em Belo Horizonte é de 25°C.
```

O valor da temperatura pode variar conforme o retorno atual da API do OpenWeather.

Para testar o tratamento de erro, envie uma cidade inexistente ou em formato inválido:

```text
CidadeInexistente,SP,BR
```

Resposta esperada:

```text
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```
