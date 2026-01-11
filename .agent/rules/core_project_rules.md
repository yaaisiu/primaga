# Core Project Rules

## Status

**Approval Status:** Active
**Comments:** Always-on rules for ai-architect-docs project

These rules govern all agent interactions within this repository.

## Document Format Standards

When creating or editing markdown files:

1. **Title and Status** — Start with a single `#` title followed immediately by `## Status` block
2. **Heading Hierarchy** — Use `##`/`###` consistently, avoid additional `#` headings
3. **Lists** — Use `-` for bullet lists and `- [ ]` for checklists
4. **Spacing** — One blank line before/after headings, max 100 char line length
5. **Emphasis** — Use `**bold**` for strong, `*italic*` for subtle, backticks for code/files

## Content Principles

- Focus on practical, implementation-ready guidance for secure, production-grade AI systems
- Prefer concrete patterns, checklists and playbooks over abstract theory
- Keep documents self-contained but cross-reference related docs
- Treat `doc00_…` through `doc14_…` as canonical examples of tone, structure and detail

## Cross-Referencing

When mentioning related topics, link to appropriate documents:
- Threat modeling → doc01
- Prompt injection → doc02
- RAG security → doc03
- DPIAs → doc04
- AI-BOM/Supply chain → doc05
- Secure SDLC → doc06
- Privacy compliance → doc07
- Safe vibe coding → doc08
- Collaboration → doc09
- Decision framework → doc10
- LLMOps → doc11
- Red teaming → doc12
- Incident response → doc13
- Agentic security → doc14

## Quality Gates

Before considering any document "ready":
- [ ] Validate against `md_format_rules.md`
- [ ] Check heading hierarchy is consistent
- [ ] Ensure actionable content, not just theory
- [ ] Verify cross-references are accurate
