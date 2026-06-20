# 05 — Multi-Agent Coordination

## Purpose

This document defines how multiple OpenLab agents coordinate safely.

---

## Core Principle

> Multi-agent systems need orchestration, isolation, handoffs, and conflict recovery.

---

## OpenLab Agent Roles

| Agent | Role |
|---|---|
| Mr. V Orchestrator | Routes tasks and manages approvals |
| Portfolio Curator Agent | Organizes student evidence |
| OLA Review Agent | Checks trust and rubric alignment |
| Validator Agent | Prepares human validation packet |
| Chapter Agent | Converts work into documentation |

---

## Coordination Pattern

```text
Teacher / Human Goal
        ↓
Mr. V Orchestrator
   ↓       ↓       ↓
Curator  OLA   Validator
   ↓       ↓       ↓
      Review Packet
        ↓
Teacher Decision
        ↓
Portfolio / Badge / Chapter
```

---

## Handoff Protocol

```yaml
from_agent:
to_agent:
mission_id:
task_summary:
input_artifacts:
output_artifacts:
open_questions:
risk_level:
approval_status:
timestamp:
```

---

## Conflict Types

| Conflict | Example | Resolution |
|---|---|---|
| Duplicate Work | Two agents summarize same artifact differently | Compare and merge with human review |
| Contradictory Output | One agent recommends badge, another says evidence missing | Escalate to teacher |
| Overlapping Edits | Multiple agents edit same file | Use branches and pull requests |
| Stale Context | Agent uses old rubric | Refresh mission state |
| Authority Conflict | Agent makes decision outside role | Enforce role boundaries |

---

## Recovery Patterns

- pause workflow
- preserve current artifacts
- identify last trusted state
- notify human reviewer
- roll back unsafe action
- create correction issue
- update agent instructions

---

## Multi-Agent Review Checklist

- [ ] Each agent role is distinct.
- [ ] Handoffs are documented.
- [ ] Shared state is controlled.
- [ ] Conflicts are detected.
- [ ] Human escalation exists.
- [ ] Audit trail is preserved.
- [ ] Agents can be retired or replaced.
