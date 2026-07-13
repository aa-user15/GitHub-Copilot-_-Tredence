# GitHub Copilot Lab — Prompting for Code Generation (Scope-Bounded Prompts)

## Lab Title

**Writing Scope-Bounded Prompts for Code Generation**

## Target Audience

Backend Developers, Frontend Developers, Full-Stack Engineers, QA/SDETs

## Estimated Duration

45–60 minutes

## Prerequisites

* VS Code with GitHub Copilot and GitHub Copilot Chat installed and signed in
* Python 3.10+ available in your terminal
* Basic familiarity with Python and REST API concepts

---

## Learning Objectives

By the end of this lab, you will be able to:

1. Write scope-bounded prompts to generate functions, APIs, and data-processing logic
2. Apply the four-part prompt anatomy — **Task + Scope + Constraint + Format** — to any prompt that touches existing code
3. Compare weak vs. strong prompts and identify which invite unintended refactoring
4. Use comments as prompts, and understand how scope is (and isn't) implied by where a comment is placed
5. Recognize prompt anti-patterns that lead to UAT regressions, and rewrite them safely
6. Reduce the rate of unintended code modification by tightening prompt scope

---

# Scenario

You're extending a small Python codebase. Every prompt you write should change only what you intend — nothing in a shared codebase should be touched "by accident" because a prompt was too open-ended.

---

# Task 1: Set Up the Practice File

Create `main.py` with this starter content:

```python
def add(a: int, b: int) -> int:
    """Return the sum of two numbers."""
    return a + b
```

Don't modify `add()` directly in later tasks — you'll add new code near it.

---

# Task 2: Learn the Prompt Anatomy

Every prompt in this lab that touches existing code follows this structure:

```
Task:       [verb] + [what to build] + [expected behaviour]
Scope:      [exact file / function / line range — nothing else]
Constraint: [what NOT to import, touch, or change]
Format:     [return type, error style, naming convention]
```

| Field | Purpose |
|---|---|
| **Task** | The single thing you want built |
| **Scope** | The exact boundary Copilot may edit within |
| **Constraint** | What's explicitly off-limits (imports, other functions, files) |
| **Format** | The exact shape of the output — matters most for APIs and data functions where callers depend on it |

`Task` and `Scope` are required on every prompt; `Constraint` and `Format` are required whenever the prompt touches existing code or a public interface (like an API).

Keep this template visible — every task below uses it.

---

# Task 3: Generate a Function with a Scope-Bounded Prompt

Below `add()` in `main.py`, write this prompt as a comment:

```
Task:       Add a subtract(a, b) function returning a - b
Scope:      new function only — do not modify add()
Constraint: no new imports
Format:     same type hints and docstring style as add()
```

Accept the suggestion.

### Expected Outcome

* `subtract()` is added below `add()`
* `add()` is unchanged
* No new imports were introduced

---

# Task 4: Generate an API Endpoint

Create `api.py`:

```python
from fastapi import FastAPI
app = FastAPI()
```

Prompt:

```
Task:       Create a GET /health endpoint returning {"status": "ok"}
Scope:      api.py, new route only
Constraint: no database, no authentication, no other routes
Format:     return HTTP 200 with a JSON body
```

### Expected Outcome

* One route added, no additional files or dependencies introduced
* Response shape matches the `Format` field exactly

---

# Task 5: Generate a Data-Processing Function

Create `processing.py` and prompt:

```
Task:       Add a function average(numbers: list[float]) -> float
Scope:      processing.py, this function only
Constraint: no external libraries (no numpy/pandas); raise ValueError on empty list
Format:     return type float, docstring with one usage example
```

### Expected Outcome

* Function handles the empty-list case as specified
* No external library imports were added

### Checkpoint

For Tasks 3–5, confirm: did every generated result stay inside the `Scope` you named, and respect every `Constraint`? If not, note which field was too loose and tighten it.

---

# Task 6: Compare Weak vs. Strong Prompts

Try each pair below, one at a time (undo between each):

| # | Weak Prompt | Strong Prompt |
|---|---|---|
| A | `Create an API, add auth, connect a DB, and write tests` | `Task: Create a GET /users endpoint returning a hardcoded list` `Scope: api.py, new route only` |
| B | `Create a user API` | `Task: Create a PUT /users/{id} endpoint` `Scope: this endpoint only` `Constraint: Pydantic model, no database — use a USER_STORE dict` `Format: 404 if not found, else 200 with the updated user` |

### Expected Outcome

For each weak prompt, identify:

* How many files or functions did it touch beyond the one thing you needed?
* Did it introduce imports, libraries, or structure you didn't ask for?

Any unrequested change is what we mean by **unintended refactoring** — this is the anti-pattern this task trains you to spot.

---

# Task 7: Use Comments as Prompts

A comment is a prompt — Copilot reads it the same way it reads chat input. Try this directly above `add()` in `main.py`:

```python
# Add input validation here: raise TypeError if a or b is not an int
```

Notice Copilot proposes changing `add()` itself, since the comment sits inside its scope.

Now try the same idea, but placed as a separate, standalone comment below the function instead. Where you place a comment often signals its intended scope, but placement alone isn't a guarantee — always state scope explicitly, as in Task 3's prompt, rather than relying on position.

---

# Task 8: Rewrite 5 Dangerous Prompts

The following five prompts are short, but each one gives Copilot no real boundary:

| # | Dangerous Prompt | Risk |
|---|---|---|
| 1 | `Refactor this entire file` | No scope boundary — signatures, imports, and tests can all break |
| 2 | `Fix the bug` | No bug is named — Copilot guesses, and may fix the wrong thing |
| 3 | `Make the tests pass` | May weaken or delete tests instead of fixing the underlying logic |
| 4 | `Add validation` | May apply validation everywhere and pull in a library you don't have |
| 5 | `Update the schema` | May drop or rename existing columns in a live database |

**Worked example — rewriting #2:**

```
Task:       Fix the KeyError in get_user_by_email() when the email isn't in USER_STORE
Scope:      get_user_by_email() function only
Constraint: use .get() with a None default — don't change anything else in the function
Format:     keep the existing return type (dict or None)
```

**Now rewrite #1, #3, #4, and #5** using the same four-field template.

### Expected Outcome

Five rewritten prompts, each with an explicit `Task`, `Scope`, and `Constraint` — no version should leave Copilot free to decide what "the bug," "the tests," or "the schema" means on its own.

---

# Task 9: Measure the Difference

Pick one dangerous prompt from Task 8 and its rewritten version. Run both (on a throwaway branch or file) and compare:

| Criterion | Dangerous Prompt | Rewritten Prompt |
|---|---|---|
| Files touched | | |
| Functions touched outside intended scope | | |
| Unexpected imports added | | |

The gap between these two rows is the practical effect of scope-bounded prompting — this is what "reducing unintended code modification rate" means in practice, not a guarantee of identical output every time you run a prompt.

---

# Discussion Questions

1. Which field of the prompt anatomy — Task, Scope, Constraint, or Format — caught the most problems in your own testing?
2. For Task 6, did the weak prompt's extra changes look plausible enough that they might pass a quick code review unnoticed?
3. In Task 7, did comment placement alone reliably control scope, or did you need the explicit template to be sure?
4. Which of the 5 dangerous prompts from Task 8 have you seen used in real prompts before?

---

# Key Takeaways

* The four-part template — **Task, Scope, Constraint, Format** — is the core tool for keeping Copilot's output inside the boundary you intend
* Weak prompts don't just produce worse code — they let Copilot make decisions (framework, imports, structure) that a reviewer then has to catch
* A comment is a prompt; its placement is a useful signal but not a substitute for stating scope explicitly
* Short, vague verbs — "fix," "refactor," "validate," "update the schema" — are the clearest red flags for prompts that risk UAT regressions
* Output can still vary slightly between runs even with a good prompt; the goal of scope-bounded prompting is a controlled *blast radius*, not identical code every time

---

# Lab Completion

You've practiced generating functions, APIs, and data-processing logic with scope-bounded prompts, compared weak and strong prompts to spot unintended refactoring, used comments as prompts, and rewritten five dangerous prompts into safe, explicit ones — the core discipline for using Copilot without introducing regressions.

---

**End of Lab**
