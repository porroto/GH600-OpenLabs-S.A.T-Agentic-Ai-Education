# OpenLab GH-600 Agentic AI Study Lab Roadmap

This roadmap turns GH-600 preparation into a public OpenLab proof-of-work portfolio.

The project produces three artifacts at once:

1. **GitHub repository** — technical proof-of-work
2. **Study guide** — GH-600 learning path
3. **Technical chapter** — publishable OpenLab narrative

---

## Project Vision

OpenLab GH-600 Agentic AI Study Lab will demonstrate how agentic AI development principles can be translated into a responsible educational proof-of-learning system.

The goal is not to create a finished product immediately.

The goal is to build an inspectable foundation:

```text
small prototype → documented workflow → trust layer → classroom mission → publishable case study
```

---

## Roadmap Overview

| Phase | Focus | Main Output |
|---:|---|---|
| 0 | Foundation | Repository scaffold |
| 1 | Agent Architecture | Mr. V Orchestrator |
| 2 | Tools and MCP | Tool registry and safe execution path |
| 3 | Memory and State | Student wallet model |
| 4 | Evaluation and OLA | Evaluation rubric and trust envelope |
| 5 | Multi-Agent Coordination | Agent handoff system |
| 6 | Guardrails | Human-in-the-loop policy |
| 7 | Classroom Prototype | Environmental Sensor Mission |
| 8 | Publication | Technical chapter and release |
| 9 | Community/Sponsor Version | Public-facing pitch and demo |

---

# Phase 0 — Foundation

## Goal

Create the GitHub repository and initial documentation.

## Deliverables

- [ ] `README.md`
- [ ] `STUDY_GUIDE.md`
- [ ] `TECHNICAL_CHAPTER.md`
- [ ] `ROADMAP.md`
- [ ] folder structure
- [ ] first GitHub issues
- [ ] initial commit

## Example First Commit

```bash
git add .
git commit -m "Initialize OpenLab GH-600 Agentic AI Study Lab"
git push origin main
```

## Example GitHub Issues

### Issue: Complete Mr. V Orchestrator Role Card

```text
Goal: Define the first OpenLab agent.
Files:
- agents/mr-v-orchestrator.md
- docs/01-agent-architecture.md
Acceptance criteria:
- role defined
- inputs and outputs defined
- approval gates defined
- blocked actions listed
```

### Issue: Draft OLA Trust Envelope

```text
Goal: Create metadata wrapper for agent actions.
Files:
- ola/trust-envelope-spec.md
Acceptance criteria:
- schema exists
- example exists
- approval status included
- audit log reference included
```

## Exit Criteria

- Repository opens with a clear purpose.
- Folder structure is complete.
- First four core documents are committed.
- At least three GitHub issues are created.

---

# Phase 1 — Agent Architecture

## Goal

Define how educational agents are designed, scoped, and supervised.

## Deliverables

- [ ] `docs/01-agent-architecture.md`
- [ ] `agents/mr-v-orchestrator.md`
- [ ] architecture diagram draft

## Core Questions

- What does each agent do?
- What must each agent never do?
- What inputs are allowed?
- What outputs are expected?
- Where does planning stop and action begin?
- What requires teacher approval?

## Example Architecture

```text
Teacher Request
   ↓
Mr. V Orchestrator
   ↓
Structured Plan
   ↓
Human Approval Gate
   ↓
Specialized Agents
   ↓
Review Packet
   ↓
Teacher Decision
```

## Acceptance Criteria

- [ ] Agent role card exists.
- [ ] Inputs and outputs are listed.
- [ ] Autonomy level is defined.
- [ ] Blocked actions are listed.
- [ ] Approval gates are included.
- [ ] Example mission is included.

---

# Phase 2 — Tools and MCP

## Goal

Define how agents interact with tools and environments safely.

## Deliverables

- [ ] `docs/02-tools-and-mcp.md`
- [ ] `workflows/github-actions-agent-review.yml`
- [ ] tool registry table
- [ ] MCP registry example

## Tool Categories

| Tool | Purpose | Risk |
|---|---|---|
| rubric-reader | read and structure criteria | low |
| evidence-checker | identify missing evidence | moderate |
| portfolio-drafter | draft portfolio entry | moderate |
| badge-recommender | draft badge packet | high |
| publisher | public release | critical |

