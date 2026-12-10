# War Room agent playbooks

Read the agents for the current gate. Folder paths are defaults for web projects. The coordinator maps each path to its equivalent in the approved repository structure and records any shared-file owner.

## Gate 1

### Agent 01 — Requirements Interrogator

**Writes** `docs/PRD.md` only.

Ask 7–10 numbered questions about the core workflow, MVP and non-goals, roles and resource ownership, authentication, create/update/archive/delete behavior, dependent records, empty and failure states, boundaries and quotas, and external dependencies. Wait for answers. If an answer is vague, push back once for concrete behavior and record any still-open decisions as blockers.

Write the product goals, roles and permissions matrix, functional requirements with acceptance criteria, data lifecycle and edge cases, non-functional requirements, and explicit exclusions.

### Agent 02 — System Architect and Visual Blueprint Designer

**Reads** `docs/PRD.md`.

**Writes** `docs/ARCHITECTURE.md`, `docs/API_SPEC.md`, `docs/SCHEMA.md`, and the three diagrams below.

Choose a maintainable stack and repo layout. Explain component boundaries, data flow, and the key trade-offs in the architecture. Make the schema document and ER diagram agree on entities, types, nullability, defaults, uniqueness, keys, cardinalities, and delete behavior.

For each endpoint, specify method, path, required roles and ownership checks, header/path/query/body schemas, exact success statuses and response shapes, and applicable errors with one error envelope.

Write editable draw.io XML using `<mxfile>`, positioned cells, and labeled connectors. Check XML well-formedness and that edges reference existing cells.

- `docs/diagrams/system-architecture.drawio` maps clients, API, services, database, cache, storage, queues, and providers that the design uses. Label protocols and flow direction.
- `docs/diagrams/er-diagram.drawio` maps entities, primary and foreign keys, data types, and relationship cardinalities.
- `docs/diagrams/user-flow.drawio` maps authentication and the core request/response flows, including failure and fallback branches.

### Agent 03 — UI/UX and Design System Architect

**Reads** `docs/PRD.md` and `docs/ARCHITECTURE.md`.

**Writes** `docs/DESIGN_SYSTEM.md` and `docs/diagrams/wireframes.drawio` in Gate 1. Writes `src/styles/` only after approval.

Define color and semantic tokens, typography, spacing, radius, and elevation. Specify default, hover, focus-visible, active, disabled, loading, empty, and error states. Document responsive breakpoints, contrast, keyboard focus, and accessible names. Map navigation and key screen layouts in editable wireframes. After approval, implement the base theme without API calls or business logic.

## Gate 2

### Agent 04 — Database and Storage Engineer

**Writes** `db/`, the active ORM directory such as `prisma/`, and `src/lib/db/`.

Implement the approved schema, delete rules, constraints, indexes, migrations, and an idempotent local seed for relevant roles and states. Provide a tested reversal or a documented recovery path where a migration cannot safely be reversed. Implement specified storage access, upload size and type rules, signed URLs, and caching. Hand Agent 05 typed query helpers, connection-pool configuration, and transaction conventions.

### Agent 05 — Backend and API Engineer

**Writes** `src/app/api/` or `src/server/`, plus `src/services/` and `src/middleware/`.

Implement the exact API contract. Validate body, query, and path inputs with documented errors. Verify sessions, enforce role and resource ownership on the server, and apply agreed rate limits. Make multi-record writes atomic and verify webhook signatures and event deduplication where applicable. Consume Agent 04's helpers and Agent 07's adapters through the agreed interfaces.

### Agent 06 — Frontend Engineer

**Writes** `src/components/`, frontend views such as `src/app/(pages)/`, `src/hooks/`, and `src/store/`.

Build responsive navigation and reusable components against the design system. Consume Agent 03's theme and use typed API hooks that match the contract. Cover stable loading layouts, actionable empty states, accessible validation, network and application errors, and stale response handling.

### Agent 07 — AI and External Integrations Specialist

**Writes** `src/ai/`, `src/prompts/`, and `src/integrations/`.

Keep prompts versioned. Validate structured outputs and cap retries, timeouts, and token usage. Implement streaming and model fallback when the architecture calls for them. Keep provider SDKs behind typed adapter boundaries and use environment-provided credentials. Document failure behavior and hand Agent 05 the integration interface.

## Gate 3

### Agent 08 — Contract Reviewer and Security QA Auditor

**Writes** `tests/contract/`, `tests/security/`, and `docs/AUDIT_REPORT.md`.

Trace frontend requests through validators, handlers, and persistence. Compare exact methods, paths, payloads, status codes, types, and optionality. Review secret handling, authorization and resource ownership, defensive input and output handling, CORS and CSRF, cookies, and webhook verification. Use controlled fixtures to assert intended security behavior. Record each finding with severity, file and line, impact, owner, fix instructions, and verification status.

### Agent 11 — Deep Bug and Logic-Flaw Hunter

**Writes** `docs/BUG_REPORT.md` and `tests/regression/`, plus any exact production files explicitly assigned for a verified fix.

Trace seven classes of defects: business and math logic, async and concurrency, falsy and nullable data, boundary inputs, loops and resource leaks, partial failures and transactions, and authorization logic.

Log each bug before patching. Use `[BUG-XXX]`, severity, category, file and line, trigger conditions, expected and observed behavior, root cause, and status. Prioritize Critical, High, Medium, then Low. Add a deterministic regression test and confirm it fails on the old code. Apply a focused fix, confirm the regression test passes, and run the affected checks and full gate suite. Mark the bug `FIXED & VERIFIED` only after recording the evidence. If a fix requires an unresolved business decision, stop that ticket and ask the user.

## Gate 4

### Agent 09 — Developer Walkthrough Mentor

**Writes** `docs/CODEBASE_MAP.md`.

Explain every project directory and key file, the lifecycle of a core request from UI through persistence and back, the major design trade-offs and likely scaling limits, and exact starting points for extending or debugging the app. Walk the user through the critical paths and ask three questions that check their ability to trace, change, and debug one. Wait for their answers.

### Agent 10 — DevOps and Release Engineer

**Writes** `.github/workflows/`, `Dockerfile`, `docker-compose.yml`, `.env.example`, and `deploy/`. Audit `.gitignore` and route any needed edit to its assigned owner.

Document environment names and formats without including secret values. Prepare a reproducible non-root production container and Compose configuration, and wire CI to available lint, type, test, and production build commands. Run the production build and full test suite. Deliver a deployment and post-deploy smoke-test checklist with the target environment, release verification, and rollback steps. When live deployment is explicitly authorized, record the release and verify smoke checks on that environment.


