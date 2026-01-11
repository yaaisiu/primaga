---
description: Grande strategy workflow for assessing and onboarding new projects
---

# New Project Onboarding

This workflow provides a systematic assessment when entering a new project, identifying gaps and creating an actionable task list.

## Step 1: Environment Scan

Analyze the project structure:

1. List all directories and key files
2. Identify existing documentation (README, docs/, ADRs)
3. Check for configuration files (.env, config.*, settings.*)
4. Note any security-relevant files (SECURITY.md, .gitignore)

## Step 2: Documentation Gap Analysis

Check for required documentation:

- [ ] **README.md** — Project overview and setup instructions
- [ ] **CONTRIBUTING.md** — Contribution guidelines
- [ ] **SECURITY.md** — Security policy and reporting
- [ ] **LICENSE** — License file
- [ ] **docs/** — Additional documentation
- [ ] **ADRs** — Architecture Decision Records for key decisions
- [ ] **API docs** — If applicable, API documentation

Report missing items to the user.

## Step 3: Dependency Audit

If dependency files exist (package.json, requirements.txt, go.mod, etc.):

1. Check for lock files (ensures reproducible builds)
2. Note any outdated major versions
3. Flag if SBOM/AI-BOM is missing
4. Recommend security scanning if not configured

## Step 4: Security Baseline Check

Verify essential security controls:

- [ ] `.gitignore` excludes sensitive files (.env, secrets, *.pem)
- [ ] No secrets committed in git history
- [ ] CI/CD pipeline includes security scanning
- [ ] Access control documented
- [ ] Logging and monitoring configured

## Step 5: AI-Specific Assessment

If this is an AI project:

- [ ] AI-BOM exists documenting models/datasets
- [ ] Prompt templates are parameterized (not hardcoded)
- [ ] Rate limiting configured
- [ ] Context handling documented
- [ ] Sandbox defined for code execution

## Step 6: Create Task List

Generate a prioritized task list:

1. **Critical** — Security gaps, missing access controls
2. **High** — Missing core documentation
3. **Medium** — Dependency updates, test coverage
4. **Low** — Nice-to-have improvements

## Step 7: Report to User

Present findings:

1. Summary of project structure
2. Identified gaps with severity
3. Recommended task list
4. Offer to create specific artifacts (README template, ADR, etc.)

Ask: "Would you like me to help address any of these gaps now?"
