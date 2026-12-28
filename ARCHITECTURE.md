# Proposed Architecture

> This document describes a target architecture. It is not evidence that each component has already been implemented.

## 1. High-level layers

```text
User Interface (Desktop / Web)
          |
Application API and Session Manager
          |
Policy, Permission and Workflow Orchestrator
          |
  +-------+-----------+-------------+
  |                   |             |
Model Router       Tool Gateway   Knowledge Layer
  |                   |             |
Local Models      Approved Tools   Index / RAG
Online Providers  MCP Adapters     Project Sources
  |                   |             |
  +-------+-----------+-------------+
          |
Observability, Audit Events and Storage
```

## 2. Core components

### Interface layer
Provides chat, task status, settings, project selection, and approval prompts. Interfaces should call application APIs rather than access provider credentials directly.

### Application/API layer
Owns sessions, project boundaries, request validation, configuration, and stable internal contracts.

### Model router
Selects a configured model based on task type, capability, privacy policy, availability, latency, and user preferences. It should expose the selected provider and relevant limitations.

### Provider adapters
Normalize requests and responses from local runtimes and approved online providers. Each adapter should declare supported features, context limits, configuration requirements, and failure modes.

### Agent/workflow orchestrator
Breaks approved tasks into steps, tracks state, and enforces limits. High-impact actions require user confirmation. Agents must not receive unrestricted access by default.

### Tool gateway
Provides a controlled interface to tools such as file operations, search, code execution, and integrations. Apply allowlists, scoped permissions, timeouts, and audit records.

### Knowledge and retrieval
Stores user-approved project information, indexes supported sources, and retrieves relevant passages. Source attribution and deletion/update behavior should be designed into this layer.

### Observability and audit
Records operational events without unnecessarily logging secrets or sensitive content. It should make failures and tool actions understandable.

## 3. Trust boundaries

Treat these as separate trust zones:
1. User interface and local user session.
2. Local application services and storage.
3. Local model runtime and extensions.
4. External model/provider services.
5. Third-party tools and remote websites.

Data crossing a boundary must be minimized and governed by explicit configuration. Retrieved web pages, documents, and tool outputs are untrusted input and must never override system policy.

## 4. Suggested request lifecycle

1. Validate the request and selected project.
2. Determine data sensitivity and applicable permissions.
3. Select a model or ask the user to choose.
4. Retrieve only authorized context.
5. Plan steps and identify required tools.
6. Request confirmation before consequential actions.
7. Execute through scoped adapters.
8. Validate results and preserve source references.
9. Present completion status, errors, and limitations.
10. Store only context the user has allowed.

## 5. Reliability requirements

- Timeouts and cancellation for external calls.
- Retries only for safe, idempotent operations.
- Explicit handling of provider rate limits and unavailable models.
- Schema validation for tool inputs and outputs.
- Sandboxed execution for untrusted code where supported.
- Versioned configuration and migration tests.
- Recovery and backup procedures.

## 6. Decisions still required

Document the rationale and test evidence before finalizing the application stack, local inference runtime, storage/vector index, agent orchestration, MCP permission model, desktop packaging, supported operating systems, minimum hardware, and logging/retention defaults.
