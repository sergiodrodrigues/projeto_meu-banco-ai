# 🏦 Meu Banco AI

Chat de finanças pessoais com dados simulados (Plaid Sandbox) e documentação Pluggy via MCP.

## 🚀 Como Executar

### Frontend (Chat)

    open index.html
# ou
    python3 -m http.server 8080

### Backend (Etapa 2 — opcional)

    cd server
    npm install
    npm run dev

O backend expõe /api/accounts, /api/transactions e /api/balances consultando a Plaid Sandbox de verdade.

## 🔌 Configuração MCP

| Servidor   | Tipo             | URL/Comando              | Chaves                          |
|------------|------------------|--------------------------|---------------------------------|
| Pluggy     | Streamable HTTP  | https://mcp.pluggy.ai/mcp| Nenhuma                         |
| Plaid      | STDIO            | uvx mcp-server-plaid     | Client ID + Secret (Sandbox)    |

### Adicionar na sua IA

    {
      "mcpServers": {
        "pluggy": { "url": "https://mcp.pluggy.ai/mcp" },
        "plaid": {
          "command": "uvx",
          "args": ["mcp-server-plaid"],
          "env": {
            "PLAID_CLIENT_ID": "ver .env",
            "PLAID_SECRET": "ver .env",
            "PLAID_ENV": "sandbox"
          }
        }
      }
    }

## ⚙️ Variáveis de Ambiente

Copie .env.example para .env e preencha:

    PLAID_CLIENT_ID=seu_client_id_sandbox
    PLAID_SECRET=seu_secret_sandbox
    PLAID_ENV=sandbox
    USD_BRL_RATE=5.65

## 📁 Estrutura

| Arquivo              | Função                                        |
|----------------------|-----------------------------------------------|
| index.html           | Chat completo (front, dados simulados)        |
| mcp-config.json      | Configuração MCP reutilizável                 |
| server/index.js      | Backend Node.js com Plaid real (Etapa 2)      |
| server/package.json  | Dependências do backend                       |
| .env.example         | Template de variáveis                         |
| .gitignore           | Ignora .env, node_modules, etc.               |

## 📊 Convenções Plaid

- Valor positivo = saída (despesa)
- Valor negativo = entrada (renda)
- Moeda base: USD (sandbox)
- Conversão BRL: taxa declarada em .env

## ⚠️ Avisos

- A Plaid Sandbox não representa o Open Finance brasileiro.
- Em produção, o Open Finance exige consentimento e LGPD.
- As chaves nunca devem ir para o frontend.

## 🧩 Ideias de Evolução

- Filtro por período / conta específica
- Webhooks → push / SMS / WhatsApp
- Skill de agente para configuração MCP
- Autenticação de usuário (OAuth Plaid)
- Dashboard com gráficos (Chart.js)

## 📄 Licença

MIT   
