---
description: Threat modeling and security review workflow
---

# Security Assessment

This workflow guides threat modeling and security reviews for AI systems.

## Step 1: Scope Definition

Gather information:

1. "What **system or feature** is being assessed?"
2. "What are the **trust boundaries**?" (user input, APIs, data stores)
3. "What **assets** need protection?" (data, models, credentials)

## Step 2: STRIDE Analysis

For each component, apply STRIDE:

| Threat | Question | Applicable? | Mitigation |
|:-------|:---------|:------------|:-----------|
| **S**poofing | Can identity be faked? | | |
| **T**ampering | Can data be modified? | | |
| **R**epudiation | Can actions be denied? | | |
| **I**nformation Disclosure | Can data leak? | | |
| **D**enial of Service | Can service be disrupted? | | |
| **E**levation of Privilege | Can access be escalated? | | |

## Step 3: OWASP LLM Top 10 Review

For AI systems, additionally check:

- [ ] **LLM01 Prompt Injection**: Are prompts parameterized?
- [ ] **LLM02 Insecure Output**: Are outputs validated/sanitized?
- [ ] **LLM03 Training Poisoning**: Is data provenance verified?
- [ ] **LLM04 Model DoS**: Is rate limiting in place?
- [ ] **LLM05 Supply Chain**: Is AI-BOM maintained?
- [ ] **LLM06 Info Disclosure**: Are logs redacted?
- [ ] **LLM07 Plugin Design**: Are plugins sandboxed?
- [ ] **LLM08 Excessive Agency**: Is least privilege applied?
- [ ] **LLM09 Overreliance**: Are outputs verified by humans?
- [ ] **LLM10 Model Theft**: Is model access controlled?

## Step 4: Control Recommendations

For each identified risk:

1. Document the threat
2. Assess likelihood and impact
3. Propose control(s)
4. Estimate implementation effort

## Step 5: Documentation

Create threat model document:

```markdown
# Threat Model: [System Name]

## Scope
[Description of assessed system]

## Data Flow Diagram
[If applicable, describe or link to diagram]

## Threats and Controls
[Table of identified threats and mitigations]

## Residual Risks
[Risks accepted without full mitigation]

## Review Date
[Date of assessment]
```

## Step 6: Report

Present findings to user:

1. Summary of identified threats
2. Recommended controls (prioritized)
3. Residual risks
4. Next steps
