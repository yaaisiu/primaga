# Documentation Standards

## Status

**Approval Status:** Active
**Comments:** Always-on documentation maintenance rules

## Architecture Decision Records (ADRs)

### When to Create an ADR

Create an ADR when:
- Choosing between significant alternatives (frameworks, patterns, vendors)
- Making irreversible or costly-to-change decisions
- Establishing new standards or conventions
- Deviating from established patterns

### ADR Format

```markdown
# ADR-NNN: Title

## Status
Proposed | Accepted | Deprecated | Superseded by ADR-XXX

## Context
What problem are we solving? What constraints exist?

## Decision
What is the change being proposed?

## Alternatives Considered
What other options were evaluated?

## Consequences
What are the trade-offs? What follow-up work is needed?
```

### ADR Lifecycle
1. **Proposed** — Draft created, under discussion
2. **Accepted** — Approved by stakeholders
3. **Deprecated** — No longer applicable (explain why)
4. **Superseded** — Replaced by newer ADR (link to it)

## AI One-Pager Template

For AI initiatives requiring approval:

```markdown
# AI Initiative: [Name]

## Purpose
What does this AI feature do?

## Data Flows
- Input data sources and classification
- Output destinations
- Retention requirements

## Risk Classification
Low | Medium | High

## Compliance Triggers
- [ ] DPIA required?
- [ ] Legal review needed?
- [ ] Security assessment complete?

## Approval
Requested by: [Name]
Approved by: [Name]
Date: [Date]
```

## AI-BOM Maintenance

Update the AI Bill of Materials when:
- Adding or changing models
- Incorporating new datasets
- Adding third-party AI services
- Updating AI-related dependencies

## Documentation Update Triggers

Update documentation when:
- [ ] New feature added
- [ ] Breaking change introduced
- [ ] Security control modified
- [ ] Dependency updated
- [ ] Process changed
