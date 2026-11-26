# Advanced Jujutsu (`jj`) Reference

Read this guide when performing history surgery, querying with revsets, resolving conflicts, recovering repository state via the operation log, or managing stacked PRs.

---

## 1. Essential Revsets (`-r`)

Use revsets to select commits accurately without guessing commit hashes:

| Revset | Meaning |
| :--- | :--- |
| `@` | Current working-copy commit (scratch space in Squash Workflow) |
| `@-` | Parent of working copy (current target commit in Squash Workflow) |
| `@--` | Grandparent of working copy |
| `trunk()` | The main integration branch (`main`/`master` on remote) |
| `trunk()..@-` | All completed commits in your current stack/branch |
| `trunk()..@` | All commits in your current stack including `@` |
| `::@-` | All ancestors of `@-` |
| `@-::` | All descendants of `@-` |
| `bookmarks()` | All commits pointed to by local bookmarks |
| `conflicts()` | All commits in the repository that currently contain conflicts |
| `description(substring:"fix")` | Commits whose description contains `"fix"` |
| `files(<path>)` | Commits modifying `<path>` |

Example inspection commands:
```bash
# View your current feature stack with diffs
jj --no-pager log -r 'trunk()..@' -p --git

# Check if any commits in your stack have unresolved conflicts
jj --no-pager log -r 'trunk()..@ & conflicts()'
```

---

## 2. Non-Interactive History Surgery

### Absorbing Fixes into Ancestor Commits (`jj absorb`)
When `@` contains small fixes that belong to several earlier commits in your stack (`trunk()..@-`), `jj absorb` automatically moves each hunk into the ancestor commit that last touched those lines:
```bash
jj absorb
jj --no-pager log -r 'trunk()..@'
```

### Non-Interactive Commit Splitting (`jj split`)
Never run bare `jj split` (it opens an interactive TUI diff editor). Always pass explicit file paths and `-m`:
```bash
# Split <path1> and <path2> out of @- into their own commit first
jj split -r @- -m "refactor(core): extract validation helper" <path1> <path2>
```
- The specified paths (`<path1> <path2>`) stay in the first commit with the message provided via `-m`.
- The remaining changes from `@-` move into a new child commit directly above it, retaining the original description of `@-`.

### Moving Changes Between Arbitrary Commits (`jj squash --from --into`)
To move changes between any two revisions without changing `@`:
```bash
# Move all changes or specific paths from <src-change-id> into <dst-change-id>
jj squash --from <src-change-id> --into <dst-change-id> -u [<paths>...]
```

### Editing an Earlier Commit in a Stack
In `jj`, descendants automatically rebase whenever an ancestor is modified:
1. Either squash directly into the ancestor from `@`:
   ```bash
   jj squash --into <ancestor-change-id> -u [<paths>...]
   ```
2. Or insert a temporary scratch commit right on top of the ancestor, edit, and squash:
   ```bash
   jj new --insert-after <ancestor-change-id>
   # ... make edits ...
   jj squash -u
   # Return to the tip of your stack
   jj new <tip-change-id>
   ```

---

## 3. Rebasing & Stacked Changes

- **Rebase current stack onto latest `trunk()`**:
  ```bash
  jj git fetch
  jj rebase -b @ -d trunk()
  ```
- **Rebase a single commit (and its descendants) onto another commit**:
  ```bash
  jj rebase -s <change-id> -d <destination-change-id>
  ```
- **Extract/reparent a single commit without its descendants** (descendants are rebased onto the moved commit's parent):
  ```bash
  jj rebase -r <change-id> -d <destination-change-id>
  ```
- **Stacked PRs (multiple bookmarks in one stack)**:
  - Create each PR's bookmark at its top commit (`jj bookmark set <child-bm> -r <change-id>`) and push both (`jj git push --bookmark <parent-bm> --bookmark <child-bm>`).
  - Open the child PR targeting the parent bookmark: `gh pr create --base <parent-bm> --head <child-bm> ...`.
  - Once `<parent-bm>` merges into `main`, run `jj git fetch`, `jj rebase -b <child-bm> -d main`, `jj git push --bookmark <child-bm>`, and update the child PR's base to `main` (`gh pr edit <pr-number> --base main`).

---

## 4. First-Class Conflict Resolution

Unlike Git, `jj` never halts mid-rebase on a conflict. It records the conflict in the commit tree and succeeds.

1. **Locate conflicted commits**:
   ```bash
   jj --no-pager log -r 'conflicts()'
   ```
2. **Resolve a conflict in `@-` (or any revision `<rev>`)**:
   - Check out a new working copy on top of the conflicted commit (or if the conflict is in `@-`, inspect the conflicted files directly):
     ```bash
     jj new <conflicted-change-id>
     ```
   - Edit the file(s) containing `<<<<<<<`, `%%%%%%%` / `=======`, `>>>>>>>` markers to resolve the conflict cleanly.
   - Squash the resolution into the conflicted parent:
     ```bash
     jj squash -u
     ```
   - Verify the conflict is gone with `jj --no-pager st`.

---

## 5. Operation Log & Time-Travel Recovery

Every `jj` command is logged atomically in the operation log. Nothing is ever lost to a bad squash, rebase, or abandon.

1. **Undo the most recent operation**:
   ```bash
   jj undo
   ```
2. **Inspect recent operations**:
   ```bash
   jj --no-pager op log -n 15
   ```
3. **Restore the entire repository (commits + bookmarks) to a previous operation ID**:
   ```bash
   jj op restore <operation-id>
   ```

---

## 6. Resolving Divergent Change IDs

If a change ID shows as `divergent` in `jj log` (e.g., two commits share the same Change ID after concurrent rewrites):
1. Run `jj --no-pager log -r 'divergent()'` and note the **Commit IDs** (hashes) of the two versions.
2. Inspect each version with `jj --no-pager show <commit-id>`.
3. Abandon the obsolete commit hash:
   ```bash
   jj abandon <obsolete-commit-id>
   ```
