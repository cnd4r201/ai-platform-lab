# ADR 0001: Build on free tiers and map each part to Azure

- **Status:** accepted
- **Date:** 2026-12-02

## Context

The goal is hands-on, explainable experience with an enterprise generative AI stack (Azure OpenAI, Azure AI Search, LangChain, LangGraph, Kubernetes, Terraform, Databricks, MLflow, AI governance). An Azure subscription with AI Search, Azure OpenAI and AKS running for months would cost far more than a learning project justifies.

## Decision

Build every part on tools with a free tier or an open-source equivalent, and keep a written mapping to its Azure counterpart (see the table in the README):

- hybrid retrieval in Postgres (pgvector + full-text search, fused with RRF), the same fusion method Azure AI Search uses;
- the OpenAI and Anthropic APIs directly, with a spending cap;
- Kubernetes on a laptop (kind), with the same manifests and Helm chart AKS would take;
- Terraform with the providers of the services actually used;
- Databricks Free Edition, which is the same product as Azure Databricks, for non-commercial learning.

## Consequences

- The concepts, the code and the trade-offs transfer directly; what does not transfer is the Azure-specific operation (identity, networking, quotas). That is stated plainly, never claimed.
- Optional final step: port the model and the search index to an Azure free account for one week, to run the same evals there.
- Some parts are deliberately not used where they would not pay off at this volume. Knowing when not to use Spark or Kubernetes is part of the exercise.
