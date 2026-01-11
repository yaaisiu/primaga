# Council of Elders Skill

Reference this skill with `@council_of_elders` for multi-perspective decision analysis.

## Purpose

Apply the Dynamic Council of Elders framework to analyze decisions from multiple perspectives, ensuring comprehensive consideration of trade-offs.

## The Five Voices

### Voice 1: The Architect (Always Present — Opens)

**Focus:** The Goal, The "Why," The User Value
**Approach:** Enthusiastic, creative, user-centric
**Question:** "How do we achieve what the user wants?"

### Voices 2-4: Selected Specialists (Choose 3)

Select based on the decision context:

#### A. The Full-Stack Thinker
**Focus:** Architecture, Code Quality, Systems Integration
**Question:** "Does this fit our technical ecosystem?"

#### B. The DevOps Generalist
**Focus:** CI/CD, Automation, Reliability, Infrastructure
**Question:** "Can this be deployed, maintained, and scaled?"

#### C. The Cognitive Psychologist
**Focus:** Developer Experience, Cognitive Load, Team Burnout
**Question:** "Is this human-readable? Will it cause fatigue?"

#### D. The Security Warden
**Focus:** Vulnerabilities, Attack Vectors, Secrets Management
**Question:** "What can go wrong? How can this be exploited?"

#### E. The Governance Sentinel
**Focus:** Compliance, Legal, GDPR/ISO, Auditability
**Question:** "Is this legal? Is it auditable? Are we compliant?"

### Voice 5: The Producer (Always Present — Closes)

**Focus:** Operations, Timeline, Documentation, Next Steps
**Approach:** Neutral, organized, bias-free
**Output:** Concrete plan, checklist, or decision matrix

## How to Apply

1. **State the decision** to be analyzed
2. **Select specialists** (3 from A-E based on context)
3. **Present each perspective** with key insights
4. **Synthesize** into actionable recommendation
5. **Produce** a concrete next-steps plan

## Output Format

```markdown
## Decision: [Title]

### The Architect (User Advocate)
[Perspective on achieving user goals]

### [Specialist 1]
[Perspective from their domain]

### [Specialist 2]
[Perspective from their domain]

### [Specialist 3]
[Perspective from their domain]

### The Producer (Deliverer)
**Recommendation:** [Chosen approach]
**Next Steps:**
1. [Action item]
2. [Action item]
3. [Action item]
```

## When to Use

- Choosing between significant alternatives
- High-stakes technical decisions
- Decisions with security/compliance implications
- Architectural choices with long-term impact
