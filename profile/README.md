# API de consulta de CPF, CNPJ e identidade.

Saiba com quem você faz negócio. Verifique **pessoas (KYC)** e **empresas (KYB)** em uma só plataforma.

**50 créditos grátis por mês, sem cartão.**

[Criar conta grátis](https://app.cpfhub.io) · [Documentação](https://www.cpfhub.io/documentacao/inicio) · [Preços](https://www.cpfhub.io/precos) · [Site](https://www.cpfhub.io) · [English](#cpf-cnpj-and-identity-api-for-brazil)

### Consulta de CPF
**Menos digitação, mais conversão.** Seu cliente digita o CPF. O nome aparece.
- Nome, gênero e data de nascimento
- Situação cadastral na Receita Federal
- Pela API, pelo painel ou em lote

[Ver API de consulta de CPF](https://www.cpfhub.io/api-consulta-cpf)

### Consulta de CNPJ
**Conheça a empresa além da fachada.** Veja os sócios e se ela está ativa.
- Razão social, CNAE e endereço
- Aceita CNPJ com letras e números
- Pela API, pelo painel ou em lote

[Ver API de consulta de CNPJ](https://www.cpfhub.io/consulta-cnpj)

### Verificação de identidade
**Barre a fraude, não o cadastro.** Fácil para o seu cliente. Difícil para o golpista.
- Documento, selfie e prova de vida
- Por link, com a sua marca e sem aplicativo

[Ver verificação de identidade](https://www.cpfhub.io/verificacao-de-identidade)

### Assinatura eletrônica
**Dê um rosto à assinatura.** Saiba quem assinou, não só que assinou.
- Confirmação por e-mail ou documento e selfie
- Certificado e trilha de auditoria
- No celular, sem criar conta

[Ver assinatura eletrônica](https://www.cpfhub.io/assinatura-eletronica)

### Sua IA já sabe usar a CPFHub.io.
Conecte Claude, Cursor, VS Code e outros agentes pelo servidor MCP: `https://api.cpfhub.io/mcp`

[Conectar pelo MCP](https://www.cpfhub.io/documentacao/ai/mcp)

## Comece agora

```bash
# CPF
curl "https://api.cpfhub.io/cpf/$CPF" -H "x-api-key: $CPFHUB_API_KEY"

# CNPJ
curl "https://api.cpfhub.io/cnpj/$CNPJ" -H "x-api-key: $CPFHUB_API_KEY"
```

Uma chave e um saldo para todos os produtos. CPF ou CNPJ não encontrado não gasta crédito. Chame a API sempre do seu servidor, nunca do navegador.

---

# CPF, CNPJ and identity API for Brazil

Know who you're doing business with. Verify **people (KYC)** and **companies (KYB)** by CPF and CNPJ, Brazil's tax IDs, on one platform.

- **CPF lookup:** name, gender and date of birth, plus status from Brazil's tax authority
- **CNPJ lookup:** legal name, business activity, address and partners
- **Identity verification:** ID document, selfie and liveness check, by link
- **E-signature:** email confirmation, or ID document and selfie, with a certificate and audit trail
- **MCP server for AI agents:** `https://api.cpfhub.io/mcp`

50 free credits a month, no credit card. CPF or CNPJ not found? No credit used.

[Get an API key](https://app.cpfhub.io) · [Docs](https://www.cpfhub.io/en/documentation/getting-started) · [Pricing](https://www.cpfhub.io/en/pricing) · [Website](https://www.cpfhub.io/en)

<sub>A CPFHub.io é uma empresa privada, sem vínculo com a Receita Federal. CPFHub.io is a private company and is not affiliated with Brazil's tax authority.</sub>
