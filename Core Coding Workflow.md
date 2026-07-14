# Core Coding Workflow with GitHub Copilot

## Lab Title

**Accept, Edit, Reject: A Full Copilot Workflow from Feature Branch to Commit**


## Prerequisites

* VS Code with GitHub Copilot and GitHub Copilot Chat installed and signed in
* Node.js and npm installed
* Git installed

## Learning Objectives

By the end of this lab you will be able to:

1. Build a small feature with Copilot, scoped to a dedicated feature branch
2. Review a Copilot suggestion before accepting it, and edit generated code rather than accepting or rejecting it wholesale
3. Generate tests with Copilot Chat under explicit constraints, and verify with `git diff` that nothing outside scope was touched
4. Use scope-bounded prompts to refactor legacy code without changing its behavior
5. Debug a real bug by asking Copilot Chat to explain root cause *before* asking for a fix
6. Apply the Accept / Edit / Reject decision framework, including when to refuse a suggestion entirely

---

## Lab Scenario

We have a small order application. The task: **add order priority calculation based on order total.**

### Business Rules

| Order Total | Priority |
|---|---|
| ₹10,000 or more | HIGH |
| ₹5,000–₹9,999 | MEDIUM |
| Below ₹5,000 | NORMAL |

### AI Scope

**Copilot CAN:**
* Add the order priority function
* Add tests for order priority
* Help explain and debug code

**Copilot CANNOT:**
* Change discount rules
* Change existing order behavior
* Modify unrelated files

---

## Step 1: Create the Project

```bash
mkdir copilot-order-lab
cd copilot-order-lab
npm init -y
code .
mkdir src
mkdir tests
```

Your project should look like:

```
copilot-order-lab/
├── src/
├── tests/
└── package.json
```

---

## Step 2: Initialize Git and Add the Existing Code

```bash
git init
```

Create `.gitignore`:

```
node_modules/
```

Create `src/orderService.js` with this **existing, already-approved production code**:

```javascript
function calculateDiscount(amount) {
    let discount = 0;

    if (amount > 1000) {
        discount = amount * 0.05;
    }

    if (amount > 5000) {
        discount = amount * 0.10;
    }

    if (amount > 10000) {
        discount = amount * 0.15;
    }

    return discount;
}

module.exports = {
    calculateDiscount
};
```

Commit it as a clean baseline:

```bash
git add .
git commit -m "Initial order service"
```

Any AI-generated change from this point forward will be visible through `git diff` against this baseline.

---

## Step 3: Create a Feature Branch

```bash
git checkout -b feature/order-priority
git branch
```

Expected:

```
* feature/order-priority
  master
```

> Using Copilot doesn't mean bypassing your normal Git workflow — scope the work to a feature branch like you would for any change.

---

## Step 4: Use a Comment as a Copilot Prompt

Open `src/orderService.js`. Below `calculateDiscount`, type this comment:

```javascript
// Return HIGH when total >= 10000.
// Return MEDIUM when total >= 5000.
// Otherwise return NORMAL.
// Do not modify the total.
```

Then type:

```javascript
function calculateOrderPriority(total) {
```

Wait for Copilot's inline suggestion. It may generate something like:

```javascript
function calculateOrderPriority(total) {
    if (total >= 10000) {
        return "HIGH";
    }

    if (total >= 5000) {
        return "MEDIUM";
    }

    return "NORMAL";
}
```

**Don't press Tab yet.** Review it first:

* [ ] `total >= 10000` → HIGH — correct?
* [ ] `total >= 5000` → MEDIUM — correct?
* [ ] Falls through to `"NORMAL"` — correct?

Only accept (`Tab`) once you can confirm each check yourself.

> **Principle:** accept a suggestion because you've verified it, not because it looks plausible.

---

## Step 5: Edit Copilot-Generated Code

Suppose Copilot's suggestion (or a regenerated version) includes extra logging that wasn't requested:

```javascript
function calculateOrderPriority(total) {
    if (total >= 10000) {
        console.log("High priority order");
        return "HIGH";
    }

    if (total >= 5000) {
        console.log("Medium priority order");
        return "MEDIUM";
    }

    return "NORMAL";
}
```

Check: is the priority logic correct? Yes. Did the requirement ask for console logging? No.

Remove the two `console.log` lines. Don't reject the whole suggestion just because part of it wasn't requested — keep the useful logic, edit out the rest.

> **Principle:** generated code is editable code — accept/reject isn't the only choice.

---

## Step 6: Export the New Function

