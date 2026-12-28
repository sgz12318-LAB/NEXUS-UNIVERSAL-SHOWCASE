# Roadmap

This roadmap is a plan, not a delivery commitment. Dates are omitted until scope, contributors, and hardware constraints are confirmed.

## Phase 0 — Public project foundation
- [x] Publish project overview and design intent.
- [x] Document proposed architecture and security principles.
- [ ] Choose and document the implementation stack.
- [ ] Add contribution and issue triage processes.
- [ ] Add an initial threat model and acceptance-test template.

## Phase 1 — Minimal local-first vertical slice
- [ ] Start the application locally.
- [ ] Connect one supported local inference runtime.
- [ ] Provide a basic chat/session interface.
- [ ] Add configuration validation and useful error messages.
- [ ] Demonstrate operation without a cloud model.

**Exit criteria:** a clean installation runs one documented local model and completes a reproducible test conversation.

## Phase 2 — Provider abstraction and routing
- [ ] Define a provider interface.
- [ ] Add one optional online provider adapter.
- [ ] Implement basic task routing and provider selection visibility.
- [ ] Handle rate limits, timeouts, and provider failures.
- [ ] Keep credentials outside source control.

**Exit criteria:** local and online providers can be selected without changing the user workflow, with privacy boundaries documented.

## Phase 3 — Knowledge and project context
- [ ] Add user-selected document ingestion.
- [ ] Implement retrieval with source references.
- [ ] Add project-level separation and access controls.
- [ ] Define retention, export, and deletion behavior.

**Exit criteria:** responses cite retrieved project passages and cannot silently cross project boundaries.

## Phase 4 — Tools and controlled agents
- [ ] Introduce a permissioned tool gateway.
- [ ] Add a small set of low-risk tools.
- [ ] Require confirmation for external writes and consequential actions.
- [ ] Add audit events, cancellation, and execution limits.
- [ ] Evaluate MCP adapter support.

**Exit criteria:** every tool call has a declared permission scope and produces an understandable result.

## Phase 5 — Coding and advanced workflows
- [ ] Repository indexing and dependency inspection.
- [ ] Isolated test execution.
- [ ] Multi-file patch proposal and review.
- [ ] Document and spreadsheet workflows.
- [ ] Optional creative-media integrations.

**Exit criteria:** workflows have repeatable tests and documented external dependencies.

## Phase 6 — Cross-platform hardening
- [ ] Desktop packaging and update process.
- [ ] Responsive web interface.
- [ ] Evaluate mobile companion support.
- [ ] Performance, accessibility, and compatibility tests.
- [ ] Backup, restore, and migration validation.

## Release discipline

A release must include version and supported environment, installation/upgrade instructions, known limitations, test evidence and failures, dependency/license notices, and security review status.

A feature is not complete merely because a design, prompt, or mock-up exists.
