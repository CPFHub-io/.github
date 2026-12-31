# CPFHub.io

**KYC, KYB e antifraude para o Brasil, em uma só API.** Consulte CPF e CNPJ, veja a situação cadastral na Receita Federal em tempo real e confirme a identidade de uma pessoa com documento, selfie e prova de vida.

[Site](https://www.cpfhub.io) · [Documentação](https://www.cpfhub.io/documentacao/inicio) · [Preços](https://www.cpfhub.io/precos) · [Criar conta grátis](https://app.cpfhub.io) · [English](#english)

## O que dá para fazer

| Produto | Para quê | Endpoint |
|---|---|---|
| Consulta Simples | Nome, gênero e data de nascimento a partir do CPF | `GET /cpf/{cpf}` |
| Consulta em Tempo Real | Situação cadastral do CPF na Receita Federal | `POST /cpf/realtime` |
| Verificação de Identidade | Documento, selfie e prova de vida, por um link | `POST /kyc/links` |
| Consulta de CNPJ | Razão social, situação, endereço, atividades e sócios | `GET /cnpj/{cnpj}` |
| Lote | Listas de CPF ou de CNPJ | `POST /cpf/bulk`, `POST /cnpj/bulk` |

O plano Grátis tem 50 créditos por mês, sem cartão. CPF não encontrado não consome crédito.

## Comece em um minuto

```bash
# Confere a chave e o saldo, sem gastar crédito
curl https://api.cpfhub.io/quota -H "x-api-key: $CPFHUB_API_KEY"

# Consulta um CPF que você tem autorização para consultar
curl "https://api.cpfhub.io/cpf/$CPF" -H "x-api-key: $CPFHUB_API_KEY"
```

Chame a API sempre do seu servidor. Nunca exponha a chave no navegador ou no aplicativo.

## Para agentes de IA

- **Servidor MCP remoto:** `https://api.cpfhub.io/mcp`, para Claude, Cursor, VS Code e outros clientes. [Como conectar](https://www.cpfhub.io/documentacao/ai/mcp)
- **OpenAPI:** [openapi.json](https://www.cpfhub.io/openapi.json)
- **llms.txt:** [português](https://www.cpfhub.io/llms.txt) e [inglês](https://www.cpfhub.io/en/llms.txt)

---

## English

**KYC, KYB and fraud prevention for Brazil in a single API.** Look up a CPF (individual taxpayer ID) or a CNPJ (company ID), check a CPF with Receita Federal in real time, and confirm someone's identity with an ID document, a selfie and a liveness check.

The Free plan has 50 credits a month, no credit card required. A CPF that isn't found uses no credits.

[Website](https://www.cpfhub.io/en) · [Docs](https://www.cpfhub.io/en/documentation/getting-started) · [Pricing](https://www.cpfhub.io/en/pricing) · [Create a free account](https://app.cpfhub.io)

<sub>A CPFHub.io é uma empresa privada, sem vínculo com a Receita Federal. Cada consulta exige finalidade legítima e base legal conforme a LGPD. CPFHub.io is a private company and is not affiliated with Receita Federal.</sub>
