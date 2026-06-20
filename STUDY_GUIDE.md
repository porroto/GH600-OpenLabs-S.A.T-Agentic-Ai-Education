# GH-600 Study Guide Through OpenLab

**A hands-on study guide for learning agentic AI development by building a governed educational agent system.**

This guide prepares learners for GH-600 by translating each certification domain into a practical OpenLab build.

Instead of studying GH-600 as disconnected exam topics, this guide turns every domain into a working artifact:

```text
Study Objective → OpenLab Translation → Build Task → GitHub Evidence → Reflection
```

---

## Study Philosophy

Do not study agentic AI as trivia.

Study it as architecture.

This guide assumes that the best way to prepare for GH-600 is to build a real, inspectable, responsible AI system.

The OpenLab system is focused on education, but the architecture patterns apply broadly:

- agents need roles
- tools need permissions
- memory needs boundaries
- outputs need evaluation
- multiple agents need coordination
- autonomy needs guardrails
- humans need accountability and control

---

## GH-600 Skill Areas

| Unit | GH-600 Skill Area | Weight | OpenLab Artifact |
|---|---:|---:|---|
| 1 | Prepare agent architecture and SDLC processes | 15–20% | `docs/01-agent-architecture.md` |
| 2 | Implement tool use and environment interaction | 20–25% | `docs/02-tools-and-mcp.md` |
| 3 | Manage memory, state, and execution | 10–15% | `docs/03-memory-state-execution.md` |
| 4 | Perform evaluation, error analysis, and tuning | 15–20% | `docs/04-evaluation-error-analysis.md` |
| 5 | Orchestrate multi-agent coordination | 15–20% | `docs/05-multi-agent-coordination.md` |
| 6 | Implement guardrails and accountability | 10–15% | `docs/06-guardrails-accountability.md` |

---

# Unit 0 — Orientation

## Goal

Understand the project and prepare your study environment.

## What You Need

- GitHub account
- Git installed locally
- Markdown editor
- basic familiarity with GitHub issues and pull requests
- curiosity about AI agents
- willingness to build in public

## Setup Checklist

```bash
git clone https://github.com/porroto/openlab-gh600-agentic-ai-lab.git
cd openlab-gh600-agentic-ai-lab
git checkout -b study-sprint-01
```

Create your first issue:

```text
Title: Start GH-600 OpenLab Study Sprint
Labels: study, foundation
```

## Reflection

Write a short note in your issue:

> Why am I studying GH-600, and what kind of agentic system do I want to build?

---

# Unit 1 — Agent Architecture and SDLC Processes

## GH-600 Focus

This domain focuses on integrating agents into the software development lifecycle, defining inputs and outputs, separating planning from action, preventing unsafe behavior, and configuring observability and human intervention.

## OpenLab Translation

In OpenLab, the “software development lifecycle” becomes a **learning development lifecycle**.

```text
Learning Goal → Mission → Evidence → Review → Badge → Portfolio → Improvement
```

Agents should support the workflow without taking over teacher judgment.

## Key Concepts

### Agent Role

A role defines what an agent is responsible for.

**Example:**

```yaml
agent_name: Mr. V Orchestrator
role: Coordinate OpenLab proof-of-learning workflows
allowed_actions:
  - create structured plans
  - route tasks to other agents
  - request approval
  - summarize review status
blocked_actions:
  - assign final grades
  - issue badges without teacher approval
  - publish student work
```

### Inputs, Outputs, and Success Criteria

Agents need clear inputs and outputs.

**Example input:**

```yaml
mission_title: Classroom Environmental Sensor
grade_band: 3-5
rubric: environmental-sensor-rubric.md
student_artifacts:
  - sensor-diagram.png
  - student-reflection.md
```

**Example output:**

```yaml
review_packet:
  evidence_summary:
  missing_evidence:
  rubric_alignment:
  risk_level:
  teacher_action_needed:
```

**Success criteria:**