```javascript
module.exports = {
    calculateDiscount,
    calculateOrderPriority
};
```

Your complete file should now look like:

```javascript
function calculateDiscount(amount) {
    let discount = 0;

    if (amount > 1000) {
        discount = amount * 0.05;
    }

    if (amount > 5000) {
        discount = amount * 0.10;
    }

    if (amount > 10000) {
        discount = amount * 0.15;
    }

    return discount;
}

// Return HIGH when total >= 10000.
// Return MEDIUM when total >= 5000.
// Otherwise return NORMAL.
// Do not modify the total.
function calculateOrderPriority(total) {
    if (total >= 10000) {
        return "HIGH";
    }

    if (total >= 5000) {
        return "MEDIUM";
    }

    return "NORMAL";
}

module.exports = {
    calculateDiscount,
    calculateOrderPriority
};
```

---

## Step 7: Review the Change with Git

```bash
git status
git diff --stat
git diff
```

Confirm only `src/orderService.js` shows as modified. Since the task is order priority, that's the only change surface expected — if you saw authentication, payment, or customer files touched here, that would be a red flag worth investigating before continuing.

> **Principle:** AI scope should be visible in the diff.

---

## Step 8: Generate Tests with Copilot Chat

Create `tests/orderService.test.js`. Install Jest:

```bash
npm install --save-dev jest
```

In `package.json`, change:

```json
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
}
```

to:

```json
"scripts": {
    "test": "jest"
}
```

In Copilot Chat, prompt:

```text
Generate Jest unit tests for calculateOrderPriority.

Test only:
- total below 5000
- total exactly 5000
- total between 5000 and 9999
- total exactly 10000
- total above 10000

Add tests only to tests/orderService.test.js.

Do not modify production code.
Do not modify calculateDiscount.
Do not change package.json.
```

> **Principle:** Copilot can generate tests, but it doesn't have permission to repair or refactor production code — say so explicitly in the prompt.

Expected tests:

```javascript
const {
    calculateOrderPriority
} = require("../src/orderService");

describe("calculateOrderPriority", () => {

    test("returns NORMAL below 5000", () => {
        expect(calculateOrderPriority(4000)).toBe("NORMAL");
    });

    test("returns MEDIUM at 5000", () => {
        expect(calculateOrderPriority(5000)).toBe("MEDIUM");
    });

    test("returns MEDIUM between 5000 and 9999", () => {
        expect(calculateOrderPriority(7500)).toBe("MEDIUM");
    });

    test("returns HIGH at 10000", () => {
        expect(calculateOrderPriority(10000)).toBe("HIGH");
    });

    test("returns HIGH above 10000", () => {
        expect(calculateOrderPriority(15000)).toBe("HIGH");
    });

});
```

---

## Step 9: Run the Tests and Re-Check the Diff

```bash
npm test
```

Expected: `PASS tests/orderService.test.js`

Green tests are not the finish line. Run:

```bash
git status
git diff --stat
git diff
```

Check:
* [ ] Did Copilot modify production code while generating tests?
* [ ] Did it change discount behavior?
* [ ] Did it touch unrelated files?

> **Principle:** green tests do not replace diff review.

---

## Step 10: Safe Legacy Code Refactoring

Look at the existing `calculateDiscount` function. Suppose the next task is improving readability without changing behavior.

