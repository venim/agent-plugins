---
name: jujutsu
description: >-
  REQUIRED for all version control (VCS) operations. Use this skill whenever initializing
  a project, checking status/diffs/logs, making or squashing commits, formatting Angular 50/72
  commit messages, managing bookmarks, syncing with remotes, or undoing changes with Jujutsu (jj).
---

# Jujutsu (`jj`) Workflow & Best Practices

Use Jujutsu (`jj`) for all version control operations instead of raw `git` commands.

---

## 1. Non-Negotiable Agent Safety Rules

1. **Always pass `--no-pager`** on commands that print output so the terminal never hangs waiting on a pager:
   ```bash
   jj --no-pager st
   jj --no-pager log
   jj --no-pager diff --git
   jj --no-pager show <change-id>
   ```
2. **Never trigger an interactive `$EDITOR` or TUI diff editor**:
   - Always pass `-m "..."` to `jj new`, `jj desc`, and `jj commit`.
   - When squashing into a described parent (`@-`), keep `@` undescribed or pass `-u` (`--use-destination-message`) or `-m "..."` so `jj squash` never opens an editor.
   - **Never** run `jj squash -i`, `jj diffedit`, `jj resolve` (without `--tool`), or `jj split` (without explicit file paths and `-m`).
3. **Always use `--git` for diffs**: Run `jj --no-pager diff --git` to output standard unified `+`/`-` diffs instead of `jj`'s default side-by-side line-number view.
4. **Prefer Change IDs over Commit IDs**: Reference revisions using their stable Change ID (e.g., `tqpwlqmp`) rather than volatile Git commit hashes.
5. **Verify after mutations**: Run `jj --no-pager st` after any mutation (`squash`, `rebase`, `abandon`, `restore`) to confirm repo state and check for conflicts.
6. **Quote revsets in PowerShell (`pwsh`)**: Always single-quote revsets containing `@` or operators (e.g., `'@-'`, `'@'`, `'trunk()..@'`) so PowerShell does not throw a `ParserError` on `@-`.
7. **Run remote/PR commands unsandboxed**: `jj git fetch`, `jj git push`, and `gh pr` require network/SSH access (`BypassSandbox: true` — running `jj git push` sandboxed fails with an `ssh.exe` `0xC0000022` error).

---

## 2. Repository Setup & Detection

Before running VCS commands in a workspace, check its state:

- **`.jj/` exists**: Use `jj` exclusively for all VCS operations.
- **Neither `.jj/` nor `.git/` exists (New Project)**: Initialize a colocated Jujutsu repository:
  ```bash
  jj git init --colocate
  ```
- **Cloning a remote repository**: Always clone in colocated mode:
  ```bash
  jj git clone --colocate <url> [destination]
  ```
- **`.git/` exists WITHOUT `.jj/` (Existing Git-only repo)**: **Stop and ask the user** before running `jj git init --colocate`.

---

## 3. Core Change Lifecycle: Small Working Commits & the Working + Squash Merge Technique

In `jj`, the working directory is always a real commit (`@`) and file edits are snapshotted automatically—there is no staging area (`git add`).

### Principle: Lots of Small Working Commits
- **Prefer many small, working commits over few large ones.** Break every task into small, atomic, logical units of work (e.g., one helper, one refactor, one bug fix, one test case).
- **Keep every logical commit working.** Verify/test each small unit before finalizing or moving on so every commit in the stack leaves the codebase in a valid, working state.
- **Keep commits focused.** Never let unrelated changes pile up in a single commit—if `@` has mixed edits, promote only the cohesive files into a logical commit and leave the rest in `@`.

### The Working + Squash Merge Technique
Separate **raw working progress** (`@`) from **small logical commits** (`@-` and its ancestors) so you can iterate freely in `@` without polluting your commit history:

```text
  @   (working progress: undescribed scratch commit — edit, test, iterate freely)
  │
  ▼   jj squash -u [<paths>]   (squash-merge verified progress into @-)
  @-  (small logical commit: described in Angular 50/72, working & tested)
  │
  ▼
 ...  (earlier small logical commits)
```

### Step 1: Set up the logical target (`@-`) and working commit (`@`)
Inspect `jj --no-pager log -r '@-..@'` first. When starting a new logical unit of work:
```bash
# 1. Create the target logical commit with its Angular 50/72 message
jj new -m "feat(auth): add token refresh middleware"

# 2. Create an empty, undescribed working commit (@) on top of it
jj new
```
Now `@-` is your described logical commit, and `@` is your isolated working-progress commit.

### Step 2: Iterate in `@` and squash-merge verified progress into `@-`
1. Make a small, incremental change in the working commit (`@`).
2. Run relevant tests/checks and inspect the diff:
   ```bash
   jj --no-pager diff --git
   ```
3. Once verified, squash-merge the working progress from `@` into `@-` without opening an editor:
   ```bash
   # Squash-merge all verified changes in @ into @- (retaining @-'s message)
   jj squash -u

   # Or squash-merge ONLY specific files into @-, keeping other WIP edits in @
   jj squash -u <path1> <path2>

   # Or squash-merge into an earlier logical commit in the stack
   jj squash --from @ --into <change-id> -u [<paths>...]
   ```
   *(After `jj squash`, `@` remains your working commit on top of `@-`, ready for the next edit.)*

