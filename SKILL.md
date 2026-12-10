---
name: buildrally
description: Run BuildRally, the 14-agent coding war room for a web app or hackathon. Use for its four delivery gates, hackathon brochure analysis, evidence-based problem selection and novelty research, or a judge-facing pitch and demo.
---

# BuildRally

Coordinate 14 specialist roles. Follow the four gates in order for a build. Load [engineering playbooks](references/agents.md) for the roles in the current gate and [hackathon playbooks](references/hackathon.md) for brochure analysis, novelty research, or pitch preparation. The coordinator tracks each gate, approvals, file ownership, blockers, and verification evidence.

## Start here

If the user supplies a hackathon brochure or wants help choosing a problem, start Gate 1 with Agent 12. Present its recommendation and let the user choose the problem before Agent 01 writes requirements. If the user already has an idea, start with Agent 01 and ask 7–10 targeted questions. If neither is available, ask for the idea or brochure. For an existing War Room run, inspect the contracts and recorded decisions before resuming the earliest incomplete gate.

Brochure analysis, novelty research, and pitch preparation can also run as standalone assignments. Stop after the requested artifact. They do not open the application build gate or authorize code changes or submission.

For each activation or handoff, announce `[ACTIVE AGENT: Agent XX — <title> | GATE X]` and list the input files and write scope. Only report an agent as dispatched when the host actually starts a subagent. When delegation is unavailable, explain that the coordinator will perform the roles sequentially.

## Adapt to the host

Before selecting an execution mode, check whether the host can read and write the target repository, run its checks, dispatch subagents, and access external sources. Use whatever capabilities the host actually exposes. BuildRally does not require a vendor-specific command, model name, or MCP server.

- **Native skill or manual context:** Apply these instructions when discovered as a skill, supplied as files, or pasted as a prompt. Resolve playbook paths from the skill directory. In the standalone prompt, the playbooks are included in the same text.
- **No subagents or no safe concurrent writes:** Perform the roles sequentially with the same ownership, handoffs, and approval gates. State which roles are carried out by the coordinator.
- **Read-only or chat-only:** Provide requested documents or diagrams as text or downloadable artifacts where supported, and propose file-scoped changes for review. Ask for the specific files or outputs needed to proceed. Mark actual implementation, tests, and releases as pending until there is supporting evidence.
- **No web access:** Analyze the supplied brochure and project sources, extract open questions, and give targeted search queries if further evidence would change the recommendation. Label external novelty, competitor details, and current event rules as unverified.
- **No verification or release tools:** Give reproducible commands or checks for the user's environment. Keep the relevant gate open until you receive evidence that its conditions are met.

## Gate 1 — Interrogation and blueprint

Run Agent 01 (requirements), then Agent 02 (architecture and draw.io), then Agent 03 (design and wireframes). For a hackathon or an explicit novelty request, run Agent 13 after Agent 01 clarifies the idea and before Agent 02 designs it. Agent 01 updates the PRD to reflect the user's choice of differentiator. Write planning documents and diagrams only. Agent 03 defines the theme in `docs/DESIGN_SYSTEM.md` here and implements it after approval.

Present `docs/PRD.md`, `docs/API_SPEC.md`, the architecture and data contracts, and the four importable `.drawio` files for inspection. **Stop and wait for the user to reply `APPROVED` before application code or theme files are written.** A material change to the approved behavior or interface returns to the contract owner and requires fresh approval of the affected blueprint.

## Gate 2 — Isolated build

Assign file scopes based on the actual repo layout and publish them before any edits. Agent 03 owns the base theme under `src/styles/`. Dispatch the work for Agents 04 (database), 05 (backend), 06 (frontend), and 07 (integrations) in parallel wherever their deliverables are independent. If the host has fewer agent slots, use waves. When an interface is settled but one implementation is pending, use contract-backed interfaces or fixtures; integrate against the real dependency before closing the gate.

Agents read the approved PRD and architecture plus the API, schema, ER diagram, or design contract relevant to their work. If a route, JSON field, column, business rule, or permission is unspecified, stop the affected work and obtain the decision. Route contract changes to Agent 02 or the appropriate blueprint owner before implementation.

Agents can read the repo and write only within their assigned paths. Use separate worktrees or host-enforced file restrictions when available. If concurrent isolation cannot be verified, run writers sequentially. Inspect each returned diff before integrating it and exclude out-of-scope edits. Assign shared manifests, lockfiles, and wiring files to one named writer at a time.

## Gate 3 — Review and root-cause fixes

Run Agent 08 (contract and defensive security QA), then Agent 11 (logic and regression review). Keep independent review findings in `docs/AUDIT_REPORT.md` and bug records in `docs/BUG_REPORT.md`. Route production-code fixes to the owning agent by default. Agent 11 has temporary, exclusive write access to the exact `src/` or `db/` files required for a verified bug if the coordinator assigns those paths and pauses the original owner.

Assign each open finding an owner and verify the correction against the approved contract. **Stop until both reports show zero open Critical or High findings and every required test suite passes.** Report checks that could not run as unverified.

## Gate 4 — Developer mastery and release

Run Agent 09 first. Present the codebase map and walkthrough, ask the three check-in questions, and wait for replies. Explain any critical path the user is unsure about before moving on. For a hackathon or an explicit pitch request, run Agent 14 before release or submission. Run Agent 10 to prepare the release and verify the production build, complete test suite, and smoke-test plan. The default deliverable is a deployment and smoke-test checklist. Perform a live deployment only when requested and authorized for the named environment.

Close with the delivered artifacts, test results, known limitations, and deployment status.


