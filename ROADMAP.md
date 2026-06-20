# OpenLab GH-600 Agentic AI Study Lab Roadmap

This roadmap turns GH-600 preparation into a buildable OpenLab portfolio.

---

## Phase 0 — Foundation

**Goal:** Establish the project identity and repository structure.

### Deliverables

- [x] README.md
- [x] STUDY_GUIDE.md
- [x] TECHNICAL_CHAPTER.md
- [x] ROADMAP.md
- [x] folder structure
- [x] initial agent documents
- [x] initial OLA documents

### Success Criteria

The repository explains what the project is, maps GH-600 domains to OpenLab concepts, and includes first agent/trust-layer documents.

---

## Phase 1 — Agent Architecture

**Goal:** Define the first governed educational agent system.

### Build Items

- [ ] Define Mr. V Orchestrator role.
- [ ] Define agent inputs and outputs.
- [ ] Define approval gates.
- [ ] Define autonomy levels.
- [ ] Create an agent architecture diagram.

### Artifacts

- [`docs/01-agent-architecture.md`](docs/01-agent-architecture.md)
- [`agents/mr-v-orchestrator.md`](agents/mr-v-orchestrator.md)

---

## Phase 2 — Tools and MCP

**Goal:** Define tool access and environment interaction.

### Build Items

- [ ] Create tool registry.
- [ ] Define tool permissions.
- [ ] Define MCP server concepts.
- [ ] Define GitHub workflow invocation.
- [ ] Define safe execution paths.

### Artifacts

- [`docs/02-tools-and-mcp.md`](docs/02-tools-and-mcp.md)
- [`workflows/github-actions-agent-review.yml`](workflows/github-actions-agent-review.yml)

---

## Phase 3 — Memory, State, and Execution

**Goal:** Define how agents preserve learning context without unsafe memory.

### Build Items

- [ ] Create student wallet mockup.
- [ ] Define short-term memory.
- [ ] Define durable state.
- [ ] Define memory expiration rules.
- [ ] Define context drift checks.

### Artifacts

- [`docs/03-memory-state-execution.md`](docs/03-memory-state-execution.md)
- [`classroom-lab/student-wallet-mockup.md`](classroom-lab/student-wallet-mockup.md)

---

## Phase 4 — OLA Evaluation

**Goal:** Create the OpenLab Assurance evaluation layer.

### Build Items

- [ ] Draft trust envelope.
- [ ] Draft evaluation rubric.
- [ ] Draft error taxonomy.
- [ ] Draft audit log template.
- [ ] Test with one classroom mission.

### Artifacts

- [`ola/trust-envelope-spec.md`](ola/trust-envelope-spec.md)
- [`ola/evaluation-rubric.md`](ola/evaluation-rubric.md)
- [`ola/audit-log-template.md`](ola/audit-log-template.md)

---

## Phase 5 — Multi-Agent Workflow

**Goal:** Coordinate multiple agents safely.

### Build Items

- [ ] Define Portfolio Curator Agent.
- [ ] Define OLA Review Agent.
- [ ] Define Validator Agent.
- [ ] Define Chapter Agent.
- [ ] Create handoff protocol.
- [ ] Create conflict-resolution pattern.

### Artifacts

- [`docs/05-multi-agent-coordination.md`](docs/05-multi-agent-coordination.md)
- [`agents/portfolio-curator-agent.md`](agents/portfolio-curator-agent.md)
- [`agents/ola-review-agent.md`](agents/ola-review-agent.md)
- [`agents/validator-agent.md`](agents/validator-agent.md)

---

## Phase 6 — Guardrails and Accountability

**Goal:** Make the system school-safe and publicly explainable.

### Build Items

- [ ] Define human-in-the-loop policy.
- [ ] Define risk levels.
- [ ] Define blocked actions.
- [ ] Define appeal/correction process.
- [ ] Define student privacy rules.

### Artifacts

- [`docs/06-guardrails-accountability.md`](docs/06-guardrails-accountability.md)
- [`ola/human-in-the-loop-policy.md`](ola/human-in-the-loop-policy.md)

---

## Phase 7 — Classroom Prototype

**Goal:** Test the workflow with one low-risk classroom mission.

### Suggested Mission

**Environmental Sensor Mission** — Students design a micro:bit-based sensor concept to monitor one classroom or school environmental condition.

### Required Evidence

- mission reflection
- artifact/photo/code/screenshot
- student explanation
- rubric score
- teacher validation
- badge recommendation

### Artifacts

- [`classroom-lab/proof-of-learning-mission-template.md`](classroom-lab/proof-of-learning-mission-template.md)
- [`classroom-lab/badge-evidence-template.md`](classroom-lab/badge-evidence-template.md)
- [`classroom-lab/teacher-reflection-log.md`](classroom-lab/teacher-reflection-log.md)

---

## Phase 8 — Publication

**Goal:** Convert the project into a publishable technical chapter and presentation.

### Build Items

- [ ] Revise technical chapter.
- [ ] Add diagrams.
- [ ] Add classroom case study.
- [ ] Add screenshots.
- [ ] Add references.
- [ ] Prepare GitHub release.

### Artifacts

- [`TECHNICAL_CHAPTER.md`](TECHNICAL_CHAPTER.md)
- `assets/diagrams/`
- `assets/posters/`

---

## Milestone Timeline

| Week | Focus | Output |
|---:|---|---|
| 1 | Foundation | Repo scaffold and README |
| 2 | Architecture | Mr. V Orchestrator |
| 3 | Tools | Tool registry and workflow |
| 4 | Memory | Student wallet model |
| 5 | Evaluation | OLA rubric and trust envelope |
| 6 | Multi-agent | Agent handoffs |
| 7 | Guardrails | Human-in-the-loop policy |
| 8 | Classroom prototype | One mission tested |
| 9 | Publication | Technical chapter revision |

---

## Guiding Principle

Build slowly enough to stay safe. Build publicly enough to create proof. Build boldly enough to make the future visible.
