# AI Architect Docs — Agent Context

## Status

**Approval Status:** Active
**Comments:** Project-specific agent configuration. Run `/project_onboarding_qa` to update.

## Setup Requirements

**Global Rules:**
This project relies on global configuration. Run the following to install:
```bash
# macOS/Linux
mkdir -p ~/.gemini && cp .agent/GEMINI.md ~/.gemini/GEMINI.md
```

## Project Overview

**Name:** ai-architect-docs
**Purpose:** Opinionated AI security and architecture guidance in markdown format
**Tech Stack:** Markdown documentation, no runtime code

## Risk Classification

**Level:** Low
**Rationale:** Documentation-only project, no code execution, no data processing

## Data Sensitivity

**Classification:** Internal
**PII/Secrets:** None expected in this repository
**Handling:** Standard documentation practices apply

## Key Constraints

- All `.md` files must follow `.agent/rules/md_format_rules.md`
- Content must be practical, implementation-ready guidance
- Documents should cross-reference related topics
- Treat `doc00_…` through `doc14_…` as canonical examples

## Active Rules

All rules in `.agent/rules/` are **Always On**:
- `core_project_rules.md` — Formatting and content standards
- `security_guardrails.md` — OWASP LLM Top 10 awareness
- `devops_standards.md` — CI/CD and deployment patterns
- `confidentiality_levels.md` — Data classification framework
- `documentation_standards.md` — ADR and doc maintenance

## Available Workflows

Invoke with `/workflow-name`:
- `/project_onboarding_qa` — Interactive Q&A to configure this file
- `/new_project_onboarding` — Grande strategy for new projects
- `/adr_creation` — Create Architecture Decision Records
- `/library_evaluation` — Evaluate and approve dependencies
- `/safe_vibe_coding` — Sandbox to production gates
- `/security_assessment` — Threat modeling workflow
- `/gap_analysis` — Identify documentation and security gaps

## Available Skills

Reference with `@filename`:
- `@council_of_elders` — Multi-perspective decision analysis
- `@threat_model_analysis` — STRIDE/OWASP analysis