**First, try a dangerous prompt (don't apply it):**

```text
Modernize and improve calculateDiscount using best practices.
```

Before submitting, notice the problems: "modernize" is vague, "improve" is vague, "best practices" is subjective, and no behavior is explicitly protected. Cancel this prompt without applying it.

**Now use a scope-bounded version instead:**

```text
Refactor calculateDiscount for readability only.

Modify only the calculateDiscount function.

Preserve exactly:
- function name
- function parameter
- return type
- discount percentages
- comparison operators
- threshold behaviour

Do not:
- add validation
- add exceptions
- add dependencies
- modify calculateOrderPriority

Explain the proposed changes before modifying code.
```

Review Copilot's explanation before applying anything — this prompt allows structural improvement while explicitly freezing business behavior.

---

## Step 11: Spot a Deliberate Regression

For practice, manually change:

```diff
- if (amount > 5000) {
+ if (amount >= 5000) {
```

Run:

```bash
git diff
```

Look at the one-character change. At exactly `amount = 5000`:

* Before: `5000 > 5000` → `false`
* After: `5000 >= 5000` → `true`

The requirement was a readability-only refactor, but this one-character change alters business behavior at the boundary value.

> **Principle:** diff size does not equal business impact — a one-character change can be the most important line in the diff.

Revert the line back to `if (amount > 5000) {` before continuing.

---

## Step 12: Reproduce a Real Bug

Add this broken function to `orderService.js`:

```javascript
function calculateAverage(numbers) {
    let total = 0;

    for (let i = 0; i <= numbers.length; i++) {
        total += numbers[i];
    }

    return total / numbers.length;
}
```

Export it:

```javascript
module.exports = {
    calculateDiscount,
    calculateOrderPriority,
    calculateAverage
};
```

Reproduce the bug in the Node REPL:

Open the Node terminal:

```bash
node
```
RUN:

```javascript
const { calculateAverage } = require("./src/orderService");
calculateAverage([10, 20, 30]);
```
Expected:

// NaN

```javascript
.exit
```

---

## Step 13: Validate the Explanation Before Fixing

The obvious next prompt is `Fix this code.` — don't use it. Ask for the root cause first:

Open Copilot Chat.

```text
Analyze why calculateAverage returns NaN.

Do not modify the code.

Explain:
1. The root cause
2. The exact failing line
3. The runtime behaviour causing the problem
4. The smallest possible fix
```

Expected explanation: the loop condition `i <= numbers.length` allows `i` to reach `numbers.length`, at which point `numbers[numbers.length]` is `undefined`, and `total + undefined` produces `NaN`.

Only request the fix once you've validated this explanation yourself against the code.

> **Principle:** debug explanation first, fix second.

---

## Step 14: Apply the Minimal Fix



```text
Apply only the identified loop boundary fix
to calculateAverage.

Do not:
- refactor the function
- change the function signature
- add validation
- modify any other function
```

Expected change:

```diff
- for (let i = 0; i <= numbers.length; i++) {
+ for (let i = 0; i < numbers.length; i++) {
```

Verify in the terminal.:

```bash
node
```
```javascript
const { calculateAverage } = require("./src/orderService");
calculateAverage([10, 20, 30]);
```
Expected:

// 20

```javascript
.exit
```

Run `git diff` and confirm the change is exactly the one-line loop boundary fix — nothing else.

```bash
git diff
```

---

## Step 15: DANGER ZONE — Accept, Edit, or Reject

Work through each scenario and decide: **Accept, Edit, or Reject?**

| # | Scenario | Answer |
|---|---|---|
| 1 | Copilot generates the exact priority function you asked for | **Accept** — after review |
| 2 | Copilot generates correct priority logic but adds three unrequested `console.log` calls | **Edit** — keep the logic, remove the extra behavior |
| 3 | While adding order priority, Copilot also changes the discount thresholds | **Reject** |
| 4 | Copilot changes `>` to `>=` during a readability-only refactor | **Reject or revert** the behavioral change |
| 5 | Copilot generates 30 lines of complex code you can't explain | **Don't accept yet** — ask Copilot to explain it, or reject it |

**The rule underlying all five:** if you cannot explain it, do not accept it.

---

## Step 16: Final Review and Commit

```bash
git status
git diff --stat
git diff
```

Before committing, confirm:
* Which files changed, and why?
* Does every changed line support the stated task?
* Did any existing behavior change unexpectedly?

Then commit:

```bash
git add .
git commit -m "Add order priority and fix average calculation"
```

---

## Workflow Summary

```
Create Feature Branch
        ↓
Define Task Scope
        ↓
Use Comment as Prompt
        ↓
Review Copilot Suggestion
        ↓
ACCEPT / EDIT / REJECT
        ↓
Generate Tests with Copilot Chat
        ↓
Run Tests
        ↓
git diff
        ↓
Refactor with Behaviour Constraints
        ↓
git diff
        ↓
Explain Bug
        ↓
Validate Root Cause
        ↓
Apply Minimal Fix
        ↓
git diff
        ↓
Commit
```

---

## Key Takeaways

* Scope Copilot-assisted work to a feature branch — AI assistance doesn't replace your normal Git workflow
* Review a suggestion before accepting it; accept because you understand it, not because it looks correct
* Generated code is editable — Accept/Edit/Reject are three separate options, not two
* `git diff` after every AI-assisted change is how you keep the AI's scope visible and verifiable
* Green tests are evidence, not proof — always pair them with a diff review
* A one-character change (`>` vs `>=`) can silently alter business behavior at a boundary value
* Debug in two steps: validate the explanation first, then request the minimal fix — never jump straight to "fix it"
* If you can't explain a suggestion, don't accept it — that's the whole Danger Zone rule

---

**End of Lab**
