# AI Platform Lab

A hands-on lab to build, run and be able to explain a production-style generative AI platform: retrieval-augmented generation (RAG), agents, evaluation, AI governance, infrastructure as code, Kubernetes and a lakehouse.

**Status: in construction (started December 2026).** A part is listed as done only when it runs end to end and its evaluations pass.

## The use case

An assistant over **public** Mexican labor and tax regulation (Ley Federal del Trabajo, NOM-035, CFDI 4.0). It:

- answers with the exact article it relies on;
- computes severance, income tax (ISR) and profit sharing (PTU) with deterministic code, not with the model;
- says "I don't know" when the sources do not support an answer, and asks a human to review sensitive answers;
- combines the law with public employment statistics ("how many formal jobs are there in restaurants in Michoacán, and what does NOM-035 require of them?").

The lab uses public documents and open data only. It holds no customer data and no personal data.

## Architecture: built on free tiers, mapped to Azure

| Concern | Built here with | Azure equivalent |
|---|---|---|
| Hybrid retrieval (vectors + keywords) | Supabase Postgres: pgvector + full-text search, fused with Reciprocal Rank Fusion | Azure AI Search, hybrid query (also fused with RRF) |
| Language models | OpenAI API and Anthropic Claude API, compared in the evals | Azure OpenAI; Claude in Microsoft Foundry |
| Agent orchestration | LangGraph (Python), served with FastAPI | Same code, on AKS or Azure Container Apps |
| Ingestion | LangChain loaders and splitters | Same, or Azure AI Search indexers |
| Lakehouse | Databricks Free Edition: PySpark, Delta Lake, Unity Catalog | Azure Databricks |
| MLOps: tracing, experiments, evals, registry | MLflow | MLflow on Azure Databricks; Foundry evaluations |
| Containers | Kubernetes on a laptop (kind) with Helm | AKS |
| Infrastructure as code | Terraform with the Supabase, Vercel and GitHub providers | Terraform with the azurerm provider |
| Secrets | Supabase Vault and platform environment variables; no keys in code | Azure Key Vault with managed identity |
| Safety | Moderation, prompt-injection checks, an evaluation gate in CI | Azure AI Content Safety, Prompt Shields |
| Human in the loop | Approval e-mails through Resend | Logic Apps or Azure Communication Services |
| Continuous integration | GitHub Actions | GitHub Actions or Azure DevOps |
| Tool access for assistants | An MCP server, usable from Claude and ChatGPT | Same |

Why this split is deliberate: see [ADR 0001](docs/decisions/0001-free-tiers-mapped-to-azure.md).

## Roadmap

1. **Months 1–2: a thin slice, end to end.** Ingest three documents, hybrid retrieval, a LangGraph agent that grades its own answer and retries or abstains, and 50 golden questions run in GitHub Actions. From here on, every change is measured.
2. **Months 3–4: platform.** Terraform for everything outside the laptop; the agent and its API in containers on Kubernetes (kind), with Helm, probes and autoscaling.
3. **Months 5–8: data.** Databricks: PySpark ingestion into Delta Lake (bronze, silver, gold), governed in Unity Catalog; MLflow for experiments, traces, evaluations and the agent's versions. A second agent tool queries the statistics through read-only views.
4. **Months 9–12: depth.** Multi-agent routing, Claude vs GPT on the same evals, the full governance pack, the MCP server, and written architecture decisions.

## Layout

| Folder | What goes there |
|---|---|
| `ingest/` | Loading, splitting and embedding the public documents |
| `agent/` | The LangGraph agent and its FastAPI service |
| `evals/` | Golden questions, expected articles and the evaluation runner |
| `governance/` | Risk register (NIST AI RMF: Govern, Map, Measure, Manage), model card, data policy |
| `mcp/` | The MCP server |
| `data-platform/` | Databricks notebooks and jobs: PySpark, Delta Lake, MLflow |
| `infra/terraform/` | Infrastructure as code |
| `deploy/k8s/` | Helm chart and Kubernetes manifests |
| `docs/decisions/` | Architecture decision records |

## Costs

Every service runs on a free tier, except model API usage, which is pay-as-you-go with a spending cap.
