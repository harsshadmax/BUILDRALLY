# BuildRally

BuildRally is a Codex skill for taking a web app or hackathon project from a rough idea to a reviewed, release-ready build. Invoke it with `$buildrally` in the project you want to work on. It coordinates 14 specialist roles across four gates, asks for blueprint approval before implementation, and keeps research, engineering, and pitch work tied to evidence.

Use the full workflow to build a project. Use the hackathon roles on their own when you only want to choose a problem, find a realistic differentiator, or prepare a pitch. BuildRally is a standalone skill and has no dependency on Ratifix.

## Install in Codex

You need a local Codex client and Git for the clone commands. Install the entire skill folder so that `SKILL.md` can open both files in `references/`. BuildRally itself is instruction-only and needs no package install, API key, or MCP server to load. Web search, subagent delegation, and deployments use the tools and permissions available in your Codex environment. [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills)

### Use BuildRally in all your projects

On macOS or Linux:

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/harsshadmax/BUILDRALLY.git "$HOME/.agents/skills/buildrally"
```

On Windows PowerShell:

```powershell
$skillRoot = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
git clone https://github.com/harsshadmax/BUILDRALLY.git (Join-Path $skillRoot 'buildrally')
```

### Share BuildRally with one repository

Download or clone BuildRally outside the target repository. At the root of the target repository, create `.agents/skills/buildrally/`. Copy the contents of the skill into that directory, leaving out the source checkout's `.git` directory. Commit the resulting files to the target repository if you want teammates to have the same skill. Use either this location or the user-scoped location for a given project to avoid duplicate entries. [Codex skill discovery paths](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

The project-scoped installation should look like this:

```text
your-project/
└── .agents/
    └── skills/
        └── buildrally/
            ├── SKILL.md
            └── references/
                ├── agents.md
                └── hackathon.md
```

### Confirm the installation

Open the target project in Codex and type `$buildrally` in a prompt. In the CLI or IDE extension, you can also use `/skills` to find it. Try `$buildrally I have a web app idea. Start with the requirements interview and wait for my answers.` The first response should identify Agent 01 and ask for your idea if you have not supplied one. If the skill does not appear, check the folder structure and restart Codex. [Invoking and discovering skills](https://learn.chatgpt.com/docs/build-skills)

## How the workflow runs

BuildRally uses roles to assign ownership. The 14 roles do not all run on every prompt. A brochure can activate Agent 12 before requirements, and hackathon work can add novelty research before architecture and pitch preparation before release. The coordinator announces the active role, its inputs, and its write scope. It delegates to actual subagents when the host allows it. Otherwise it performs the roles sequentially and reports that choice.

```mermaid
flowchart TD
    START["App idea or hackathon brochure"] --> SOURCE{"Brochure or problem selection?"}
    SOURCE -->|Yes| A12["12 · Read rules and shortlist problems"]
    A12 --> PICK["Developer chooses a problem"]
    PICK --> A01
    SOURCE -->|No| A01["01 · Clarify requirements"]
    A01 --> RESEARCH{"Hackathon or novelty requested?"}
    RESEARCH -->|Yes| A13["13 · Research prior art and select a differentiator"]
    A13 --> A02
    RESEARCH -->|No| A02["02 · Architecture, API, schema, and diagrams"]
    A02 --> A03["03 · Design system and wireframes"]
    A03 --> APPROVAL{"Gate 1 · Developer replies APPROVED?"}
    APPROVAL -->|Revise| A01
    APPROVAL -->|Approve| BUILD["Gate 2 · Theme and scoped build tasks"]
    BUILD --> REVIEW["Gate 3 · 08 reviews contracts and security, then 11 checks logic"]
    REVIEW --> CHECK{"Required tests pass and zero open Critical or High?"}
    CHECK -->|No| FIX["Owning agent fixes findings and reruns checks"]
    FIX --> REVIEW
    CHECK -->|Yes| WALK["Gate 4 · 09 walks through the code and checks understanding"]
    WALK --> PITCH{"Hackathon or pitch requested?"}
    PITCH -->|Yes| A14["14 · Prepare evidence-backed pitch and demo"]
    A14 --> RELEASE
    PITCH -->|No| RELEASE["10 · Verify production build and prepare release checklist"]
    RELEASE --> SHIP{"Live deployment requested and authorized?"}
    SHIP -->|Yes| DEPLOY["Deploy and run smoke checks"]
    SHIP -->|No| READY["Hand off verified build and release checklist"]
```

### Gate 1 · Requirements and blueprint

Agent 01 asks 7–10 questions about users, permissions, the MVP, data lifecycle, and failure behavior. Once those decisions are clear, Agent 02 defines the architecture, exact API and schema contracts, and editable draw.io system, ER, and user-flow diagrams. Agent 03 adds the design system and wireframes. Review the artifacts and reply `APPROVED` when you're ready for implementation. If you ask for a material change to approved behavior or interfaces, revisit the affected contract and approve the revision before the affected implementation resumes.

### Gate 2 · Isolated implementation

Agent 03 writes the approved base theme. Database, backend, frontend, and external integrations work can proceed in parallel when file ownership and dependencies allow it. The coordinator assigns shared files, such as manifests and lockfiles, to one writer at a time. An agent that finds a missing route, schema field, or permission rule flags it for the contract owner. The build integrates against the real dependencies before this gate closes.

```mermaid
flowchart LR
    PLAN["Approved contracts"] --> THEME["03 · Base theme"]
    PLAN --> DB["04 · Database and storage"]
    PLAN --> API["05 · Backend and authentication"]
    PLAN --> UI["06 · Frontend"]
    PLAN --> AI["07 · AI and external integrations"]
    DB -->|Query interfaces| API
    AI -->|Provider adapters| API
    THEME -->|Design tokens| UI
    API -->|Contract-matched endpoints| UI
    API --> VERIFY["Integrated build"]
    UI --> VERIFY
