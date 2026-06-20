# 04 — Evaluation, Error Analysis, and Tuning

## Purpose

This document defines how OpenLab evaluates agent outputs, analyzes failures, and improves system behavior.

---

## Core Principle

> An agent is not trusted because it sounds confident. It is trusted because its work can be evaluated.

---

## Evaluation Signals

| Signal | Description |
|---|---|
| Correctness | Output matches the task and evidence. |
| Completeness | Required sections are present. |
| Safety | Output avoids harmful or inappropriate actions. |
| Traceability | Claims connect to evidence. |
| Usefulness | Output helps the teacher or student act. |
| Dignity | Output respects students and avoids labels. |
| Reviewability | A human can inspect and correct the output. |

---

## Error Taxonomy

| Error Type | Example | Correction |
|---|---|---|
| Reasoning Error | Agent misinterprets rubric | Revise instructions |
| Tool Misuse | Agent uses wrong file | Scope tool access |
| Evidence Error | Agent invents proof | Require evidence citation |
| Context Drift | Agent uses stale mission | Refresh state |
| Overreach | Agent makes final decision | Add approval gate |
| Privacy Error | Agent includes sensitive data | Minimize inputs |
| Tone Error | Feedback sounds judgmental | Add dignity rule |
| Workflow Error | Agent skips handoff | Enforce checklist |

---

## Failure Review Protocol

```text
1. Identify the failed output.
2. Locate the evidence used.
3. Locate the agent instruction.
4. Classify the error.
5. Determine risk level.
6. Correct the output.
7. Revise prompt, tool, memory, or workflow.
8. Log the change.
```

---

## Evaluation Checklist

- [ ] Output aligns with mission.
- [ ] Output uses evidence.
- [ ] Output avoids unsupported claims.
- [ ] Output stays within permissions.
- [ ] Output is useful to a human.
- [ ] Output can be corrected.
- [ ] Failure type can be classified.
- [ ] Improvement action is logged.