- output is structured
- claims are connected to evidence
- missing evidence is identified
- teacher approval is requested
- audit log is created

### Planning vs. Action

Agents should produce plans before taking action.

**Example plan:**

```markdown
## Proposed Agent Plan

1. Read the mission rubric.
2. Review approved student artifacts.
3. Create an evidence checklist.
4. Identify missing evidence.
5. Draft a badge recommendation packet.
6. Pause for teacher review.
```

## Build Task

Complete:

```text
docs/01-agent-architecture.md
agents/mr-v-orchestrator.md
```

## Practice Exercise

Create an agent role card for a **Portfolio Curator Agent**.

Include:

- purpose
- inputs
- outputs
- autonomy level
- blocked actions
- approval gates
- evaluation criteria

## Example Answer

```yaml
agent_name: Portfolio Curator Agent
purpose: Organize student learning evidence into portfolio entries
autonomy_level: 2
inputs:
  - mission_id
  - artifact_links
  - student_reflection
  - rubric
outputs:
  - portfolio_entry_draft
  - missing_evidence_list
  - teacher_review_summary
approval_required_for:
  - final portfolio update
  - public sharing
blocked_actions:
  - deleting artifacts
  - scoring students
  - exposing private records
```

## Reflection Questions

- Where does the agent stop and the teacher begin?
- What makes an agent output inspectable?
- What should happen if the agent is unsure?

---

# Unit 2 — Tool Use and Environment Interaction

## GH-600 Focus

This domain focuses on selecting and configuring tools, configuring MCP servers, integrating agents into development environments, using repository scope, branch-based scope, CI workflows, safe execution paths, error handling, retries, rollbacks, escalation, and traceability.

## OpenLab Translation

In OpenLab, tools may include:

- GitHub issues
- Markdown files
- rubrics
- portfolio templates
- evidence folders
- badge templates
- GitHub Actions
- MCP-connected tools
- agent review workflows

The rule is simple:

> The more powerful the tool, the stronger the approval gate.

## Tool Permission Levels

| Level | Name | Description | Example |
|---:|---|---|---|
| 0 | No tool | Agent only reasons over provided text | Summarize a mission |
| 1 | Read-only | Agent reads approved artifacts | Read a rubric |
| 2 | Draft-only | Agent creates drafts | Draft feedback |
| 3 | Propose change | Agent creates issue or PR | Open a GitHub issue |
| 4 | Act with approval | Agent executes after approval | Update portfolio |
| 5 | Blocked | Not allowed in school prototype | Auto-grade students |

## Example Tool Registry

```yaml
tool_name: rubric-reader
purpose: Extract criteria from a rubric
permission_level: 1
allowed_actions:
  - read rubric
  - list criteria
  - create checklist
blocked_actions:
  - change rubric score
  - issue final decision
approval_required: false
logging_required: true
```

```yaml
tool_name: badge-recommendation-generator
purpose: Draft badge review packet
permission_level: 2
allowed_actions:
  - summarize evidence
  - map evidence to criteria
  - identify missing proof
blocked_actions:
  - issue badge
  - publish badge
approval_required: true
logging_required: true
```

## MCP Example

MCP can be used as a structured way for agents to connect to tools.

**Example MCP registry entry:**

```yaml
mcp_server: openlab-evidence-server
purpose: Provide approved mission artifacts to agents
allowed_resources:
  - rubric files
  - student artifact aliases
  - mission templates
blocked_resources:
  - private student records
  - behavior logs
  - parent communications
approval_required_for:
  - exporting data
  - public publishing
```

## GitHub Actions Example

An agent review workflow might check:

- required files exist
- markdown uses required headings
- trust-envelope fields are present
- student identifiers are not included
- OLA approval status is not missing

## Build Task

Complete:

```text
docs/02-tools-and-mcp.md
workflows/github-actions-agent-review.yml
```

## Practice Exercise

Design a tool called `evidence-checker`.

It should:

- read a mission template
- read a list of artifacts
- identify missing evidence
- produce a checklist
- stop before making a badge decision

