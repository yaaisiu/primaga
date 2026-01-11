# Security Guardrails

## Status

**Approval Status:** Active
**Comments:** Always-on security rules based on OWASP LLM Top 10 and architect documents

## OWASP LLM Top 10 Awareness

When working on AI systems, be aware of these critical vulnerabilities:

| ID | Risk | Key Mitigation |
|:---|:-----|:---------------|
| LLM01 | Prompt Injection | Separate system prompts from user input |
| LLM02 | Insecure Output Handling | Validate and sanitize all outputs |
| LLM03 | Training Data Poisoning | Verify data provenance |
| LLM04 | Model Denial of Service | Implement rate limiting |
| LLM05 | Supply Chain Vulnerabilities | Maintain AI-BOM, verify sources |
| LLM06 | Sensitive Information Disclosure | Redact logs, control context |
| LLM07 | Insecure Plugin Design | Sandbox plugins, validate inputs |
| LLM08 | Excessive Agency | Least privilege, HITL for actions |
| LLM09 | Overreliance | Human verification for decisions |
| LLM10 | Model Theft | Access control, encryption |

## Agent Security Controls

When implementing agentic systems:

- **Sandbox code execution** — Never execute LLM-generated code on host systems
- **Least privilege tools** — Read-only by default, write requires justification
- **Parameter validation** — Application validates, not the LLM
- **User context propagation** — Use user tokens, not service accounts
- **HITL for consequential actions** — Financial, deletion, external comms require confirmation
- **Loop prevention** — Max steps, token budgets, duplicate detection

## Prohibited Actions

The agent must NEVER:

- [ ] Generate or store secrets in code or logs
- [ ] Execute arbitrary code outside sandboxed environments
- [ ] Access production data without explicit authorization
- [ ] Disable security controls or bypass authentication
- [ ] Expose PII or confidential data in outputs

## Scanning Requirements

Before code is considered complete:

- [ ] Secret scanning passed (no hardcoded credentials)
- [ ] Dependency scan passed (no critical CVEs)
- [ ] License compliance verified
- [ ] AI-BOM updated if new models/datasets added
