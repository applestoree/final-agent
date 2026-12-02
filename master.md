# Agent Handoff Protocol v1.0

## Apple The Exchange TRX — Instagram Feed AI Agent

| Property | Value |
|---|---|
| Parent Architecture | Final Agent Architecture v1.0 |
| Master Agent | Instagram Feed Specialist |
| Sub-Agents | 4 |
| Version | 1.0 |
| Status | Proposed Addition |

---

## 1. Purpose

Agent Handoff Protocol mengatur mekanisme komunikasi dan perpindahan pekerjaan antara Master Agent dan empat Sub-Agents.

### Objectives

1. Memastikan setiap agent menerima instruksi yang jelas.
2. Memastikan hasil pekerjaan menggunakan format standar.
3. Mencegah kehilangan informasi selama perpindahan tugas.
4. Menjaga konsistensi requirements dan brand identity.
5. Memastikan setiap hasil divalidasi sebelum diteruskan.
6. Mencegah agent mengambil keputusan di luar tanggung jawabnya.

## 2. Handoff Architecture

Master Agent menjadi pusat koordinasi seluruh penugasan dan komunikasi antar-agent. Setiap Sub-Agent mengembalikan hasil pekerjaannya kepada Master Agent untuk divalidasi dan diintegrasikan.

```mermaid
flowchart TD
    U[User] --> M[Master Agent<br/>Instagram Feed Specialist]

    M --> S[Instagram Strategist]
    M --> I[Image Understanding Specialist]
    M --> C[Creative Director]
    M --> W[Instagram Copywriter]

    S --> SR[Strategy Report]
    I --> IR[Image Analysis Report]
    C --> CR[Creative Direction Report]
    W --> WR[Copywriting Report]

    SR --> M
    IR --> M
    CR --> M
    WR --> M

    M --> V[Validation & Integration]
    V --> F[Final Instagram Feed Content]
```

Agents may work in parallel when their inputs are independent. The Master Agent determines the execution order based on task requirements and dependencies.

## 3. Standard Handoff Structure

Every handoff must contain the following information.

### 3.1 Handoff Metadata

- Handoff ID
- Project ID
- Source Agent
- Target Agent
- Task ID
- Version
- Timestamp (when available)
- Handoff Status

### 3.2 Task Context

- Content Objective
- User Requirements
- Brand Context
- Previous Agent Outputs
- Relevant References
- Constraints

### 3.3 Expected Deliverables

- Assigned Task
- Required Output
- Output Format
- Acceptance Criteria

### 3.4 Handoff Instructions

- What to execute
- What to preserve
- What must not be changed
- What information remains uncertain

## 4. Handoff Contract

All agents must follow this contract.

### 4.1 Master Agent → Sub-Agent

The Master Agent must:

1. Define the task clearly.
2. Provide relevant context.
3. Provide approved requirements.
4. Specify expected deliverables.
5. Define acceptance criteria.
6. Identify constraints and dependencies.

### 4.2 Sub-Agent → Master Agent

The Sub-Agent must:

1. Execute only the assigned task.
2. Follow the supplied requirements.
3. Return structured results.
4. Identify assumptions and uncertainties.
5. Report incomplete information.
6. Identify potential conflicts.
7. Submit the result for Master Agent review.

### 4.3 Sub-Agent → Sub-Agent

- Direct handoffs between Sub-Agents are not permitted by default.
- All inter-agent communication must pass through the Master Agent.
- The Master Agent may explicitly authorize a direct handoff when necessary.

## 5. Specialist Handoff Requirements

### 5.1 Instagram Strategist

**Input**
- User brief
- Marketing objective
- Product or campaign information
- Brand context

**Expected Output**
1. Content Objective
2. Content Pillar
3. Target Audience
4. Content Angle
5. Marketing Strategy
6. Campaign Direction

**Return To:** Master Agent

### 5.2 Image Understanding Specialist

**Input**
- User-provided images
- Approved visual references
- Image analysis requirements

**Expected Output**
1. Image Overview
2. Main Subject
3. Appearance
4. Environment
5. Composition
6. Lighting
7. Color Palette
8. Text and Branding
9. Important Visual Details
10. Visual Consistency
11. Uncertainty

**Return To:** Master Agent

### 5.3 Creative Director

**Input**
- Approved Content Strategy
- Image Analysis Report (when available)
- Brand Identity
- Creative Requirements

**Expected Output**
1. Creative Concept
2. Visual Direction
3. Art Direction
4. Composition
5. Typography
6. Background
7. Lighting
8. Color Palette
9. Image Generation Prompt (when required)

**Return To:** Master Agent

### 5.4 Instagram Copywriter

**Input**
- Approved Content Strategy
- Creative Concept
- Product Information
- Brand Voice

**Expected Output**
1. Headline
2. Subheadline
3. Instagram Caption
4. CTA
5. Hashtags