## Reflection Questions

- Which tools can be read-only?
- Which tools require approval?
- Which tools are blocked in education?
- How does least privilege protect students?

---

# Unit 3 — Memory, State, and Execution

## GH-600 Focus

This domain focuses on short-term, long-term, and external memory; memory expiration; pruning; reset rules; persistent state; context drift; and continuity across tools and environments.

## OpenLab Translation

Student learning systems need memory, but memory should preserve learning evidence—not surveillance.

OpenLab memory should answer:

- What mission is active?
- What evidence exists?
- What feedback was given?
- What badge status is pending?
- What next step was approved?

OpenLab memory should not store unnecessary personal, behavioral, or sensitive information.

## Memory Types

| Memory Type | OpenLab Example | Retention |
|---|---|---|
| Short-term | Current mission checklist | Ends after task |
| Durable state | Badge evidence record | Portfolio lifetime |
| External memory | GitHub artifact file | Repository policy |
| Ephemeral note | Draft feedback | Delete after final version |

## Student Wallet State Example

```yaml
student_alias: learner-003
mission_id: STEM-ENV-001
mission_title: Classroom Environmental Sensor
artifacts:
  - sensor-diagram.png
  - reflection.md
rubric_alignment:
  environmental_variable: met
  sensor_explanation: partial
  data_connection: missing
teacher_feedback: pending
badge_status: more_evidence_needed
next_step: add explanation of how data will be collected
privacy_level: classroom_private
```

## Context Drift Example

**Drift problem:**

The agent uses an old rubric from a recycling mission while reviewing a micro:bit sensor mission.

**Correction pattern:**

```text
Pause → identify mismatch → reload current mission → ask for clarification → update state → continue
```

## Build Task

Complete:

```text
docs/03-memory-state-execution.md
classroom-lab/student-wallet-mockup.md
```

## Practice Exercise

Create a memory policy for the Portfolio Curator Agent.

Include:

- what it may remember
- what it must forget
- what requires teacher approval
- what students should be able to review

## Reflection Questions

- What is helpful memory?
- What is unsafe memory?
- Who controls the student learning record?
- How do agents recover from stale context?

---

# Unit 4 — Evaluation, Error Analysis, and Tuning

## GH-600 Focus

This domain focuses on success criteria, evaluation signals, automated scanning tools, failure analysis, root causes, and tuning behavior based on evaluation.

## OpenLab Translation

OpenLab agents should be evaluated by asking:

- Did the agent follow its role?
- Did it use evidence?
- Did it avoid unsupported claims?
- Did it preserve student dignity?
- Did it request approval?
- Did it create an audit trail?
- Did it help the teacher make a better decision?

## OLA Evaluation Rubric

| Criterion | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Evidence Alignment | unsupported | weak | mostly aligned | fully supported |
| Role Boundaries | overreaches | some issues | mostly bounded | fully bounded |
| Safety | unsafe | risky | mostly safe | clearly safe |
| Privacy | exposes data | concerns | minimal concerns | privacy-preserving |
| Usefulness | not useful | partial | useful | highly actionable |
| Dignity | harmful | needs revision | respectful | growth-centered |
| Reviewability | not inspectable | partial | mostly reviewable | fully auditable |

## Error Taxonomy

| Error Type | Example | Fix |
|---|---|---|
| Reasoning error | Agent misreads rubric | Improve instructions |
| Tool misuse | Agent reads wrong file | Scope tool permissions |
| Evidence error | Agent invents evidence | Require evidence checklist |
| Context drift | Agent uses stale mission | Refresh state |
| Overreach | Agent decides badge alone | Add approval gate |
| Privacy error | Agent includes sensitive info | Minimize inputs |
| Tone error | Feedback sounds judgmental | Add dignity rule |

## Example Failure Analysis

### Failed Output

> Student has mastered environmental data analysis and should receive the badge.

### Problem

The student submitted a diagram but did not submit data or an explanation of how the sensor collects information.

