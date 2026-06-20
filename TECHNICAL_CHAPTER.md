# The Classroom as an Agentic Learning Lab

## How GitHub, AI Agents, and Proof-of-Learning Systems Can Rebuild Educational Trust

**Draft technical chapter for the OpenLab GH-600 Agentic AI Study Lab**

---

## Abstract

This chapter proposes the classroom as an **agentic learning lab**: a governed environment where students complete meaningful missions, produce evidence of learning, receive human validation, and build portable proof-of-learning portfolios. The chapter connects emerging agentic AI development practices with education by translating software development concepts—issues, pull requests, workflows, artifacts, reviews, audit logs, and guardrails—into a human-centered learning architecture.

OpenLab does not position AI agents as replacements for teachers. Instead, it frames agents as bounded support systems that help organize evidence, scaffold reflection, evaluate artifacts against rubrics, and preserve transparent records of learning decisions. The OpenLab Assurance framework, or OLA, provides a trust layer for educational agents using human-in-the-loop review, privacy boundaries, evidence-based validation, and auditability.

The central argument is that education does not only need more AI tools. It needs governed systems for deciding when, how, and why AI should support human learning.

---

## 1. Introduction: The Split Teacher

Many educators live inside two timelines.

One timeline is the existing classroom system: pacing guides, grading, observations, compliance tasks, behavior management, limited planning time, and fragmented data.

The other timeline is the emerging learning system many educators can already imagine: real-world projects, adaptive feedback, verified portfolios, student agency, AI-supported workflows, community validation, and proof-of-learning pathways.

This split can feel like distraction. But it may be better understood as **system friction**.

The teacher is not distracted from education. The teacher is noticing that the current system no longer matches the learning architecture now becoming possible.

OpenLab begins from this tension.

It asks:

> What if the classroom is not separate from the future of AI systems?  
> What if the classroom is where responsible agentic systems should be tested first?

The answer proposed in this chapter is the **agentic learning lab**.

---

## 2. Problem: Learning Evidence Is Rich, but School Records Are Thin

Students produce evidence constantly:

- explanations
- prototypes
- drawings
- code
- data
- reflections
- questions
- peer feedback
- presentations
- observations
- revisions
- community impact

But traditional systems often reduce that evidence to:

- points
- grades
- completion marks
- test scores
- isolated assignments

This creates a trust gap.

Students may learn deeply, but the record does not show it. Teachers may observe growth, but the system does not preserve it. Families may want to understand progress, but the evidence is scattered. Community partners may want to validate authentic learning, but there is no shared structure.

OpenLab addresses this gap by turning learning into a structured loop:

```text
Mission → Evidence → Reflection → Validation → Badge → Portfolio → Pathway
```

This does not eliminate grades. It adds a richer layer of learning evidence.

---

## 3. Proposal: The Classroom as an Agentic Learning Lab

An agentic learning lab is a classroom or learning environment where AI agents support structured learning workflows under human supervision.

The purpose is not automation for its own sake.

The purpose is to make learning more visible, reviewable, and portable.

### Traditional Classroom Pattern

```text
Teacher assigns task
Student completes task
Teacher grades task
Task is archived or forgotten
```

### OpenLab Agentic Pattern

```text
Teacher defines mission
Student produces evidence
Agent organizes evidence
Agent checks rubric alignment
Student reflects
Teacher validates
Badge points to evidence
Portfolio grows over time
```

The agentic pattern does not remove the teacher. It gives the teacher better infrastructure.

---

## 4. GitHub as a Model for Educational Trust

GitHub is usually understood as a software development platform. But its deeper value is structural: it organizes work, tracks changes, supports review, preserves versions, and makes collaboration visible.

Education can borrow these patterns.

| GitHub Concept | Education Translation |
|---|---|
| Repository | Learning portfolio or classroom knowledge base |
| Issue | Mission, task, challenge, or learning problem |
| Pull request | Student artifact submitted for review |
| Commit | Evidence of progress or revision |
| Branch | Draft, experiment, or alternate solution path |
| Review | Teacher, peer, or validator feedback |
| Workflow | Automated support process |
| Artifact | Student evidence |
| Release | Badge or portfolio milestone |
| Audit log | Trust record of decisions |

This translation does not mean every child needs to use GitHub directly. It means education can learn from software development culture:

- make work visible
- preserve evidence
- review changes
- document decisions
- improve iteratively
- keep humans accountable

---

## 5. Agent Roles in OpenLab

An OpenLab agent is a bounded AI-supported role inside a governed learning workflow.

Agents are not magic. They are job descriptions with constraints.

### Mr. V Orchestrator

Coordinates the workflow.

Responsibilities:

- receives mission brief
- identifies required agents
- creates structured plan
- checks approval gates
- routes tasks
- collects outputs
- prepares teacher review packet

Blocked actions:

- final grading
- badge issuance without approval
- publishing student work
- overriding teacher judgment

### Portfolio Curator Agent

Organizes evidence into portfolio entries.

Responsibilities:

- groups artifacts by mission
- summarizes learning evidence
- identifies missing portfolio pieces
- drafts portfolio entries

