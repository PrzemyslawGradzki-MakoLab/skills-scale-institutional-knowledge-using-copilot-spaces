# OctoAcme — Handoff Checklist

## Purpose
Ensure smooth, low-ambiguity handoffs between key roles and phases of the OctoAcme lifecycle. A completed handoff means the receiving party has everything they need to proceed without interrupting the sender.

---

## PdM → PM Handoff (Initiation → Planning)

Use when Product Management hands a validated initiative to the Project Manager to begin planning.

### Checklist
- [ ] Problem statement and business case documented in the Project One-pager
- [ ] Success metrics defined and agreed with stakeholders
- [ ] High-level scope and out-of-scope items stated
- [ ] Priority and target timeline provided by PdM
- [ ] Key stakeholders and their communication preferences identified
- [ ] Known constraints, risks, or dependencies captured
- [ ] PdM availability confirmed for planning kickoff

### Sign-off
| | Name | Date |
|---|---|---|
| **PdM (sender)** | | |
| **PM (receiver)** | | |

---

## PM / PdM → Engineering Handoff (Planning → Execution)

Use when the planning phase completes and engineering takes over delivery.

### Checklist
- [ ] Backlog items are prioritized and accessible on the project board
- [ ] All sprint-ready items meet the [Definition of Ready](octoacme-definition-of-ready-done.md)
- [ ] Acceptance criteria are written and reviewed by QA and BA
- [ ] Architecture overview or design docs shared with Tech Lead and Developers
- [ ] Key design assets (wireframes, specs) delivered by UX/UI Designer
- [ ] Risk Register is populated and reviewed
- [ ] Definition of Done agreed and visible to the full team
- [ ] [RACI Matrix](octoacme-raci-matrix-template.md) reviewed and shared with the team
- [ ] CI pipeline configured (tests, linting, security scans)
- [ ] Sprint/iteration schedule communicated

### Sign-off
| | Name | Date |
|---|---|---|
| **PM (sender)** | | |
| **PdM (sender)** | | |
| **Tech Lead (receiver)** | | |

---

## Engineering → QA Handoff (In Review → QA)

Use when a feature or fix is ready for quality assurance.

### Checklist
- [ ] PR merged to the agreed branch (or PR link shared for QA on branch)
- [ ] Acceptance criteria listed in the issue/PR and verified by the developer
- [ ] Automated tests passing (unit, integration) in CI
- [ ] Known limitations or deferred items noted in the PR description
- [ ] Test environment updated and accessible
- [ ] Any dependent services or configuration changes documented
- [ ] UX/UI Designer has completed design QA (for user-facing features)
- [ ] Release notes draft updated with this change

### Sign-off
| | Name | Date |
|---|---|---|
| **Developer (sender)** | | |
| **QA (receiver)** | | |

---

## QA / Engineering → Release Handoff (QA → Release)

Use when the team is ready to proceed to release.

### Checklist
- [ ] All acceptance criteria verified and signed off by QA
- [ ] All planned items for the release are in **Done** on the project board
- [ ] No open P0/P1 bugs for this release
- [ ] Passing CI: tests, linting, and security scans
- [ ] Release notes reviewed and approved by PdM
- [ ] Rollback / mitigation plan documented
- [ ] Deployment window confirmed with relevant teams
- [ ] Stakeholder announcement drafted and ready to send
- [ ] Post-deploy verification steps documented

### Sign-off
| | Name | Date |
|---|---|---|
| **Tech Lead (sender)** | | |
| **QA (sender)** | | |
| **PM (receiver / coordinator)** | | |

---

## Related Documents
- [Roles & Personas](octoacme-roles-and-personas.md)
- [RACI Matrix Template](octoacme-raci-matrix-template.md)
- [Definition of Ready / Done](octoacme-definition-of-ready-done.md)
- [Release & Deployment Guide](octoacme-release-and-deployment.md)
