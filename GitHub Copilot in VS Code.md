# GitHub Copilot in VS Code – Inline Suggestions, Inline Chat & Comment-Driven Development

## Lab Title

**Setting Up and Using GitHub Copilot in VS Code (Inline Completions, Inline Chat, Comment-Driven Coding)**

## Target Audience

Backend Developers, Frontend Developers, Full-Stack Engineers, QA/SDETs

## Prerequisites

* VS Code installed (latest stable version)
* Active GitHub account with a Copilot license (Individual, Business, or Enterprise)
* Node.js / Python / Java runtime installed depending on the exercises chosen
* A sample repository or empty project folder to work in

---

## Learning Objectives

By the end of this lab, participants will be able to:

* Install and configure the GitHub Copilot extension in VS Code
* Understand Copilot's licensing model and how it's activated per-user
* Use **inline suggestions** (ghost text) effectively — accept, reject, cycle through alternatives
* Practice **comment-driven development** to steer Copilot's output
* Use **Copilot Inline Chat** to generate, refactor, and fix code without leaving the editor
* Distinguish inline chat from the Copilot Chat side panel
* Understand what context Copilot uses when generating suggestions

---

# LAB 1: Installing & Configuring Copilot in VS Code

## Step 1: Install the Extension

1. Open VS Code
2. Go to the Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`)
3. Search for **GitHub Copilot**
4. Install both:
   * **GitHub Copilot** (inline suggestions engine)
   * **GitHub Copilot Chat** (chat panel + inline chat)

## Step 2: Sign In & License Activation

1. Click the Copilot icon in the VS Code status bar
2. Select **Sign in to GitHub**
3. Authorize VS Code in the browser prompt
4. Confirm your license type (Individual / Business / Enterprise) is active in your GitHub account settings

## Step 3: Verify Copilot Is Active

* The Copilot icon in the status bar should appear **enabled** (not greyed out or showing a warning symbol)
* Open any code file and start typing — grey "ghost text" suggestions should appear

### Checkpoint Task

Open a blank `.js` or `.py` file and type a function name. Confirm a suggestion appears within a few seconds.

---

# LAB 2: Inline Suggestions (Ghost Text)

## How It Works

As you type, Copilot predicts the next line(s) of code and shows them as greyed-out **ghost text**. You can accept, reject, or cycle through alternative suggestions.

## Key Shortcuts

| Action | Shortcut (Win/Linux) | Shortcut (Mac) |
|---|---|---|
| Accept suggestion | `Tab` | `Tab` |
| Reject suggestion | `Esc` | `Esc` |
| Next suggestion | `Alt+]` | `Option+]` |
| Previous suggestion | `Alt+[` | `Option+[` |
| Open suggestions panel | `Ctrl+Enter` | `Cmd+Enter` |
| Trigger suggestion manually | `Alt+\` | `Option+\` |

## Hands-on Task

### Task

Write a function signature and let Copilot complete the body.

### Prompt (type this into the editor, then pause)

```python
def calculate_discount(price, customer_type):
```

### Expected Outcome

* Copilot proposes a full function body handling different `customer_type` values
* Use `Alt+]` / `Alt+[` to cycle through at least 3 alternative implementations
* Accept the version that handles an unknown `customer_type` gracefully

### Discussion Point

Ask participants: which alternative suggestion was most defensive about edge cases? This sets up the value of instructions files (covered in Lab 2 of this series).

---

# LAB 3: Comment-Driven Development

## Concept

Writing a clear, intention-revealing comment **before** code often produces better Copilot suggestions than an empty function signature, because Copilot uses the comment as explicit intent.

## Hands-on Task

### Task

Generate a utility function purely from a comment.

### Prompt

```javascript
// Function to validate an email address using regex
// Should return true/false and handle null or empty input
```

### Expected Outcome

* Copilot generates a complete, validated function directly beneath the comment
* Input validation for `null`/empty strings is included
* Function name and signature roughly match the comment's description

### Best Practices to Reinforce

* Be specific in comments (mention inputs, outputs, edge cases)
* Vague comments ("do the thing") produce vague/incorrect code
* Comments act as lightweight prompts — treat them with the same care as a chat prompt

---

# LAB 4: Copilot Inline Chat

## Concept

Inline Chat (`Ctrl+I` / `Cmd+I`) lets you have a conversational exchange **directly inside the editor**, scoped to the selected code or cursor location — without switching to the side panel.

## Hands-on Task 1: Refactor Existing Code

1. Select a block of code (e.g., a function with nested `if/else` statements)
2. Press `Ctrl+I` / `Cmd+I`
3. Prompt:

```text
Refactor this function to reduce nesting and improve readability
```

### Expected Outcome

* Copilot proposes a diff-style refactor inline
* Review and accept/reject the change with the inline action buttons

## Hands-on Task 2: Fix a Bug

1. Introduce a small bug (e.g., off-by-one error in a loop)
2. Select the buggy function
3. Open Inline Chat and prompt:

```text
Fix the bug in this loop and explain what was wrong
```

### Expected Outcome

* Copilot identifies and fixes the bug
* A short explanation is shown before the fix is applied

## Hands-on Task 3: Generate Tests Inline

1. Select a pure function (e.g., the `calculate_discount` function from Lab 2)
2. Open Inline Chat and prompt:

```text
Generate unit tests for this function covering edge cases
```

### Expected Outcome

* Tests are generated in a new block or file, covering normal and edge cases

---

# LAB 5: Copilot Chat Panel — Slash Commands, Chat Participants & Variables

## Concept

The Chat side panel (`Ctrl+Alt+I` / `Cmd+Ctrl+I`) is better suited for longer conversations, multi-file questions, or exploratory tasks — as opposed to inline chat's scoped, single-location edits.

Three building blocks make Chat panel prompts precise:

* **Slash commands** (`/explain`, `/fix`, ...) — tell Copilot *what kind of task* to perform
* **Chat variables** (`#file`, `#selection`, `#codebase`, ...) — tell Copilot *what to look at*
* **Chat participants** (`@workspace`, `@vscode`, `@terminal`, ...) — tell Copilot *which specialist* to route the question to

Combining all three (e.g., `@workspace /fix #file:orderService.js`) is what produces the most accurate results — this lab practices each in isolation first, then combined.

## 5.1 — Slash Commands

| Command | Purpose |
|---|---|
| `/explain` | Explain the selected code or active file |
| `/fix` | Suggest a fix for a compile error, bug, or problem |
| `/tests` | Generate unit tests for the selected code |
| `/doc` | Add documentation/comments to the selected code |
| `/new` | Scaffold a new project or file structure |
| `/fixTestFailure` | Analyze a failing test and propose a fix |
| `/optimize` | Suggest performance improvements for the selection |

### Hands-on Task A: Run Each Command

Select a moderately complex function (10+ lines, at least one loop or conditional) and run, one at a time, in the Chat panel:

```text
/explain
```
```text
/tests
```
```text
/doc
```
```text
/optimize
```

For each, capture in a shared doc:
* What the response contained
* Whether it referenced code outside the selection
* One thing it got right and one thing you'd correct

### Discussion Point

Compare the `/tests` and `/doc` outputs here against the same requests made via **Inline Chat** in Lab 4. Which surface gave more detailed, multi-part answers? Which was faster to apply directly into the file?

---

## 5.2 — Chat Variables: Controlling What Copilot Sees

| Variable | Purpose |
|---|---|
| `#file:<name>` | Pull in a specific file as context |
| `#selection` | Reference the currently selected code |
| `#codebase` | Let Copilot search the whole indexed workspace for relevant context |
| `#editor` | Reference the currently active editor's full content |

### Hands-on Task B: Scope a Question with `#file`

Open two related files (e.g., a controller and its service class). In the Chat panel, without selecting any code, ask:

```text
#file:orderController.js #file:orderService.js
Explain how these two files interact, and flag any inconsistency
in error handling between them.
```

### Expected Outcome

* The response references logic from **both** named files specifically, not generic guesses
* Compare this to asking the same question with no `#file` references — note how much vaguer the unscoped answer is

---

## 5.3 — Chat Participants: `@workspace`, `@vscode`, `@terminal`

`@workspace` is the most important participant for day-to-day development — it lets Copilot search across your **entire open workspace/repo**, not just open tabs, to answer questions or make changes.

| Participant | Purpose |
|---|---|
| `@workspace` | Answer questions using the whole repository as context |
| `@vscode` | Answer questions about VS Code itself (settings, commands, extensions) |
| `@terminal` | Answer questions about terminal commands/output |

### Hands-on Task C: `@workspace` for Codebase-Wide Questions

With no files manually opened for context, ask in the Chat panel:

```text
@workspace Where in this repository is the discount logic implemented,
and which other modules call it?
```

### Expected Outcome

* Copilot searches the indexed workspace and names actual file paths/functions
* Compare accuracy against a plain `/explain` or unscoped question with the same intent

### Hands-on Task D: `@workspace` to Make a Cross-File Change

```text
@workspace /fix There's a bug where discount is applied twice for
premium customers. Find where this happens and propose a fix.
```

### Expected Outcome

* Copilot locates the relevant file(s) itself (rather than requiring you to select code first)
* Proposed fix references the actual call sites it found

### Hands-on Task E: `@terminal` for Command Help

Open the integrated terminal, run a command that produces an error (e.g., a failing `npm test` or `pytest` run), then in Chat ask:

```text
@terminal Explain this error and suggest the command to fix it
```

### Expected Outcome

Copilot reads the terminal's recent output and gives a targeted explanation tied to the actual error text, not a generic answer.

---

## 5.4 — Combining Commands, Variables & Participants

### Hands-on Task F: Full Combination

```text
@workspace /tests #file:feeCalculator.js
Generate tests for edge cases only — assume happy-path tests already exist.
```

### Expected Outcome

* Participants see how stacking a participant + command + variable narrows and sharpens the result compared to any single element used alone (Task A vs. Task F)

### Wrap-up Comparison Table

Have each participant fill this in after completing 5.1–5.4:

| Approach | Precision (1-5) | Time to Useful Answer | Notes |
|---|---|---|---|
| `/explain` alone | | | |
| `#file` + question | | | |
| `@workspace` + question | | | |
| `@workspace` + `/fix` + `#file` | | | |

---

# LAB 6: Understanding Copilot's Context Window

## Concept

Copilot doesn't just look at the current line — it considers, in increasing order of scope:

* The current file's surrounding code (near the cursor)
* Other **open tabs** in the editor
* Recently edited files
* Explicit references in Copilot Chat: `#file`, `#selection`, `#codebase`
* The indexed workspace, when a `@workspace` participant is used

This lab runs three scenarios, each isolating **one** context source at a time, so participants can see its individual effect rather than a blended one.

## Scenario 1: Inline Suggestions — Open Tabs as Context

### Hands-on Task

1. Close all files except a blank one. Ask Copilot (via inline suggestion, not chat) to generate a function that uses a custom class from your project — observe the result (likely generic or incorrect, since it can't see the class definition)
2. Open the file containing that custom class as a **second tab** (don't select or scroll to any code in it, just have it open)
3. Retry the same inline completion and observe the improvement

### Expected Outcome

Participants directly observe that **having relevant files open** materially improves inline suggestion accuracy, even without explicitly referencing the file.

---

## Scenario 2: Chat Panel — Manual `#file` vs. Automatic `@workspace`

### Hands-on Task

Pick a question that requires knowledge spread across 2–3 files (e.g., "How is a discount applied end-to-end, from API request to database write?").

1. **No context**: Ask the question in Chat with no files open and no `#file`/`@workspace`. Record the answer.
2. **Manual context**: Open the 2–3 relevant files as tabs and add them explicitly with `#file:name` in the prompt. Ask the same question. Record the answer.
3. **Automatic context**: Close the tabs, and instead prefix the question with `@workspace`. Ask the same question again. Record the answer.

### Expected Outcome

A three-way comparison table, filled in live:

| Method | Files referenced correctly? | Missed anything? | Time/effort to set up |
|---|---|---|---|
| No context | | | |
| `#file` (manual) | | | |
| `@workspace` (automatic) | | | |

### Discussion Point

`#file` gives precise, deliberate control (good when you know exactly what's relevant); `@workspace` trades some precision for convenience by searching the repo itself (good for exploratory questions). Ask participants: for a large, unfamiliar codebase, which would they reach for first?

---

## Scenario 3: Context Limits — When More Isn't Better

### Hands-on Task

1. In Chat, reference a very large file (500+ lines) with `#file` alongside a narrow question that only concerns a small part of it (e.g., "What does the `formatCurrency` helper at the bottom of this file do?")
2. Compare the answer's accuracy/focus to selecting just that function and asking `/explain` on the **selection** alone

### Expected Outcome

Participants see that dumping an entire large file into context isn't always better than a precise, scoped selection — Copilot can lose focus or summarize instead of answering precisely when given too much irrelevant surrounding code.

### Discussion Point

This motivates a practical habit: **scope context as narrowly as the question allows** — use `#selection` or a targeted `#file` first, and reach for `@workspace` only when the answer genuinely requires searching across the repo.

---

## Key Takeaways

* Copilot in VS Code offers three complementary modes: **inline suggestions**, **inline chat**, and the **chat panel** — each suited to different tasks
* Comment-driven development is a lightweight but powerful way to guide Copilot's output
* Inline Chat is best for quick, scoped edits; the Chat panel is best for exploration and multi-step reasoning
* Slash commands (`/explain`, `/fix`, `/tests`, `/doc`, `/optimize`) tell Copilot *what task* to do; variables (`#file`, `#selection`) tell it *what to look at*; participants (`@workspace`, `@terminal`, `@vscode`) tell it *where to search or which specialist to use* — combining all three gives the sharpest results
* `@workspace` trades precision for convenience by searching the whole repo automatically; `#file`/`#selection` give deliberate, narrow control — neither is strictly better, they suit different situations
* More context isn't always better — overly broad context (e.g., a huge file via `#file`) can dilute a precise answer; scope context as narrowly as the question allows
* Copilot's suggestion quality is directly tied to what context (open files, comments, selections, workspace index) it can see
* This context awareness is the foundation for why a `copilot-instructions.md` file (covered in the companion lab) has such a strong effect on output consistency

---

**End of Lab**
