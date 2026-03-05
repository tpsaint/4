<!-- Workspace Copilot / Agent instructions - minimal bootstrap -->
# Copilot / Agent Instructions

Purpose
-------
This file gives a concise, machine- and human-readable summary so an assistant (Copilot/AI agent)
can be immediately productive in this repository. Keep it short; link to fuller docs if they exist.

Scope
-----
- Primary repo: root of workspace.
- Agent goals: help with small automation tasks (editing files, adding missing CI/docs, scaffolding),
  code suggestions, and repository housekeeping.

Principles
----------
- Preserve existing files and conventions; prefer minimal, reversible changes.
- Prefer small commits / patches with clear descriptions.
- Ask for clarification when the task is ambiguous or could change behavior.

How to use
----------
- When asking the agent to modify code, include the desired goal, any constraints, and a short
  test or verification step (if applicable).

What the agent may do autonomously
----------------------------------
- Create or update documentation files (README, small HOWTOs).
- Add missing minimal configuration files (linters, basic CI templates) when explicitly requested.
- Implement small, well-scoped code changes and run repository tests (if present).

What the agent should not do without approval
--------------------------------------------
- Make large architectural changes or remove entire directories.
- Push changes to remote or create PRs without explicit permission.

Examples prompts
---------------
- "Add a minimal README.md that explains what this repo is for and how to run basic tasks."
- "Create a GitHub Actions workflow that runs `pytest` on Windows and Ubuntu.`" 
- "Refactor `module/foo.py` to extract a helper function and add unit tests for it." 

Suggested next customizations
----------------------------
- Add `applyTo` scoped instructions for subfolders if this repo grows multiple components.
- Create small agent hooks for common tasks (formatting, running tests, changelog generation).

Contact / Maintainer
--------------------
If uncertain, ask the repository owner (git author) or open an issue for clarification.

Revision notes
--------------
This is a minimal bootstrap. Expand with project-specific commands, build steps, and tests when
those files exist.