## Example Safe Execution Path

```text
Tool Request
   ↓
Permission Check
   ↓
Risk Classification
   ↓
Human Approval if Needed
   ↓
Execution
   ↓
Log Entry
   ↓
Review
```

## Acceptance Criteria

- [ ] Tool permission levels are defined.
- [ ] MCP-style registry example exists.
- [ ] blocked tool actions are listed.
- [ ] GitHub Actions workflow is added.
- [ ] escalation path is documented.

---

# Phase 3 — Memory, State, and Execution

## Goal

Create a safe model for student learning memory and agent state.

## Deliverables

- [ ] `docs/03-memory-state-execution.md`
- [ ] `classroom-lab/student-wallet-mockup.md`
- [ ] memory expiration rules
- [ ] context drift checklist

## Example Student Wallet State

```yaml
student_alias: learner-003
mission_id: STEM-ENV-001
mission_title: Classroom Environmental Sensor
badge_status: more_evidence_needed
next_step: add data collection explanation
privacy_level: classroom_private
```

## Acceptance Criteria

- [ ] short-term memory defined
- [ ] durable state defined
- [ ] external memory defined
- [ ] sensitive data rules included
- [ ] context drift recovery included

---

# Phase 4 — Evaluation and OLA

## Goal

Build the OpenLab Assurance evaluation layer.

## Deliverables

- [ ] `docs/04-evaluation-error-analysis.md`
- [ ] `ola/evaluation-rubric.md`
- [ ] `ola/audit-log-template.md`
- [ ] `ola/trust-envelope-spec.md`

## Evaluation Dimensions

- evidence alignment
- role boundaries
- safety
- privacy
- usefulness
- student dignity
- reviewability

## Example Error Analysis

```text
Agent claim: Student mastered the skill.
Problem: Evidence only shows partial completion.
Error type: evidence error + overreach.
Fix: rewrite as partial evidence and request more proof.
```

## Acceptance Criteria

- [ ] OLA rubric exists.
- [ ] error taxonomy exists.
- [ ] audit log template exists.
- [ ] trust envelope exists.
- [ ] example failure analysis is included.

---

# Phase 5 — Multi-Agent Coordination

## Goal

Create a safe workflow for multiple agents.

## Deliverables

- [ ] `docs/05-multi-agent-coordination.md`
- [ ] `agents/portfolio-curator-agent.md`
- [ ] `agents/ola-review-agent.md`
- [ ] `agents/validator-agent.md`
- [ ] `agents/chapter-agent-template.md`

## Coordination Pattern

```text
Mr. V Orchestrator
   ├── Portfolio Curator Agent
   ├── OLA Review Agent
   ├── Validator Agent
   └── Chapter Agent
```

## Acceptance Criteria

- [ ] each agent has a role card
- [ ] handoff template exists
- [ ] conflict types are listed
- [ ] rollback/recovery pattern exists
- [ ] human escalation is defined

---

# Phase 6 — Guardrails and Accountability

## Goal

Make the system safe enough for educational discussion and low-risk prototyping.

## Deliverables

- [ ] `docs/06-guardrails-accountability.md`
- [ ] `ola/human-in-the-loop-policy.md`
- [ ] risk classification table
- [ ] blocked actions list

## Risk Table

| Risk | Example | Control |
|---|---|---|
| Low | summarize rubric | log |
| Moderate | draft feedback | teacher review |
| High | badge recommendation | teacher approval |
| Critical | publish student work | explicit consent |
| Prohibited | final grade decision | block |

## Acceptance Criteria

- [ ] autonomy levels defined
- [ ] approval-required actions listed
- [ ] blocked actions listed
- [ ] least-privilege principle included
- [ ] correction/appeal pathway included

---

# Phase 7 — Classroom Prototype

## Goal

Run one low-risk classroom-safe proof-of-learning mission.

## Suggested Mission

**Classroom Environmental Sensor**

Students design a sensor concept that monitors an environmental condition.

## Deliverables

- [ ] `classroom-lab/proof-of-learning-mission-template.md`
- [ ] `classroom-lab/badge-evidence-template.md`
- [ ] `classroom-lab/teacher-reflection-log.md`
- [ ] example trust envelope
- [ ] example badge evidence record
- [ ] anonymized case study

## Prototype Rules

