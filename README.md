# BuildRally

BuildRally is a portable [Agent Skill](https://agentskills.io/specification) for taking a web app or hackathon project from a rough idea to a reviewed, release-ready build. Install the same `buildrally` folder in any host that supports Agent Skills, or use the [standalone prompt](BUILDRALLY_PROMPT.md) in a chat that accepts text or attachments. It coordinates 14 specialist roles across four gates, asks for blueprint approval before implementation, and keeps research, engineering, and pitch work tied to evidence.

Use the full workflow to build a project. Use the hackathon roles on their own when you only want to choose a problem, find a realistic differentiator, or prepare a pitch. BuildRally is a standalone skill and has no dependency on Ratifix.

## Install in your coding agent

BuildRally uses standard `SKILL.md` frontmatter and two Markdown playbooks. Copy `SKILL.md` and the entire `references/` directory into a lowercase `buildrally` folder at the location your host discovers. Keep one copy per project to avoid precedence and discovery issues.

| Coding agent | Documented project installation | How to start |
| --- | --- | --- |
| Codex | `.agents/skills/buildrally/` | Type `$buildrally` or select it from `/skills`. [Codex docs](https://learn.chatgpt.com/docs/build-skills) |
| Claude Code | `.claude/skills/buildrally/` | Type `/buildrally`. [Claude Code docs](https://code.claude.com/docs/en/skills) |
| GitHub Copilot in VS Code or supported Copilot agents | `.github/skills/buildrally/` or `.agents/skills/buildrally/` | Ask Copilot to use the BuildRally skill. [Copilot docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) |
| Gemini CLI | `.agents/skills/buildrally/` or `.gemini/skills/buildrally/` | Check `/skills list`, then ask Gemini to use the BuildRally skill. [Gemini CLI docs](https://geminicli.com/docs/cli/skills/) |
| Google Antigravity IDE and desktop app | `.agents/skills/buildrally/` | Type `/buildrally`. [Antigravity docs](https://antigravity.google/docs/skills/) |
| Grok Build Agents Window | `.agents/skills/buildrally/` or `.cursor/skills/buildrally/` | Use the skill picker or ask the agent to use BuildRally. [Grok Build docs](https://docs.grok.com/build/agents-window/skills) |
| Devin Local | `.agents/skills/buildrally/` or `.devin/skills/buildrally/` | Type `/buildrally`. [Devin docs](https://docs.devin.ai/desktop/devin-local/customizations#skills) |
| OpenCode | `.agents/skills/buildrally/` or `.opencode/skills/buildrally/` | Ask OpenCode to load the BuildRally skill. [OpenCode docs](https://opencode.ai/docs/skills/) |
| Cline | `.cline/skills/buildrally/` | Check the Skills tab and ask Cline to use BuildRally. [Cline docs](https://docs.cline.bot/customization/skills) |
| Kilo Code | `.agents/skills/buildrally/` or `.kilo/skills/buildrally/` | Type `/buildrally` or select it in the skill menu. [Kilo docs](https://kilo.ai/docs/customize/skills) |

A team using several hosts can share a single `.agents/skills/buildrally/` copy where all those hosts support that location. For other hosts, use their documented skill directory or the manual mode below. Hosted sessions must have access to the installed files in their own environment.

### Google Antigravity IDE and desktop app

1. Put `SKILL.md` and `references/` in `.agents/skills/buildrally/` at your project root. For use across local projects, install the same folder at `~/.gemini/config/skills/buildrally/`.
2. In the **standalone IDE**, open the project and find BuildRally under **Customizations** in the agent side panel. In the **desktop app**, attach the local project to a conversation and invoke `/buildrally`. [Google's skill discovery guide](https://antigravity.google/docs/skills/)
3. Try `/buildrally I want a neighborhood tool-lending app. Start at Gate 1 and wait for my answers.` Expect Agent 01 to ask requirements questions before writing any application files.

For a remote conversation, commit the project skill to the attached repository or upload the skill through **Customizations → Skills**. A local-only install is unavailable remotely. [Google's remote agent guide](https://antigravity.google/docs/remote-agents/)

### Use it without native skill loading

- **Agent with file access:** Open the target project. Give the agent the path to the BuildRally folder and say, “Read `SKILL.md` and the playbooks linked from it, then use BuildRally for this task.”
- **Chat-only agent:** Attach or paste [BUILDRALLY_PROMPT.md](BUILDRALLY_PROMPT.md), then add your task. The prompt contains the four gates and both playbooks. You can use it for planning, document drafts, and review. Implementation, test results, and deployments depend on the host's tools and evidence.
- **Prompt example for either mode:** “Use BuildRally for this app idea. Ask the Gate 1 questions and stop before implementation.” For a research-only task, “Use BuildRally Agent 12 on the attached brochure. Return the research brief only.”

On hosts other than Codex, replace the `$buildrally` prefix in the examples below with your host's skill command or an explicit request to use BuildRally.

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

## Maintain the standalone prompt

`SKILL.md` and the two playbooks are the source files. After editing them, regenerate the standalone prompt with Python 3:

```bash
python scripts/build_portable_prompt.py
python scripts/build_portable_prompt.py --check
```

These commands are for maintainers. Users can use the committed prompt directly.

## Repository files

- [SKILL.md](SKILL.md) contains the host-neutral entry point and gate rules.
- [BUILDRALLY_PROMPT.md](BUILDRALLY_PROMPT.md) is the generated single-file version for agents without native skills.
- [Engineering playbooks](references/agents.md) define the build, review, walkthrough, and release roles.
- [Hackathon playbooks](references/hackathon.md) define brochure analysis, novelty research, and pitch preparation.
