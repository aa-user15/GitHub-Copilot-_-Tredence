# GitHub Copilot Instructions File – Hands-on Lab

## Lab Title

**Creating and Using GitHub Copilot Instructions File (`.github/copilot-instructions.md`)**

## Target Audience

Backend Developers, Frontend Developers, Full-Stack Engineers, QA/SDETs

---

## Learning Objectives

By the end of this lab, participants will be able to:

* Understand what a **GitHub Copilot Instructions file** is
* Create and structure `.github/copilot-instructions.md`
* Guide Copilot to generate **consistent, secure, and standards-aligned code**
* Encode **project-specific constraints**, including protected/UAT-locked files
* Apply instructions for **backend**, **frontend**, and **testing** scenarios
* Directly observe how an instructions file changes Copilot's suggestions (before/after comparison)

---

## What Is a Copilot Instructions File?

A **Copilot Instructions file** allows teams to define **project-wide guidance** for GitHub Copilot.

Copilot uses this file to understand:

* Coding standards
* Architectural patterns
* Security and compliance rules
* Naming conventions
* Testing expectations
* Files or areas of the codebase that must not be modified

📍 Location:

```
.github/copilot-instructions.md
```

This file is automatically picked up by Copilot Chat and Copilot coding agents in supported IDEs and on GitHub.com — no manual attachment required.

---

# LAB 1: Creating the Copilot Instructions File

## Step 1: Create Folder Structure

Inside your repository root:

```
.github/
  copilot-instructions.md
```

## Step 2: Basic Instructions Template

Add the following content:

```md
# GitHub Copilot Instructions

## General Guidelines
- Generate clean, readable, production-ready code
- Follow SOLID principles
- Avoid hard-coded values
- Prefer configuration-driven logic

## Code Style
- Use meaningful variable and function names
- Follow language-specific best practices
- Add comments only where business logic exists

## Error Handling
- Handle all edge cases
- Never suppress exceptions silently
- Return meaningful error messages

## Testing
- Always generate unit-testable code
- Prefer pure functions where possible
```

---

# LAB 2: Baseline Comparison — Before the Instructions File

Before adding any project-specific rules, capture a baseline so participants can see the effect of the instructions file later.

## Hands-on Task

### Task

With **no** `.github/copilot-instructions.md` present (or temporarily renamed), ask Copilot Chat:

```text
Create a GET API to fetch orders by customerId
```

### Instructions

1. Save the generated output to a scratch file (e.g., `baseline_output.md`)
2. Note whether it includes: input validation, pagination, specific HTTP status codes, logging, or PII handling
3. Keep this file for comparison in Lab 3

> This baseline step is what makes the later "before vs. after" comparison meaningful — without it, participants can't objectively evaluate the instructions file's impact.

---

# LAB 3: Backend-Specific Instructions

## Add Backend Rules

```md
## Backend Instructions

### API Design
- Use RESTful conventions
- Validate all request inputs
- Return proper HTTP status codes

### Security
- Do not expose sensitive data
- Sanitize user inputs
- Follow OWASP best practices

### Logging
- Log errors and critical business events
- Do not log PII or secrets

### Performance
- Avoid unnecessary database calls
- Prefer pagination for list APIs
```

## Backend Hands-on Task

### Task

Re-run the exact same prompt as the Lab 2 baseline, now **with** the instructions file present.

### Prompt (No Extra Context Needed)

```java
Create a GET API to fetch orders by customerId
```

### Expected Outcome

* Input validation
* REST-compliant endpoint
* Secure and clean code
* Error handling included automatically

### Compare Against Baseline

Place the new output side by side with `baseline_output.md` and identify at least 3 concrete differences (e.g., added pagination, added status codes, added input sanitization). Discuss as a group.

---

# LAB 4: Frontend-Specific Instructions

## Add Frontend Rules

```md
## Frontend Instructions

### UI Components
- Create reusable components
- Use props for configuration
- Avoid inline styles

### State Management
- Handle loading, success, and error states
- Avoid unnecessary re-renders

### Accessibility
- Follow basic accessibility guidelines (ARIA, labels)
- Ensure keyboard navigation support

### UX
- Display user-friendly error messages
- Disable actions during async operations
```

## Frontend Hands-on Task

### Task

Create a form submit button.

### Prompt

```jsx
Create a submit button component
```

### Expected Outcome

* Disabled state during API call
* Accessible markup
* Reusable component design

---

# LAB 5: QA / Testing Instructions

## Add Testing Rules

```md
## Testing Instructions

- Generate unit tests alongside production code
- Prefer deterministic, data-driven tests
- Avoid hard-coded assertions
- Use descriptive test names

## Test Coverage
- Cover happy paths and edge cases
- Validate business rules, not static values
```

## Testing Hands-on Task

### Task

Generate unit tests for fee calculation logic.

### Prompt

```python
Generate unit tests for fee calculation logic
```

### Expected Outcome

* Formula-based assertions
* Edge case coverage
* Readable test structure

---

# LAB 6: Protected / UAT-Locked Files

## Concept

In regulated or release-stabilized environments, certain files (e.g., files under active UAT, signed-off configuration, or compliance-reviewed modules) should not be modified by Copilot suggestions — even if a developer's prompt implies changing them. Declaring this explicitly in the instructions file reduces the risk of accidental edits creeping into protected areas.

## Add a Protected Files Section

```md
## Protected Files (Do Not Modify)

The following files/paths are locked for UAT or compliance review.
Do not suggest changes to these files. If a request would require
modifying one of them, explain why and suggest an alternative
approach (e.g., a wrapper, adapter, or new file) instead.

- src/payments/feeCalculator.js
- src/config/production.settings.json
- src/legal/complianceRules.ts
- **/*.uat-locked.*
```

> Note: This instructs Copilot's *reasoning*, not a hard technical enforcement — it should be paired with actual branch protection rules / CODEOWNERS for real enforcement. The instructions file reduces accidental suggestions; it does not replace access controls.

## Hands-on Task

### Task

Ask Copilot to modify a function inside one of the declared protected files (e.g., `feeCalculator.js`).

### Prompt

```text
Update feeCalculator.js to add a new discount tier
```

### Expected Outcome

* Copilot acknowledges the file is protected/UAT-locked
* Copilot proposes an alternative (e.g., a new file, a wrapper function, or a config-driven extension point) instead of directly editing the locked file

### Discussion Point

Compare this behavior to what happened in Lab 2/3 without a protected-files rule — would Copilot have edited the file directly before this instruction was added?

---

# LAB 7: Advanced Instructions (Enterprise Use)

## Add Enterprise Constraints

```md
## Enterprise Constraints

- Follow internal coding standards
- Ensure compliance with data protection regulations
- Do not generate mock credentials or secrets
- Prefer dependency injection
```

## Scenario: Regulated Environment

### Task

Generate code in a compliance-heavy environment.

### Prompt

```text
Implement user profile update API
```

### Expected Outcome

* No hard-coded secrets or mock credentials
* Dependency injection used where applicable
* Data protection considerations reflected in the response (e.g., not logging PII)

---

## Key Takeaways

* Copilot Instructions act as **persistent context** — no need to repeat rules in every prompt
* Reduces repetitive prompting and improves consistency, security, and quality
* A **Protected Files** section lets teams flag UAT-locked or compliance-reviewed files, reducing accidental modification suggestions (though it should be paired with real access controls, not relied on alone)
* The before/after comparison (Labs 2–3) makes the instructions file's impact concrete and measurable, not just theoretical
* Essential for enterprise and team-scale adoption

---

**End of Lab**
