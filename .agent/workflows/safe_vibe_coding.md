---
description: Two-zone sandbox to production workflow for safe experimentation
---

# Safe Vibe Coding

This workflow implements the two-zone model for safe AI/code experimentation.

## Zone 1: Playground (Sandbox)

### Playground Rules

When prototyping in the sandbox:

- [ ] **Isolation**: Work in isolated environment (separate branch, container)
- [ ] **No production data**: Use synthetic, anonymized, or public data only
- [ ] **No secrets**: No API keys, credentials, or tokens
- [ ] **Limited scope**: No external network calls unless explicitly allowlisted
- [ ] **Instrumentation**: Log prompts and outputs for debugging

### Playground Checklist

Before starting a prototype:

1. "What are you trying to build/test?"
2. "What data will you use?" (Must be non-sensitive)
3. "What external services are needed?" (Must be approved)

## Zone 2: Productionization Gates

### Gate 1: AI One-Pager

Create documentation using template from `documentation_standards.md`:

- [ ] Purpose and use case defined
- [ ] Data flows documented
- [ ] Risk classification determined

### Gate 2: Threat Model

Perform threat analysis (reference `@threat_model_analysis`):

- [ ] STRIDE analysis completed
- [ ] OWASP LLM Top 10 reviewed
- [ ] Controls defined for identified risks

### Gate 3: DPIA Check

If processing personal data:

- [ ] DPIA trigger assessment completed
- [ ] DPIA conducted if required
- [ ] Legal/compliance sign-off obtained

### Gate 4: Security Checklist

Verify security controls:

- [ ] Input validation implemented
- [ ] Output filtering configured
- [ ] Secrets in secrets manager (not hardcoded)
- [ ] Logging with redaction
- [ ] Rate limiting configured
- [ ] Access control implemented

### Gate 5: Approval

Obtain sign-off:

- [ ] Security review passed
- [ ] Legal/compliance approved (if needed)
- [ ] Technical lead approved

## Promotion to Production

Only after all gates pass:

1. Merge prototype to main branch
2. Deploy to staging for verification
3. Deploy to production with monitoring
4. Update documentation and AI-BOM

## Workflow Completion

Report to user:
- Gates passed/failed
- Outstanding items
- Next steps for promotion
