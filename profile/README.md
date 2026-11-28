# Becda

**Your software learns from your experts. When it is not sure, it does not make things up.**
*Yazılımınız uzmanlarınızdan öğrensin. Emin değilse uydurmasın.*

Becda is a deterministic, CPU-only decision API that ERP, e-invoice and accounting software teams embed into their products. Each customer runs as an isolated tenant: Becda learns from past expert-approved records (such as ledger account codes on invoice lines), automates routine entries when confident, and routes uncertain entries to a person with a clear reason.

No external LLM sits in the decision path. Hard company and compliance rules can be enforced before and after Becda via visual Decision Rules.

---

## Public Repositories (Connectors, MCP & Starter Kits)

| Repository | Purpose | License |
|---|---|---|
| [`becda/becda-mcp`](https://github.com/becda/becda-mcp) | Official Model Context Protocol (MCP) server for AI agents (predict, explain, rule summary/simulate/telemetry, draft-only staging) | MIT |
| [`becda/n8n-nodes-becda`](https://github.com/becda/n8n-nodes-becda) | Official n8n community node (7 operations on `/v2`, zero external runtime deps) | MIT |
| [`becda/becda-odoo`](https://github.com/becda/becda-odoo) | Official Odoo 17 & 18 accounting plugin (vendor bill account suggestions, warm-up wizard, rollback) | LGPL-3.0 |
| [`becda/becda-ubl-tr`](https://github.com/becda/becda-ubl-tr) | Türkiye e-Invoice (UBL-TR) starter kit (Python, .NET 8 C#, Postman, OpenAPI 3.1, Decision Rule templates) | MIT |

> **Note:** Becda's decision engine core is proprietary software. All integration connectors, MCP servers and starter kits above are open source.

---

## Documentation & Trust

- **Website & Free 14-Day Sandbox:** [becda.com](https://becda.com)
- **Open API Reference & OpenAPI 3.1:** [becda.com/belgeler](https://becda.com/belgeler) · [`openapi.json`](https://becda.com/openapi.json)
- **User Guide (TR / EN):** [becda.com/rehber](https://becda.com/rehber)
- **Blind Benchmarks (Weak Results Included):** [becda.com/olcum](https://becda.com/olcum)
- **1-Page Security Architecture Summary:** [becda.com/guvenlik](https://becda.com/guvenlik)
- **Contact:** [sales@becda.com](mailto:sales@becda.com) · [support@becda.com](mailto:support@becda.com)
