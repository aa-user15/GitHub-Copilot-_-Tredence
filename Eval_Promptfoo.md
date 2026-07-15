# Evaluating Code Generation Prompts Using Promptfoo

## Objective

Learn how to evaluate a code-generation prompt automatically using Promptfoo, instead of manually reviewing every response.

By the end of this lab, you will be able to:

- Create a simple code-generation prompt
- Configure Promptfoo for evaluation
- Define pass/fail criteria
- Run the evaluation
- Interpret the results


---

## A Correction Before You Start

The original version of this lab used `providers: - id: github:copilot` — **that provider doesn't exist**, and the config would fail to run.

Here's why, in plain terms: Promptfoo needs to "call" an AI model directly — like dialing a phone number — to get a response it can automatically check. GitHub Copilot doesn't have a number Promptfoo can dial. Copilot only runs inside your code editor when you type; there's no public way for an outside tool to say "send this prompt to Copilot and hand me back the answer."

What GitHub *does* offer separately is **GitHub Models** — a way to call real AI models (like GPT-5) directly, which Promptfoo can dial. It's not Copilot itself, just other AI models GitHub happens to host. This lab uses one of those models as a stand-in, the way you'd test-drive a similar car if the exact model you wanted wasn't available — the driving lesson (how the eval works) is the same, even though it's not the exact car (not literally Copilot's suggestions).

If you specifically want to evaluate real Copilot output rather than a stand-in model, see **"Evaluating Actual Copilot Output"** near the end of this lab.

---

## Prerequisites

Before starting, ensure you have:

- Node.js installed
- A GitHub personal access token with `models:read` scope, set as `GITHUB_TOKEN`
- Promptfoo installed

### Getting a Token

1. Go to GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens**
2. Click **Generate new token**
3. Give it a **Token name** — e.g. `models:read token` — so you can recognize it later in your token list
4. Leave **Repository access** as **Public repositories** (no repo access is needed for this lab)
5. Under **Permissions**, add the **Account** permission **Models**, and set it to **Read-only**
6. Click **Generate token** and copy it — you won't be able to see it again after leaving the page


Install Promptfoo if needed:

```bash
npm install -g promptfoo
```

Set your token:

```bash
export GITHUB_TOKEN=your_github_token
```

| Paste your copied token in place of `your_github_token`

---

## Lab Scenario

Your team wants to verify that a model consistently generates a Python function that reverses a string, using slicing rather than some other approach — before you decide whether that's the pattern you want your team standardizing on.

Instead of manually reviewing every response, you'll automate the validation using Promptfoo.

---

## Step 1: Create the Project

```text
copilot-eval-lab/
│
├── promptfooconfig.yaml
└── prompts.txt
```

---

## Step 2: Create the Prompt

Open `prompts.txt` and add:

```text
Write a Python function named reverse_string that accepts a string and returns the reversed string.
```

---

## Step 3: Configure Promptfoo

Create `promptfooconfig.yaml`:

```yaml
description: Code Generation Evaluation via GitHub Models

prompts:
  - file://prompts.txt

providers:
  - id: github:openai/gpt-5-mini

tests:
  - vars: {}

    assert:
      - type: contains
        value: "def reverse_string"

      - type: contains
        value: "[::-1]"
```

### What are we testing?

Promptfoo will verify that the generated code:

- Defines a function named `reverse_string`
- Uses Python slicing (`[::-1]`) to reverse the string

---

## Step 4: Run the Evaluation

```bash
promptfoo eval
```

Example output:

```text
Running 1 test...

✓ Passed

Prompt:
Write a Python function named reverse_string...

Assertions

✓ contains "def reverse_string"

✓ contains "[::-1]"
```

---

## Step 5: Understanding Pass and Fail

### Example 1 — PASS

```python
def reverse_string(text):
    return text[::-1]
```

Function name is correct, and it uses slicing. **Result: PASS**

### Example 2 — FAIL

```python
print("Hello")
```

The generated code doesn't contain the required function at all. **Result: FAIL**

### Example 3 — FAIL

```python
def reverse_string(text):
    return reversed(text)
```

The function works and is arguably just as readable, but the assertion specifically expected `[::-1]`. Since that exact text is missing, the test fails — even though the code isn't "wrong." This is worth discussing: an assertion this strict tests for one specific implementation, not just correctness. If you want to allow either approach, you'd loosen the assertion (e.g., check only for the function name and a correct behavioral test, not a specific line of code).

---

## Step 6: Interpreting the Results

| Assertion | Expected | Result |
|---|---|---|
| Function definition | `def reverse_string` | ✅ Pass |
| Uses slicing | `[::-1]` | ✅ Pass |
| Missing function | No | ❌ Fail |
| Different implementation | No | ❌ Fail |

---

## Expected Output

```python
def reverse_string(text):
    return text[::-1]
```

---

## Evaluating Actual Copilot Output (Optional)

Since Copilot itself can't be called as a Promptfoo provider, if you specifically want to evaluate what Copilot generates in your editor (not a stand-in model), you have two practical options:

1. **Manual capture:** run the prompt in Copilot Chat yourself, paste the result into a file, and use Promptfoo's `file://` provider or a static test fixture to assert against that saved output. This checks a snapshot, not live generation.
2. **Promptfoo's `github-copilot-cli` community providers or custom script providers:** some community-maintained custom providers shell out to Copilot CLI where available. These aren't official Promptfoo providers and may change — check Promptfoo's provider list for current status before relying on one in a real pipeline.

Either way, the assertions and pass/fail logic from this lab (Steps 3–6) work the same regardless of where the code came from — the evaluation layer doesn't care whether the source was Copilot, GitHub Models, or a human.

---

## Lab Summary

In this lab, you:

- Created a code-generation prompt
- Configured Promptfoo with a real, working provider (GitHub Models)
- Defined pass/fail assertions
- Ran the evaluation using `promptfoo eval`
- Learned how to interpret the results — including a case where "different but correct" code still fails a too-strict assertion

This demonstrates the basic concept of **Evaluation-Driven Development (EDD)**: AI-generated code is validated automatically against predefined criteria instead of relying solely on manual review.

---

## Key Takeaways

- Promptfoo automates evaluation of AI-generated outputs — but it queries real providers, not GitHub Copilot's editor-integrated engine directly
- Assertions define what makes an output successful, and an assertion that's too strict (matching exact syntax) can fail correct code
- Evaluations help ensure consistent code quality, but the assertion itself needs review, not just the output being tested
- Automated testing builds confidence — as long as you know exactly what your assertions are and aren't checking

---

**End of Lab**
