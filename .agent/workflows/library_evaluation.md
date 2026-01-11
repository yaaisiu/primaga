---
description: Workflow for evaluating and approving new dependencies
---

# Library Evaluation

This workflow ensures new dependencies are properly vetted before adoption.

## Step 1: Requirements Gathering

Ask the user:

1. "What **functionality** do you need?"
2. "Are there **specific requirements** (license, size, performance)?"
3. "Is this for **production** or **development only**?"

## Step 2: Candidate Identification

For the required functionality:

1. Search for popular libraries that provide it
2. Identify 2-3 candidates
3. Check basic metrics:
   - GitHub stars / npm downloads
   - Last update date
   - Open issues count
   - Maintainer activity

## Step 3: Security Assessment

For each candidate, evaluate:

- [ ] **CVEs**: Check for known vulnerabilities
- [ ] **Dependencies**: Review transitive dependency count
- [ ] **Maintenance**: Active maintainers, security policy?
- [ ] **License**: Compatible with project requirements?
- [ ] **Supply chain**: Verified publisher, signed releases?

Use tools: `npm audit`, `pip-audit`, `snyk`, or similar.

## Step 4: Comparison Matrix

Present findings in a table:

| Criteria | Candidate A | Candidate B | Candidate C |
|:---------|:------------|:------------|:------------|
| Stars/Downloads | | | |
| Last Update | | | |
| Known CVEs | | | |
| License | | | |
| Bundle Size | | | |
| Recommendation | | | |

## Step 5: User Decision

Ask the user:

1. Present the comparison matrix
2. Provide a recommendation with rationale
3. "Do you want to proceed with **[recommended library]**?"

## Step 6: Implementation

Upon approval:

1. Add dependency to appropriate file (package.json, requirements.txt, etc.)
2. Update lock file
3. Update AI-BOM if this is an AI-related dependency
4. Document in ADR if this is a significant choice

## Step 7: Commit

Commit with message: "deps: add [library] for [purpose]"
