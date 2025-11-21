# Git Stash Commands - Complete Guide

## Table of Contents

- [What is Git Stash?](#what-is-git-stash)
- [Core Stashing Commands](#core-stashing-commands)
- [Viewing Stashed Changes](#viewing-stashed-changes)
- [Applying Stashed Changes](#applying-stashed-changes)
- [Stash Management](#stash-management)
- [Advanced Commands](#advanced-commands)
- [Common Workflows](#common-workflows)

---

## What is Git Stash?

Git stash is a powerful utility that temporarily shelves (or "stashes") changes in your working directory and staging area without committing them. Think of it as a temporary clipboard for your uncommitted work.

**When to use it:**

- You need to switch branches but aren't ready to commit
- You want to pull latest changes without conflicts
- You need to quickly test something on a clean working directory
- You want to save experimental changes for later

---

## Core Stashing Commands

### Creating a Stash

```bash
git stash push -m "message" --include-untracked --all
```

**What it does:** Saves your current changes (both staged and unstaged) onto a stash stack, giving you a clean working directory.

**Word-by-word breakdown:**

| Word                  | Meaning                                                                                            |
| --------------------- | -------------------------------------------------------------------------------------------------- |
| `git`                 | Invokes the Git version control system                                                             |
| `stash`               | The subcommand to interact with stash functionality                                                |
| `push`                | Explicitly saves the current state onto the stash stack (default behavior)                         |
| `-m "message"`        | Attaches a custom, descriptive message to the stash entry for easy identification later            |
| `--include-untracked` | Also saves untracked files (new files not yet added to Git) into the stash                         |
| `--all`               | Includes all ignored and untracked files in the stash (more aggressive than `--include-untracked`) |

**When to use it:** When you want maximum control and clarity over what you're stashing, especially when working with untracked files.

**Shorthand alternatives:**

```bash
git stash                    # Simple stash (tracked files only)
git stash save "message"     # Deprecated but still widely used
git stash -u                 # Include untracked files
```

---

## Viewing Stashed Changes

### List All Stashes

```bash
git stash list
```

**What it does:** Displays a history of all stashed entries in a LIFO (Last In, First Out) stack format.

**Word-by-word breakdown:**

| Word    | Meaning                                                                   |
| ------- | ------------------------------------------------------------------------- |
| `git`   | Invokes Git                                                               |
| `stash` | The stash subcommand                                                      |
| `list`  | Shows all stash entries with their index, originating branch, and message |

**When to use it:** Before applying or dropping stashes, to see what you have saved and identify the correct stash entry.

**Example output:**

```
stash@{0}: On main: WIP on feature X
stash@{1}: On develop: Experimental UI changes
stash@{2}: On main: Bug fix attempt
```

---

### Inspect a Specific Stash

```bash
git stash show -p stash@{n}
```

**What it does:** Displays the detailed changes (diff) contained in a specific stash entry.

**Word-by-word breakdown:**

| Word        | Meaning                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------- |
| `git`       | Invokes Git                                                                                 |
| `stash`     | The stash subcommand                                                                        |
| `show`      | Displays a summary diff of a stash entry                                                    |
| `-p`        | (--patch) Shows the full difference (patch content), not just a file summary                |
| `stash@{n}` | Specifies which stash entry to show (e.g., `stash@{1}`). Omit for most recent (`stash@{0}`) |

**When to use it:** When you need to review what changes are in a stash before applying it, especially if you have multiple stashes.

**Example:**

```bash
git stash show -p stash@{1}   # Show full diff of second stash
git stash show stash@{0}       # Show summary of most recent stash
```

---

## Applying Stashed Changes

### Apply and Keep Stash

```bash
git stash apply stash@{n}
```

**What it does:** Restores changes from the stash to your working directory while keeping the stash entry in the list for future use.

**Word-by-word breakdown:**

| Word        | Meaning                                                                      |
| ----------- | ---------------------------------------------------------------------------- |
| `git`       | Invokes Git                                                                  |
| `stash`     | The stash subcommand                                                         |
| `apply`     | Takes changes from a stash and applies them to the current working directory |
| `stash@{n}` | The index of the specific stash to apply. Omit to apply `stash@{0}`          |

**When to use it:** When you want to apply the same stashed changes to multiple branches, or when you're not sure if the application will be successful and want to keep the stash as a backup.

**Example:**

```bash
git stash apply              # Apply most recent stash
git stash apply stash@{2}    # Apply third stash from the list
```

---

### Apply and Remove Stash

```bash
git stash pop stash@{n}
```

**What it does:** Restores changes from the stash to your working directory AND removes the entry from the stash list in one operation.

**Word-by-word breakdown:**

| Word        | Meaning                                                                                              |
| ----------- | ---------------------------------------------------------------------------------------------------- |
| `git`       | Invokes Git                                                                                          |
| `stash`     | The stash subcommand                                                                                 |
| `pop`       | Applies the changes to the working directory and then deletes the entry from the stack if successful |
| `stash@{n}` | The index of the specific stash to apply and drop. Omit to pop `stash@{0}`                           |

**When to use it:** When you're confident about applying the stash and don't need to keep it afterwards. This is the most common workflow for temporary work interruptions.

**Important note:** If there are conflicts during `pop`, the stash is NOT removed automatically, allowing you to resolve conflicts and try again.

**Example:**

```bash
git stash pop                # Pop most recent stash
git stash pop stash@{1}      # Pop second stash from the list
```

---

## Stash Management

### Delete a Specific Stash

```bash
git stash drop stash@{n}
```

**What it does:** Permanently removes a single stash entry from the list.

**Word-by-word breakdown:**

| Word        | Meaning                                                          |
| ----------- | ---------------------------------------------------------------- |
| `git`       | Invokes Git                                                      |
| `stash`     | The stash subcommand                                             |
| `drop`      | Removes a single entry from the stash list (generally permanent) |
| `stash@{n}` | The specific index to remove. Omit to drop `stash@{0}`           |

**When to use it:** When you've applied a stash using `apply` and no longer need it, or when you want to clean up obsolete stashes.

**Example:**

```bash
git stash drop stash@{2}     # Delete third stash
git stash drop               # Delete most recent stash
```

---

### Clear All Stashes

```bash
git stash clear
```

**What it does:** Deletes every single stash entry from the repository simultaneously.

**Word-by-word breakdown:**

| Word    | Meaning                          |
| ------- | -------------------------------- |
| `git`   | Invokes Git                      |
| `stash` | The stash subcommand             |
| `clear` | Empties the entire stash history |

**When to use it:** When you want to start fresh and remove all stashed changes. **Use with extreme caution** as this action is permanent and cannot be undone.

---

## Advanced Commands

### Create Branch from Stash

```bash
git stash branch <new_branch_name> stash@{n}
```

**What it does:** Creates a new branch starting from the commit where the stash was originally made, applies the stashed changes to it, and then drops the stash. This is the cleanest way to resume work from a stash.

**Word-by-word breakdown:**

| Word                | Meaning                                                                    |
| ------------------- | -------------------------------------------------------------------------- |
| `git`               | Invokes Git                                                                |
| `stash`             | The stash subcommand                                                       |
| `branch`            | Creates and checks out a new branch based on the stash's origin point      |
| `<new_branch_name>` | The name for the newly created branch                                      |
| `stash@{n}`         | The index of the stash to apply to the new branch. Omit to use `stash@{0}` |

**When to use it:** When you realize your stashed changes deserve their own feature branch, or when applying a stash to your current branch causes conflicts. This command applies the stash at the exact commit it was created, eliminating many potential conflicts.

**Example:**

```bash
git stash branch feature-new-ui stash@{0}
```

---

### Create Stash Object (Low-Level)

```bash
git stash create
```

**What it does:** Creates a new stash commit object and returns its SHA-1 hash, but does NOT store it in the reflog or modify your working directory.

**When to use it:** Primarily for scripting or debugging. This is an extremely low-level command rarely used in normal workflows.

---

### Store Stash Object (Low-Level)

```bash
git stash store <commit>
```

**What it does:** Takes a previously created stash commit SHA-1 (from `git stash create`) and stores it correctly in the repository's stash reference history.

**When to use it:** As a companion to `git stash create` for advanced scripting scenarios.

---

## Common Workflows

### Quick Context Switch

```bash
# Save your work
git stash push -m "WIP: feature X"

# Switch branches and do other work
git checkout main
# ... do work ...

# Return to original work
git checkout feature-branch
git stash pop
```

### Stash Untracked Files

```bash
# Include new files you haven't added yet
git stash push -u -m "Including new config files"
```

### Apply Stash to Multiple Branches

```bash
# Keep the stash for reuse
git stash apply
git checkout other-branch
git stash apply
git stash drop  # Clean up when done
```

### Resolve Stash Applied to Wrong Branch

```bash
# Create a proper branch for the stashed work
git stash branch correct-feature-branch
```

### Clean Slate Testing

```bash
# Temporarily hide all changes
git stash -u

# Test something on clean directory
# ... testing ...

# Restore your work
git stash pop
```

---

## Pro Tips

1. **Always use descriptive messages** with `-m` flag to make `git stash list` readable
2. **Use `git stash show -p` before applying** to preview changes and avoid surprises
3. **Prefer `pop` over `apply`** unless you specifically need to keep the stash
4. **Regular cleanup** with `git stash drop` prevents a cluttered stash list
5. **Use `git stash branch`** when stash conflicts arise instead of manual conflict resolution
6. **Stash index is 0-based** so `stash@{0}` is the most recent, `stash@{1}` is second, etc.

---

## Summary

Git stash is your safety net for uncommitted work. Master these commands to seamlessly switch contexts, experiment fearlessly, and maintain a clean working directory without losing your progress.
