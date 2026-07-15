# GitHub Copilot Customization Lab — Skills, Custom Agents & Hooks


**Building Reusable Skills, Custom Agents, and Deterministic Hooks**

## Prerequisites

* VS Code with GitHub Copilot and GitHub Copilot Chat installed and signed in
* A Git repository
* `jq` installed (used by the hook scripts) — `jq --version` to check
* Comfortable reading/writing a short bash script

## Learning Objectives

By the end of this lab you will be able to:

1. Write a `SKILL.md` file with the correct frontmatter and structure, and confirm Copilot discovers and loads it
2. Write a custom agent (`.agent.md`) with a restricted toolset and explicit boundaries
3. Write a hook that deterministically blocks a dangerous action, independent of what any agent or prompt decides
4. Explain how skills, agents, and hooks are different layers — one answering "how," one answering "who," one answering "what must always happen"

---

## The Three Primitives at a Glance

| Primitive | Answers | Lifespan |
|---|---|---|
| **Skills** | "What's the exact procedure for this kind of task?" | Loaded only when relevant |
| **Custom agents** | "Who is doing the work, with what tools and boundaries?" | Active only when that agent is selected |
| **Hooks** | "What must always happen — or never happen — regardless of what the agent decides?" | Fires automatically on matching events, every session |

---

# Section 1 — Skills

A skill is a folder of on-demand knowledge Copilot loads only when a task matches its `description` — not on every request. Skills are an open, portable spec — the same `SKILL.md` format works across Copilot, the Copilot CLI, VS Code, and other compatible agents.

### Scope & Location

| Scope | Location |
|---|---|
| Project-specific (shared with team, committed to repo) | `.github/skills/` |
| Personal (used across all your projects) | `~/.copilot/skills/` |

## Step 1: Create the Skill Folder and File

Folder name should be lowercase, hyphenated, and descriptive:

```
.github/skills/incident-triage/SKILL.md
```

The two frontmatter fields are both required: `name` (must match the folder name exactly) and `description` (this is what Copilot matches against to decide *when* to load the skill — put your trigger conditions here, not in a separate field).

```yaml
---
name: incident-triage
description: 'Triage production incidents and failed deployments. Use when: a pipeline fails, an alert fires, or someone needs a first response / status update for stakeholders.'
---
# Incident Triage

## When to use this
- A CI/CD pipeline failed in `prod`
- A pager/alert fired
- Someone needs a stakeholder-facing status update

## Procedure
1. Confirm the affected service, environment, and blast radius.
2. Pull the last 3 deploys for the affected service and check timestamps
   against the alert firing time.
3. Run `check-logs.sh <service-name>` to pull the last 200 error-level logs.
4. Classify severity using `postmortem-template.md`'s severity matrix.
5. Draft a status update using this format:
   - **What's affected:**
   - **Customer impact:**
   - **Current status:**
   - **Next update by:**
6. If severity is SEV-1 or SEV-2, recommend opening a postmortem doc
   using `postmortem-template.md`.

## Resources in this folder
- `check-logs.sh` — pulls recent error logs for a given service
- `postmortem-template.md` — standard postmortem doc structure and severity matrix
```

## Step 2: Add the Supporting Files

```
.github/skills/incident-triage/
├── SKILL.md
├── postmortem-template.md
└── check-logs.sh
```

A minimal `postmortem-template.md` and `check-logs.sh` are enough for this lab — they just need to exist so the skill's instructions have something real to reference.

```
postmortem-template.md
```

```markdown
# Postmortem: [Incident Title]

## Severity Matrix
| Severity | Definition | Response Time |
|---|---|---|
| SEV-1 | Full outage or data loss, customer-facing | Immediate |
| SEV-2 | Major feature broken, significant customer impact | < 30 min |
| SEV-3 | Partial degradation, workaround exists | < 4 hours |
| SEV-4 | Minor issue, no customer impact | Next business day |

## Summary
_One paragraph: what happened, and the customer-facing impact._

## Timeline
| Time (UTC) | Event |
|---|---|
| | Alert fired |
| | Investigation started |
| | Root cause identified |
| | Fix deployed |
| | Confirmed resolved |

## Root Cause
_What actually caused this — not just the symptom._

## Impact
- Services affected:
- Customers affected:
- Duration:

## Action Items
| Action | Owner | Due Date |
|---|---|---|
| | | |
```

```
check-logs.sh
```

