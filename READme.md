# GitHub Copilot Training — Lab Series

This README indexes all labs in the series, the recommended order, and how they map to the training curriculum.

## Lab Order & Files

| # | Lab | File | Focus |
|---|---|---|---|
| 1 | VS Code Copilot Integration | `Lab1_Copilot_VSCode_Integration.md` | Installing/configuring Copilot, inline suggestions, comment-driven development, Inline Chat, Chat panel (slash commands, `@workspace`, `#file`), context window |
| 2 | Copilot Instructions File | `Lab2_Copilot_Instructions_File.md` | Creating `.github/copilot-instructions.md`, backend/frontend/testing/enterprise rules, protected/UAT-locked files, before/after comparison |
| 3 | Copilot Agent Mode | `Lab3_Copilot_Agent_Mode_NumberGuessGame.md` | Building a full app with Agent Mode, working-set review (Keep/Undo), iterative feature requests, debugging, refactoring |
| 4 | Prompt Engineering for Code Generation | `Lab4_Prompt_Engineering_Final.md` | Single/Specific/Short/Surround, Task+Scope+Constraint+Format anatomy, weak vs. strong prompts, 5 dangerous prompt rewrites, reproducibility testing |

> **Note on Lab 4:** several earlier drafts of this lab exist in this folder (`Lab4_Prompt_Engineering_Basics.md`, `_Simple.md`, `_Simplified.md`, `_StepByStep.md`, `_Restructured.md`, `_Guide.md`). **`Lab4_Prompt_Engineering_Final.md` is the one to use** — it supersedes the others, which were kept only as intermediate iterations.

## Prerequisites (all labs)

* Visual Studio Code (latest stable version)
* Active GitHub Copilot subscription with Copilot Chat extension installed and signed in
* Python 3.10+ for Labs 2, 3, and 4
* A Git repository, for scope-checking with `git diff`

## Recommended Sequence

Run the labs in order — each one assumes familiarity built in the previous:

1. **Lab 1** first — establishes the basic surfaces (inline suggestions, Inline Chat, Chat panel, `@workspace`) that every later lab uses without re-explaining.
2. **Lab 2** next — introduces `.github/copilot-instructions.md` as persistent, project-wide context, building on Lab 1's context-window concepts.
3. **Lab 3** — moves from single suggestions to Agent Mode building/iterating on a full application across multiple files.
4. **Lab 4** — the discipline layer: how to *prompt* well regardless of which surface (inline, Chat, or Agent) you're using.

## Curriculum Coverage Map

| Curriculum Topic | Covered By |
|---|---|
| Copilot architecture, IDEs, licensing, install & setup | Lab 1 (Lab 1 only) |
| Interfaces: inline completions, Chat, GitHub.com, CLI | Lab 1 |
| Context window: what Copilot sees | Lab 1 |
| `copilot-instructions.md`: encoding project constraints | Lab 2 |
| Copilot Agent Mode: app generation, multi-file edits, debugging, refactoring | Lab 3 |
| Prompt anatomy, scope-bounded prompts, anti-patterns, reproducibility | Lab 4 |

## Known Gaps — Not Yet Covered

The following curriculum items were identified in discussion but do **not** have a lab yet:

* **Core Coding Workflows** — accepting/cycling/rejecting suggestions on a feature branch, editing generated code with developer accountability, line-by-line `git diff` review of a refactor, validating a Chat explanation before accepting a fix, and the **Danger Zone** (when to refuse a suggestion). Partially touched by Lab 1 (accept/cycle/reject shortcuts) and Lab 3 (multi-file scope awareness), but not as a connected workflow — planned as **Lab 5**.

## Facilitator Notes

* All labs assume a shared, disposable practice project — none require production code
* Labs 2 and 4 use a running `user_api.py` / FastAPI example; Lab 3 builds a standalone browser game; Lab 1 uses generic snippets
* Estimated total time for Labs 1–4 back to back: ~3.5–4.5 hours; each can also be run as a standalone 45–75 minute session

---

*Last updated to reflect Lab 4 (Final) — July 2026*
