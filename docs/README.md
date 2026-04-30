# OctoAcme Project Management Docs

This folder is the central entry point for all project management process documentation maintained for the OctoAcme project. Use it to understand how work moves from idea to delivery, who owns what, and how the team stays aligned and continuously improves.

## Project Management Process Overview

OctoAcme's project management approach follows a lightweight, iterative lifecycle with clearly defined artifacts and decision points. Work moves through **Initiation → Planning → Execution → Release → Close/Retrospective**, with each phase emphasizing clarity of outcomes, ownership, and measurable progress. Initiation centers on validating the business need and aligning stakeholders via a **Project One-pager** (problem statement, SMART goal, success metrics), a stakeholder and communication plan, a high-level timeline, and an initial risk list—serving as the go/no-go gate before deeper planning begins.

Roles are explicitly separated to maintain clear accountability. The **Project Manager (PM)** coordinates delivery—schedule, risks, communications, and ceremonies—while the **Product Manager (PdM)** owns outcomes: problem definition, prioritization, and success measurement. **Developers** design and implement in small, reviewable increments with tests and documentation, and **QA/Testing** validates acceptance criteria and quality gates. Stakeholders provide input and approvals, and the process emphasizes psychological safety and data-informed decision-making so teams can iterate quickly while staying aligned.

Day-to-day execution is driven by a consistent team rhythm and transparent tracking. Teams use a project board (GitHub Projects) with the flow **Backlog → Ready → In Progress → In Review → QA → Done**, supported by **daily standups** (progress, blockers, and dependencies), **weekly delivery syncs** (progress and risk review), and regular sprint/milestone demos. Risk management is handled through a **Risk Register** (impact, likelihood, owner, mitigation, status) reviewed during weekly syncs, with a clear escalation path from team triage to PM/Product Lead to sponsor-level for business-impacting risks. Stakeholder communications follow a single source of truth (project README or release doc) and a structured weekly status template covering progress, next steps, risks/blockers, and decisions needed.

Quality assurance is embedded throughout delivery and release. Development practices favor **small PRs** linked to issues and acceptance criteria, with CI checks (tests, linting, and security scanning) required before review and merge—along with at least one approval per team policy. Testing expectations include **unit tests** for new logic, **integration tests** where appropriate, and **end-to-end smoke tests** for critical flows, especially before release. Releases follow a standardized checklist (acceptance criteria met, passing CI/scans, release notes, rollback plan, staged smoke tests, post-deploy verification, and stakeholder announcements). Continuous improvement is formalized through retrospectives that produce a small set of owned, time-bound action items tracked as regular backlog work.

## Process Docs Index

| Document | Description |
|---|---|
| [Project Management Overview](octoacme-project-management-overview.md) | Lifecycle phases, key principles, and guiding approach |
| [Project Initiation](octoacme-project-initiation.md) | One-pager, stakeholder alignment, and go/no-go gate |
| [Project Planning](octoacme-project-planning.md) | Scope, milestones, task breakdown, and dependencies |
| [Execution & Tracking](octoacme-execution-and-tracking.md) | Board workflow, standups, delivery syncs, and progress reporting |
| [Risks & Communication](octoacme-risks-and-communication.md) | Risk register, escalation path, and stakeholder communication cadence |
| [Release & Deployment](octoacme-release-and-deployment.md) | Release checklist, rollback/incident playbook, and announcements |
| [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Retro format, action items, and process improvement tracking |
| [Roles & Personas](octoacme-roles-and-personas.md) | PM, PdM, Developer, QA, Stakeholder, UX/UI Designer, Scrum Master, Solution Architect, Business Analyst, Tech Lead responsibilities and expectations |
| [RACI Matrix Template](octoacme-raci-matrix-template.md) | Ownership matrix template mapping roles to lifecycle activities |
| [Handoff Checklist](octoacme-handoff-checklist.md) | Phase-transition checklists for PdM→PM, PM/PdM→Engineering, Engineering→QA, and QA→Release |
| [Decision Log Template](octoacme-decision-log-template.md) | Template for logging and tracking significant project decisions |
| [Definition of Ready / Done](octoacme-definition-of-ready-done.md) | Shared criteria for sprint readiness and completion of backlog items |
