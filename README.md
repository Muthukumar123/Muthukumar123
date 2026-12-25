# Muthukumar Vijayakumar

**Principal Solution Architect · Forward Deployed Engineer**  
Amsterdam · [LinkedIn](https://www.linkedin.com/in/muthukumar-vijayakumar-48435b76/)

I design and build enterprise integration, payment and event-streaming platforms using Azure, C# and Python. I’m exploring how AI agents can work together and trace their answers back to source data.

## Agent-to-agent communication in multi-agent systems

How can one agent delegate an investigation and still verify the answer? Here’s a proposed extension to my read-only payment demo using synthetic data.

1. **Delegate the task.** A **LangChain** coordinator sends a case reference and a question to a **CrewAI** investigation team over the [Agent2Agent (A2A) protocol](https://a2a-protocol.org/latest/topics/a2a-and-mcp/). **LangGraph** tracks the task and its status.
2. **Gather and check evidence.** One agent calls the payment tools through the **Model Context Protocol (MCP)**. A second agent checks the proposed explanation against the source XML.
3. **Return the result.** The team sends the rejection code and supporting field references back over A2A. If the messages don’t match or evidence is missing, the coordinator pauses the workflow for human review.

## How can an AI agent explain a rejected payment?

For [ISO 20022 Payment Investigation](https://github.com/Muthukumar123/iso20022-payment-evidence-investigation-mcp), I built a read-only Python MCP server so an agent can trace its answer back to the original payment messages.

In the [synthetic example](https://github.com/Muthukumar123/iso20022-payment-evidence-investigation-mcp/blob/main/docs/ISO20022_MCP_Happy_Path_Complete_Flow.md), the server matches a payment instruction (`pacs.008`) to its status report (`pacs.002`) using exact identifiers. The report gives `AC04` (closed account) as the reason for rejection. The agent can point to the exact XML fields that support its answer. An operator still needs to verify the account details before any retry.

The demo runs locally. It cannot change or send a payment.

[Solution architecture](https://github.com/Muthukumar123/iso20022-payment-evidence-investigation-mcp/blob/main/docs/ISO20022_MCP_Solution_Architecture.md) · [Integration test](https://github.com/Muthukumar123/iso20022-payment-evidence-investigation-mcp/blob/main/tests/test_mcp_integration.py)

## More projects

| Project | What to explore |
| --- | --- |
| [Regulation Navigator](https://github.com/Muthukumar123/reg-nav-mvp) | A FastAPI service that retrieves relevant passages and uses Azure OpenAI to answer GDPR, PSD2, AML and MiFID II questions with citations. |
| Multi-tenant AI platform | A multi-tenant pilot that uses Entra ID and Open Policy Agent to control which HR and payroll records an AI agent can access. The records are synthetic. |
| [Azure document processing](https://github.com/Muthukumar123/document-upload-processing) | An event-driven pipeline using Azure Functions, Service Bus and Azure SQL. A test run processed 150 synthetic spreadsheets into 22,950 cases in 42.96 seconds with zero failed documents. |
| [Pulsar vs Azure Event Hubs](https://github.com/Muthukumar123/apache-pulsar-e2e-PoC) | A visual lab showing why a third consumer sits idle with two Event Hubs partitions and how a Pulsar shared subscription distributes work across all three. |
| [WebForms Document Viewer](https://github.com/Muthukumar123/WebFormsDocumentViewer) | My migration of an open-source WebForms control to ASP.NET Core on .NET 8, including the fix for a stored XSS vulnerability in the email converter. |
| Trader portal | A working React and ASP.NET Core MVP for traders to track receivables, record payments and review invoices. Runs locally with role-based access. |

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
