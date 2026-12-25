# OpenLab GH-600 Agentic AI Study Lab

**A proof-of-learning project that turns GH-600 certification preparation into a real GitHub portfolio, study guide, and publishable OpenLab technical chapter.**

OpenLab GH-600 Agentic AI Study Lab is an applied learning repository for developing, documenting, and evaluating governed AI agents for education. It translates the GH-600: Developing in Agentic AI Systems certification domains into a working OpenLab architecture focused on classroom missions, student evidence, teacher validation, and responsible AI governance.

This repository is built around one guiding question:

> How can governed AI agents support teachers, validate learning evidence, preserve human judgment, and create trustworthy proof-of-learning systems for the future classroom?

This project connects three layers:

1. **GH-600 certification preparation** — agent architecture, tools, memory, evaluation, multi-agent coordination, and guardrails.
2. **OpenLab / S.A.T. classroom experimentation** — missions, evidence, reflection, badges, portfolios, and pathways.
3. **OLA: OpenLab Assurance** — a trust layer for educational agents using human-in-the-loop review, audit logs, and evidence-based validation.

---

## North Star

> **OpenLab turns the classroom into a governed agentic learning lab where students produce evidence, teachers validate growth, and AI agents support—not replace—human judgment.**

---

## Why This Exists

Education already produces rich evidence of learning: projects, explanations, data, prototypes, reflections, presentations, and teacher observations. But traditional systems often compress that learning into grades, compliance, and fragmented records.

OpenLab proposes a different pattern:

```text
Mission → Evidence → Reflection → Validation → Badge → Portfolio → Pathway
```

AI agents can support this pattern by helping organize evidence, draft feedback, map artifacts to rubrics, identify missing proof, and prepare review packets.

But in education, agents must be governed.

That means:

- clear roles
- limited permissions
- human approval gates
- privacy boundaries
- audit logs
- explainable outputs
- non-financial proof-of-learning badges
- no automated high-stakes decisions

This repository is the working scaffold for that system.

---

## GH-600 Alignment

The official GH-600 study guide identifies six major skill areas. This repo maps each one to an OpenLab build artifact.

| GH-600 Skill Area | OpenLab Translation | Repository Artifact |
|---|---|---|
| Prepare agent architecture and SDLC processes | Define agents as governed roles inside a learning workflow | `docs/01-agent-architecture.md` |
| Implement tool use and environment interaction | Define tool permissions, MCP-style tool access, and GitHub workflows | `docs/02-tools-and-mcp.md` |
| Manage memory, state, and execution | Design student learning wallet state and safe memory rules | `docs/03-memory-state-execution.md` |
| Perform evaluation, error analysis, and tuning | Build OLA rubric, error taxonomy, and evaluation loop | `docs/04-evaluation-error-analysis.md` |
| Orchestrate multi-agent coordination | Coordinate Mr. V, Portfolio Curator, OLA Review, Validator, and Chapter Agents | `docs/05-multi-agent-coordination.md` |
| Implement guardrails and accountability | Define human-in-the-loop policy, risk levels, and auditability | `docs/06-guardrails-accountability.md` |

---

## Repository Structure

```text
GH600-OpenLabs-S.A.T-Agentic-Ai-Education/
│
├── README.md
├── STUDY_GUIDE.md
├── TECHNICAL_CHAPTER.md
├── ROADMAP.md
│
├── docs/
│   ├── 01-agent-architecture.md
│   ├── 02-tools-and-mcp.md
│   ├── 03-memory-state-execution.md
│   ├── 04-evaluation-error-analysis.md
│   ├── 05-multi-agent-coordination.md
│   ├── 06-guardrails-accountability.md
│   └── glossary.md
│
├── agents/
│   ├── mr-v-orchestrator.md
│   ├── portfolio-curator-agent.md
│   ├── ola-review-agent.md
│   ├── validator-agent.md
│   └── chapter-agent-template.md
│
├── ola/
│   ├── trust-envelope-spec.md
│   ├── evaluation-rubric.md
│   ├── audit-log-template.md
│   └── human-in-the-loop-policy.md
│
├── classroom-lab/
│   ├── proof-of-learning-mission-template.md
│   ├── student-wallet-mockup.md
│   ├── badge-evidence-template.md
│   └── teacher-reflection-log.md
│
├── workflows/
│   ├── github-actions-agent-review.yml
│   ├── pull-request-checklist.md
│   └── issue-template-agent-task.md
│
└── assets/
    ├── diagrams/
    ├── badges/
    └── posters/
```

---

## Core OpenLab Learning Loop

The OpenLab learning loop turns ordinary classroom work into structured evidence.

### 1. Mission

A mission is a real-world learning challenge.

**Example:**

> Students design a micro:bit-based environmental sensor concept to monitor temperature, sound, or light in a classroom ecosystem.

### 2. Evidence

Evidence is the proof that learning happened.

**Examples:**

- student reflection
- code screenshot
- micro:bit prototype photo
- data table
- CER explanation
- presentation slide
- teacher note
- peer feedback

### 3. Reflection

The student explains what they tried, learned, changed, or improved.

**Example reflection prompt:**

> What did you build or investigate? What evidence shows your learning? What would you improve next?

### 4. Validation

A teacher, peer, mentor, or approved reviewer checks the evidence against criteria.

### 5. Badge

A badge marks a verified learning milestone. In school contexts, badges should be non-financial and non-tradable.

### 6. Portfolio

The portfolio preserves evidence over time.

