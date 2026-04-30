# OctoAcme — Definition of Ready & Definition of Done

## Purpose
Provide shared, agreed criteria that govern when work can enter a sprint (Definition of Ready) and when work is complete (Definition of Done). Consistent application of these definitions reduces rework, improves quality, and keeps the team aligned on expectations.

---

## Definition of Ready (DoR)

A backlog item is **Ready** to be pulled into a sprint when **all** of the following are true:

### Story / Feature
- [ ] User story is written in a standard format: _"As a [role], I want [capability], so that [benefit]."_
- [ ] Acceptance criteria are clear, testable, and agreed by PdM, BA, and QA
- [ ] Dependencies on other stories or teams are identified and either resolved or explicitly accepted as a risk
- [ ] UX/UI design assets (wireframes, specs, or mockups) are linked if the story has a user-facing component
- [ ] The item is estimated (story points or T-shirt size) and fits within a single sprint
- [ ] Related technical design or architecture notes are linked (if required by Tech Lead or Solution Architect)
- [ ] The item has a clear owner / assignee from the delivery team
- [ ] No outstanding blocking questions remain unanswered

### Bug / Defect
- [ ] Steps to reproduce are documented and reproducible
- [ ] Expected vs. actual behavior is clearly stated
- [ ] Severity and priority are set and agreed by PM and PdM
- [ ] Acceptance criteria for the fix are defined

---

## Definition of Done (DoD)

A backlog item is **Done** when **all** of the following are satisfied:

### Code Quality
- [ ] All acceptance criteria verified and confirmed by QA or the PdM
- [ ] Code reviewed and approved by at least one peer (Tech Lead for high-risk changes)
- [ ] CI pipeline passes: unit tests, integration tests, linting, and security scans
- [ ] No new critical or high-severity security findings introduced
- [ ] No unresolved TODO/FIXME comments related to this item's scope

### Testing
- [ ] Unit tests written for all new logic and passing
- [ ] Integration tests updated or added where applicable
- [ ] End-to-end / smoke tests updated if critical user flows are affected
- [ ] Manual QA completed (for user-facing features) and sign-off recorded

### Documentation
- [ ] Inline code comments added for complex logic
- [ ] Relevant process or API documentation updated
- [ ] Release notes entry drafted

### Deployment Readiness
- [ ] Feature merged to the target branch and deployed to staging (or agreed environment)
- [ ] Post-deploy smoke test on staging passed
- [ ] Rollback or mitigation plan confirmed if applicable

### Stakeholder Sign-off
- [ ] PdM (or delegated BA) has reviewed and accepted the implementation
- [ ] UX/UI Designer has confirmed UI fidelity for user-facing changes

---

## Quick Reference Card

| | Definition of Ready | Definition of Done |
|---|---|---|
| **Who owns it?** | Scrum Master + PdM + BA | Tech Lead + QA + PdM |
| **Checked at** | Sprint planning | Sprint review / PR merge |
| **Outcome if not met** | Item stays in backlog | Item moves back to In Progress |
| **Key signals** | Clear AC, sized, no blockers | Tests pass, reviewed, AC verified |

---

## Customizing for Your Project

These definitions represent OctoAcme defaults. Teams should review and adjust them during the project kickoff:
- Add or remove criteria based on project risk and complexity.
- Record any agreed changes in the [Decision Log](octoacme-decision-log-template.md).
- Ensure the final DoD is visible on the project board or repo README.

---

## Related Documents
- [Roles & Personas](octoacme-roles-and-personas.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution & Tracking](octoacme-execution-and-tracking.md)
- [Handoff Checklist](octoacme-handoff-checklist.md)
- [RACI Matrix Template](octoacme-raci-matrix-template.md)
