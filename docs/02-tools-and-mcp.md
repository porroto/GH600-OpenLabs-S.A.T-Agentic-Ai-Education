# 02 — Tool Use and MCP

## Purpose

This document defines how OpenLab agents interact with tools, repositories, workflows, and external systems.

---

## Core Principle

> Tool access is power. In education, power must be scoped, logged, and reviewable.

Agents should only use tools necessary for the current mission.

---

## Tool Permission Levels

| Level | Name | Description |
|---:|---|---|
| 0 | No Tool | Agent only reasons over provided text. |
| 1 | Read Only | Agent can read approved documents or artifacts. |
| 2 | Draft Only | Agent can generate files or recommendations. |
| 3 | Propose Change | Agent can create proposed changes, issues, or PRs. |
| 4 | Act with Approval | Agent can act after explicit human approval. |
| 5 | Blocked | Tool is not allowed in school prototype. |

---

## Approved Tool Categories

| Tool Category | Example Use | Approval Needed |
|---|---|---|
| Rubric Reader | Read a rubric and extract criteria | No, if rubric is provided |
| Evidence Organizer | Sort artifacts by mission criteria | No, if artifacts are approved |
| GitHub Issue Drafting | Draft a mission issue | Yes before posting |
| Pull Request Drafting | Propose repo changes | Yes before merge |
| Workflow Execution | Run checks | Depends on risk |
| Badge Recommendation | Draft badge decision | Teacher approval required |
| Portfolio Update | Draft wallet entry | Teacher/student approval required |

---

## Blocked Tool Use

Agents should not access private student records without permission, publish student information publicly, issue official grades, mint or issue badges without approval, delete records, modify permanent files, contact families automatically, or create financial tokens for minors.

---

## MCP Concept

Model Context Protocol, or MCP, allows agents to connect to external tools and data sources in a structured way.

In OpenLab, MCP should be treated as a governed bridge, not an open door.

### MCP Registry Requirements

```yaml
name:
purpose:
allowed_actions:
blocked_actions:
data_access:
risk_level:
approval_required:
logging_required:
owner:
review_date:
```

---

## Safe Execution Path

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
Artifact Output
   ↓
Review
```

---

## Tool Review Checklist

- [ ] Tool purpose is clear.
- [ ] Tool permissions are scoped.
- [ ] Blocked actions are listed.
- [ ] Approval rules are defined.
- [ ] Data access is limited.
- [ ] Use is logged.
- [ ] Tool can be disabled.
- [ ] Human owner is named.