### 7. Pathway

The student’s portfolio can unlock future learning opportunities, showcases, mentorship, or advanced projects.

---

## Agent System Overview

| Agent | Purpose | Human Approval Needed? |
|---|---|---|
| **Mr. V Orchestrator** | Coordinates the workflow and routes tasks to agents | Yes for high-risk actions |
| **Portfolio Curator Agent** | Organizes evidence into student portfolio entries | Yes before final update |
| **OLA Review Agent** | Checks evidence, safety, rubric alignment, and trust envelope | Yes before validation |
| **Validator Agent** | Prepares a validation packet for human review | Yes before badge decision |
| **Chapter Agent** | Converts project work into documentation and publishable chapters | Yes before public release |

---

## Example Workflow

```text
Teacher creates mission
        ↓
Mr. V Orchestrator creates plan
        ↓
Students produce artifacts and reflection
        ↓
Portfolio Curator organizes evidence
        ↓
OLA Review Agent checks rubric alignment and trust risks
        ↓
Validator Agent creates review packet
        ↓
Teacher approves, revises, or rejects
        ↓
Badge evidence is added to portfolio
        ↓
Chapter Agent documents the case study
```

---

## Example Mission

### Mission Title

**Classroom Environmental Sensor**

### Learning Goal

Students will design a sensor system that monitors one environmental condition and explain how data can support decision-making.

### Student Evidence

- labeled sensor diagram
- micro:bit code screenshot or pseudocode
- data table
- short reflection
- peer feedback
- final explanation

### Badge

**Environmental Data Designer**

### Badge Criteria

- Identifies an environmental variable
- Explains how the sensor collects data
- Connects data to a real classroom or community problem
- Uses evidence to explain design choices
- Reflects on one improvement

### Agent Support

The agent may organize evidence and identify missing pieces.

### Human Approval

The teacher decides whether the badge is awarded.

---

## OLA Trust Layer

OpenLab Assurance, or OLA, is the governance layer.

Every meaningful agent action should be wrapped in a **Trust Envelope**:

```yaml
trust_envelope_id: OLA-TE-0001
mission_id: STEM-ENV-001
agent_name: Mr. V Orchestrator
action_type: badge_recommendation_packet
risk_level: high
evidence_used:
  - sensor-diagram.png
  - student-reflection.md
  - data-table.csv
approval_required: true
approval_status: pending_teacher_review
audit_log_reference: audit-0001.md
```

---

## What This Repo Produces

This repository produces three connected artifacts:

### 1. GitHub Portfolio

A public proof-of-work repository showing agentic AI architecture, documentation, workflows, and safety design.

### 2. GH-600 Study Guide

A hands-on study guide aligned to GH-600 domains.

### 3. Publishable Technical Chapter

A chapter titled:

> **The Classroom as an Agentic Learning Lab**

---

## Getting Started

### Step 1: Clone the repository

```bash
git clone https://github.com/porroto/GH600-OpenLabs-S.A.T-Agentic-Ai-Education.git
cd GH600-OpenLabs-S.A.T-Agentic-Ai-Education
```

### Step 2: Read the study guide

```text
STUDY_GUIDE.md
```

### Step 3: Build the first agent

```text
agents/mr-v-orchestrator.md
docs/01-agent-architecture.md
```

### Step 4: Test one classroom mission

```text
classroom-lab/proof-of-learning-mission-template.md
```

### Step 5: Apply OLA review

```text
ola/trust-envelope-spec.md
ola/evaluation-rubric.md
ola/audit-log-template.md
```

---

## Suggested First GitHub Issues

### Issue 1: Define Mr. V Orchestrator

**Task:** Complete the first agent role card.  
**Output:** `agents/mr-v-orchestrator.md`

### Issue 2: Create First Mission Template

**Task:** Build a classroom mission for environmental sensor learning.  
**Output:** `classroom-lab/proof-of-learning-mission-template.md`

### Issue 3: Draft OLA Trust Envelope

**Task:** Create a metadata wrapper for agent actions.  
**Output:** `ola/trust-envelope-spec.md`

### Issue 4: Add Architecture Diagram

**Task:** Create a diagram showing teacher, agents, evidence, OLA, and portfolio.  
**Output:** `assets/diagrams/openlab-agentic-learning-lab.png`

---

## Responsible AI Commitments

OpenLab agents should:

- support teacher judgment
- protect student privacy
- preserve student dignity
- cite or point to evidence
- identify uncertainty
- request approval when needed
- produce inspectable artifacts
- remain reversible and auditable

OpenLab agents should not:

- replace teachers
- issue final grades
- make disciplinary decisions
- diagnose students
- expose sensitive records
- create financial tokens for minors
- publish student work without consent
- make high-stakes decisions automatically

---

## Status

```text
Current phase: Foundation scaffold
Next milestone: Complete core documents and first mission prototype
Long-term goal: Public GitHub portfolio + study guide + technical chapter
```

---

## References

- GH-600 Study Guide: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600
- GitHub Docs: https://docs.github.com/
- GitHub Copilot Docs: https://docs.github.com/en/copilot
- Model Context Protocol: https://modelcontextprotocol.io/
- Microsoft Responsible AI: https://www.microsoft.com/ai/responsible-ai
- UNESCO AI Competency Frameworks: https://www.unesco.org/en/artificial-intelligence/recommendation-ethics

---

## License

Suggested license: **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International** for educational documentation, or **MIT License** for code-only components.

Choose the license before broad public release.
