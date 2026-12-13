# DocFlow MCP Server

Private e-signature for AI agents — pay only per successfully signed document. Documents are never stored readable; signers are free.

- **Endpoint:** https://getdocflow.eu/mcp (Streamable HTTP)
- **Auth:** OAuth 2.1 (PKCE S256) or Bearer API key (`df_test_` / `df_live_`)
- **Registry:** `eu.getdocflow/docflow`
- **Tools (9):** create, get, list, download signed PDF, audit trail, cancel, remind signer, replace signer, request feature
- **Pricing:** 10 free signed docs/month, then $0.40-$0.60 per signed document. Unsigned/declined/expired/test = $0. Billing not yet enabled (beta).
- **Trust:** https://getdocflow.eu/trust · **Sandbox:** https://getdocflow.eu/sandbox · **Privacy:** https://getdocflow.eu/privacy · **Terms:** https://getdocflow.eu/terms

## VS Code / Copilot
Add MCP server URL `https://getdocflow.eu/mcp` (type: http). OAuth consent opens in browser.

## Claude / ChatGPT
Add custom connector with URL `https://getdocflow.eu/mcp`.

Honest limits: beta, no SLA, simple electronic signature (SES) — not AES/QES/QTSP, no SOC 2/ISO yet.

License: MIT for docs/config in this repo; hosted service proprietary under DocFlow terms.
