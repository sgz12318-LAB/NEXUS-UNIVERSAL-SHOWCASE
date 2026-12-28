# Project Overview

## 1. Summary

NEXUS Universal is a planned personal AI workspace focused on bringing multiple AI engines and practical tools into a single, modular environment. Its central idea is to coordinate models and tools rather than depend on one model or provider for every task.

The project emphasizes local-first operation, extensibility, transparent capability status, and user control.

## 2. Problem being explored

Working across research, software development, documents, and creative tasks often requires switching between separate applications and providers. Context, permissions, files, and workflows become fragmented.

NEXUS explores a common workspace that can select an appropriate model or agent, connect approved tools, reuse project context with controlled retrieval, keep suitable workloads on-device, and present execution status consistently.

These are design goals, not assertions that all integrations currently exist.

## 3. Intended use cases

- Summarize user-approved local documents with a local model.
- Route a coding task to a configured coding agent.
- Search approved sources and produce a cited research brief.
- Create or transform documents using user-approved tools.
- Run repeatable workflows with explicit confirmation for consequential actions.

## 4. Scope

### In scope
- Model/provider abstraction.
- Local model runtime integration.
- Online provider adapters where credentials and terms permit.
- Agent and tool orchestration.
- Retrieval-augmented generation (RAG) and project knowledge.
- Workflow automation with permission boundaries.
- Desktop/web interface concepts.
- Testing, observability, and security controls.

### Not claimed in this showcase
- Parity with commercial AI products.
- Autonomous access to every application or device.
- Distribution of proprietary model weights or bypassing provider restrictions.
- A guarantee that every planned capability works offline or at zero cost.
- Publication of private project records, credentials, or user data.

## 5. Non-functional goals

- **Privacy:** minimize data sent to external services and disclose external processing.
- **Reliability:** validate inputs and outputs; provide clear error states.
- **Maintainability:** use modular interfaces and documented dependencies.
- **Portability:** isolate operating-system-specific behavior.
- **Cost awareness:** show provider usage and avoid implying third-party services are unlimited or free.
- **Accessibility:** support keyboard navigation and clear status messages.

## 6. Success criteria

1. Documented architecture and threat model.
2. Working vertical slice with a defined local model.
3. Provider adapter with safe credential handling.
4. Tool execution gated by permissions.
5. Automated tests for routing, failures, and data boundaries.
6. Repeatable installation and upgrade procedure.
7. Published limitations and test results.

## 7. Status vocabulary

- **Planned:** described in the roadmap, not implemented.
- **In progress:** implementation has started, but acceptance criteria are not met.
- **Implemented:** code exists and can be inspected.
- **Tested:** a named test was run and its result recorded.
- **Experimental:** available for evaluation but not supported as stable.
- **Not supported:** explicitly outside current scope.

Do not label a feature tested without test evidence.