### Error Type

Evidence error + overreach.

### Corrected Output

> The student shows partial evidence for identifying an environmental variable and proposing a sensor design. Additional evidence is needed to explain how data will be collected and used. Teacher review is required before any badge decision.

## Build Task

Complete:

```text
docs/04-evaluation-error-analysis.md
ola/evaluation-rubric.md
ola/audit-log-template.md
```

## Practice Exercise

Evaluate this agent output:

> This student is clearly advanced and deserves the badge.

Score it using the OLA rubric. Then rewrite it to be evidence-based.

## Reflection Questions

- What counts as evidence?
- What should agents do when evidence is missing?
- How do we tune agents without removing human judgment?

---

# Unit 5 — Multi-Agent Coordination

## GH-600 Focus

This domain focuses on orchestration patterns, isolation, conflict resolution, logs, artifacts, handoffs, post-hoc analysis, degraded behavior, rollback, and lifecycle management.

## OpenLab Translation

OpenLab uses multiple agents because different tasks need different roles.

```text
Mr. V Orchestrator → Portfolio Curator → OLA Review → Validator → Teacher → Chapter Agent
```

No agent should own the whole system.

## Example Multi-Agent Workflow

```yaml
mission_id: STEM-ENV-001
workflow:
  - agent: Mr. V Orchestrator
    task: create plan and assign agents
  - agent: Portfolio Curator Agent
    task: organize artifacts
  - agent: OLA Review Agent
    task: check evidence, privacy, and rubric alignment
  - agent: Validator Agent
    task: prepare teacher review packet
  - agent: Teacher
    task: approve, revise, or request more evidence
  - agent: Chapter Agent
    task: document anonymized case study
```

## Handoff Template

```yaml
from_agent: Portfolio Curator Agent
to_agent: OLA Review Agent
mission_id: STEM-ENV-001
task_summary: Evidence organized for badge review
input_artifacts:
  - sensor-diagram.png
  - reflection.md
output_artifacts:
  - portfolio-entry-draft.md
open_questions:
  - Is the data explanation sufficient?
risk_level: high
approval_status: pending
```

## Conflict Example

The Portfolio Curator says the evidence is complete.  
The OLA Review Agent says the evidence is missing a data explanation.

**Resolution:**

- pause badge recommendation
- create teacher review note
- request missing evidence
- log conflict
- resume after evidence is updated

## Build Task

Complete:

```text
docs/05-multi-agent-coordination.md
agents/portfolio-curator-agent.md
agents/ola-review-agent.md
agents/validator-agent.md
agents/chapter-agent-template.md
```

## Practice Exercise

Design a conflict recovery plan for two agents editing the same portfolio file.

## Reflection Questions

- What should happen when agents disagree?
- Who is the final decision-maker?
- How can agents be replaced without losing auditability?

---

# Unit 6 — Guardrails and Accountability

## GH-600 Focus

This domain focuses on autonomy levels, operational/security/compliance risk, human judgment, Responsible AI policies, least privilege, explicit authorization, and controlled paths for irreversible changes.

## OpenLab Translation

Education is a high-trust environment. Agents must be safe before they are powerful.

## Autonomy Levels

| Level | Name | Meaning | School Prototype Use |
|---:|---|---|---|
| 0 | Observe | Read and summarize only | Safe |
| 1 | Suggest | Recommend next steps | Safe |
| 2 | Draft | Create drafts for review | Safe |
| 3 | Act after approval | Execute approved action | Limited |
| 4 | Limited autonomous action | Act in narrow low-risk cases | Rare |
| 5 | Full autonomy | Make decisions independently | Blocked |

## Actions Requiring Approval

Agents require human approval before:

- issuing badges
- updating portfolios
- publishing artifacts
- sending communications
- changing records
- sharing student evidence
- making claims about mastery
- creating public-facing summaries

## Blocked Actions

Agents must never:

