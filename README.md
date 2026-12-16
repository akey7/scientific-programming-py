# scientific-programming-py
Following "Computational Physics: Scientific Programming with Python" by Dr. Börge Göbel, with my own enhancements

## Repository layout

- Code is written in Jupyter notebooks (`.ipynb`), one directory per course section.
- Some notebooks have companion `.py` files in the same directory that they import from.

## Environment

This project uses [`uv`](https://docs.astral.sh/uv/) for everything: the Python
version, the dependencies, and the virtual environment. No other package
manager (pip, conda, Pipenv, Poetry) is supported, and there is no
`requirements.txt` or `environment.yml`.

| What | Where |
| --- | --- |
| Project definition and dependencies | `pyproject.toml` (committed) |
| Exact locked versions | `uv.lock` (committed) |
| Pinned Python version (3.13.15) | `.python-version` (committed) |
| Virtual environment | `.venv/` in the repo root (local only, not committed) |

Dependencies:

- **Runtime:** `numpy`, `scipy`, `pandas`
- **Dev:** `ipykernel`, which VS Code needs to start a notebook kernel from `.venv`

The project is an application, not an installable package. It has no package
source or build system, only a `pyproject.toml` that lists dependencies.

### Set up an existing checkout

You need `uv` installed. From the repository root, run:

```bash
uv sync
```

This reads `uv.lock` and creates `.venv/` with the pinned Python and the exact
locked versions of every dependency, dev dependencies included. If Python
3.13.15 isn't on the machine yet, uv downloads it.

uv keeps its Python installs in its own folder (on macOS,
`~/.local/share/uv/python/`), separate from system or Homebrew Python.
`.venv/` links to that interpreter and holds only this project's packages.
To install the interpreter ahead of time, run `uv python install 3.13.15`.

Run `uv sync` again after pulling changes or switching machines.

### Run notebooks in VS Code

1. Install the **Python** and **Jupyter** extensions in VS Code.
2. Open the repository root folder in VS Code.
3. Open a notebook and choose **Select Kernel** > **Python Environments**, then
   pick the interpreter in `.venv` at the repository root.

Each notebook runs with its own folder as the working directory (VS Code's
default `jupyter.notebookFileRoot`). This lets a notebook import a companion
`.py` file in the same folder with a plain `import module_name`.

### Change dependencies

| Task | Command |
| --- | --- |
| Add a runtime package | `uv add <package>` |
| Add a dev-only tool | `uv add --dev <package>` |
| Remove a package | `uv remove <package>` |
| Upgrade one package | `uv lock --upgrade-package <package>`, then `uv sync` |
| Change the Python version | `uv python pin <version>`, then `uv sync` |

Commit the updated `pyproject.toml` and `uv.lock` (and `.python-version` if
it changed).

### How the project was created

These commands created the initial setup and only need to run once:

```bash
uv python install 3.13.15
uv init --bare --python 3.13
uv python pin 3.13.15
uv add numpy scipy pandas
uv add --dev ipykernel
```
