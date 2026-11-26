# Version Control Policy (Jujutsu)

- **Always use Jujutsu (`jj`) instead of raw `git` commands** for all version control operations, history inspection, and project initialization.
- **Activate the `jujutsu` skill first**: Before running any `jj` command, initializing a repository, or managing commits/bookmarks, read and follow the `jujutsu` skill.
- **Existing `.git`-only repositories**: If a repository has a `.git/` directory but no `.jj/` directory, ask the user for confirmation before initializing colocated Jujutsu (`jj git init --colocate`).

# Python Execution Policy (`uv`)

- **Always use `uv` instead of bare `python`, `pip`, `venv`, `pytest`, or `ruff`** for all local Python execution, dependency management, linting, formatting, type checking, testing, and one-off scripts.
- **Activate the `uv-python` skill first**: Before running Python scripts, creating Python environments, installing packages, or invoking Python CLI tools, read and follow the `uv-python` skill.
- **Never run bare `pip install`** into the system or global/conda environment; use `uv add` for projects, `uv run --with <pkg>` (or PEP 723 `# /// script` headers) for standalone scripts, and `uvx` for standalone CLI tools.
- **Strongly typed Python only**: Write fully type-annotated Python for all saved scripts and project code (excluding throwaway scratch one-offs) and verify with `ty`.

# Skill Validation Policy (`skill-reach`)

- **Validate every new or edited skill** using [`skill-reach`](https://github.com/google/skill-reach) via `uvx` (`BypassSandbox: true`):
  - Static checks: `uvx --from git+https://github.com/google/skill-reach reach lint <skills-dir>` and `reach overlap <skills-dir>`.
  - Empirical routing evals: run `reach eval` (after `reach init` / `reach query draft` if `.reach/` is not yet initialized) to verify real trigger accuracy and catch misroutes or false positives.
