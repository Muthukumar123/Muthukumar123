# Muthukumar Vijayakumar

**Principal Solution Architect · Forward Deployed Engineer**  
Amsterdam · [LinkedIn](https://www.linkedin.com/in/muthukumar-vijayakumar-48435b76/)

I design payment and event-streaming platforms and write production code in C# and Python alongside client teams. I’ve spent 20 years in banking, insurance and financial services. Today I focus on building AI agents whose answers banking teams can verify.

At a pan-European digital bank in Luxembourg, I lead architecture and engineering for the enterprise integration platform. We’ve onboarded **8 business domains** and cut the time to integrate a new domain by **about 60%**. The platform handles **around 100,000 transactions a day**.

## How can an AI agent explain a rejected payment?

For [ISO 20022 Payment Investigation](https://github.com/Muthukumar123/iso20022-payment-evidence-investigation-mcp), I built a read-only Python server using the Model Context Protocol (MCP) so an agent can trace its answer back to the original payment messages.

In the [worked example](https://github.com/Muthukumar123/iso20022-payment-evidence-investigation-mcp/blob/main/docs/ISO20022_MCP_Happy_Path_Complete_Flow.md), the server matches a payment instruction (`pacs.008`) to its status report (`pacs.002`) using exact identifiers. The report gives `AC04` (closed account) as the reason for rejection. The agent can point to the XML fields where the bank reported that reason. An operator still needs to verify the account details before any retry.

The demo runs locally with synthetic messages. It cannot change or send a payment.

[Solution architecture](https://github.com/Muthukumar123/iso20022-payment-evidence-investigation-mcp/blob/main/docs/ISO20022_MCP_Solution_Architecture.md) · [Integration test](https://github.com/Muthukumar123/iso20022-payment-evidence-investigation-mcp/blob/main/tests/test_mcp_integration.py)

## More projects

| Project | What to explore |
| --- | --- |
| [Regulation Navigator](https://github.com/Muthukumar123/reg-nav-mvp) | A FastAPI service that retrieves relevant passages and uses Azure OpenAI to answer GDPR, PSD2, AML and MiFID II questions with citations. |
| [BCS ONE Platform](https://github.com/Muthukumar123/BCS-ONEPlatform) | A multi-tenant pilot that uses Entra ID and Open Policy Agent to control which HR and payroll records an AI agent can access. The records are synthetic. |
| [Azure document processing](https://github.com/Muthukumar123/document-upload-processing) | An event-driven pipeline using Azure Functions, Service Bus and Azure SQL. A test run processed 150 synthetic spreadsheets into 22,950 cases in 42.96 seconds with zero failed documents. |
| [Pulsar vs Azure Event Hubs](https://github.com/Muthukumar123/apache-pulsar-e2e-PoC) | A visual lab showing why a third consumer sits idle with two Event Hubs partitions and how a Pulsar shared subscription distributes work across all three. |
| [WebForms Document Viewer](https://github.com/Muthukumar123/WebFormsDocumentViewer) | My migration of an open-source WebForms control to ASP.NET Core on .NET 8, including the fix for a stored XSS vulnerability in the email converter. |
| [Badri TradeFlow](https://github.com/Muthukumar123/Project-Badri) | A working React and ASP.NET Core MVP for traders to track receivables, record payments and review invoices. Runs locally with role-based access. |

## Technical toolkit

| Area | Technologies and practices |
| --- | --- |
| Languages and frameworks | C#, .NET, Python, TypeScript, React, SQL |
| AI and agents | Azure OpenAI, Azure AI Search, RAG, MCP, LangGraph, agent evaluations, human review |
| Azure | Functions, Container Apps, Service Bus, Event Hubs, Cosmos DB, Azure SQL, Blob Storage, Key Vault, Application Insights |
| Integration | API Management, Dapr, CloudEvents, Schema Registry, Camunda 8, Apache Pulsar |
| Architecture | TOGAF 10, BIAN, domain-driven design, CQRS, event sourcing, architecture decision records |
| Delivery and security | Azure DevOps, GitHub Actions, Bicep, Terraform, Entra ID, OAuth 2.0, OpenID Connect, threat modelling |

**Certifications** · TOGAF 10 · Microsoft Certified: Azure DevOps Engineer Expert (AZ-400)  
**In progress** · Applied Agentic AI
