# Muthukumar Vijayakumar

**Principal Solution Architect · Forward Deployed Engineer (hands-on)** · 20 years in banking, insurance and financial services · Amsterdam

I embed with client teams, work out what they actually need, and build it through to production.
I design payment, integration and event-streaming platforms for regulated banks, and I still write
the critical code myself (C#/.NET, Python, Azure, DevSecOps). My current focus is making AI agents
safe, governed and reliable in regulated financial systems.

At a pan-European digital bank in Luxembourg I lead the architecture and engineering of the enterprise
integration platform: 8 business domains onboarded, ~60% shorter integration lead time for a new domain,
~100,000 transactions a day.

## Projects

### AI and agents for regulated finance
- **[iso20022-payment-evidence-investigation-mcp](https://github.com/Muthukumar123/iso20022-payment-evidence-investigation-mcp)**:
  read-only Python MCP server with six tools to parse, validate, explain and investigate ISO 20022
  `pacs.008` / `pacs.002` payments. Free text is treated as untrusted input (prompt-injection and XXE
  defences); includes a pytest suite and an evaluation task set for banking agents.
- **[reg-nav-mvp](https://github.com/Muthukumar123/reg-nav-mvp)**:
  Regulation Navigator, a RAG system for GDPR, PSD2, AML and MiFID II questions, with grounded
  answers, citations and hallucination controls (FastAPI, Azure OpenAI, Azure AI Search).
- **[BCS-ONEPlatform](https://github.com/Muthukumar123/BCS-ONEPlatform)**:
  governed, multi-tenant AI + MCP integration platform pilot (Entra ID, OPA policy, LangGraph
  orchestration, MCP capabilities, Azure OpenAI). Business data in the pilot is synthetic.

### Azure and event-driven engineering
- **[document-upload-processing](https://github.com/Muthukumar123/document-upload-processing)**:
  event-driven Azure document ingestion (Functions, Service Bus, Azure SQL, Bicep, OIDC CI/CD).
  Benchmarked at 150 documents / 22,950 cases in ~43 s with zero failures.
- **[apache-pulsar-e2e-PoC](https://github.com/Muthukumar123/apache-pulsar-e2e-PoC)**:
  visual lab comparing how Apache Pulsar shared subscriptions and Azure Event Hubs consumer groups
  distribute work.
- **[WebFormsDocumentViewer](https://github.com/Muthukumar123/WebFormsDocumentViewer)**:
  migration of an open-source ASP.NET WebForms control to .NET 8 / ASP.NET Core, with migration plan,
  tests and architecture documentation, plus a security review that found and fixed a stored XSS issue.

### In progress
- **[Project-Badri](https://github.com/Muthukumar123/Project-Badri)**:
  Badri TradeFlow, an early .NET 10 / React starter for a distribution SaaS. Local development
  scaffold only, not a production product.

## Tools and skills

| Area | Stack |
|---|---|
| AI and agents | Azure OpenAI, RAG, MCP, LangGraph, evaluation and guardrails, human-in-the-loop controls |
| Languages | C#/.NET (2.0 to 8+), Python, TypeScript/React, SQL |
| Azure | Functions, Container Apps, Service Bus, Event Hubs, Cosmos DB, Azure SQL, Blob Storage, AI Search, Key Vault, Application Insights |
| Integration | Dapr, CloudEvents, Schema Registry, API Management, Camunda 8, Apache Pulsar |
| Architecture | TOGAF 10, BIAN, DDD, CQRS, event sourcing, ADRs, reference architectures |
| Delivery and security | Azure DevOps, GitHub Actions, Bicep, Terraform, Entra ID, OAuth 2.0 / OIDC, threat modelling |

**Certifications:** TOGAF 10 · Microsoft Certified: Azure DevOps Engineer Expert (AZ-400) · Applied Agentic AI (in progress)

## Focus areas
Agentic AI in BFSI · Evals and guardrails · Payments (ISO 20022, PSD2) · Event-driven architecture · Azure

📫 [LinkedIn](https://www.linkedin.com/in/muthukumar-vijayakumar-48435b76/)
