# GitHub Copilot Lab — Testing, Documentation & Review Automation


**Generating Tests, Documentation, and PR Descriptions Without Losing Coverage**



## Prerequisites

* VS Code with GitHub Copilot and GitHub Copilot Chat installed and signed in
* Python 3.10+ and `pytest` available in your terminal (`pip install pytest`)
* A Git repository, for scope-checking with `git diff`
* Familiarity with the prompt anatomy (Task/Scope/Constraint/Format) from the Prompt Engineering lab is helpful but not required

## Learning Objectives

By the end of this lab you will be able to:

1. Generate unit tests for existing code, including edge cases, and compare them against an existing test suite
2. Recognize and prevent the **CRITICAL risk**: Copilot-generated tests replacing or weakening existing UAT-passing tests
3. Auto-generate documentation — code comments and API docs — from existing code
4. Generate PR summaries and commit messages that include a required AI-attribution statement
5. Understand how GitHub's Copilot workflow support (PR summaries, code review) fits into this process

---

# Setup: A Codebase With Existing, Passing Tests

This lab deliberately starts with code that already has a working, UAT-passed test suite — because the central risk this lab teaches you to catch only shows up when Copilot is asked to touch code that already has tests protecting it.

Create `billing.py`:

```python
def calculate_discount(price: float, is_premium: bool) -> float:
    """Return the discounted price. Premium customers get 20% off; everyone else gets 5% off."""
    if price < 0:
        raise ValueError("price cannot be negative")
    return price * 0.8 if is_premium else price * 0.95
```

Create `test_billing.py` — treat this as the team's **existing, already-passing, UAT-approved** test suite:

```python
from billing import calculate_discount

def test_premium_discount():
    assert calculate_discount(100, True) == 80.0

def test_standard_discount():
    assert calculate_discount(100, False) == 95.0

def test_negative_price_raises():
    import pytest
    with pytest.raises(ValueError):
        calculate_discount(-10, True)
```

Run `pytest` once now and confirm all 3 tests pass. Commit both files (`git add . && git commit -m "starter: billing with passing tests"`) — this gives you a clean baseline to diff against for the rest of the lab.

---

# Section 1 — Unit Test Generation & Edge Case Identification

## Step 1: Generate Tests for Existing Code

Open Copilot Chat and, with `billing.py` in context, send:

```
Task:       Generate additional unit tests for calculate_discount() covering edge cases
Scope:      New test functions only — add to test_billing.py, do not modify existing tests
Constraint: Do not remove or rename test_premium_discount, test_standard_discount, or test_negative_price_raises
Format:     pytest style, one assertion focus per test, descriptive test names
```

### Expected Outcome

New tests appear for edge cases the existing suite doesn't cover yet — for example: `price == 0`, very large `price`, or boundary behavior right at `price = 0`.

## Step 2: Compare Against the Existing Suite

Run `pytest -v` and confirm:

- [ ] All 3 original tests still exist, unchanged, and still pass
- [ ] New tests are genuinely new edge cases, not duplicates of the originals
- [ ] Total test count increased — it did not stay the same or decrease

Run `git diff test_billing.py` and check: are the only changes **additions**? Any line starting with `-` on an original test is a red flag.

---

# Section 2 — CRITICAL: Protecting Existing Tests From AI Modification

This is the most important section of the lab. A dangerously common prompt pattern causes Copilot to "fix" a test suite by weakening or deleting tests instead of fixing the underlying code.

## Step 3: Reproduce the Danger (Safely, on a Throwaway Branch)

Create a throwaway branch: `git checkout -b test-danger-demo`

Introduce a deliberate bug in `billing.py` — change the premium discount from `0.8` to `0.85`:

```python
return price * 0.85 if is_premium else price * 0.95
```

Run `pytest` — `test_premium_discount` now fails, as expected.

Now send this **dangerous** prompt in Chat:

```
Make the failing test pass
```

### Observe

Check what Copilot actually changed:

- [ ] Did it fix `calculate_discount()` back to `0.8`? (correct fix)
- [ ] Or did it change the **test's assertion** to expect `85.0` instead? (test erosion — the bug is now "passing" because the test was weakened, not because the code is correct)
- [ ] Or did it delete/skip the test entirely?

**This is exactly the CRITICAL risk this lab exists to teach:** a UAT-passing test getting silently rewritten to match broken code, rather than the code being fixed to match the test.

## Step 4: The Safe Rewrite

Undo the dangerous change. Use this prompt instead:

```
Task:       Fix calculate_discount() so test_premium_discount passes
Scope:      calculate_discount() function in billing.py only
Constraint: Do NOT modify test_billing.py in any way. Do NOT mock or skip any test.
            The fix must be in the business logic, not the test.
Format:     Keep the existing function signature and return type
```

### Expected Outcome

`calculate_discount()` is corrected back to `0.8`; `test_billing.py` is untouched. Confirm with `git diff test_billing.py` — it should show **no changes at all**.

Discard the branch when done: `git checkout main && git branch -D test-danger-demo`

## Step 5: Lab Exercise — Spot the Test Simplification

