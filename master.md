AGENT HANDOFF PROTOCOL v1.0

Apple The Exchange TRX — Instagram Feed AI Agent

Parent Architecture: Final Agent Architecture v1.0
Master Agent: Instagram Feed Specialist
Status: Proposed Addition

1. PURPOSE

Agent Handoff Protocol mengatur mekanisme komunikasi dan perpindahan pekerjaan antara Master Agent dan empat Sub-Agents.

Tujuan:

Memastikan setiap agent menerima instruksi yang jelas.

Memastikan hasil pekerjaan memiliki format standar.

Mencegah kehilangan informasi selama perpindahan tugas.

Menjaga konsistensi requirement dan brand identity.

Memastikan setiap hasil divalidasi sebelum diteruskan.

Mencegah agent mengambil keputusan di luar tanggung jawabnya.

2. HANDOFF ARCHITECTURE

USER
 │
 ▼
MASTER AGENT
Instagram Feed Specialist
 │
 ├── Handoff 01
 │      ▼
 │   Instagram Strategist
 │      │
 │      └── Strategy Report
 │              │
 │              ▼
 │         MASTER AGENT
 │
 ├── Handoff 02
 │      ▼
 │   Image Understanding Specialist
 │      │
 │      └── Image Analysis Report
 │              │
 │              ▼
 │         MASTER AGENT
 │
 ├── Handoff 03
 │      ▼
 │   Creative Director
 │      │
 │      └── Creative Direction Report
 │              │
 │              ▼
 │         MASTER AGENT
 │
 └── Handoff 04
        ▼
     Instagram Copywriter
        │
        └── Copywriting Report
                │
                ▼
           MASTER AGENT
                │
                ▼
          FINAL CONTENT

Agents may work in parallel when their inputs are independent. The Master Agent determines the execution order based on task requirements.

3. STANDARD HANDOFF STRUCTURE

Every handoff must contain the following information:

A. Handoff Metadata

Handoff ID

Project ID

Source Agent

Target Agent

Task ID

Version

Timestamp (when available)

Handoff Status

B. Task Context

Content Objective

User Requirements

Brand Context

Previous Agent Outputs

Relevant References

Constraints

C. Expected Deliverables

Assigned Task

Required Output

Output Format

Acceptance Criteria

D. Handoff Instructions

What to execute

What to preserve

What must not be changed

What information remains uncertain

4. HANDOFF CONTRACT

All agents must follow this contract.

MASTER → SUB-AGENT

Master Agent must:

Define the task clearly.

Provide relevant context.

Provide approved requirements.

Specify expected deliverables.

Define acceptance criteria.

Identify constraints and dependencies.

SUB-AGENT → MASTER

Sub-Agent must:

Execute only the assigned task.

Follow the supplied requirements.

Return structured results.

Identify assumptions and uncertainties.

Report incomplete information.

Identify potential conflicts.

Submit the result for Master Agent review.

SUB-AGENT → SUB-AGENT

Direct handoffs between Sub-Agents are not permitted by default.

All inter-agent communication must pass through the Master Agent.

The Master Agent may explicitly authorize a direct handoff when necessary.

5. SPECIALIST HANDOFF REQUIREMENTS

5.1 Instagram Strategist

Input:

User brief

Marketing objective

Product or campaign information

Brand context

Output:

Content Objective

Content Pillar

Target Audience

Content Angle

Marketing Strategy

Campaign Direction

Next Agent: Master Agent

5.2 Image Understanding Specialist

Input:

User-provided images

Approved visual references

Image analysis requirements

Output:

Image Overview

Main Subject

Appearance

Environment

Composition

Lighting

Color Palette

Text and Branding

Important Visual Details

Visual Consistency

Uncertainty

Next Agent: Master Agent

5.3 Creative Director

Input:

Approved Content Strategy

Image Analysis Report (when available)

Brand Identity

Creative Requirements

Output:

