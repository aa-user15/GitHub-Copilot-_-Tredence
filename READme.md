# GitHub Copilot Training — Lab Series

This README indexes all labs in the series, the recommended order, and how they map to the training curriculum.

## Labs & Files

| Lab | File (as in repo) | Focus |
|---|---|---|
| VS Code Copilot Integration | `GitHub Copilot in VS Code.md` | Installing/configuring Copilot, inline suggestions, comment-driven development, Inline Chat, Chat panel (slash commands, `@workspace`, `#file`), context window |
| Copilot Instructions File | `Instructions File.md` | Creating `.github/copilot-instructions.md`, backend/frontend/testing/enterprise rules, protected/UAT-locked files, before/after comparison |
| Copilot Agent Mode | `GitHub Copilot Agent Mode — Build a Number Guessing Game.md` | Building a full app with Agent Mode, working-set review (Keep/Undo), iterative feature requests, debugging, refactoring |
| Prompt Engineering for Code Generation | `Prompt Engineering.md` | Single/Specific/Short/Surround, Task+Scope+Constraint+Format anatomy, weak vs. strong prompts, 5 dangerous prompt rewrites, reproducibility testing |

## Prerequisites (all labs)

* Visual Studio Code (latest stable version)
* Active GitHub Copilot subscription with Copilot Chat extension installed and signed in
* Python 3.10+ for Instructions File, Agent Mode, and Prompt Engineering labs
* A Git repository, for scope-checking with `git diff`

## Recommended Sequence

Run the labs in order — each one assumes familiarity built in the previous:

1. **GitHub Copilot in VS Code** first — establishes the basic surfaces (inline suggestions, Inline Chat, Chat panel, `@workspace`) that every later lab uses without re-explaining.
2. **Instructions File** next — introduces `.github/copilot-instructions.md` as persistent, project-wide context, building on the context-window concepts from the VS Code lab.
3. **Copilot Agent Mode** — moves from single suggestions to Agent Mode building/iterating on a full application across multiple files.
4. **Prompt Engineering** — the discipline layer: how to *prompt* well regardless of which surface (inline, Chat, or Agent) you're using.


---

*Last updated to reflect the current Prompt Engineering lab — July 2026*