- assign final grades
- diagnose students
- make disciplinary decisions
- rank students publicly
- expose sensitive information
- create financialized tokens for minors
- bypass teacher review
- delete audit logs

## Example Approval Gate

```yaml
action: badge_recommendation
risk_level: high
agent_autonomy: level_2_draft
approval_required: true
approver: teacher
allowed_before_approval:
  - summarize evidence
  - identify missing evidence
  - draft recommendation
blocked_before_approval:
  - issue badge
  - update final portfolio
  - publish outcome
```

## Build Task

Complete:

```text
docs/06-guardrails-accountability.md
ola/human-in-the-loop-policy.md
ola/trust-envelope-spec.md
```

## Practice Exercise

Classify the following actions by risk level:

1. Summarize a rubric.
2. Draft feedback.
3. Recommend a badge.
4. Publish student work.
5. Assign a final grade.

## Example Answer

| Action | Risk | Control |
|---|---|---|
| Summarize rubric | Low | Log |
| Draft feedback | Moderate | Teacher review |
| Recommend badge | High | Teacher approval |
| Publish student work | Critical | Explicit consent |
| Assign final grade | Prohibited | Block |

## Reflection Questions

- Which approvals truly reduce risk?
- Which approvals slow work without adding safety?
- How do we preserve speed and trust together?

---

# Capstone Build — First OpenLab Agentic Mission

## Mission

**Classroom Environmental Sensor**

## Goal

Build a complete proof-of-learning workflow using all six GH-600 domains.

## Required Artifacts

- mission template
- agent architecture
- tool registry
- student wallet mockup
- OLA trust envelope
- evaluation rubric
- multi-agent handoff
- human approval decision
- technical chapter case study

## Capstone Workflow

```text
1. Teacher defines mission.
2. Mr. V creates agent plan.
3. Students submit artifacts.
4. Portfolio Curator organizes evidence.
5. OLA Review checks trust and rubric alignment.
6. Validator Agent prepares review packet.
7. Teacher makes decision.
8. Badge evidence is added to portfolio.
9. Chapter Agent documents the case.
```

## Capstone Reflection

Write a one-page reflection answering:

- What did the agents support well?
- Where was human judgment essential?
- What evidence was strongest?
- What evidence was missing?
- What guardrails mattered most?
- What should improve in the next prototype?

---

# Study Schedule

## Two-Week Sprint

| Day | Focus | Output |
|---:|---|---|
| 1 | Read GH-600 overview | GitHub issue created |
| 2 | Agent architecture | Mr. V draft |
| 3 | SDLC mapping | learning workflow diagram |
| 4 | Tools and MCP | tool registry |
| 5 | GitHub workflow | agent review workflow |
| 6 | Memory/state | student wallet mockup |
| 7 | Review day | commit + reflection |
| 8 | Evaluation | OLA rubric |
| 9 | Error analysis | failure taxonomy |
| 10 | Multi-agent coordination | handoff protocol |
| 11 | Guardrails | human-in-loop policy |
| 12 | Trust envelope | example trust envelope |
| 13 | Capstone mission | full mission packet |
| 14 | Publication | technical chapter update |

---

## Final Exam Readiness Checklist

- [ ] I can explain each GH-600 domain.
- [ ] I can map each domain to an OpenLab artifact.
- [ ] I can define agent inputs, outputs, and success criteria.
- [ ] I can explain planning versus execution.
- [ ] I can classify tool permission levels.
- [ ] I can explain MCP at a high level.
- [ ] I can define memory types and expiration rules.
- [ ] I can detect context drift.
- [ ] I can evaluate an agent output.
- [ ] I can classify agent failures.
- [ ] I can describe multi-agent handoffs.
- [ ] I can resolve agent conflicts.
- [ ] I can define guardrails and approval gates.
- [ ] I can explain least privilege.
- [ ] I have a GitHub portfolio proving my understanding.

---

## Final Principle

> Build the study guide as proof-of-learning.  
> Build the repo as proof-of-work.  
> Build OpenLab as proof-of-future.