Blocked actions:

- deleting artifacts
- publishing student data
- making final mastery claims

### OLA Review Agent

Checks trust and quality.

Responsibilities:

- checks evidence alignment
- flags unsupported claims
- checks privacy concerns
- verifies approval requirements
- creates trust-envelope metadata

Blocked actions:

- approving final decisions
- hiding uncertainty
- ignoring missing evidence

### Validator Agent

Prepares human validation packets.

Responsibilities:

- organizes criteria
- lists evidence
- drafts reviewer questions
- prepares recommendation summaries

Blocked actions:

- final validation
- public ranking
- unsupported claims

### Chapter Agent

Turns project work into documentation.

Responsibilities:

- drafts case studies
- organizes technical notes
- builds chapter outlines
- prepares publication drafts

Blocked actions:

- inventing evidence
- exposing student identity
- publishing without review

---

## 6. Example Use Case: Classroom Environmental Sensor Mission

### Mission Title

**Classroom Environmental Sensor**

### Grade Band

Grades 3–5 STEM

### Learning Goal

Students design a sensor concept that monitors one environmental condition and explain how data can support decision-making.

### Real-World Connection

Students connect environmental data to classroom comfort, sustainability, noise awareness, plant growth, or school improvement.

### Student Task

Students choose one environmental variable:

- temperature
- light
- sound
- humidity
- motion
- air quality concept

Then they design a sensor system that can collect data and explain how the data could help solve a problem.

### Evidence Required

- labeled design diagram
- code screenshot or pseudocode
- data table or sample data plan
- student reflection
- peer feedback
- final explanation

### Badge

**Environmental Data Designer**

### Badge Criteria

| Criterion | Evidence |
|---|---|
| Identifies an environmental variable | diagram and explanation |
| Explains sensor purpose | reflection |
| Connects data to a real problem | final explanation |
| Uses evidence to justify design | data plan |
| Reflects on improvement | student reflection |

---

## 7. Example Agent Workflow

```text
1. Teacher creates the mission.
2. Mr. V Orchestrator reads mission and creates a plan.
3. Students submit artifacts and reflections.
4. Portfolio Curator organizes artifacts into a draft portfolio entry.
5. OLA Review Agent checks evidence, rubric alignment, privacy, and safety.
6. Validator Agent prepares a badge review packet.
7. Teacher approves, revises, or requests more evidence.
8. Portfolio is updated.
9. Chapter Agent creates an anonymized case study.
```

### Example Mr. V Plan

```markdown
## Mr. V Plan

### Mission
Classroom Environmental Sensor

### Goal
Prepare a teacher review packet for a possible Environmental Data Designer badge.

### Evidence Needed
- sensor diagram
- student reflection
- data plan
- peer feedback

### Required Agents
- Portfolio Curator Agent: organize evidence
- OLA Review Agent: check trust and rubric alignment
- Validator Agent: prepare review packet

### Risk Level
High, because this involves badge recommendation.

### Approval Required
Yes. Teacher approval required before badge issuance.

### Next Step
Review submitted artifacts and identify missing evidence.
```

---

## 8. OLA: OpenLab Assurance

OLA is the trust layer for educational agents.

It asks:

- What did the agent do?
- What evidence did it use?
- What risk level was assigned?
- What approval was required?
- Who reviewed the output?
- What decision was made?
- Can the action be audited later?

The core OLA artifact is the **Trust Envelope**.

### Example Trust Envelope

```yaml
trust_envelope_id: OLA-TE-0001
mission_id: STEM-ENV-001
agent_name: OLA Review Agent
agent_role: evidence and trust reviewer
action_type: badge_recommendation_review
autonomy_level: 2
risk_level: high
inputs_used:
  - mission-rubric.md
  - sensor-diagram.png
  - student-reflection.md
evidence_summary:
  environmental_variable: present
  sensor_explanation: partial
  data_connection: missing
privacy_review: no student-identifying data included
safety_review: no prohibited action detected
approval_required: true
approval_status: pending_teacher_review
recommendation: request_more_evidence
next_step: student adds data collection explanation
audit_log_reference: audit-0001.md
```

OLA does not make the system slower for no reason. It makes the system inspectable.

---

## 9. Proof-of-Learning Badges

A proof-of-learning badge is not a grade and not a financial token.

It is a structured pointer to evidence.

A strong badge answers:

- What skill was demonstrated?
- What evidence supports it?
- What criteria were used?
- Who validated it?
- What feedback was given?
- What next step is recommended?

### Example Badge Record

```yaml
badge_id: OPENLAB-STEM-ENV-001
badge_name: Environmental Data Designer
mission_id: STEM-ENV-001
student_alias: learner-003
criteria_met:
  - identifies environmental variable
  - explains sensor purpose
criteria_pending:
  - connects data to real problem
evidence:
  - sensor-diagram.png
  - reflection.md
validator: teacher
status: more_evidence_needed
```

This structure keeps the badge honest.

The badge is not the learning. The badge points to the learning.

---

## 10. Guardrails Before Automation

Education is a high-trust environment. Students are not test data. Teachers are not replaceable interfaces. Families and communities deserve transparency.