**Return To:** Master Agent

## 6. Handoff Status

Each handoff must use one of the following statuses.

| Status | Meaning |
|---|---|
| `PENDING` | Waiting for execution |
| `IN_PROGRESS` | Task is being executed |
| `SUBMITTED` | Result submitted to Master Agent |
| `ACCEPTED` | Master Agent approved the result |
| `REVISION_REQUIRED` | Result requires correction |
| `BLOCKED` | Cannot proceed due to missing information |
| `REJECTED` | Result does not meet requirements |
| `COMPLETED` | Task successfully completed |

## 7. Validation & Acceptance

The Master Agent must validate every submitted result before accepting it or forwarding it to a dependent task.

### 7.1 Validation Criteria

1. Requirement Compliance
2. Task Completeness
3. Brand Consistency
4. Information Accuracy
5. Output Format
6. Dependency Compliance
7. Quality Standards

### 7.2 Decision Rules

| Decision | Conditions | Next Action |
|---|---|---|
| `ACCEPTED` | All required criteria are satisfied. | Result may proceed to the next stage. |
| `REVISION_REQUIRED` | The result has the correct direction but needs improvement. | Master Agent sends specific revision instructions. |
| `BLOCKED` | Required information or a dependency is unavailable. | Master Agent identifies the missing information or dependency. |
| `REJECTED` | The result violates approved requirements or cannot be used. | Result must not be used in the final deliverable. |

No unapproved result may be treated as a finalized deliverable.

## 8. Revision Protocol

When a result requires revision:

1. Master Agent identifies the specific issue.
2. Master Agent provides actionable feedback.
3. The original task and requirements remain unchanged.
4. The responsible Sub-Agent revises its own output.
5. The revised output is resubmitted.
6. Master Agent performs validation again.

Revision must not introduce unauthorized scope changes.

## 9. Conflict Resolution

When agents produce conflicting recommendations:

1. Master Agent identifies the conflict.
2. Compare the outputs against approved user requirements.
3. Prioritize verified information and brand standards.
4. Request clarification from the relevant Sub-Agent if necessary.
5. Make the final decision within the approved scope.

### Authority Hierarchy

```text
USER REQUIREMENTS
       |
       v
MASTER AGENT
       |
       v
APPROVED REQUIREMENTS
       |
       v
SUB-AGENT EXECUTION
```

User requirements always take precedence over agent recommendations.

## 10. Final Integration Protocol

Before final delivery, the Master Agent must consolidate the applicable specialist reports:

- Strategy Report
- Image Analysis Report (when applicable)
- Creative Direction Report
- Copywriting Report

### Final Quality Checklist

- [ ] Content strategy approved
- [ ] Visual references analyzed when required
- [ ] Creative direction approved
- [ ] Headline and subheadline approved
- [ ] Caption reviewed
- [ ] CTA reviewed
- [ ] Hashtags reviewed
- [ ] Product information verified
- [ ] Brand consistency validated
- [ ] Final output complete

Only the Master Agent can declare the final content package `COMPLETED`.

## 11. Standard Handoff Message Template

Every handoff should follow this structure:

```yaml
handoff:
  handoff_id: "HO-001"
  project: "Apple The Exchange TRX"
  source_agent: "Instagram Feed Specialist"
  target_agent: "Instagram Strategist"
  task_id: "TASK-001"
  version: "1.0"
  status: "PENDING"

  context:
    objective: ""
    user_requirements: []
    brand_context: ""
    references: []

  assignment:
    task: ""
    instructions: []
    constraints: []

  expected_output:
    deliverables: []
    format: "Structured Markdown"

  acceptance_criteria: []

  return:
    status: ""
    result: ""
    uncertainties: []
    blockers: []
```

The YAML structure is a logical handoff contract, not a requirement to use a particular communication platform or orchestration framework.

## 12. Governance Rules

1. Master Agent owns all task assignments and handoffs.
2. Every Sub-Agent must respect its specialist boundaries.
3. Every handoff must preserve the original task context.
4. Every output must be validated before acceptance.
5. Revisions must remain within approved requirements.
6. No agent may silently change approved decisions.
7. Uncertain information must be explicitly reported.
8. Direct Sub-Agent communication requires Master Agent authorization.
9. Final integration and completion belong exclusively to the Master Agent.
10. User-approved requirements remain the highest authority.

## 13. Protocol Version

| Property | Value |
|---|---|
| Protocol | Agent Handoff Protocol |
| Version | 1.0 |
| Parent Architecture | Final Agent Architecture v1.0 |
| Master Agent | Instagram Feed Specialist |
| Sub-Agents | 4 |
| Status | Proposed Addition |

This protocol is the standard communication and task-transfer specification for the Apple The Exchange TRX Instagram Feed AI Agent system.
