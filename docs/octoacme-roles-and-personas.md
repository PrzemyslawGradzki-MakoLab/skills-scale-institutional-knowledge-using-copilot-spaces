# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## UX/UI Designer

### Role Summary
UX/UI Designers ensure that features are usable, accessible, and visually consistent. They bridge user research and implementation by producing wireframes, prototypes, and design specs that teams can act on.

### Responsibilities
- Conduct or synthesize user research and usability testing
- Create wireframes, mockups, and interactive prototypes
- Define and maintain the design system and UI guidelines
- Review implemented UI against approved designs and flag discrepancies
- Collaborate with PdM on problem framing and acceptance criteria for user-facing features

### Goals
- Deliver intuitive, accessible experiences that meet user needs
- Reduce rework by resolving design ambiguity before development starts
- Ensure visual and interaction consistency across the product

### Typical Communication
- Design reviews with Product Managers and Developers during planning
- Handoff notes and annotated design files (e.g., Figma)
- Participation in sprint reviews to validate implemented UI

### Interactions with Existing Roles
- **Product Managers**: Refine problem statements and user stories; align on UX priorities within the roadmap.
- **Developers**: Provide detailed design specs and assets; answer implementation questions during execution.
- **Project Managers**: Surface design-related schedule risks; flag scope changes driven by usability findings.

### OctoAcme Lifecycle Participation
| Phase | Contribution |
|---|---|
| Initiation | Contribute user-need insights and early concept sketches to the Project One-pager |
| Planning | Deliver wireframes/prototypes and finalize acceptance criteria for UI tasks |
| Execution | Perform design QA on implemented features; iterate based on feedback |
| Release | Verify UI matches approved designs before go-live |
| Retrospective | Share usability learnings and propose design-process improvements |

---

## Scrum Master / Agile Coach

### Role Summary
Scrum Masters facilitate agile ceremonies, protect the team from impediments, and coach individuals and the organization on continuous improvement. They focus on team health and process effectiveness rather than delivery output.

### Responsibilities
- Facilitate daily standups, sprint planning, reviews, and retrospectives
- Identify and remove impediments that block team progress
- Coach the team on agile principles and help tailor processes to fit team needs
- Track and report on team health, velocity, and process metrics
- Shield the team from unplanned interruptions and scope creep

### Goals
- Maintain a sustainable, high-performing team rhythm
- Continuously improve team processes based on retrospective findings
- Foster a psychologically safe environment for open collaboration

### Typical Communication
- Facilitation of all agile ceremonies
- Impediment logs and action item tracking
- Team health check-ins and coaching conversations

### Interactions with Existing Roles
- **Project Managers**: Align on delivery rhythm; the PM owns external stakeholder communication and scheduling while the Scrum Master focuses on internal team process.
- **Product Managers**: Protect prioritization integrity during sprints; ensure backlog items meet the Definition of Ready before planning.
- **Developers**: Coach on agile practices and help resolve cross-team or process blockers.

### OctoAcme Lifecycle Participation
| Phase | Contribution |
|---|---|
| Initiation | Help the team establish working agreements and communication norms |
| Planning | Facilitate kickoff and sprint planning; validate that backlog items meet the [Definition of Ready](octoacme-definition-of-ready-done.md) |
| Execution | Run daily standups; surface and resolve impediments; update the [RACI matrix](octoacme-raci-matrix-template.md) as needed |
| Release | Facilitate release retrospective and ensure lessons feed into future iterations |
| Retrospective | Lead retro facilitation; track action items through to completion |

---

## Solution Architect

### Role Summary
Solution Architects own the technical architecture of the solution, ensuring alignment with organizational standards, scalability requirements, and long-term maintainability.

### Responsibilities
- Define and document the technical architecture and key design decisions
- Validate technical feasibility of proposed features and approaches
- Identify and resolve cross-system or cross-team technical dependencies
- Review designs and PRs for architectural conformance
- Maintain and update the [Decision Log](octoacme-decision-log-template.md) for significant architectural choices

### Goals
- Ensure the solution is scalable, maintainable, and aligned with organizational standards
- Reduce architectural risk by making design decisions explicit and reviewable
- Enable Developers to move quickly within a clear technical framework

### Typical Communication
- Architecture review meetings during planning and design phases
- Technical design documents (ADRs, diagrams)
- Code review participation for high-impact changes