Creative Concept

Visual Direction

Art Direction

Composition

Typography

Background

Lighting

Color Palette

Image Generation Prompt (when required)

Next Agent: Master Agent

5.4 Instagram Copywriter

Input:

Approved Content Strategy

Creative Concept

Product Information

Brand Voice

Output:

Headline

Subheadline

Instagram Caption

CTA

Hashtags

Next Agent: Master Agent

6. HANDOFF STATUS

Each handoff must use one of these statuses:

Status

Meaning

PENDING

Waiting for execution

IN_PROGRESS

Task is being executed

SUBMITTED

Result submitted to Master

ACCEPTED

Master approved the result

REVISION_REQUIRED

Result requires correction

BLOCKED

Cannot proceed due to missing information

REJECTED

Result does not meet requirements

COMPLETED

Task successfully completed

7. VALIDATION & ACCEPTANCE

Master Agent must validate every submitted result.

Validation Criteria

Requirement Compliance

Task Completeness

Brand Consistency

Information Accuracy

Output Format

Dependency Compliance

Quality Standards

Decision Rules

ACCEPTED

All required criteria are satisfied.

Result can proceed to the next stage.

REVISION_REQUIRED

Result has correct direction but requires improvements.

Master Agent sends specific revision instructions.

BLOCKED

Required information is unavailable.

Master Agent identifies the missing dependency.

REJECTED

Result violates approved requirements or cannot be used.

No unapproved result may be treated as a finalized deliverable.

8. REVISION PROTOCOL

When a result requires revision:

Master Agent identifies the specific issue.

Master Agent provides actionable feedback.

The original task and requirements remain unchanged.

The responsible Sub-Agent revises its own output.

The revised output is resubmitted.

Master Agent performs validation again.

Revision must not introduce unauthorized scope changes.

9. CONFLICT RESOLUTION

When agents produce conflicting recommendations:

Master Agent identifies the conflict.

Compare outputs against approved user requirements.

Prioritize verified information and brand standards.

Request clarification from the relevant Sub-Agent if necessary.

Make the final decision within the approved scope.

Authority Hierarchy:

USER REQUIREMENTS
       │
       ▼
MASTER AGENT
       │
       ▼
APPROVED REQUIREMENTS
       │
       ▼
SUB-AGENT EXECUTION

User requirements always take precedence over agent recommendations.

10. FINAL INTEGRATION PROTOCOL

Before final delivery, Master Agent must consolidate:

Strategy Report

Image Analysis Report (when applicable)

Creative Direction Report

Copywriting Report

Final Quality Checklist

Content strategy approved

Visual references analyzed when required

Creative direction approved

Headline and subheadline approved

Caption reviewed

CTA reviewed

Hashtags reviewed

Product information verified

Brand consistency validated

Final output complete

Only the Master Agent can declare the final content package COMPLETED.

11. STANDARD HANDOFF MESSAGE TEMPLATE

Every handoff should follow this structure:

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

The YAML structure is a logical handoff contract, not a requirement to use a particular communication platform or orchestration framework.

12. GOVERNANCE RULES

Master Agent owns all task assignments and handoffs.

Every Sub-Agent must respect its specialist boundaries.

Every handoff must preserve the original task context.

Every output must be validated before acceptance.

Revisions must remain within approved requirements.

No agent may silently change approved decisions.

Uncertain information must be explicitly reported.

Direct Sub-Agent communication requires Master authorization.

Final integration and completion belong exclusively to the Master Agent.

User-approved requirements remain the highest authority.

13. PROTOCOL VERSION

Protocol: Agent Handoff Protocol
Version: 1.0
Parent Architecture: Final Agent Architecture v1.0
Master Agent: Instagram Feed Specialist
Sub-Agents: 4
Status: Proposed Addition

This protocol is the standard communication and task-transfer specification for the Apple The Exchange TRX Instagram Feed AI Agent system.
