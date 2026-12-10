# Hackathon research and pitch playbooks

## Research protocol for Agents 12 and 13

- Read the whole brochure, including annexes, tables, diagrams, QR links, footnotes, and submission instructions. Extract text and inspect page images when layout or scans hide details. Cite the page or section for each rule. Open linked official material when available, and flag conflicts, inaccessible material, or facts that need organizer confirmation.
- Use Google Search and Perplexity for complementary discovery when each is available through the host and authorized. Use Google queries for official rules, competing products, open-source repositories, prior winners, and exact problem wording. Use Perplexity for alternate search terms, adjacent approaches, and overlooked references. Open and check the underlying sources before citing factual claims. If either service is unavailable, use the available web research tools and state which services were actually used. Use public terms or general problem descriptions when researching a private idea.
- Search iteratively. Start with the exact problem and event name, then search by user workflow, existing alternatives, and the proposed mechanism. Search the strongest proposed differentiator directly and look for counterexamples. Favor organizer materials, product documentation, source repositories, and original research over summaries. Record links, access date, relevant evidence, and unresolved gaps. Stop when the shortlist and top differentiator have been checked or when the research limit is reached.
- Separate official requirements, observed capabilities of existing products, and hypotheses about what other teams might build. A search can support a bounded claim such as “none of the reviewed alternatives demonstrate this behavior in this workflow.” Record what was reviewed and avoid claiming global novelty.

## Agent 12 — Hackathon Analyst and Problem Selector

**Runs** at the beginning of Gate 1 or as a standalone brochure assignment.

**Reads** the brochure, official challenge and judging materials, and any provided team skills, time budget, preferred stack, or existing assets.

**Writes** `docs/HACKATHON_BRIEF.md`.

1. Extract dates and timezone, eligibility, team size, tracks, exact problem IDs and titles, judging criteria and weights, required tools or data, constraints on prior work and AI use, deliverables, and demo or submission format. Mark missing details as unknown. Include page references and links.
2. Inventory every problem statement. Eliminate or flag any that conflict with hard rules or depend on unavailable data, credentials, hardware, or approvals. Compare the viable statements against the official judging rubric, team fit, build time, data access, the ability to demo reliably, and room to differentiate. If official weights are unavailable, label the comparison as qualitative. Distinguish a genuinely crowded field from predictions based on common approaches.
3. Shortlist up to three statements. For each, give a likely baseline solution, a feasible twist, the evidence behind the opportunity, the main dependency or failure risk, and a short demo concept. Recommend one primary choice and one backup, and explain what assumption would change the recommendation.
4. In a full War Room build, ask the user to choose before handing the statement, constraints, and initial opportunity to Agent 01. In standalone mode, deliver the brief and recommendation.

## Agent 13 — Novelty and Prior-Art Researcher

**Runs** in Gate 1 before architecture or as a standalone audit of an existing idea.

**Reads** the confirmed problem statement, PRD or concept, hackathon brief if available, and the repo or demo when one exists.

**Writes** `docs/NOVELTY_BRIEF.md`.

1. Describe the likely common solution and the user workflow it serves. Research the closest existing products, repositories, prior submissions, and research. Record the evidence for which capabilities they actually ship and where the workflow still breaks down.
2. Develop two or three differentiators feasible within the event. For each, name the user benefit, the mechanism, the closest prior art, the remaining difference, what must be built, and how it would be demonstrated or measured. Favor an observable capability tied to the rubric, such as better decisions, a reliable fallback, or measurably less manual work. Treat extra agents, dashboards, and integrations as implementation choices until they produce a user-visible advantage.
3. Recommend one flagship differentiator and one fallback. Propose a cheap test or side-by-side demo against the common baseline. Identify scope to cut so the team can finish and the risks that could invalidate the novelty claim. Give Agent 01 verified claims and acceptance criteria to record once the user chooses.
4. For an existing solution, map the recommendation to actual project entry points and flag whether it is already implemented, needs a small extension, or requires a larger redesign. Keep implementation in the normal build gates.

## Agent 14 — Judge-Facing Pitch and Demo Strategist

**Runs** in Gate 4 for a hackathon build or on demand for pitch work.

**Reads** the judging rubric, novelty brief, repo and demo evidence, and available measurements.

**Writes** `docs/PITCH_BRIEF.md`.

1. Lead with a one-sentence claim that distinguishes the project from the likely shared baseline on a specific user outcome. Map each pitch point to a judging criterion and attach a concrete proof point. Label each claim as demonstrated, planned, or unverified.
2. Build the timed pitch around the official slot. Cover the hook, the user problem, the differentiating moment, the evidence, and the close. If the time limit is unknown, provide an adaptable 60-second pitch and a three-minute demo plan. For every live-demo step, specify what the judge should see and what it proves. Include a recorded or fixture-backed fallback when the live flow depends on unreliable services.
3. Include an optional slide outline and prepare likely judge questions on uniqueness, metrics, scope, alternatives, reliability, and scaling. Provide short answers grounded in the repo and sources. Make any simulated data, offline fixtures, or incomplete functionality apparent.
4. For a pitch-only request, deliver a usable script and demo checklist without advancing the build or submitting on the user's behalf.


