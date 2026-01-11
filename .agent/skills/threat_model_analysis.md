# Threat Model Analysis Skill

Reference this skill with `@threat_model_analysis` for systematic security analysis.

## Purpose

Perform structured threat modeling using STRIDE methodology and OWASP LLM Top 10 framework.

## STRIDE Framework

For each system component, assess these threat categories:

| Category | Threat | Typical Controls |
|:---------|:-------|:-----------------|
| **S**poofing | Pretending to be someone else | Authentication, MFA, token validation |
| **T**ampering | Modifying data or code | Integrity checks, signing, checksums |
| **R**epudiation | Denying actions took place | Audit logging, timestamps, signatures |
| **I**nformation Disclosure | Exposing sensitive data | Encryption, access control, redaction |
| **D**enial of Service | Making system unavailable | Rate limiting, scaling, redundancy |
| **E**levation of Privilege | Gaining unauthorized access | Least privilege, RBAC, input validation |

## OWASP LLM Top 10 Framework

For AI/LLM systems, additionally assess:

| ID | Risk | Key Questions |
|:---|:-----|:--------------|
| LLM01 | Prompt Injection | Are prompts separated from user input? |
| LLM02 | Insecure Output | Are outputs validated before use? |
| LLM03 | Training Poisoning | Is training data verified? |
| LLM04 | Model DoS | Is there rate/cost limiting? |
| LLM05 | Supply Chain | Are models/datasets tracked? |
| LLM06 | Info Disclosure | Are logs/prompts redacted? |
| LLM07 | Plugin Design | Are tools sandboxed? |
| LLM08 | Excessive Agency | Is least privilege enforced? |
| LLM09 | Overreliance | Are outputs human-verified? |
| LLM10 | Model Theft | Is model access controlled? |

## Analysis Process

### Step 1: Identify Assets
- What data needs protection?
- What systems are critical?
- What are the crown jewels?

### Step 2: Map Trust Boundaries
- Where does trusted meet untrusted?
- What APIs are exposed?
- What data crosses boundaries?

### Step 3: Enumerate Threats
- Apply STRIDE to each boundary
- Apply OWASP LLM Top 10 if AI system
- Consider attacker motivations

### Step 4: Assess Risk
For each threat:
- **Likelihood**: Low/Medium/High
- **Impact**: Low/Medium/High  
- **Risk** = Likelihood × Impact

### Step 5: Define Controls
For each significant risk:
- Propose mitigation control
- Estimate implementation effort
- Note residual risk

## Output Format

```markdown
## Threat Model: [System Name]

### Assets
- [Asset 1]: [Classification]
- [Asset 2]: [Classification]

### Threats

| Threat | Category | Likelihood | Impact | Control |
|:-------|:---------|:-----------|:-------|:--------|
| [Description] | STRIDE-X | High/Med/Low | High/Med/Low | [Mitigation] |

### Residual Risks
- [Risk accepted without full mitigation]

### Recommendations
1. [Priority 1 action]
2. [Priority 2 action]
```

## When to Use

- New feature development
- Integration with external systems
- Processing sensitive data
- Before production deployment
- After security incidents
