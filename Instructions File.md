# GitHub Copilot Instructions File – Hands-on Lab

## Lab Title

**Creating and Using GitHub Copilot Instructions Files (Repository-Wide and Path-Specific)**

## Target Audience

Backend Developers, Frontend Developers, Full-Stack Engineers, QA/SDETs

---

## Learning Objectives

By the end of this lab, you will be able to:

* Understand the two types of Copilot instructions files and when to use each
* Create a repository-wide `.github/copilot-instructions.md`
* Create path-specific `.github/instructions/NAME.instructions.md` files scoped with `applyTo`
* Guide Copilot to generate **consistent, secure, and standards-aligned code** per area of the codebase
* Encode **project-specific constraints**, including protected/UAT-locked files
* Directly observe how instructions files change Copilot's suggestions (before/after comparison)

---

## Two Types of Instructions Files

| Type | Location | Scope | Frontmatter |
|---|---|---|---|
| **Repository-wide** | `.github/copilot-instructions.md` | Every file in the repo | None |
| **Path-specific** | `.github/instructions/NAME.instructions.md` | Only files matching the `applyTo` glob | Required — `applyTo: "..."` |

**Why two types?** A repository-wide file is the right place for general rules that should apply everywhere (SOLID principles, error handling, protected files). But rules like "use ARIA labels" only make sense for frontend files, and applying them repo-wide just adds noise Copilot has to sift through for every request — including backend and test files where they don't apply. Path-specific files let you scope rules to exactly the files they're relevant to.

> Both file types are automatically picked up by Copilot Chat and Copilot coding agents — no manual attachment required. Path-specific instructions are currently supported in Copilot Chat (VS Code, Visual Studio, JetBrains, Eclipse, Xcode — some in preview), Copilot coding agent, and Copilot code review on GitHub.com.

---

# LAB 1: Creating the Repository-Wide Instructions File

## Step 1: Create the File

Inside your repository root:

```
.github/
  copilot-instructions.md
```

## Step 2: Basic Instructions Template

Add the following content — general rules that should apply to every file in the repo, regardless of language or layer:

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
```

Notice what's **not** here: backend, frontend, and testing rules. Those go in path-specific files, built in Labs 3–5.

---

# LAB 2: Baseline Comparison — Before Any Instructions

Before adding project-specific rules, capture a baseline so you can see the effect later.

## Hands-on Task

### Task

With **no** `.github/copilot-instructions.md` present (temporarily rename it), ask Copilot Chat:

```text
Create a GET API to fetch orders by customerId
```

### Instructions

1. Save the generated output to a scratch file (e.g., `baseline_output.md`)
2. Note whether it includes: input validation, pagination, specific HTTP status codes, logging, or PII handling
3. Restore `copilot-instructions.md` and keep the baseline file for comparison in Lab 3

> This baseline step is what makes the later "before vs. after" comparison meaningful.

---

# LAB 3: Path-Specific Backend Instructions

## Step 1: Create the Instructions Directory and File

```
.github/
  instructions/
    backend.instructions.md
```

## Step 2: Add `applyTo` Frontmatter and Rules

```md
---
applyTo: "src/api/**,**/*.py"
---

# Backend Instructions

## API Design
- Use RESTful conventions
- Validate all request inputs
- Return proper HTTP status codes

## Security
- Do not expose sensitive data
- Sanitize user inputs
- Follow OWASP best practices

## Logging
- Log errors and critical business events
- Do not log PII or secrets

