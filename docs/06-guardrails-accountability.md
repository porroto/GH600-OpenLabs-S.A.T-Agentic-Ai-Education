# 06 — Guardrails and Accountability

## Purpose

This document defines the guardrails required for OpenLab educational agents.

---

## Core Principle

> In education, speed is never more important than trust.

---

## Risk Levels

| Level | Risk | Example | Required Control |
|---:|---|---|---|
| 1 | Low | Formatting a checklist | Log only |
| 2 | Moderate | Drafting feedback | Human review |
| 3 | High | Badge recommendation | Teacher approval |
| 4 | Critical | Student record change | Explicit authorization |
| 5 | Prohibited | Automated grading decision | Blocked |

---

## Actions Requiring Human Approval

Agents must request approval before issuing badge recommendations, updating portfolios, publishing student work, creating public GitHub content from student artifacts, sharing summaries externally, changing records, contacting adults on behalf of teacher/student, or making claims about mastery, behavior, or ability.

---

## Blocked Actions

Agents must not assign final grades, make disciplinary decisions, diagnose students, rank students publicly, expose sensitive information, create financialized tokens for minors, bypass teacher approval, or hide/delete audit logs.

---

## Accountability Questions

Every meaningful agent action should answer:

1. Who requested the action?
2. What was the mission?
3. What evidence was used?
4. What did the agent produce?
5. What risk level was assigned?
6. Who approved it?
7. Where is the audit log?
8. How can the decision be challenged or corrected?

---

## Guardrail Checklist

- [ ] Autonomy level assigned.
- [ ] Risk level assigned.
- [ ] Approval gate defined.
- [ ] Student privacy protected.
- [ ] Evidence required.
- [ ] Human reviewer identified.
- [ ] Audit log created.
- [ ] Correction path available.
