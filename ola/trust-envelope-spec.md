# OLA Trust Envelope Specification

## Purpose

The Trust Envelope is the core metadata wrapper for OpenLab Assurance.

It documents what an agent did, what evidence it used, what risks were identified, what human approval occurred, and what artifact was produced.

---

## Core Principle

> Every meaningful agent action should be reviewable after the fact.

---

## Trust Envelope Schema

```yaml
trust_envelope_id:
created_at:
mission_id:
agent_name:
agent_role:
human_requester:
action_type:
autonomy_level:
risk_level:
inputs_used:
evidence_references:
tools_used:
output_artifacts:
rubric_alignment:
privacy_review:
safety_review:
approval_required:
approval_status:
approved_by:
decision:
next_steps:
audit_log_reference:
```

---

## Field Definitions

| Field | Description |
|---|---|
| trust_envelope_id | Unique identifier for this review packet |
| created_at | Timestamp |
| mission_id | Learning mission |
| agent_name | Agent that produced the output |
| agent_role | Role assigned to the agent |
| human_requester | Teacher, student, or reviewer who requested action |
| action_type | Draft, review, organize, recommend, publish, etc. |
| autonomy_level | 0–5 autonomy level |
| risk_level | Low, moderate, high, critical, prohibited |
| inputs_used | Approved inputs reviewed by agent |
| evidence_references | Links or descriptions of learning evidence |
| tools_used | Tools accessed |
| output_artifacts | Files or summaries produced |
| rubric_alignment | Criteria connected to evidence |
| privacy_review | Privacy concerns or confirmation |
| safety_review | Safety concerns or confirmation |
| approval_required | Yes/No |
| approval_status | Pending, approved, revised, rejected |
| approved_by | Human reviewer |
| decision | Final human decision |
| next_steps | Follow-up actions |
| audit_log_reference | Link to audit log entry |

---

## Example Trust Envelope

```yaml
trust_envelope_id: OLA-TE-0001
created_at: 2026-06-19
mission_id: STEM-ENV-001
agent_name: Mr. V Orchestrator
agent_role: workflow coordinator
human_requester: teacher
action_type: badge recommendation packet
autonomy_level: 2
risk_level: high
inputs_used:
  - mission rubric
  - student reflection
  - project artifact
evidence_references:
  - microbit-sensor-diagram.png
  - student-reflection.md
tools_used:
  - rubric-reader
  - evidence-organizer
output_artifacts:
  - validation-packet.md
rubric_alignment:
  - identifies environmental variable
  - explains proposed sensor use
privacy_review: no sensitive information included
safety_review: requires teacher approval before badge
approval_required: true
approval_status: pending
approved_by:
decision:
next_steps:
  - teacher reviews recommendation
  - student adds missing testing explanation
audit_log_reference: audit-0001.md
```

---

## Risk Level Mapping

| Risk | Description | Approval |
|---|---|---|
| Low | Formatting or summarization | Not always required |
| Moderate | Draft feedback | Review required |
| High | Badge recommendation | Teacher approval required |
| Critical | Record change/public release | Explicit approval required |
| Prohibited | Automated high-stakes decision | Blocked |

---

## Trust Envelope Checklist

- [ ] Mission ID included.
- [ ] Agent role clear.
- [ ] Evidence listed.
- [ ] Tools listed.
- [ ] Risk level assigned.
- [ ] Approval status clear.
- [ ] Output artifact named.
- [ ] Audit log reference included.
