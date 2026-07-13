# GitHub Copilot Agent Mode — Build a Number Guessing Game

## Lab Title

**Building and Iterating on an Application with GitHub Copilot Agent Mode**

## Target Audience

Backend Developers, Frontend Developers, Full-Stack Engineers, QA/SDETs

## Estimated Duration

* **Core lab (Tasks 1–6):** ~45–60 minutes
* **Extension tasks (7–11):** ~45–60 minutes
* **Challenge exercise:** open-ended (30+ minutes), optional / take-home

---

## Prerequisites

* Visual Studio Code (latest stable version)
* Active GitHub Copilot subscription (Individual/Business/Enterprise) with Agent Mode entitlement
* GitHub Copilot Chat extension installed
* A Live Server extension (or equivalent) to preview `index.html`
* Familiarity with basic HTML/CSS/JS is helpful but not required — the agent generates the code

---

## Learning Objectives

By the end of this lab, participants will be able to:

1. Launch and verify **Agent Mode** in Copilot Chat
2. Use Agent Mode to generate a **complete, multi-file application** from a single natural-language prompt
3. Review, accept, or reject agent-proposed file changes using the **working set / diff review** workflow
4. Modify application requirements iteratively using natural language
5. Use the agent to **debug**, **refactor**, and **explain** existing code
6. Distinguish when Agent Mode is the right tool versus inline suggestions or Inline/Chat panel usage (covered in the companion VS Code Integration lab)

---

# Scenario

Build a browser-based Number Guessing Game where:

* The system generates a random number between 1 and 100
* The player enters guesses
* The application provides hints: **Too High**, **Too Low**, **Correct Guess**
* The application tracks the number of attempts
* The player can restart the game

---

# Task 1: Create the Project Folder

Create a folder named:

```text
NumberGuessGame
```

Open the folder in VS Code (`File > Open Folder`). Starting from an **empty** folder is intentional — it lets you observe the agent creating a project from nothing.

---

# Task 2: Launch and Verify Agent Mode

Copilot Chat offers three modes, selectable from the same dropdown:

| Mode | Purpose |
|---|---|
| **Ask** | Question-and-answer only — no file edits, good for explanations and exploration |
| **Plan** | Produces a step-by-step implementation plan for review *before* any code is written — no files are edited in this mode either |
| **Agent** | Autonomously edits/creates files, runs terminal commands where needed, and iterates until the task is complete |

This lab uses **Agent** mode throughout, since the goal is to have Copilot actually generate and modify files, not just describe what it would do.

1. Open Copilot Chat (`Ctrl+Alt+I` / `Cmd+Ctrl+I`)
2. In the mode dropdown at the top/bottom of the Chat panel, select **Agent**
3. Confirm the agent indicator/icon is visible in the chat input area
4. Note the **model picker** — Agent Mode may let you choose between available models; leave the default selected unless you specifies otherwise

### Checkpoint

Before moving on, confirm you can see:
* The mode is set to **Agent** (not "Ask" or "Plan")
* An empty **working set** panel or file-change tracker is visible — this is where the agent will list files it creates or modifies

> If you don't see an Agent option, check: Copilot Chat extension is up to date, your subscription tier includes Agent Mode, and Agent Mode is enabled in VS Code settings (`github.copilot.chat.agent.enabled`).

---

# Task 3: Generate the Application

Provide the following prompt:

```text
Create a complete browser-based Number Guessing Game.

Requirements:
- Use HTML, CSS, and JavaScript.
- Generate a random number between 1 and 100.
- Allow the user to enter guesses.
- Display feedback if the guess is too high or too low.
- Show the number of attempts.
- Include a restart button.
- Use modern responsive styling.
- Create all required files.
```

## Expected Outcome

Copilot should generate:

```text
NumberGuessGame/
├── index.html
├── style.css
└── script.js
```

## Reviewing Agent Changes (Important)

Agent Mode doesn't write files silently — it proposes them in a **working set** with per-file **Keep** / **Undo** controls, plus a **Keep All** / **Undo All** option.

1. Open each proposed file from the working set and skim the diff
2. Confirm `script.js` actually generates a number in the 1–100 range (not 0–99 — this matters for Task 9 later)
3. Click **Keep All** once satisfied

###  Checklist

- [ ] All 3 files created
- [ ] `index.html` links both `style.css` and `script.js`
- [ ] No inline `<script>`/`<style>` left over (agent used separate files, as requested)

---

# Task 4: Run the Application

1. Open `index.html`
2. Right-click → **Open with Live Server** (or your preferred local server)

### Verification Checklist

- [ ] Game loads without console errors (open DevTools → Console to confirm)
- [ ] Input box is displayed
- [ ] Guess button submits and returns "too high"/"too low"/"correct" feedback
- [ ] Attempt counter increments correctly
- [ ] Restart button resets the number, attempts, and input field

---

# Task 5: Ask the Agent to Explain the Code

Prompt:

```text
Explain how the game logic works in script.js.
```

Observe how Copilot explains:

* Random number generation
* Event handling (button click / Enter key)
* Attempt tracking
* Input validation

### Discussion Point

This is a good moment to compare: would `/explain` in the regular Chat panel (non-agent) have given a similar answer? Agent Mode's explanation should be grounded in the *actual generated file*, not a generic description — verify the explanation matches your real `script.js` line by line.

---

# Task 6: Improve the User Interface

Prompt:

```text
Enhance the user interface.

Requirements:
- Add gradient background.
- Add animations.
- Improve button styling.
- Improve mobile responsiveness.
- Use modern card-based design.
```

Review the diff in the working set, then accept.

Run the application again and confirm the game still functions (styling changes sometimes break layout or event bindings — always re-test after accepting).

---

## ✅ Core Lab Checkpoint

At this point you have a working, styled number-guessing game generated end-to-end by Agent Mode. Everything below extends it with iterative, multi-turn prompting — the part of Agent Mode that most resembles real feature development.

---

# Task 7: Add Difficulty Levels

Prompt:

```text
Add difficulty levels:

Easy: 1-50
Medium: 1-100
Hard: 1-500

Allow the player to select a difficulty before starting the game.
Update the game logic accordingly.
```

Review and accept the changes.

### Verification

- [ ] Difficulty selector appears before the game starts
- [ ] The random number range actually changes per difficulty (test all three)
- [ ] Restart respects the currently selected difficulty (or returns to selection — decide as a team and note the behavior)

---

# Task 8: Add Score Tracking

Prompt:

```text
Add a scoring system.

Requirements:
- Start with 100 points.
- Deduct 5 points for every incorrect guess.
- Display the current score.
- Show final score when the user wins.
```

### Verification

- [ ] Score starts at 100 and decreases by 5 per wrong guess
- [ ] Score is visible during play, not just at the end
- [ ] Check the edge case: does score go negative with enough wrong guesses? If so, ask the agent to clamp it at 0 as a follow-up prompt:

```text
Prevent the score from going below 0.
```

This follow-up is a good demonstration of **iterative refinement** — you don't need to redo the whole prompt, just describe the delta.

---

# Task 9: Debug Using the Agent

## Introduce the Bug

Manually edit `script.js` and change the target-number generation line to:

```javascript
let targetNumber = Math.floor(Math.random() * 100);
```

This produces integers from **0 to 99** — the value 100 can never be the target, and 0 is an invalid target the player can never legally guess (if your input validation restricts guesses to 1–100).

## Prompt

```text
The target number generation seems off — the maximum number (100)
is never being selected as the target. Find and fix the bug.
```

## Expected Agent Behavior

* Locates the correct line in `script.js` (not just any random-number-looking code)
* Explains the root cause: `Math.random()` returns `[0, 1)`, so `Math.floor(Math.random() * 100)` yields `0–99`, not `1–100`
* Proposes the fix, typically: `Math.floor(Math.random() * 100) + 1`
* You **Keep** the fix and re-test: play several rounds and confirm both boundary values (1 and 100) are reachable — this may take several attempts since it's random; alternatively, temporarily log `targetNumber` to the console to verify the range directly

### Discussion Point

Ask participants: did the agent only patch the line, or did it also check other places in the code that might depend on the old (0–99) range (e.g., difficulty logic from Task 7)? This tests whether the agent reasons about ripple effects, not just the literal bug location.

---

# Task 10: Add a Leaderboard

Prompt:

```text
Add a local leaderboard.

Requirements:
- Store top 5 scores.
- Use browser localStorage.
- Display leaderboard on the page.
- Sort scores in descending order.
```

Review generated code — pay attention to:
* Does it read/write `localStorage` with a namespaced key (e.g., `numberGuessGame_leaderboard`) rather than a generic one like `scores`?
* Does it correctly cap the list at 5 entries and sort descending?

### Verification

- [ ] Win the game 6+ times with different scores and confirm only the top 5 persist
- [ ] Refresh the page and confirm the leaderboard survives (proves `localStorage`, not just in-memory state)

---

# Task 11: Refactor the Application

Prompt:

```text
Refactor the JavaScript code.

Requirements:
- Improve readability.
- Separate concerns into functions.
- Add comments.
- Follow JavaScript best practices.
```

Review the suggested improvements in the diff view before accepting.

### Verification

- [ ] Application behavior is unchanged after refactor (re-run the full verification checklist from Task 4)
- [ ] Functions are more clearly separated by responsibility (e.g., `generateTarget()`, `handleGuess()`, `updateScore()`, `renderLeaderboard()`)

> This task is also a good check on regressions: refactors are exactly the kind of change where agents can silently break working functionality. Never skip re-testing after a refactor prompt.

---

# Challenge Exercise (Optional)

Use Agent Mode to implement:

1. Dark mode toggle
2. Sound effects
3. Countdown timer
4. High score persistence (if not already covered by Task 10)
5. Multiple visual themes

Suggested Prompt:

```text
Enhance the game with advanced features including:
- Dark mode toggle
- Sound effects
- Countdown timer
- Theme selection
- Persistent high scores

Update all necessary files.
```

### Suggested Approach

Rather than sending this as one giant prompt, try splitting it into **one feature per prompt** and compare the result quality/stability against the single combined prompt. This directly demonstrates a key Agent Mode skill: scoping requests appropriately.

---


# Key Takeaways

* GitHub Copilot Agent Mode can generate a complete, multi-file application from a single natural-language prompt
* Agent Mode can create and modify multiple files simultaneously, and reasons across files during debugging and refactoring
* Natural language prompts can drive an entire iterative development workflow — from initial build, to feature additions, to bug fixes
* Smaller, sequential prompts often produce more reliable results than one large combined prompt
* The working set's **Keep/Undo** review step exists specifically because human review remains essential — always re-test functionality after accepting agent changes, especially after refactors

---

END
