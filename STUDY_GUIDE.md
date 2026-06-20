# GH-600 Study Guide Through OpenLab

**Purpose:** Prepare for GH-600 by building a real agentic education system.

This guide translates GH-600 skill domains into OpenLab artifacts. Instead of only reading, the learner builds a portfolio that demonstrates agent architecture, tool use, memory, evaluation, coordination, and guardrails.

---

## Study Method

```text
Read → Build → Commit → Reflect → Review → Improve
```

For each unit:

1. Read the official objective.
2. Translate it into an OpenLab classroom problem.
3. Build a GitHub artifact.
4. Reflect on trust, safety, and human judgment.
5. Commit the artifact to the repository.

---

## GH-600 Domain Map

| Unit | GH-600 Skill Area | Weight | OpenLab Build |
|---|---:|---:|---|
| 1 | Prepare agent architecture and SDLC processes | 15–20% | Mr. V Orchestrator architecture |
| 2 | Implement tool use and environment interaction | 20–25% | Tool registry, MCP plan, GitHub workflow integration |
| 3 | Manage memory, state, and execution | 10–15% | Student wallet memory and task state |
| 4 | Perform evaluation, error analysis, and tuning | 15–20% | OLA evaluation rubric and failure analysis |
| 5 | Orchestrate multi-agent coordination | 15–20% | Multi-agent classroom workflow |
| 6 | Implement guardrails and accountability | 10–15% | Human-in-the-loop policy and audit trail |

---

# Unit 1 — Agent Architecture and SDLC Processes

## What It Means

Agents need clear roles, scoped tasks, boundaries, inputs, outputs, approval gates, and success criteria. They should fit inside a development lifecycle instead of acting invisibly.

## OpenLab Translation

A classroom agent should know what mission it is supporting, what evidence it is allowed to inspect, what actions require teacher approval, what output format it must produce, and how to leave an audit trail.

## Build Task

Create the Mr. V Orchestrator specification.

## Evidence Artifact

- [`agents/mr-v-orchestrator.md`](agents/mr-v-orchestrator.md)
- [`docs/01-agent-architecture.md`](docs/01-agent-architecture.md)

## Reflection Questions

- What should an educational agent never do without teacher approval?
- How does the agent support learning without replacing the teacher?
- What evidence should be inspectable later?

---

# Unit 2 — Tool Use and Environment Interaction

## What It Means

Agents become useful when they interact with tools, environments, repositories, files, workflows, and APIs. But tool access creates risk, so permissions must be scoped.

## OpenLab Translation

An OpenLab agent may need tools to read a rubric, summarize evidence, create a badge recommendation, open a GitHub issue, create a pull request, run an evaluation workflow, or generate a teacher checklist.

## Build Task

Create a tool registry that lists allowed tools, blocked tools, approval rules, and permission levels.

## Evidence Artifact

- [`docs/02-tools-and-mcp.md`](docs/02-tools-and-mcp.md)
- [`workflows/github-actions-agent-review.yml`](workflows/github-actions-agent-review.yml)

---

# Unit 3 — Memory, State, and Execution

## What It Means

Agents need memory strategies. Some context is temporary, some is durable, and some should expire. Agents must avoid stale context and context drift.

## OpenLab Translation

A student learning wallet should preserve important learning evidence without exposing unnecessary personal data.

Memory should include mission title, artifact links, rubric alignment, teacher feedback, student reflection, badge status, and next steps.

Memory should avoid sensitive personal details, unsupported judgments, private behavior notes, irrelevant identity information, and permanent storage of temporary mistakes.

## Evidence Artifact

- [`docs/03-memory-state-execution.md`](docs/03-memory-state-execution.md)
- [`classroom-lab/student-wallet-mockup.md`](classroom-lab/student-wallet-mockup.md)

---

# Unit 4 — Evaluation, Error Analysis, and Tuning

## What It Means

Agents must be evaluated using signals: output quality, safety, completeness, traceability, correctness, and alignment with intended goals.

## OpenLab Translation

An OpenLab agent should be judged by whether it correctly understands the mission, uses the rubric appropriately, identifies missing evidence, avoids unsupported claims, preserves student dignity, asks for human review when needed, and produces useful feedback.

## Evidence Artifact

- [`ola/evaluation-rubric.md`](ola/evaluation-rubric.md)
- [`docs/04-evaluation-error-analysis.md`](docs/04-evaluation-error-analysis.md)

---

# Unit 5 — Multi-Agent Coordination

## What It Means

Multiple agents can work together, but they need handoffs, isolation, shared state rules, conflict detection, and recovery plans.

## OpenLab Translation

A classroom workflow may include Mr. V Orchestrator, Portfolio Curator Agent, OLA Review Agent, Validator Agent, and Chapter Agent. Each agent has a role, but no agent should overwrite another agent’s work without review.

## Evidence Artifact

- [`docs/05-multi-agent-coordination.md`](docs/05-multi-agent-coordination.md)
- [`agents/chapter-agent-template.md`](agents/chapter-agent-template.md)

---

# Unit 6 — Guardrails and Accountability

## What It Means

Agents require autonomy levels, approval gates, least-privilege access, human-in-the-loop workflows, and auditability.

## OpenLab Translation

School-safe agents must respect student privacy, teacher authority, family/community trust, responsible AI principles, evidence quality, age-appropriate use, non-financial learning tokens, and no automated high-stakes decisions.

## Evidence Artifact

- [`ola/human-in-the-loop-policy.md`](ola/human-in-the-loop-policy.md)
- [`ola/audit-log-template.md`](ola/audit-log-template.md)
- [`docs/06-guardrails-accountability.md`](docs/06-guardrails-accountability.md)

---

## Six-Week Sprint

| Week | Focus | Output |
|---:|---|---|
| 1 | Orientation and architecture | README + Mr. V Orchestrator |
| 2 | Tools and MCP | Tool registry + workflow |
| 3 | Memory and state | Student wallet model |
| 4 | Evaluation and OLA | Rubric + trust envelope |
| 5 | Multi-agent workflows | Handoffs + conflict rules |
| 6 | Guardrails and publication | Policy + chapter revision |

---

## Exam Prep Checklist

- [ ] I can explain each GH-600 domain.
- [ ] I can map each domain to an OpenLab artifact.
- [ ] I can describe safe agent autonomy levels.
- [ ] I can define agent inputs, outputs, and success criteria.
- [ ] I can identify tool permission risks.
- [ ] I can explain MCP server use at a high level.
- [ ] I can define memory strategies and context drift.
- [ ] I can evaluate an agent output using a rubric.
- [ ] I can describe multi-agent conflict and recovery.
- [ ] I can explain guardrails, least privilege, and human review.
- [ ] I have committed portfolio evidence to GitHub.

---

## Final Study Principle

Do not study GH-600 as trivia. Study it as architecture.

Build the system you wish schools already had.