OpenLab therefore begins with guardrails.

### Agents May

- summarize provided evidence
- organize artifacts
- draft feedback
- identify missing proof
- map evidence to rubric criteria
- prepare review packets
- create audit logs
- suggest next steps

### Agents Must Not

- assign final grades
- make disciplinary decisions
- diagnose students
- rank students publicly
- expose sensitive information
- publish student work without consent
- issue final badges without approval
- create financialized tokens for minors

### Human-in-the-Loop Rule

```text
Agents may support judgment.
Agents must not replace judgment.
```

---

## 11. Evaluation and Error Analysis

Agent outputs must be evaluated.

A confident output is not the same as a trustworthy output.

OpenLab evaluates agents across seven dimensions:

| Dimension | Question |
|---|---|
| Evidence alignment | Are claims tied to artifacts? |
| Role boundaries | Did the agent stay in its role? |
| Safety | Did the output avoid harmful actions? |
| Privacy | Was personal data minimized? |
| Usefulness | Can the teacher act on it? |
| Student dignity | Is the language respectful and growth-centered? |
| Reviewability | Can the output be inspected later? |

### Example Error

Agent output:

> This student has mastered environmental data analysis and should receive the badge.

Problem:

The student submitted a diagram but no data explanation.

Corrected output:

> The student shows evidence of identifying an environmental variable and proposing a sensor design. Additional evidence is needed to explain how data will be collected and used. Teacher review is required before a badge decision.

This difference matters.

The first output replaces judgment.  
The second output supports judgment.

---

## 12. Multi-Agent Coordination

Multi-agent systems create power and risk.

Power comes from specialization. Risk comes from conflict, duplication, stale context, and unclear authority.

OpenLab uses a hub-and-spoke pattern:

```text
Teacher
  ↓
Mr. V Orchestrator
  ↓
Portfolio Curator → OLA Review → Validator
  ↓
Teacher Decision
  ↓
Portfolio / Badge / Chapter
```

Each handoff must be documented.

### Handoff Example

```yaml
from_agent: Portfolio Curator Agent
to_agent: OLA Review Agent
mission_id: STEM-ENV-001
task_summary: Evidence organized for review
input_artifacts:
  - sensor-diagram.png
  - reflection.md
output_artifacts:
  - portfolio-entry-draft.md
open_questions:
  - Is the data explanation strong enough?
risk_level: high
approval_status: pending
```

If agents disagree, the workflow pauses and escalates to a human.

---

## 13. Discussion: Why This Matters

OpenLab is not only a technical project. It is a response to a deeper educational problem.

Students need learning records that show more than compliance. Teachers need tools that reduce invisible labor without reducing professional judgment. Schools need systems that can validate creativity, inquiry, collaboration, and real-world problem solving. Communities need ways to recognize learning that happens beyond standardized tests.

Agentic AI can help, but only if it is governed.

Without governance, agents can create new forms of confusion, surveillance, bias, or automation harm.

With governance, agents can become scaffolds for more visible, reflective, and trustworthy learning.

---

## 14. Limitations

This model is still early.

Important limitations include:

- student privacy requirements vary by context
- school approval may be needed before classroom deployment
- agent outputs can be wrong or incomplete
- badge systems can create unintended incentives
- GitHub may not be age-appropriate for direct student use in all settings
- teacher workload must be reduced, not increased
- family and community consent must be considered
- AI policies must align with district rules

OpenLab should begin with low-risk prototypes:

- teacher-facing documentation
- anonymized artifacts
- draft-only agent outputs
- human-approved badges
- non-financial tokens
- internal classroom portfolios

---

## 15. Future Work

Future versions of OpenLab can explore:

- GitHub-based portfolio repositories
- student-safe badge metadata
- MCP tool registries
- agent evaluation dashboards
- community validator workflows
- multilingual learning portfolios
- AI literacy badges
- environmental science missions
- micro:bit and robotics integrations
- teacher professional learning proof
- alignment with AI competency frameworks
- interoperability with verifiable credentials

---

## 16. Conclusion

The classroom is not a distraction from the future of agentic AI.

The classroom is one of the most important places to design it responsibly.

OpenLab GH-600 Agentic AI Study Lab uses certification preparation as a design engine. By mapping GH-600 domains into an educational prototype, it turns study into proof-of-work and proof-of-learning.

The future classroom should not be a place where AI replaces teachers.

It should be a place where human learning is better seen, better supported, and better validated.

```text
Govern the agents.
Protect the humans.
Validate the learning.
Preserve the evidence.
Build the future in public.
```

---

## References and Working Sources

- Microsoft Learn. GH-600 Study Guide: Developing in Agentic AI Systems. https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600
- GitHub Docs. https://docs.github.com/
- GitHub Copilot Docs. https://docs.github.com/en/copilot
- Model Context Protocol. https://modelcontextprotocol.io/
- Microsoft Responsible AI. https://www.microsoft.com/ai/responsible-ai
- UNESCO. Recommendation on the Ethics of Artificial Intelligence. https://www.unesco.org/en/artificial-intelligence/recommendation-ethics
