# Monitor de Preços

Monitora automaticamente o preço de produtos na Amazon e Kabum e envia um alerta no Telegram quando o preço cai abaixo da meta definida.

## O que faz

- Monitora preços de produtos na Amazon Brasil e Kabum
- Salva histórico de preços em banco de dados local (SQLite)
- Envia alerta no Telegram quando o produto atinge o preço desejado

## Como usar

1. Clone o repositório
2. Instale as dependências:
```bash
   npm install
```
3. Configure o `products.json` com os produtos, preços alvo e dados do seu bot Telegram
4. Execute:
```bash
   npm start
```

## Configuração (products.json)
```json
{
  "products": [
    {
      "name": "Nome do produto",
      "url": "URL do produto",
      "target_price": 500.00,
      "store": "kabum"
    }
  ],
  "telegram": {
    "bot_token": "SEU_TOKEN",
    "chat_id": "SEU_CHAT_ID"
  }
}
```

## Tecnologias

- Node.js
- Playwright — automação do navegador para captura de preços
- better-sqlite3 — banco de dados local para histórico
- Axios — requisições HTTP
- Telegram Bot API — envio de alertas
