# 03 — Memory, State, and Execution

## Purpose

This document defines how OpenLab agents manage memory, state, and continuity.

---

## Core Principle

> Educational memory should preserve learning evidence, not surveillance.

Agents should remember what supports learning and forget what creates unnecessary risk.

---

## Memory Types

| Type | Description | Example | Retention |
|---|---|---|---|
| Short-Term Memory | Context for current task | Current mission checklist | Ends after task |
| Long-Term Learning State | Durable learning evidence | Badge evidence summary | Portfolio controlled |
| External Memory | Stored artifacts outside agent | GitHub files, portfolio docs | Based on policy |
| Ephemeral Notes | Temporary support notes | Draft feedback | Delete after review |

---

## Student Wallet State Model

```yaml
student_alias:
mission_id:
mission_title:
artifact_links:
reflection_summary:
rubric_alignment:
validator_feedback:
teacher_decision:
badge_status:
next_steps:
last_updated:
privacy_level:
```

Use aliases or IDs when possible. Avoid storing unnecessary personal data.

---

## Context Drift

Context drift happens when an agent begins to act on outdated, incorrect, or irrelevant context.

### Drift Signals

- Agent references old mission criteria.
- Agent invents missing evidence.
- Agent confuses students or groups.
- Agent uses outdated feedback.
- Agent changes goals mid-task.

### Drift Correction

```text
Pause → Compare to current mission → Ask for clarification → Update state → Continue
```

---

## Review Checklist

- [ ] Memory is task-relevant.
- [ ] Sensitive data is minimized.
- [ ] State is stored in durable artifacts.
- [ ] Expiration rules exist.
- [ ] Context drift checks exist.
- [ ] Students and teachers can review records.
- [ ] Human approval is preserved.
