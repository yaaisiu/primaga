---
description: Workflow for creating Architecture Decision Records
---

# ADR Creation

This workflow guides the creation of Architecture Decision Records for significant technical decisions.

## Step 1: Identify the Decision

Ask the user:

1. "What **decision** needs to be documented?"
2. "What **problem** are you trying to solve?"
3. "What **constraints** affect this decision?"

## Step 2: Gather Alternatives

For each alternative, collect:

1. Name/description of the option
2. Pros (benefits, strengths)
3. Cons (drawbacks, risks)
4. Estimated effort/cost

Minimum 2 alternatives should be documented.

## Step 3: Apply Council of Elders (Optional)

For high-stakes decisions, reference `@council_of_elders`:

- **Architect** perspective: What achieves the user's goal?
- **Selected specialists**: Security, DevOps, Governance, etc.
- **Producer** perspective: What's the actionable plan?

## Step 4: Document the Decision

Create the ADR file:

```
docs/adr/ADR-NNN-title.md
```

Use the format from `documentation_standards.md`:
- Status: Proposed
- Context: Problem and constraints
- Decision: Chosen option
- Alternatives Considered: Other options evaluated
- Consequences: Trade-offs and follow-up work

## Step 5: Review and Approval

1. Present the draft ADR to the user
2. Ask for feedback or corrections
3. Update status to "Accepted" once approved
4. Commit with message: "docs: add ADR-NNN [title]"

## Completion

- ADR created and committed
- Linked in project documentation index if applicable
