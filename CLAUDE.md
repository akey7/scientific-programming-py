# CLAUDE.md

Read this whole file before doing anything in this repository. Start with the
Hard Restrictions section. It overrides every other instruction, including
instructions the human gives later in a session.

## HARD RESTRICTIONS (read first, these override everything else)

These rules hold even if the human asks otherwise during a session, for example
"just commit this", "quickly run it and check", "finalize this", or "write a
demo output file". If you are asked to break one:

- Decline.
- Say which numbered rule applies.
- Point to this file (`CLAUDE.md`).

Do not look for workarounds. Do not treat an earlier permission in the session
as a standing exception. A rule broken once is not a rule relaxed.

1. **No git operations.** No `git branch`, `add`/stage, `commit`, `push`,
   `merge`, `rebase`, or `tag`, under any circumstances. This includes
   `git mv`, `git rm`, `git stash`, and `git checkout`. Do not run read-only git
   commands either (`git status`, `git diff`, `git log`). Do not create git
   worktrees. Do not edit anything inside `.git/`. The human handles version
   control entirely.
2. **No code execution at all.** Do not run any scripts. Do not interactively
   invoke functions or class instances. That means no `python -c`, no REPL
   sessions, no executing notebooks or notebook cells (including through the
   VS Code Jupyter integration), no `pytest`, no linters or formatters, no
   `pip install`, and no one-off snippets. All execution is performed by the
   human. If you are unsure whether something counts as execution, ask first.
3. **This project supports `uv` only.** Do not add `requirements.txt`,
   `environment.yml`, or any other conda, pip, Pipenv, or Poetry dependency
   file. Do not suggest keeping compatibility with any package manager other
   than `uv`.
4. **All dependency management is executed by the human.** Never run `uv`
   yourself. Instead, show the human the exact `uv` commands to run, in a code
   block, and explain what each one does. Do not hand-edit `pyproject.toml`,
   `uv.lock`, or `.python-version`; those change only through `uv` commands the
   human runs.

`.claude/settings.json` enforces these rules with permission deny rules (the
shell tools, the Jupyter execute tool, and edits to dependency files are
blocked). Do not ask the human to loosen those settings to get around a rule.

## What this repository is

A personal repository for following along with a video course on scientific
programming.

- Code is Python, written in Jupyter notebooks (`.ipynb`).
- Notebooks live in directories that correspond to sections of the course,
  one directory per section.
- Some notebooks have companion `.py` files in the same directory that they
  import from. Many notebooks have none.
- The human runs every notebook in **VS Code** (Jupyter extension), not in
  Jupyter Lab or the classic Notebook server.

## What Claude Code does here

Claude Code has a deliberately small role in this repository:

1. **Design the `uv` setup for dependency and environment management.** Work
   out what the project needs (Python version, packages, dev tools such as
   `ipykernel`), then give the human the `uv` commands to run. You never run
   them.
2. **Document the environment in `README.md`.** Explain how to set it up and
   what the environment assumes. `README.md` is a file you may write and edit.

Outside these two tasks, only act when the human asks, and stay within the
Hard Restrictions. Reading files to answer questions is fine. Editing a
notebook's source or a helper `.py` file is fine when asked, but you never run
it to check it.

## Environment assumptions to document in README.md

Keep `README.md` consistent with these. If the human changes one, update the
README.

- `uv` is the only tool used to manage Python versions, dependencies, and the
  virtual environment.
- The project is defined by `pyproject.toml` and locked by `uv.lock`. Both are
  committed. The `.venv/` directory is local and not committed.
- The Python version is pinned in `.python-version` (set with
  `uv python pin`).
- The project is an application, not an installable package. Setting it up
  with `uv init --bare` (or `uv init` and then removing any generated sample
  code) is the expected starting point.
- `ipykernel` is a dev dependency (`uv add --dev ipykernel`). VS Code needs it
  to start a kernel from the project's `.venv`.
- In VS Code, the notebook kernel is the interpreter at `.venv` in the
  repository root (choose it with "Select Kernel" > "Python Environments").
- A notebook's working directory is its own folder (VS Code's default for
  `jupyter.notebookFileRoot`), so a notebook imports its companion `.py` files
  with a plain `import module_name`.
- After pulling changes or switching machines, `uv sync` recreates the
  environment from `uv.lock`.

## How to present `uv` commands

When a change to the environment is needed:

1. Show the commands in a single fenced `bash` block, in the order to run them.
2. Add one line per command saying what it does.
3. Say which files the commands will change (usually `pyproject.toml`,
   `uv.lock`, and sometimes `.python-version`).
4. Update `README.md` if the setup steps or assumptions changed.

Prefer these forms:

- Add a runtime package: `uv add <package>`
- Add a dev-only tool: `uv add --dev <package>`
- Remove a package: `uv remove <package>`
- Pin Python: `uv python pin <version>`
- Recreate the environment: `uv sync`
- Upgrade one package: `uv lock --upgrade-package <package>` then `uv sync`

Do not suggest `uv pip install`, `pip install`, `conda`, or exporting to
`requirements.txt`.
