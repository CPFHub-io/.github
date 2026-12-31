# CPFHub.io: CPF lookup API for Brazil

**Look up a CPF and get the name, gender and date of birth in JSON.** The CPF is Brazil's individual taxpayer ID. One REST call, one API key, and 50 free credits a month with no credit card.

[Website](https://www.cpfhub.io/en) · [Docs](https://www.cpfhub.io/en/documentation/getting-started) · [Pricing](https://www.cpfhub.io/en/pricing) · [Get an API key](https://app.cpfhub.io) · [Português](#português)

## Quick start

```bash
# Look up a CPF you are authorized to check
curl "https://api.cpfhub.io/cpf/$CPF" -H "x-api-key: $CPFHUB_API_KEY"

# Check your key and balance, at no cost
curl https://api.cpfhub.io/quota -H "x-api-key: $CPFHUB_API_KEY"
```

A CPF that isn't found uses no credits. Call the API from your server only, and never expose the key in a browser or mobile app.

## CPF lookup

| Product | What you get | Endpoint |
|---|---|---|
| **Simple Lookup** | Name, gender and date of birth from a CPF | `GET /cpf/{cpf}` |
| **Real-Time Lookup** | CPF registration status at Receita Federal, Brazil's tax authority | `POST /cpf/realtime` |
| **Bulk Lookup** | The same data for a list of CPFs | `POST /cpf/bulk` |

## Also with the same API key

| Product | What you get | Endpoint |
|---|---|---|
| CNPJ Lookup | Company name, status, address, activities and partners | `GET /cnpj/{cnpj}` |
| Identity Verification (KYC) | ID document, selfie and liveness check, through a link | `POST /kyc/links` |

## For AI agents

- **Remote MCP server:** `https://api.cpfhub.io/mcp`, for Claude, Cursor, VS Code and other clients
- **OpenAPI:** [openapi.json](https://www.cpfhub.io/openapi.json)
- **llms.txt:** [English](https://www.cpfhub.io/en/llms.txt) and [Portuguese](https://www.cpfhub.io/llms.txt)

---

## Português

**API de consulta de CPF para empresas e desenvolvedores.** Envie o CPF e receba nome, gênero e data de nascimento em JSON. Também dá para ver a situação cadastral na Receita Federal em tempo real e consultar listas em lote.

Com a mesma chave, você consulta CNPJ e faz a verificação de identidade (KYC) com documento, selfie e prova de vida.

O plano Grátis tem 50 créditos por mês, sem cartão. CPF não encontrado não consome crédito.

[Site](https://www.cpfhub.io) · [Documentação](https://www.cpfhub.io/documentacao/inicio) · [Preços](https://www.cpfhub.io/precos) · [Servidor MCP](https://www.cpfhub.io/documentacao/ai/mcp) · [Criar conta grátis](https://app.cpfhub.io)

<sub>CPFHub.io is a private company and is not affiliated with Receita Federal. Every lookup requires a legitimate purpose and a legal basis under LGPD, Brazil's data protection law. A CPFHub.io é uma empresa privada, sem vínculo com a Receita Federal.</sub>
