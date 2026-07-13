# GitHub Copilot Lab — Prompt Engineering 

## What You'll Learn

How to write Copilot prompts using four rules — **Single, Specific, Short, Surround** — and how to spot prompts that risk breaking existing code.

## Before You Start

* VS Code with GitHub Copilot Chat installed and signed in
* No existing project needed — you'll create one small file in Step 1

---

## Step 1: Create Your Practice File

Create a file named `main.py` with this starter content:

```python
def add(a: int, b: int) -> int:
    """Return the sum of two numbers."""
    return a + b
```

You'll add new prompts below this function in later steps — don't modify `add()` itself.

---

## Step 2: Try a Weak Prompt (Single)

In `main.py`, below `add()`, type this exact prompt as a comment and let Copilot suggest a completion:

```
# Create an API, add auth, connect a DB, and write tests
```

**Look at the suggestion.** Notice how much it decided on your behalf — framework, auth placement, database, test structure — all from one line.

Undo this suggestion (`Ctrl+Z`) before continuing.

---

## Step 3: Try a Strong Prompt (Single)

Now try:

```
# Create a GET /users endpoint in FastAPI returning a hardcoded list
```

**Compare:** one task, one file, one predictable result.

> **Rule 1 — Single:** One task per prompt. If your prompt has "and" connecting unrelated actions, split it into separate prompts.

---

## Step 4: Try a Vague vs. Specific Prompt

Type and compare these two, one at a time (undo between them):

```
# Create a user API
```
```
# Create a FastAPI PUT /users/{id} endpoint using a Pydantic model; return 404 if not found
```

**Check:** did the vague version invent things — a framework choice, extra fields, its own error format? The specific version shouldn't need any guessing.

> **Rule 2 — Specific:** Name the framework, fields, and error behavior explicitly. Don't leave decisions for Copilot to make.

---

## Step 5: Try a Verbose vs. Short Prompt

Compare:

```
# I am building a very large enterprise-grade scalable service and I need you to help me 
# generate a simple endpoint using best practices and maybe some logging if possible
```
```
# Create a GET /users endpoint returning JSON from USER_STORE
```

**Check:** did the verbose version add things you didn't ask for — logging, extra middleware, new imports? Filler phrases like "best practices" and "if possible" give Copilot room to add scope you didn't intend.

> **Rule 3 — Short:** Say only what's needed. Cut filler words — they're where scope creep sneaks in.

---

## Step 6: Try Prompting With and Without Context

First, create a **separate, blank** file named `scratch.py` and type only:

```
# Add validation and return 400 if invalid
```

Accept the suggestion. Notice what Copilot had to invent — a framework, variable names, its own idea of "invalid."

Now go back to `main.py`. Place the same kind of comment **directly below** `add()`, so it relates to real code, and trigger Copilot again:

```
# Validate that a and b are integers and raise ValueError if not
```

**Check:** does the second version match `add()`'s actual style, types, and naming better than the first?

> **Rule 4 — Surround:** Place prompts next to the real code they relate to. Copilot uses what it can see — an empty file forces it to guess.

---

## Step 7: Apply All Four Rules Together

In `main.py`, below `add()`, write one prompt for a small new feature (e.g., "a `subtract(a, b)` function that returns the difference"). Before typing it, make sure it is:

- [ ] **Single** — one task only
- [ ] **Specific** — names the function, inputs, and return behavior
- [ ] **Short** — under ~20 words, no filler
- [ ] **Surrounded** — placed next to related existing code, not a blank file

Type it as a comment and accept Copilot's suggestion.

**Verify:**
- [ ] It only added what you asked for
- [ ] It didn't touch other functions
- [ ] It didn't add unexpected imports

If either check fails, tighten the prompt and try again.

---

## Step 8: Spot and Rewrite a Risky Prompt

These prompts are short but dangerous — they give Copilot no boundary:

| Risky prompt | What can go wrong |
|---|---|
| `Refactor this entire file` | Can rename/restructure things tests depend on |
| `Fix the bug` | Copilot guesses which bug — may fix the wrong thing |
| `Make the tests pass` | May weaken or delete tests instead of fixing logic |
| `Add validation` | May apply everywhere and add libraries you don't have |
| `Update the schema` | May drop or rename existing columns |

Pick one of the above. Rewrite it using this template:

```
Task:       what to build
Scope:      exactly which file/function — nothing else
Constraint: what NOT to change or import
```

**Example rewrite of "Fix the bug":**

```
Task:       Fix the KeyError in get_user_by_email() when the email isn't in USER_STORE
Scope:      get_user_by_email() function only
Constraint: Use .get() with a None default — don't change anything else in the function
```

---

## Step 9: Wrap-Up

You've now practiced all four rules and the scope-safe template. Going forward, before sending any prompt that touches existing code, check it against this template:

```
Task:       what to build
Scope:      exactly which file/function — nothing else
Constraint: what NOT to change or import
```


---


## Quick Reference — The Four Principles

| Principle | Rule | Anti-pattern to avoid |
|---|---|---|
| **Single** | One task per prompt | Task bundling — combining auth + DB + tests in one prompt |
| **Specific** | Name the framework, fields, error codes, and constraints explicitly | "Create a user API" — Copilot decides everything |
| **Short** | Target under 25 words for inline prompts | "enterprise-grade scalable best practices" — triggers scope creep |
| **Surround** | Ensure imports, types, and shared state are visible above the prompt | Context starvation — prompting on a blank file |

## Quick Reference — Scope-Safe Prompt Template

```python
# Task:       [Verb] + [what to build] + [expected behaviour]
# Scope:      [Exact file, function, or line range — nothing else]
# Constraint: [What NOT to do, what NOT to import, what NOT to modify]
# Format:     [Return type, error style, naming convention]
```

## Quick Reference — Anti-Pattern Red Flags

If your prompt contains any of these phrases, rewrite it before using it:

| Red flag phrase | Why it's dangerous |
|---|---|
| `refactor this entire file` | No scope boundary — everything is at risk |
| `fix the bug` | No bug specified — Copilot guesses |
| `make the tests pass` | Copilot may delete or weaken tests |
| `add validation` | Applied everywhere, may add new libraries |
| `update the schema` | May drop or rename existing columns |
| `best practices` | Undefined standard — triggers scope creep |
| `and also` | Multiple tasks — split into separate prompts |
| `if possible` | Signals optionality — Copilot will include it |

---

END
