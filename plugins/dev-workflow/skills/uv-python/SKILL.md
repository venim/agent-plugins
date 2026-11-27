---
name: uv-python
description: >-
  REQUIRED for all local Python execution, authoring, and environment management. Use this
  skill whenever running Python scripts or one-liners, writing saved/reusable Python scripts
  (PEP 723, strong typing), executing tests/linters/formatters/type-checkers (pytest,
  unittest, ruff, ty, marimo), initializing projects, adding dependencies, running ephemeral
  scripts with --with, invoking standalone Python CLI tools with uvx, or fixing PowerShell
  quoting and Windows sandbox issues when invoking uv commands.
---

# Python Execution & Environment Workflow (`uv-python`)

Use `uv` (and `uvx`) for **all** local Python execution, dependency management, and tooling. Never invoke bare `python`, `python3`, `pip`, `pip3`, `venv`, `pytest`, or `ruff` on the local machine.

*(Exception: remote commands over `ssh` or `kubectl exec` where `uv` is not installed on the target container/host. For managed VPS/Linux hosts, prefer installing and using `uv` there too.)*

---

## 1. Non-Negotiable Agent Rules

1. **Always run Python through `uv run`**:
   ```powershell
   uv run python script.py
   uv run python -c "print('ok')"
   uv run python -m unittest discover -s tests -v
   ```
2. **Never run `pip install` or `python -m venv`**:
   - For a project: use `uv init`, `uv add`, and `uv sync`.
   - For a reusable standalone script: embed PEP 723 `# /// script` metadata and run with `uv run script.py`.
   - For a throwaway scratch script needing packages: use `uv run --with <pkg>`.
   - For a standalone CLI tool: use `uvx`.
3. **Never pollute global or Conda `(base)` environments**: Let `uv` manage isolated `.venv` directories and ephemeral environments automatically.
4. **Strongly typed Python only (saved scripts & projects)**:
   - Every saved Python script and project module (anything beyond a throwaway scratch file) **must** use strict, complete type annotations (all function parameters, return types, class attributes, and non-obvious container variables; prefer modern built-in generics like `list[str]`, `dict[str, Any]`, `X | None` over legacy `typing.List`/`Optional`).
   - Avoid untyped `dict`/`list` or gratuitous `Any`; use `TypedDict`, `@dataclass`, `Protocol`, or Pydantic models for structured data.
   - Verify types with `ty` (`uv run ty check` in projects or `uvx ty check <script.py>` for standalone scripts).
5. **Minimize unsandboxed commands (Windows Sandbox)**:
   - **Run sandboxed (`BypassSandbox: false`)** when `.venv` or cache already has what you need: `uv run python ...`, `uv run ruff check .`, `uv run ruff format --check .`, `uv run ty check`, `uv run pytest`, `uv run --offline --with <cached-pkg> ...`, `uv init`.
   - **Run unsandboxed (`BypassSandbox: true`)** *only* when `uv` must hit the network or write to `AppData\Roaming\uv\tools`:
     - `uv add <pkg>` / `uv sync` (when downloading new packages)
     - `uv run --with <uncached-pkg>` or first run of a PEP 723 script with uncached deps
     - `uvx ...` (writes to `%APPDATA%\uv\tools`, which fails sandboxed with `Access is denied (os error 5)`)
   - **Split chains**: Do not elevate `uv init && uv add ...` together; run `uv init` sandboxed and `uv add` unsandboxed by itself.
6. **Avoid PowerShell `` `u `` escape errors**: In `pwsh`, never put `` `uv ...` `` inside double-quoted strings (`"..."`) because `` `u `` is parsed as a Unicode escape sequence and throws `ParserError`. Use single-quoted strings (`'...'`) when embedding backticks around `uv` commands.
7. **Ignore benign hardlink warnings**: `warning: Failed to hardlink files; falling back to full copy` is harmless on Windows across filesystems/sandboxes.

---

## 2. Standalone & Ephemeral Scripts

### Reusable Standalone Scripts (PEP 723 Inline Metadata)
When saving a reusable standalone script outside a `pyproject.toml` project, declare its Python version and dependencies with a PEP 723 `# /// script` header (or `uv init --script` / `uv add --script`):

```python
# /// script
# requires-python = ">=3.12"
# dependencies = [
#   "httpx>=0.28",
# ]
# ///

from __future__ import annotations

import httpx


def fetch_status(url: str) -> int:
    response = httpx.get(url, timeout=10.0)
    return response.status_code


if __name__ == "__main__":
    print(fetch_status("https://example.com"))
```

Run and manage it directly with `uv`:
```powershell
# Add/update inline script dependencies
uv add --script path\to\script.py httpx

# Execute (uv reads # /// script automatically)
uv run path\to\script.py
```

### Throwaway Scratch Scripts & One-Liners (`--with`)
```powershell
# Stdlib-only scratch script (pass --no-project when inside an unrelated repo)
uv run --no-project python path\to\scratch_script.py

# Scratch script with ad-hoc dependencies (never pip install!)
uv run --with httpx --with pyjwt python path\to\scratch_script.py

# Inline one-liner with ad-hoc dependencies
uv run --with pyjwt --with cryptography python -c "import jwt; print(jwt.__version__)"

# Strictly offline against already-cached packages (works inside sandbox)
uv run --offline --with fido2 python path\to\scratch_script.py
```

### Standalone CLI Tools (`uvx`)
```powershell
# Run a PyPI CLI tool without installing globally
uvx ruff check .
uvx ruff format --check .
uvx ty check path\to\script.py

# Run a tool directly from a Git repository (with optional extra packages)
uvx --from git+https://github.com/google/skill-reach reach lint .agents/skills
uvx --with google-antigravity --from git+https://github.com/google/skill-reach reach check --yes
```

---

## 3. Project Lifecycle & Tooling

### Initialize & Manage Dependencies
```powershell
# New lightweight project
uv init --no-readme

# New standalone project with pinned Python version (avoids parent workspace pickup)
uv init --name myproj --no-workspace --python 3.12

# Add runtime and dev dependencies
uv add numpy scipy matplotlib
uv add "nats-py>=2.9"
uv add --dev ruff ty pytest

# Sync environment from pyproject.toml / uv.lock
uv sync
```

### Lint, Format, Type-Check, Test & Run
```powershell
# Linting & formatting
uv run ruff check .
uv run ruff check --fix path\to\file.py
uv run ruff format .
uv run ruff format --check .

# Static type checking (ty)
uv run ty check

# Testing (check whether the project uses pytest or unittest)
uv run pytest
uv run python -m unittest discover -s tests -v

# Project console entry points ([project.scripts])
uv run <entry-point> --help

# Headless matplotlib scripts/notebooks
$env:MPLBACKEND="Agg"; uv run python plot_results.py
```

### Running in Another Directory / Jujutsu Workspace (`--directory`)
Avoid `cd` when targeting a nested project or `.workspaces\<name>` directory:
```powershell
uv run --directory .workspaces\fast-sync ruff check .
uv run --directory .workspaces\fast-sync ty check
uv run --directory .workspaces\fast-sync python -m unittest discover -s tests -v
```

---

## 4. CI & Remote Linux Host Conventions

- **GitHub Actions**: Use `astral-sh/setup-uv` pinned to a full commit SHA (or exact semver tag — `setup-uv` does not publish floating major tags like `@v10`); look up the latest release rather than hardcoding a stale version.
- **Remote Linux / VPS install**: Install `uv` system-wide so both root and non-root users can invoke it:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sudo env UV_INSTALL_DIR=/usr/local/bin sh
  ```