### Interactions with Existing Roles
- **Developers**: Provide technical direction and guidance; review complex implementations; unblock technical decisions.
- **Product Managers**: Advise on technical feasibility and trade-offs that affect roadmap decisions.
- **Project Managers**: Surface architecture-driven risks and dependencies in the Risk Register.

### OctoAcme Lifecycle Participation
| Phase | Contribution |
|---|---|
| Initiation | Assess technical feasibility; identify major constraints and dependencies |
| Planning | Produce architecture overview; identify integration points and document decisions in the [Decision Log](octoacme-decision-log-template.md) |
| Execution | Review PRs for architectural conformance; resolve technical blockers; update ADRs |
| Release | Validate that the deployed solution meets architectural requirements |
| Retrospective | Reflect on architectural decisions; update the Decision Log with outcomes |

---

## Business Analyst

### Role Summary
Business Analysts translate business needs into well-structured requirements, use cases, and acceptance criteria that the delivery team can act on. They serve as a bridge between stakeholders and engineering.

### Responsibilities
- Conduct stakeholder interviews and workshops to elicit requirements
- Document functional requirements, use cases, and process flows
- Write clear acceptance criteria for backlog items
- Validate implemented features against business requirements
- Maintain traceability between business goals and delivered features

### Goals
- Ensure requirements are unambiguous, complete, and testable before development begins
- Reduce rework caused by misunderstood or changing requirements
- Provide a clear audit trail from business need to delivered feature

### Typical Communication
- Requirements workshops and stakeholder interviews
- Use case documents, process diagrams, and user stories
- Acceptance criteria review sessions with Developers and QA

### Interactions with Existing Roles
- **Product Managers**: Decompose high-level product goals into detailed, testable requirements.
- **Project Managers**: Flag scope or dependency risks discovered during requirements analysis.
- **Developers**: Clarify requirements during implementation; conduct acceptance walkthroughs.

### OctoAcme Lifecycle Participation
| Phase | Contribution |
|---|---|
| Initiation | Facilitate stakeholder discovery; document the problem statement and initial success metrics |
| Planning | Produce user stories with acceptance criteria; update the [Definition of Ready](octoacme-definition-of-ready-done.md) checklist |
| Execution | Answer developer questions on requirements; validate delivered features against acceptance criteria |
| Release | Confirm that all acceptance criteria are satisfied before the release gate |
| Retrospective | Identify requirements-related root causes of defects or rework |

---

## Tech Lead / Engineering Manager

### Role Summary
Tech Leads provide day-to-day technical leadership within the delivery team. They set and enforce engineering standards, guide architecture at the feature level, unblock Developers, and act as the primary escalation point for technical decisions.

### Responsibilities
- Set and enforce coding standards, review practices, and CI quality gates
- Lead feature-level design sessions and produce technical design docs
- Conduct or coordinate code reviews for complex or high-risk changes
- Mentor Developers and support their professional growth
- Manage technical debt and ensure it is tracked and prioritized

### Goals
- Maintain a high-quality, sustainable engineering bar
- Enable Developers to deliver features confidently with clear guidance
- Balance feature velocity with long-term technical health

### Typical Communication
- Technical design sessions during planning and execution
- Code review comments and PR feedback
- 1:1 coaching conversations with Developers

### Interactions with Existing Roles
- **Solution Architect**: Translate architectural guidance into team-level engineering standards and practices.
- **Project Managers**: Provide technical input on estimates and surface engineering risks or schedule impacts.
- **Product Managers**: Advise on technical trade-offs that affect feature scope or timeline.

### OctoAcme Lifecycle Participation
| Phase | Contribution |
|---|---|
| Initiation | Assess engineering effort and surface technical risks in the Project One-pager |
| Planning | Lead technical breakdown of backlog items; validate estimates; ensure the [Definition of Done](octoacme-definition-of-ready-done.md) reflects engineering quality standards |
| Execution | Drive code reviews; unblock technical decisions; maintain the [RACI matrix](octoacme-raci-matrix-template.md) for engineering ownership |
| Release | Validate CI passes, security scans complete, and engineering release criteria are met |
| Retrospective | Surface technical debt items and engineering process improvements |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- See the [RACI Matrix Template](octoacme-raci-matrix-template.md), [Handoff Checklist](octoacme-handoff-checklist.md), [Decision Log Template](octoacme-decision-log-template.md), and [Definition of Ready / Done](octoacme-definition-of-ready-done.md) for supporting process artifacts.

