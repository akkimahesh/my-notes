# Git Useful Commands Guide

## 1. Revert Latest Commit (Safe Rollback)

If code was pushed by mistake to `main` or `staging`:

```bash
git revert HEAD
git push origin main   # Confirm branch before pushing
```

### What it does

* Creates a new commit that reverses the latest commit
* Safe for shared branches
* Keeps Git history intact

### Note

This may remove changes/files from:

* Local branch
* Remote branch

because Git is reversing the previous commit changes.

---

## 2. Undo Latest Commit Without Removing Local Files

If you want to:

* Keep files locally
* Remove latest commit from remote

Use:

```bash
git reset --soft HEAD~1
```

### Then push carefully

```bash
git push --force origin main
```

### What it does

* Removes latest commit
* Keeps all files and changes locally
* Requires force push because remote history changes

⚠️ Use `--force` carefully on shared branches.

---

# Branch Push & Delete Commands

## Push Local `staging` Branch to Remote

```bash
git push -u origin staging
```

### What it does

* Pushes local `staging` branch to remote
* Creates remote branch if it does not exist
* Sets upstream tracking

After this, you can use:

```bash
git push
git pull
```

without specifying branch name.

---

## Delete Remote `staging` Branch

```bash
git push origin --delete staging
```

### What it does

* Deletes `staging` branch from remote repository
* Local branch still remains

---

## Delete Local Branch

```bash
git branch -d staging
```

### What it does

* Deletes local branch safely
* Works only if branch is already merged

---

## Force Delete Local Branch

```bash
git branch -D staging
```

### What it does

* Force deletes local branch
* Deletes even if not merged

---

# Recover Previous Working State After Failed Pull/Build

If:

* `git pull` was done on server
* Build/deployment failed
* Need to rollback previous working code

Use:

```bash
git reflog
```

### Example Output

```bash
HEAD@{0}   # Current state
HEAD@{1}   # Previous working state
```

---

## Rollback to Previous State

```bash
git reset --hard HEAD@{1}
```

or using commit ID:

```bash
git reset --hard def5678
```

### What it does

* Restores repository to previous working commit
* Removes current broken changes completely

⚠️ `--hard` removes:

* Uncommitted changes
* Modified files
* Current working state

Use carefully.

---

# Discard & Unstage Changes (`git restore`)

`git restore` is used to undo uncommitted changes in your working directory, unstage files from the staging area, or restore files from another commit/branch (introduced in Git 2.23 as a clearer alternative to `git checkout --` and `git reset HEAD`).

## Discard Unstaged Changes in Working Directory

If you edited a tracked file by mistake and want to revert it back to the last committed/staged state:

```bash
git restore filename.txt
```

To discard changes across all tracked files in the current directory:

```bash
git restore .
```

### What it does

* Reverts modified tracked files in the working directory
* Does **not** remove untracked (newly created) files
* Keeps commit history untouched

⚠️ Discards uncommitted local modifications permanently (cannot be undone via Git).

---

## Unstage a File (Keep Local Changes)

If you ran `git add` by mistake and want to remove the file from staging without losing your edits:

```bash
git restore --staged filename.txt
```

To unstage all staged files:

```bash
git restore --staged .
```

### What it does

* Removes the file from the staging area (`git add` is undone)
* Keeps all your local file modifications intact in the working directory

---

## Unstage and Discard Changes Together

If you already staged changes (`git add`) and want to completely revert both the staging area and working directory:

```bash
git restore --staged --worktree filename.txt
```

### What it does

* Unstages the file from the index
* Discards local working directory changes back to `HEAD`

⚠️ Permanently removes both staged and unstaged edits for that file.

---

## Restore a File from a Specific Commit or Branch

If you want to pull an older version of a file from a commit or another branch without switching branches:

```bash
git restore --source=HEAD~1 filename.txt
```

or from a commit ID / branch name:

```bash
git restore --source=def5678 filename.txt
git restore --source=main filename.txt
```

### What it does

* Copies the file version from the specified commit/branch into your working directory
* Leaves the change unstaged so you can review and commit it if needed
* Add `--staged` if you also want it staged immediately

---

Relevant software entities:

* Git
* GitHub


