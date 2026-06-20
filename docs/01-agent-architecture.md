# 01 — Agent Architecture and SDLC Processes

## Purpose

This document defines how OpenLab agents are designed, scoped, reviewed, and integrated into a safe learning workflow.

The goal is to translate GH-600 agent architecture principles into a K–12 proof-of-learning system.

---

## Core Design Principle

> An educational agent must be useful, bounded, inspectable, and accountable.

An agent should never be a hidden actor. It should leave evidence of what it did, why it did it, what information it used, and where human approval occurred.

---

## Agent Architecture Pattern

```text
Human Goal
   ↓
Mission Definition
   ↓
Agent Plan
   ↓
Human Approval Gate
   ↓
Agent Execution
   ↓
Evidence Artifact
   ↓
OLA Review
   ↓
Teacher Validation
   ↓
Portfolio Update
```

---

## Required Agent Fields

| Field | Description |
|---|---|
| Agent Name | Human-readable name |
| Role | What the agent is responsible for |
| Mission Scope | What tasks the agent can support |
| Inputs | What information the agent may use |
| Outputs | What artifacts the agent may produce |
| Tools | Tools the agent may access |
| Autonomy Level | How much action the agent may take |
| Approval Gates | What requires human approval |
| Blocked Actions | What the agent must never do |
| Logging | What must be recorded |
| Evaluation Criteria | How output quality is judged |

---

## Autonomy Levels

| Level | Name | Description | Example |
|---:|---|---|---|
| 0 | Observe | Agent only reads and summarizes. | Summarize a rubric. |
| 1 | Suggest | Agent recommends actions. | Suggest badge criteria alignment. |
| 2 | Draft | Agent creates a draft for review. | Draft feedback for teacher approval. |
| 3 | Act with Approval | Agent acts only after approval. | Create a GitHub issue after teacher approval. |
| 4 | Limited Autonomous Action | Agent acts within narrow predefined rules. | Label a GitHub issue. |
| 5 | Prohibited in School Prototype | Agent makes high-impact decisions without review. | Auto-issuing grades or official records. |

OpenLab classroom prototypes should mostly operate at Levels 0–3.

---

## Planning vs. Execution

Agents must distinguish between planning and acting.

Before acting, the agent should produce a structured plan that includes mission, requested outcome, evidence needed, tools needed, risk level, and approval status.

If a task involves student records, badge recommendations, public posting, GitHub changes, or validation decisions, the agent must wait for approval.

---

## Common Anti-Patterns

| Anti-Pattern | Risk | OpenLab Correction |
|---|---|---|
| Agent acts without plan | Unsafe autonomy | Require structured plan |
| Agent overcollects data | Privacy risk | Scope inputs |
| Agent makes final judgments | Replaces teacher | Require human validation |
| Agent hides reasoning | Low trust | Produce inspectable artifacts |
| Agent stores everything | Stale/sensitive memory | Use expiration rules |
| Agent changes records silently | Accountability failure | Require audit log |
| Agent ignores rubric | Poor evaluation | Align outputs to criteria |

---

## SDLC Translation for Education

| SDLC Concept | OpenLab Education Equivalent |
|---|---|
| Requirement | Learning goal |
| Issue | Mission |
| Branch | Draft learning path |
| Commit | Evidence update |
| Pull request | Artifact submitted for review |
| Review | Teacher/peer validation |
| CI workflow | Automated rubric/evidence check |
| Release | Badge or portfolio milestone |
| Audit log | Trust record |

---

## Minimum Viable Agent Workflow

```text
1. Teacher defines mission.
2. Agent converts mission into structured checklist.
3. Student submits evidence.
4. Agent organizes evidence.
5. Agent compares evidence to rubric.
6. Agent identifies missing proof.
7. Agent drafts badge recommendation.
8. Teacher approves, revises, or rejects.
9. Portfolio is updated.
10. Audit log is saved.
```

---

## Review Checklist

- [ ] Agent role is clear.
- [ ] Inputs are scoped.
- [ ] Outputs are structured.
- [ ] Approval gates are explicit.
- [ ] Blocked actions are defined.
- [ ] Logging is required.
- [ ] Student privacy is protected.
- [ ] Teacher remains final validator.
- [ ] Output can be reviewed later.
