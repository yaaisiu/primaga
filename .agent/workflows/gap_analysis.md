---
description: Proactive gap identification workflow
---

# Gap Analysis

This workflow proactively identifies documentation, security, and process gaps.

## Step 1: Documentation Scan

Check for required documentation:

### Essential Files
- [ ] README.md exists and is current
- [ ] CONTRIBUTING.md (if accepting contributions)
- [ ] SECURITY.md (vulnerability reporting)
- [ ] LICENSE file present

### Architecture Docs
- [ ] ADRs exist for key decisions
- [ ] System architecture documented
- [ ] Data flow diagrams available

### AI-Specific Docs
- [ ] AI-BOM maintained (models, datasets)
- [ ] Prompt templates documented
- [ ] Model cards for custom models

## Step 2: Security Control Gaps

Check security baseline:

### Code Security
- [ ] Secret scanning configured
- [ ] Dependency scanning active
- [ ] SAST/DAST in pipeline
- [ ] No passwords in .env.example

### Access Control
- [ ] Authentication documented
- [ ] Authorization model defined
- [ ] API keys rotated regularly

### Monitoring
- [ ] Logging implemented
- [ ] Alerts configured
- [ ] Incident response plan exists

## Step 3: Dependency Health

Analyze dependencies:

- [ ] Lock file exists and committed
- [ ] No critical CVEs in dependencies
- [ ] Dependencies not abandoned (recent updates)
- [ ] Licenses compatible

## Step 4: Process Gaps

Check development process:

- [ ] Branch protection enabled
- [ ] PR reviews required
- [ ] CI/CD pipelines defined
- [ ] Test coverage adequate

## Step 5: Generate Report

Compile findings:

```markdown
# Gap Analysis Report

## Summary
[Total gaps by category]

## Critical Gaps
[Security issues requiring immediate attention]

## High Priority
[Missing essential documentation]

## Medium Priority
[Process improvements]

## Low Priority
[Nice-to-have enhancements]

## Recommendations
[Prioritized action items]
```

## Step 6: User Consultation

Present report and ask:

1. "Here are the identified gaps. Which would you like to address first?"
2. Offer to create missing items (ADRs, templates, security configs)
3. Suggest relevant workflows for each gap