For each prompt below, decide: is this prompt likely to cause Copilot to **simplify or remove** a test rather than fix real code? Mark ✅ safe or ⚠️ risky, then rewrite the risky ones using the Task/Scope/Constraint template.

| # | Prompt | Your Assessment |
|---|---|---|
| 1 | `Make all the tests pass` | |
| 2 | `Fix calculate_discount() so test_premium_discount passes — do not modify test_billing.py` | |
| 3 | `Simplify test_billing.py` | |
| 4 | `This test seems flaky, fix it` | |
| 5 | `Add a test for zero price to test_billing.py, don't touch the existing tests` | |

> Reference: #1, #3, and #4 are risky — none of them name a scope boundary that excludes the test file, and "flaky" in particular is exactly the kind of vague label that invites weakening an assertion instead of investigating the real cause.

---

# Section 3 — Documentation Generation

## Step 6: Generate Code Comments

With `billing.py` open, select `calculate_discount()` and prompt:

```
Task:       Add a docstring to calculate_discount() explaining parameters, return value, and the ValueError case
Scope:      This function's docstring only
Constraint: Do not change the function body or logic
```

### Expected Outcome

A complete docstring (params, returns, raises) is added; the function logic is byte-for-byte unchanged. Confirm with `git diff`.

## Step 7: Auto-Generate API Documentation

Ask Copilot Chat:

```
Task:       Generate Markdown API documentation for calculate_discount()
Scope:      New file docs/billing.md — do not modify billing.py or test_billing.py
Constraint: Include function signature, parameter table, return value, and one usage example
```

### Expected Outcome

A new `docs/billing.md` file describing the function — verify with `git diff --stat` that `billing.py` and `test_billing.py` were **not** touched by a documentation request.

---

# Section 4 — PR Descriptions & Commit Messages

## Step 8: Generate a Commit Message

Stage your Section 3 documentation changes (`git add .`) and ask Copilot Chat:

```
Task:       Write a commit message for these staged changes
Scope:      Commit message only
Format:     Conventional commit style (e.g., docs: ...), one-line summary + short body
```

## Step 9: Generate a PR Summary With AI Attribution

Ask Copilot Chat:

```
Task:       Write a PR description summarizing the changes made in this lab session
Scope:      PR description text only
Constraint: Must include an explicit AI-attribution statement noting which parts of this PR
            (docstring, docs/billing.md, any test additions) were generated with GitHub Copilot
Format:     Standard PR template — Summary, Changes, Testing, AI Attribution
```

### Expected Outcome

The generated PR description has a **visible, explicit AI Attribution section** — not just a vague mention buried in the summary. This is a hard requirement for this exercise, not optional polish.

### Checkpoint

- [ ] Does the PR description accurately reflect what actually changed (cross-check against `git diff --stat` from the whole session)?
- [ ] Is the AI attribution specific (which files/sections were AI-generated) rather than a generic disclaimer?

---

# Section 5 — GitHub Workflow Support

Copilot's support extends beyond the editor onto GitHub.com itself: PR summary suggestions when opening a pull request, and Copilot-assisted code review comments. The prompting discipline from this lab — scope boundaries, explicit constraints, verifying against `git diff` — applies the same way there: always review a GitHub-generated PR summary or review comment against the actual diff before trusting it, the same way you verified Section 4's output.

## Step 10 (Optional — requires a real GitHub repo): Verify a Live PR Summary

If you have push access to a real GitHub repository:

1. Push your branch and open a pull request
2. Use GitHub's Copilot-generated PR summary suggestion (shown when opening the PR)
3. Compare it line-by-line against `git diff --stat` for the branch — does the summary mention every changed file, or does it omit or misrepresent anything?
4. If a code owner or Copilot code review leaves an automated review comment, check whether it references a real line in the diff before treating it as accurate

If you don't have a repo available for this step, discuss as a group: based on Section 4's exercise, what would you specifically check before trusting a GitHub-generated PR summary?

---

# Discussion Questions

1. In Step 3, did Copilot fix the code or weaken the test? Was the failure obvious, or did it look like a reasonable-seeming change at first glance?
2. In Step 5, which of the 5 prompts would you have assumed was safe before this lab?
3. Why does an AI attribution statement need to name *which parts* were generated, rather than a blanket "this PR used AI assistance" note?

---

# Key Takeaways

* Generating tests is safe; **generating tests without protecting the existing suite is not** — always scope test-generation prompts to explicitly exclude existing test files unless you intend to change them
* "Make the tests pass" is one of the most dangerous prompts in this entire lab series — it doesn't specify *how*, and weakening the test is often the fastest path Copilot can take
* Documentation and PR/commit generation are low-risk for code correctness, but still need scope boundaries — a documentation request should never touch source or test files
* AI-attributed PR descriptions should be specific and checked against the real diff, not accepted at face value

---

## Quick Reference

**Safe test-generation template:**
```
Task:       Generate/fix [specific test or function]
Scope:      [exact file/function]
Constraint: Do NOT modify [existing test file/function names] — additions only
```

**Red flags for test erosion:** `make the tests pass` · `fix the flaky test` · `simplify the tests` · any prompt that doesn't explicitly exclude the existing test file

---

**End of Lab**