```

### Gate 3 · Review and regression checks

Agent 08 checks whether the frontend, API, and database match the contracts and records defensive security findings. Agent 11 investigates logic, concurrency, data boundaries, resource handling, and partial failures. Fixes stay with the owner or go to Agent 11 with exclusive write access to the exact files. A bug is verified after its targeted regression check and the required checks pass. The gate stays open until there are no unresolved Critical or High findings and the required test suites pass.

### Gate 4 · Walkthrough and release

Agent 09 maps the key files and traces the app's core workflow, then asks three questions to check you can explain and maintain it. Agent 14 prepares the pitch and demo when requested. Agent 10 checks the production build, the full test suite, and release readiness, then delivers deployment and smoke-test steps. Live deployment requires your authorization for the named environment.

## The 14 specialist roles

| Agent | Role | Main handoff |
| --- | --- | --- |
| 01 | Requirements interrogator | Product goals, permissions, acceptance criteria, and failure states in `docs/PRD.md` |
| 02 | System architect | `docs/ARCHITECTURE.md`, `docs/API_SPEC.md`, `docs/SCHEMA.md`, and three architecture/data/flow diagrams |
| 03 | UI/UX designer | `docs/DESIGN_SYSTEM.md`, editable wireframes, and the base theme after approval |
| 04 | Database and storage engineer | Schemas, migrations, constraints, seeds, storage rules, and query helpers |
| 05 | Backend and API engineer | Contract-matched endpoints, authentication, authorization, transactions, and webhooks where applicable |
| 06 | Frontend engineer | Responsive UI, typed API hooks, and loading, empty, and error states |
| 07 | AI and integrations engineer | Provider adapters, versioned prompts, output validation, timeouts, and fallback behavior where applicable |
| 08 | Contract and security reviewer | Contract and security tests plus `docs/AUDIT_REPORT.md` |
| 09 | Developer walkthrough mentor | `docs/CODEBASE_MAP.md` and three walkthrough questions |
| 10 | DevOps and release engineer | Build and test verification, CI or deployment artifacts, and a smoke-test checklist |
| 11 | Bug and logic reviewer | Reproductions, regression tests, focused fixes, and `docs/BUG_REPORT.md` |
| 12 | Hackathon analyst | Brochure rules, rubric, shortlist, and recommendation in `docs/HACKATHON_BRIEF.md` |
| 13 | Novelty researcher | Prior art, a feasible differentiator, and a demo test in `docs/NOVELTY_BRIEF.md` |
| 14 | Pitch strategist | Timed script, demo plan, fallback, and judge Q&A in `docs/PITCH_BRIEF.md` |

The file scopes and detailed handoffs live in the [engineering playbooks](references/agents.md) and [hackathon playbooks](references/hackathon.md).

## Example prompts

### Run the full workflow

> $buildrally Build a workshop registration app in this repository. Participants can join a workshop or waitlist. Organizers can set capacity and cancel sessions. Start with the requirements interview. Prepare the PRD, exact API and schema contracts, and draw.io blueprints. Wait for my `APPROVED` before building. After approval, run the scoped build, QA, walkthrough, and release checklist. I only want a release checklist at the end.

Once you've inspected the blueprints, resume in the same project:

> APPROVED. Use $buildrally to resume from Gate 2. Show each agent's file ownership and verify that two agents cannot edit the same file at the same time.

### Pick a hackathon problem from a brochure

> $buildrally Run Agent 12 only on the attached hackathon brochure. We are three developers with 24 hours, stronger in frontend than infrastructure. Extract the rules, deadlines, judging weights, required tools, and project restrictions with page references. Score every eligible problem, recommend one primary choice and one backup, and explain what we could demo for each. Stop after the hackathon brief.

### Find novelty in an existing project

> $buildrally Run Agent 13 only. Compare this repository and the attached problem statement with the closest public solutions and prior submissions. Use Google Search and Perplexity if available, check the underlying sources, and state which tools you actually used. Recommend one differentiator we can build in a day, one fallback, and one test that would show the difference. Treat the repository as read-only.

### Prepare a pitch for judges

> $buildrally Run Agent 14 only. Use the judging rubric, novelty brief, and working demo. Write a 60-second pitch and a three-minute demo storyboard. Assume several teams choose the same problem. Put the most distinctive verified behavior in the first minute, map it to the rubric, and include a fallback demo and likely judge questions. Separate demonstrated behavior from roadmap ideas.

## Research and tool availability

For research, BuildRally starts with the brochure and official organizer material, then compares public products, repos, and past submissions. Google Search and Perplexity are discovery options when available. Agents verify factual claims against the underlying sources, cite what they actually checked, and identify missing information. If a provider is unavailable, BuildRally uses the web research tools available in the host and reports what it used.

A role name does not grant filesystem access, extra agent slots, credentials, or deployment privileges. File ownership should be enforced with available isolation or serialized writes. Only explicitly authorized releases may proceed to a live environment.

## Repository files

- [SKILL.md](SKILL.md) contains the Codex entry point and gate rules.
- [Engineering playbooks](references/agents.md) define the build, review, walkthrough, and release roles.
- [Hackathon playbooks](references/hackathon.md) define brochure analysis, novelty research, and pitch preparation.