### Step 3: Advance frequently to the next small logical commit
As soon as `@-` represents a complete, working logical unit, start a new logical commit rather than bloating `@-`:
- **If `@` is empty** (all progress was squashed into `@-`):
  ```bash
  jj desc -m "test(auth): cover expired refresh token edge cases"
  jj new
  ```
- **If `@` already holds the next cohesive unit of work** (and you want to turn it directly into its own logical commit):
  ```bash
  # Commit all of @ (or specific paths) as a new logical commit and open a fresh @
  jj commit -m "test(auth): cover expired refresh token edge cases" [<paths>...]
  ```
- **If `@-`'s scope evolved slightly**, update its description:
  ```bash
  jj desc @- -m "feat(auth): add token refresh and expiry validation"
  ```
- **If a commit accidentally grew too large**, split it non-interactively by path (see [references/advanced-jj.md](./references/advanced-jj.md)):
  ```bash
  jj split -r @- -m "refactor(auth): extract token expiry helper" <path1> <path2>
  ```

---

## 4. Commit Message Convention: Angular 50/72 Format

All commit descriptions (`jj desc` / `jj new -m`) **must** follow the Angular 50/72 specification:

```text
<type>(<scope>): <short summary>
                                   <-- blank line (required if body is present)
<body>
                                   <-- blank line (required if footer is present)
<footer>
```

### Header Rules (Max 50 Characters)
- **Format**: `<type>(<scope>): <short summary>` (or `<type>: <short summary>` if no narrow scope applies).
- **Length**: Hard limit of **50 characters** total.
- **Types**:
  - `feat`: A new feature
  - `fix`: A bug fix
  - `docs`: Documentation-only changes
  - `style`: Formatting, missing semicolons, whitespace (no code logic change)
  - `refactor`: Code change that neither fixes a bug nor adds a feature
  - `perf`: A code change that improves performance
  - `test`: Adding missing tests or correcting existing tests
  - `build`: Changes that affect the build system or external dependencies
  - `ci`: Changes to CI configuration files and scripts
  - `chore`: Other maintenance tasks that don't modify src or test files
  - `revert`: Reverts a previous commit
- **Summary style**: Imperative mood (`add`, `fix`, `remove` — not `added` or `adds`), lowercase first letter, **no trailing period**.

### Body & Footer Rules (Wrap at 72 Characters)
- Separate header from body with a **blank line**.
- Wrap all body and footer lines at **72 characters**.
- Use the body to explain **what** and **why** vs. **how**.
- Pass multi-line messages using multiple `-m` flags (each `-m` becomes a paragraph separated by a blank line) or a quoted multiline string:
  ```bash
  jj desc @- -m "fix(parser): handle empty payload on EOF" -m "Prevent unexpected panic when upstream closes the stream before sending a header frame."
  ```

---

## 5. Bookmarks, Remotes & GitHub PR Workflow

- **Never create/move bookmarks or push to remotes unless explicitly requested by the user.**
- **Never push directly to `main` / `trunk()`** unless explicitly instructed.
- **Name bookmarks after the PR**: Use `<type>/<short-topic>` (e.g., `feat/headscale`, `fix/renovate-action`, `ci/setup-uv-v10`).
- **One PR = One Bookmark (stack small commits)**: To add follow-up small commits to an open PR, stack them on `@-` and move the **existing** PR bookmark forward rather than creating a new bookmark per commit.

### Opening & Updating a PR
```bash
# 1. Fetch latest remote state
jj git fetch

# 2. Point the PR bookmark at the completed parent commit ('@-')
jj bookmark set <bookmark-name> -r '@-'

# 3. Push the bookmark (do NOT pass --allow-new; it is removed in current jj)
jj git push --bookmark <bookmark-name>

# 4. Create the PR (first time only)
gh pr create --base main --head <bookmark-name> --title "<type>(<scope>): <summary>" --body "<what and why>"
```

### Post-Merge Cleanup & Starting Fresh
After a PR is merged (or squash-merged) on GitHub:
```bash
# 1. Fetch updated main (jj auto-abandons commits whose changes landed)
jj git fetch

# 2. Delete the merged local bookmark (and remote bookmark if GitHub didn't auto-delete it)
jj bookmark delete <bookmark-name>
jj git push --deleted

# 3. Start the next task cleanly from main
jj new main -m "<type>(<scope>): <next-summary>"
jj new
```

---

## 6. Quick Undo & Recovery

Never use `git reset --hard`, `git checkout -- .`, or `git stash`.
- **Undo the last `jj` operation**: `jj undo`
- **Discard uncommitted edits in `@` (or specific files)**: `jj restore` (or `jj restore <path>`)
- **Abandon a change**: `jj abandon <change-id>`

For complex history surgery (splitting commits, `jj absorb`, revset recipes, conflict resolution, operation-log time travel, and stacked PRs), read [references/advanced-jj.md](./references/advanced-jj.md).
