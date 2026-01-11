---
description: Interactive Q&A workflow to populate AGENT.md with project-specific context
---

# Project Onboarding Q&A

This workflow guides the agent through a structured conversation to fill the project's `AGENT.md` configuration file.

## Step 1: Project Identity

Ask the user:

1. "What is the **project name**?"
2. "What is the **primary purpose** of this project? (1-2 sentences)"
3. "What is the **tech stack**? (languages, frameworks, databases)"

## Step 2: Risk Classification

Ask the user:

1. "What type of data does this project handle?"
   - Public data only
   - Internal/business data
   - Customer/personal data
   - Financial/health/sensitive data

2. Based on their answer, propose a risk level:
   - **Low**: Public data, no PII, no financial impact
   - **Medium**: Internal data, limited PII, moderate business impact
   - **High**: Sensitive data, significant PII, high business/regulatory impact

3. "Do you agree with **[Level]** risk classification?"

## Step 3: Data Sensitivity

Ask the user:

1. "What data classifications apply?" (reference confidentiality_levels.md)
   - Public
   - Internal
   - Confidential
   - Restricted

2. "Does this project process PII or secrets?"
3. "Are there regulatory requirements (GDPR, HIPAA, etc.)?"

## Step 4: Key Constraints

Ask the user:

1. "Are there specific **libraries or frameworks** that must be used?"
2. "Are there technologies that are **prohibited**?"
3. "Who are the **key stakeholders** for decisions?"
4. "Any **deadlines or milestones** to be aware of?"

## Step 5: Populate AGENT.md

After gathering all information:

1. Open `.agent/AGENT.md`
2. Update the following sections with user responses:
   - Project Overview (name, purpose, tech stack)
   - Risk Classification (level, rationale)
   - Data Sensitivity (classification, PII/secrets, handling)
   - Key Constraints (requirements, prohibitions, stakeholders)

3. Inform the user: "I've updated AGENT.md with your project configuration."

## Completion

Confirm with the user:

- "AGENT.md has been configured. Would you like to run `/new_project_onboarding` to perform a gap analysis?"