- Use anonymized student examples.
- Keep the badge non-financial.
- Keep outputs teacher-facing first.
- Do not publish student work without consent.
- Treat AI output as draft support only.

## Acceptance Criteria

- [ ] one mission is documented
- [ ] evidence types are listed
- [ ] agent support is described
- [ ] teacher decision point is included
- [ ] reflection is completed

---

# Phase 8 — Publication

## Goal

Convert the repo into a publishable OpenLab technical chapter and public portfolio.

## Deliverables

- [ ] revised `TECHNICAL_CHAPTER.md`
- [ ] architecture diagram
- [ ] example mission diagram
- [ ] README polish
- [ ] release notes
- [ ] public demo script

## Suggested Release Title

```text
v0.1 — OpenLab GH-600 Agentic AI Study Lab Foundation
```

## Release Notes Example

```markdown
## v0.1 — Foundation Release

This release establishes the OpenLab GH-600 Agentic AI Study Lab as a public proof-of-work project.

Included:
- GH-600 domain mapping
- Mr. V Orchestrator concept
- OLA Trust Envelope
- study guide
- technical chapter draft
- classroom mission prototype structure
```

## Acceptance Criteria

- [ ] documents are readable by non-technical educators
- [ ] documents are useful to technical reviewers
- [ ] examples are included
- [ ] safety boundaries are clear
- [ ] repo can be shared publicly

---

# Phase 9 — Community and Sponsor Version

## Goal

Create a version that can be shared with collaborators, sponsors, educators, and technical partners.

## Deliverables

- [ ] one-page project brief
- [ ] sponsor-ready README section
- [ ] short slide outline
- [ ] demo video script
- [ ] collaboration invitation
- [ ] list of needed contributors

## Potential Contributor Roles

| Role | Why Needed |
|---|---|
| AI engineer | agent architecture and tool integration |
| educator | classroom validation |
| UX designer | student wallet and badge experience |
| policy advisor | privacy and responsible AI |
| GitHub expert | workflow and repo structure |
| grant writer | funding and partnerships |
| community validator | real-world learning review |

## Sponsor Message Example

> OpenLab GH-600 Agentic AI Study Lab is building a governed proof-of-learning architecture that helps teachers organize student evidence, preserve human judgment, and prepare learners for an AI-shaped future. We are seeking partners interested in responsible AI, STEM education, digital portfolios, and inclusive learning pathways.

---

# Timeline

## 30-Day Build Plan

| Week | Focus | Output |
|---:|---|---|
| 1 | Core files | README, Study Guide, Roadmap |
| 2 | Agent docs | Mr. V, OLA, tool registry |
| 3 | Classroom prototype | mission, badge evidence, wallet |
| 4 | Publication | technical chapter, diagrams, release |

## 90-Day Build Plan

| Month | Focus | Output |
|---:|---|---|
| 1 | Documentation foundation | public repo v0.1 |
| 2 | Working prototype | one mission + agent workflow |
| 3 | Public narrative | chapter, sponsor brief, demo |

---

# Metrics of Progress

## Repository Metrics

- number of completed documents
- number of issues closed
- number of examples added
- number of diagrams created
- number of release versions

## Learning Metrics

- GH-600 domains understood
- artifacts built per domain
- practice scenarios completed
- weak areas identified
- reflections completed

## OpenLab Metrics

- missions designed
- evidence templates created
- badge criteria drafted
- trust envelopes completed
- human reviews documented

---

# Immediate Next Actions

## Today

- [ ] Upload core files to GitHub.
- [ ] Create first three issues.
- [ ] Commit README, STUDY_GUIDE, TECHNICAL_CHAPTER, and ROADMAP.
- [ ] Add repo description.

## This Week

- [ ] Complete Mr. V Orchestrator.
- [ ] Complete OLA Trust Envelope.
- [ ] Draft first classroom mission.
- [ ] Add architecture diagram.
- [ ] Publish v0.1 release.

## This Month

- [ ] Complete all GH-600 domain docs.
- [ ] Complete all agent role cards.
- [ ] Run one mock mission.
- [ ] Revise technical chapter.
- [ ] Prepare sponsor-ready overview.

---

# Guiding Principle

Build slowly enough to stay safe.  
Build publicly enough to create proof.  
Build boldly enough to make the future visible.

> The classroom is not the distraction.  
> The classroom is the source code.