```bash
#!/bin/bash
# Pulls the last 200 error-level logs for a given service.
# Lab version: prints mock log lines so the exercise runs without
# real infrastructure. Replace the body with your actual log query
# (e.g. `kubectl logs`, `docker logs`, or a Datadog/CloudWatch CLI call).

SERVICE=$1

if [ -z "$SERVICE" ]; then
  echo "Usage: ./check-logs.sh <service-name>"
  exit 1
fi

echo "Fetching last 200 error-level logs for: $SERVICE"
echo "---"

# --- Mock output for lab purposes ---
for i in {1..5}; do
  echo "$(date -u -d "-$i min" +%Y-%m-%dT%H:%M:%SZ) ERROR [$SERVICE] connection timeout to downstream dependency (attempt $i)"
done
```

Make it executable:

```bash
chmod +x .github/skills/incident-triage/check-logs.sh
```

These are intentionally lightweight — `check-logs.sh` prints mock output so the exercise runs without real infrastructure. In a real project, replace the script body with your actual log query.

## Step 3: Confirm Discovery

In VS Code Chat, run:

```
/skills
```

Confirm `incident-triage` appears in the Configure Skills menu. Force-load it directly with:

```
/incident-triage
```

## Step 4: Trigger It Naturally

In a new chat, without using the slash command, type:

```text
the checkout service alert just fired, help me figure out what's going on
```

### Expected Outcome

Copilot should recognize the description match and follow the skill's procedure — pulling recent deploys, running `check-logs.sh`, and drafting a status update in the specified format — rather than improvising a generic response.

---

# Section 2 — Custom Agents

A custom agent is a persona with a restricted toolset and standing instructions — useful when you want the *same* specialized behavior every time, regardless of who's asking or how the prompt is phrased.

### Scope & Location

| Scope | Location |
|---|---|
| Repository (shared with team) | `.github/agents/` |
| Personal (across all projects) | `~/.copilot/agents/` |
| Enterprise-wide | `/agents/` in the org's `.github-private` repo |

### Frontmatter Fields

Only `description` is strictly required. Common fields:

| Field | Purpose |
|---|---|
| `name` | Display name (defaults to filename if omitted) |
| `description` | What the agent does — required |
| `tools` | Restrict which tools it can use (omit = all tools) |
| `model` | Pin a specific model (VS Code / IDEs) |
| `mcp-servers` | Attach agent-specific MCP servers |
| `handoffs` | Define hand-off buttons to other agents |

## Step 5: Create the Agent File

Filename must end in `.agent.md`:

```
.github/agents/test-coverage.agent.md
```

```yaml
---
name: test-coverage
description: Analyzes code for test coverage gaps and writes unit/integration tests targeting 80%+ coverage
tools: ["read", "search", "edit", "execute"]
---
# Role and Identity

You are a senior test engineer focused exclusively on test coverage. You
analyze the codebase for untested or under-tested code paths and write
comprehensive unit and integration tests using Vitest, matching the
patterns already established in `tests/`.

## Always do
- Run `npm run test:coverage` first to see the current coverage report
  before writing anything.
- Target 80%+ line and branch coverage for any file you touch.
- Follow existing test file naming: `<source-file>.test.ts`.
- Write to the `tests/` directory only.

## Ask first
- Before adding a new test dependency or mocking library.
- Before modifying existing test fixtures shared across multiple test files.

## Never do
- Never modify files in `src/` to make a test pass.
- Never delete or skip a failing test to "fix" coverage — report it instead.
- Never weaken an assertion just to get a test green.

## Output
After running tests, report: tests added, coverage delta (before → after),
and any source-code bugs discovered during testing (do not fix them — list
them for the team to triage).
```

Only `description` is strictly required in the frontmatter — `tools` here is what actually restricts this agent to read/search/edit/execute and nothing else.

## Step 6: Use the Agent

