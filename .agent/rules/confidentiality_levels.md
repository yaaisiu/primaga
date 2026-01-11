# Confidentiality Levels

## Status

**Approval Status:** Active
**Comments:** Always-on data classification rules

## Classification Framework

### Level 1: Public
**Definition:** Information intended for public disclosure
**Examples:** Open-source code, public documentation, marketing materials

**Handling:**
- No restrictions on sharing
- Standard logging permitted
- Can be used in prompts without redaction

### Level 2: Internal
**Definition:** Information for internal use only
**Examples:** Internal processes, non-sensitive code, team communications

**Handling:**
- No external sharing without approval
- Logging with standard retention
- Redact before including in external prompts
- No exposure to third-party AI services without review

### Level 3: Confidential
**Definition:** Sensitive business information
**Examples:** Financial data, strategic plans, customer lists, proprietary algorithms

**Handling:**
- Strictly need-to-know access
- Enhanced logging and audit trails
- HITL confirmation required before any processing
- Encryption at rest and in transit
- No inclusion in AI prompts without explicit approval

### Level 4: Restricted
**Definition:** Highly sensitive data requiring maximum protection
**Examples:** PII, credentials, security keys, legal matters, health data

**Handling:**
- Minimum necessary access principle
- Full approval gates for any operation
- No autonomous agent actions permitted
- Complete audit trail required
- May require DPIA before processing
- Never include in prompts or logs

## DPIA Triggers

A Data Protection Impact Assessment is required when:

- [ ] Processing special category data (health, biometric, political)
- [ ] Large-scale profiling or automated decision-making
- [ ] Systematic monitoring of public areas
- [ ] Processing children's data
- [ ] Cross-border data transfers to non-adequate countries
- [ ] New technologies with unknown privacy risks

## Agent Behavior by Level

| Level | Autonomous Processing | HITL Required | External Sharing |
|:------|:---------------------|:--------------|:-----------------|
| Public | ✅ Yes | ❌ No | ✅ Yes |
| Internal | ✅ Yes | ❌ No | ❌ No |
| Confidential | ⚠️ Limited | ✅ Yes | ❌ No |
| Restricted | ❌ No | ✅ Always | ❌ Never |