## Performance
- Avoid unnecessary database calls
- Prefer pagination for list APIs
```

Adjust the `applyTo` glob to match your actual backend path — the pattern above targets anything under `src/api/` plus any `.py` file anywhere in the repo. You can list multiple comma-separated patterns in one `applyTo` line.

## Backend Hands-on Task

### Task

Re-run the exact same prompt as the Lab 2 baseline, this time from a file that matches your `applyTo` pattern (e.g., open or create a file under `src/api/`) so the path-specific instructions apply.

### Prompt

```text
Create a GET API to fetch orders by customerId
```

### Expected Outcome

* Input validation
* REST-compliant endpoint
* Secure and clean code
* Error handling included automatically

### Compare Against Baseline

Place the new output side by side with `baseline_output.md` and identify at least 3 concrete differences (e.g., added pagination, added status codes, added input sanitization).

### Verify Scoping

Now open a file that does **not** match `applyTo` (e.g., a frontend `.jsx` file) and run the same prompt. Confirm the backend rules do **not** show up in the response — this confirms the file is properly scoped rather than acting like a repository-wide file.

---

# LAB 4: Path-Specific Frontend Instructions

## Step 1: Create the File

```
.github/instructions/frontend.instructions.md
```

## Step 2: Add `applyTo` Frontmatter and Rules

```md
---
applyTo: "**/*.jsx,**/*.tsx"
---

# Frontend Instructions

## UI Components
- Create reusable components
- Use props for configuration
- Avoid inline styles

## State Management
- Handle loading, success, and error states
- Avoid unnecessary re-renders

## Accessibility
- Follow basic accessibility guidelines (ARIA, labels)
- Ensure keyboard navigation support

## UX
- Display user-friendly error messages
- Disable actions during async operations
```

## Frontend Hands-on Task

### Task

In a `.jsx` file, prompt:

```text
Create a submit button component
```

### Expected Outcome

* Disabled state during API call
* Accessible markup
* Reusable component design

---

# LAB 5: Path-Specific Testing Instructions

## Step 1: Create the File

```
.github/instructions/testing.instructions.md
```

## Step 2: Add `applyTo` Frontmatter and Rules

```md
---
applyTo: "**/*.test.*,tests/**"
---

# Testing Instructions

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

In a file matching the `applyTo` pattern (e.g., `tests/test_fees.py`), prompt:

```text
Generate unit tests for fee calculation logic
```

### Expected Outcome

* Formula-based assertions
* Edge case coverage
* Readable test structure

---

# LAB 6: Protected / UAT-Locked Files

## Concept

In regulated or release-stabilized environments, certain files (e.g., files under active UAT, signed-off configuration, or compliance-reviewed modules) should not be modified by Copilot suggestions — even if a prompt implies changing them. This rule should apply repo-wide regardless of file type, so it belongs in `copilot-instructions.md`, not a path-specific file.

## Add a Protected Files Section to `copilot-instructions.md`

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

Compare this behavior to what happened in Labs 2/3 without a protected-files rule — would Copilot have edited the file directly before this instruction was added?

---

# LAB 7: Advanced Instructions (Enterprise Use)

## Add Enterprise Constraints to `copilot-instructions.md`

Enterprise-wide compliance rules apply regardless of file type, so these also belong in the repository-wide file:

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

## Final File Structure

By the end of this lab, your repo should look like:

```
.github/
  copilot-instructions.md          # general, protected files, enterprise — applies everywhere
  instructions/
    backend.instructions.md        # applyTo: src/api/**, **/*.py
    frontend.instructions.md       # applyTo: **/*.jsx, **/*.tsx
    testing.instructions.md        # applyTo: **/*.test.*, tests/**
```

---

## Key Takeaways

* Copilot supports **two** instructions mechanisms — repository-wide (`copilot-instructions.md`) and path-specific (`.github/instructions/*.instructions.md` with `applyTo`) — and they serve different purposes
* Repository-wide rules (general standards, protected files, enterprise constraints) belong in `copilot-instructions.md`; layer-specific rules (backend, frontend, testing) belong in scoped `*.instructions.md` files
* Scoping rules with `applyTo` keeps Copilot focused and prevents backend rules from leaking into frontend suggestions and vice versa
* A **Protected Files** section reduces accidental modification suggestions (though it should be paired with real access controls, not relied on alone)
* The before/after comparison (Labs 2–3) makes the instructions file's impact concrete and measurable, not just theoretical
* If the path you're working in matches both a repository-wide and a path-specific file, both are used together — avoid writing conflicting rules across files, since Copilot's resolution of conflicts is not guaranteed to be consistent

---

**End of Lab**