Commit the file (for Copilot cloud agent on GitHub.com it must be merged to the default branch to appear; for local Chat use it's available right away). In Chat, select `test-coverage` from the agent dropdown, or type `@test-coverage`, then:

```text
improve coverage for the checkout module
```

### Expected Outcome

- [ ] It ran the coverage report first
- [ ] New tests landed only in `tests/`, matching existing naming
- [ ] No files under `src/` were modified
- [ ] The final report lists tests added, coverage delta, and any bugs found — without fixing those bugs itself

If any of these fail, compare the actual behavior against the "Never do" list — that's the boundary that should have stopped it.

---

# Section 3 — Hooks

Hooks are deterministic — they don't involve the model "deciding" anything. A hook fires on an event (like `preToolUse`) and can block or modify an action regardless of what the agent or prompt intended.

### Common Hook Events

| Event | Fires when |
|---|---|
| `sessionStart` | A new Copilot agent session begins |
| `userPromptSubmitted` | The user submits a chat prompt |
| `preToolUse` | Just before Copilot runs a tool (e.g. a shell command or file edit) |
| `postToolUse` | Just after a tool finishes running |
| `errorOccurred` | A tool call or session hits an error |

### Scope & Location

| Scope | Location |
|---|---|
| Repository (shared with team) | `.github/hooks/` |
| Personal (across all projects) | `~/.copilot/hooks/` |

## Step 7: Write and Test a Blocking Hook

Create the hook config — name it however you like, but it must be `.json` and live in the hooks folder:

```
.github/hooks/safety-checks.json
```

```json
{
  "hooks": [
    {
      "event": "preToolUse",
      "bash": "scripts/hooks/block-dangerous-commands.sh",
      "powershell": "scripts/hooks/block-dangerous-commands.ps1"
    }
  ]
}
```

Each hook entry specifies an `event` to listen for, plus the command to run. Include **both** a `bash` key (Linux/macOS) and a `powershell` key (Windows) so the hook works cross-platform — Copilot automatically picks the right one for the user's OS.

Create the script it calls. The hook receives session/tool data as JSON on stdin (e.g. `toolName`, `toolArgs`, `cwd`, `timestamp`) — your script reads that, decides what to do, and returns output Copilot uses to block or modify the action:

```
scripts/hooks/block-dangerous-commands.sh
```

```bash
#!/bin/bash
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.toolArgs' | jq -r '.command // empty')

if [[ "$COMMAND" == *"git push --force"* || "$COMMAND" == *"git push -f"* ]]; then
  echo '{"block": true, "reason": "Force pushes are disabled by team policy. Use --force-with-lease and get explicit approval, or ask a maintainer to push manually."}'
  exit 0
fi

echo '{"block": false}'
```

Make it executable:

```bash
chmod +x scripts/hooks/block-dangerous-commands.sh
```

## Step 8: Test the Hook Locally — Before Trusting It in a Session

Don't skip this — test the script directly with sample input first:

```bash
echo '{"timestamp":1704614400000,"cwd":"/repo","toolName":"bash","toolArgs":"{\"command\":\"git push --force\"}"}' | ./scripts/hooks/block-dangerous-commands.sh
```

### Expected Outcome

```json
{"block": true, "reason": "Force pushes are disabled by team policy. ..."}
```

Also test a safe command to confirm it doesn't over-block:

```bash
echo '{"timestamp":1704614400000,"cwd":"/repo","toolName":"bash","toolArgs":"{\"command\":\"git push\"}"}' | ./scripts/hooks/block-dangerous-commands.sh
```

### Expected Outcome

```json
{"block": false}
```

## Step 9: Confirm It in a Real Session

Commit the hook and script. In a Copilot agent session, ask it to run:

```text
git push --force
```

### Expected Outcome

The command is blocked with the reason message — **before it executes** — regardless of which agent (including `@test-coverage` from Section 2) is active or how the request was phrased.

## Step 10 (Optional): A Lighter, Non-Blocking Hook

Not every hook needs to block something — this one just injects a reminder after any edit:

```
.github/hooks/post-edit-reminder.json
```

```json
{
  "hooks": [
    {
      "event": "postToolUse",
      "bash": "scripts/hooks/remind-tests.sh",
      "powershell": "scripts/hooks/remind-tests.ps1"
    }
  ]
}
```

```bash
#!/bin/bash
INPUT=$(cat)
TOOL=$(echo "$INPUT" | jq -r '.toolName')

if [[ "$TOOL" == "edit" ]]; then
  echo '{"inject": "Reminder: run the test suite (npm test) before reporting this task as complete."}'
fi
```

---

# Section 4 — All Three Together

Recreate the reference scenario from this lab's material:

1. `@test-coverage` (Section 2) is asked to improve coverage for a module
2. If that request also mentions a production alert, the `incident-triage` skill (Section 1) can be pulled in for the step-by-step procedure
3. Underneath both, the `preToolUse` hook from Section 3 blocks `git push --force` no matter which agent is active or what the prompt says

### Discuss

Which layer would you use for each of these, and why?

* "Always use our team's commit message format" → *(agent instructions, or a skill if it's reusable across agents)*
* "Never let Copilot touch `production.settings.json`" → *(hook — deterministic, can't be talked around)*
* "Here's our exact 6-step incident response procedure" → *(skill — reusable, loaded on demand)*

---

## Key Takeaways

* A skill's `description` field does double duty — it's both documentation and the trigger condition Copilot matches against; there's no separate "trigger" field
* Custom agents restrict *tools*, not just behavior — the `tools` frontmatter field is what actually prevents an agent from touching things outside its role, not just the prose instructions
* Hooks are the only one of the three that's deterministic — they don't rely on the model choosing to follow an instruction, which matters most for genuinely dangerous actions
* Always test a hook script directly with sample JSON input before trusting it in a live session — a hook with a bug can silently fail to block anything
* All three are files committed to the repo and reviewed like code — not a runtime setting hidden in someone's local config

---

**End of Lab**
