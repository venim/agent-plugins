# agent-plugins

Antigravity plugins, always-on rules, and skills for opinionated engineering workflows.

## Plugins

### `dev-workflow` ([`plugins/dev-workflow`](plugins/dev-workflow))

- **Always-on rules** ([`rules/AGENTS.md`](plugins/dev-workflow/rules/AGENTS.md)):
  - Enforces [Jujutsu (`jj`)](https://martinvonz.github.io/jj/) over raw `git` commands.
  - Enforces [`uv`](https://docs.astral.sh/uv/) / `uvx` and strict Python typing verified with [`ty`](https://github.com/astral-sh/ty).
  - Enforces [`skill-reach`](https://github.com/google/skill-reach) validation for new or edited skills.
- **Skills**:
  - [`jujutsu`](plugins/dev-workflow/skills/jujutsu/SKILL.md) — non-interactive `jj` workflows, small working commits with squash-merge, Angular 50/72 commit messages, bookmarks/PRs, and an [advanced reference](plugins/dev-workflow/skills/jujutsu/references/advanced-jj.md).
  - [`uv-python`](plugins/dev-workflow/skills/uv-python/SKILL.md) — `uv`/`uvx` execution, PEP 723 standalone scripts, strong typing with `ty`, Windows sandbox guidance, and CI conventions.

## Installation

Clone this repository locally (colocated Jujutsu or standard Git):

```bash
# With Jujutsu (colocated)
jj git clone --colocate https://github.com/venim/agent-plugins /path/to/agent-plugins

# Or with Git
git clone https://github.com/venim/agent-plugins /path/to/agent-plugins
```

Register the `plugins` directory in `~/.gemini/config/plugins.json`:

```json
{
  "entries": [
    {
      "path": "/path/to/agent-plugins/plugins"
    }
  ]
}
```

*(On Windows, use forward slashes such as `"C:/dev/agent-plugins/plugins"`.)*

## Validation

Static checks run automatically in GitHub Actions via [`skill-reach`](https://github.com/google/skill-reach). To run them locally:

```bash
uvx --from git+https://github.com/google/skill-reach reach lint plugins/dev-workflow/skills
uvx --from git+https://github.com/google/skill-reach reach overlap plugins/dev-workflow/skills
```

## License

Licensed under the [Apache License 2.0](LICENSE).
