# OctoAcme — Decision Log Template

## Purpose
Record significant decisions made during the project lifecycle so the team maintains a clear audit trail of *what* was decided, *why*, *who* made the call, and *what the outcome was*. The Decision Log is especially valuable for:
- Onboarding new team members
- Resolving disagreements about past choices
- Post-release retrospectives and risk reviews

---

## Decision Log

> **How to use**: Add a new row for each significant decision. Keep entries brief — link to design docs, ADRs, or meeting notes for deeper context.

| ID | Date | Decision | Rationale | Alternatives Considered | Decision Maker(s) | Status | Outcome / Review Date |
|---|---|---|---|---|---|---|---|
| DEC-001 | YYYY-MM-DD | _Short description of the decision_ | _Why this option was chosen_ | _Other options evaluated_ | _Name / Role_ | `Accepted` / `Superseded` / `Under Review` | _Link or date_ |
| DEC-002 | | | | | | | |

### Status Values
| Status | Meaning |
|---|---|
| `Proposed` | Decision is under discussion; not yet finalized |
| `Accepted` | Decision is finalized and in effect |
| `Under Review` | Decision is being re-evaluated due to new information |
| `Superseded` | Decision replaced by a newer decision (reference new ID) |
| `Rejected` | Option was formally considered and not adopted |

---

## Decision Entry Template

Copy this block for each new entry:

```markdown
### DEC-XXX: <Short Decision Title>

- **Date**: YYYY-MM-DD
- **Status**: Proposed / Accepted / Under Review / Superseded / Rejected
- **Decision Maker(s)**: Name (Role)
- **Context**: Brief description of the problem or situation that required a decision.
- **Decision**: What was decided.
- **Rationale**: Why this option was chosen over alternatives.
- **Alternatives Considered**:
  - Option A: ...
  - Option B: ...
- **Risks / Trade-offs**: Known downsides or risks accepted with this decision.
- **Outcome**: (fill in after implementation) Did the decision achieve the intended result?
- **Review Date**: Date when the decision should be reviewed if still relevant.
- **Related Links**: Links to ADRs, design docs, Slack threads, or meeting notes.
```

---

## Example Entry

### DEC-001: Use GitHub Projects as the project board tool

- **Date**: 2024-01-15
- **Status**: Accepted
- **Decision Maker(s)**: Jane Smith (PM), Alex Lee (Tech Lead)
- **Context**: The team needed a project board integrated with the code repository to avoid context switching and keep issues, PRs, and status in sync.
- **Decision**: Use GitHub Projects (v2) with a Kanban board.
- **Rationale**: Natively integrated with GitHub Issues and PRs; no additional tool licensing required; supports automation via GitHub Actions.
- **Alternatives Considered**:
  - Jira: More feature-rich but requires separate license and sync tooling.
  - Linear: Good UX but not natively integrated with GitHub.
- **Risks / Trade-offs**: Limited advanced reporting; teams accustomed to Jira may need onboarding.
- **Outcome**: Team adopted successfully; velocity tracking implemented via built-in charts.
- **Review Date**: 2024-07-01
- **Related Links**: [Project board setup ADR](../adrs/adr-001-project-board.md)

---

## When to Log a Decision

Log decisions that are:
- **Hard to reverse** (technology choices, architectural patterns, vendor selections)
- **Cross-team or cross-role** in impact
- **Contentious** — where alternatives were seriously considered
- **Risk-affecting** — where the choice introduces known trade-offs or risks

Routine implementation details (e.g., variable naming, minor refactors) do not need a log entry.

---

## Related Documents
- [Roles & Personas](octoacme-roles-and-personas.md) — Decision Maker role context
- [Risk Management & Communication](octoacme-risks-and-communication.md) — Escalation paths for high-risk decisions
- [RACI Matrix Template](octoacme-raci-matrix-template.md) — Accountability for decisions per activity
