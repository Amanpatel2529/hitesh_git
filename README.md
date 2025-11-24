# Git & GitHub Learning Notes
A concise, interview-focused guide to Git and GitHub, based on commonly used commands, workflows, and questions.
> Target audience: Beginners to intermediate developers who want a practical Git/GitHub reference and interview prep notes.
---

## Table of Contents

- [Overview](#overview)
- [Core Concepts](#core-concepts)
- [Getting Started](#getting-started)
- [Working with Changes](#working-with-changes)
- [Branching & Merging](#branching--merging)
- [Remote Repositories & GitHub](#remote-repositories--github)
- [Ignoring Files](#ignoring-files)
- [Stash (Temporary Work)](#stash-temporary-work)
- [Undoing Changes](#undoing-changes)
- [Advanced Commands](#advanced-commands)
- [Hooks & Automation](#hooks--automation)
- [Git vs SVN / Git vs GitHub](#git-vs-svn--git-vs-github)
- [Interview-Focused Topics](#interview-focused-topics)
---

## Overview
Git is a **distributed version control system** that tracks changes in source code and allows multiple developers to collaborate safely on the same project.  
GitHub is a **hosting and collaboration platform** built on top of Git where repositories live remotely, with extra features like pull requests, issues, and code review.

**Why learn Git/GitHub?**
- Track complete history of your code.
- Safely experiment using branches.
- Collaborate with teams and open-source projects.
- Frequently asked in interviews (`Imp for interview`).
---

## Core Concepts
- **Repository (repo)**: A project tracked by Git. Contains a hidden `.git` folder with all metadata and history.
- **Working directory**: Your current files on disk.
- **Staging area (Index)**: Intermediate area where you list changes you want to include in the next commit. (`Imp for interview`)
- **Commit**: A snapshot of your project at a point in time, with:
  - Tracked files state
  - Pointer to parent commit(s)
  - Unique SHA-1 hash
- **Branch**: A movable pointer to a sequence of commits (e.g. `main`, `master`, `feature/login`).
- **HEAD**: Reference to the current checked-out branch/commit.
---

## Getting Started
### 1. Configure Git (one-time, global)
```
  git config --global user.name "Your Name"`
  git config --global user.email "your@email.com"`
  git config --global color.ui auto`
  git config --global core.excludesfile <path-to-global-gitignore>` # optional

```

**Notes**
- Required so commits can be attributed to you. (`Imp for interview`)

### 2. Create or Clone a Repository
**Initialize an existing folder as a Git repo:**
```
cd your-project-folder
git init
```

**Clone an existing remote repository:**
```
  git clone <repo-url>
  git clone <repo-url> <folder-name> # clone into custom folder
```

**Notes**
```
 git init creates the `.git folder; your code can already exist.
 git clone creates a full local copy with entire history. (`Imp for interview`)
```

## Working with Changes
### 1. Check Status & History
``` 
  git status
  git status --short # compact view
  git log`
  git log --oneline # one-line per commit
```

### 2. Stage Files
```
  git add <file>
  git add --all
  git add -A
  git add
```
- **Untracked** files become **staged** when added.
- Staged files are ready for commit.

### 3. Unstage Without Losing Changes
```
git reset <file>
```
- Removes file from staging area, but keeps edits in working directory. (`Imp for interview`)

### 4. View Diffs
-`git diff` # changes not staged
-`git diff --staged` # staged vs last commit

### 5. Commit Changes
-`git commit -m "Meaningful message"`

Commit tracked file changes directly (skipping explicit add)
-`git commit -a -m "Message"`

**Notes**
- Each commit is a restore point.
- Commit messages should describe *what* and ideally *why*.
---

## Branching & Merging
### 1. Branch Basics
-`git branch` # list branches (current marked with *)
-`git branch <name>` # create branch
-`git checkout <name>` # switch branch
-`git checkout -b <name>` # create + switch
-`git branch -d <name>` # delete branch

**Concepts**
- Use a stable `main`/`master` and feature branches (e.g. `feature/auth`).  
- You can switch branches without affecting other branches’ work.

### 2. Merging
From branch that should receive changes (e.g. main)
-`git checkout main`
-`git merge <source-branch>`

**Merge Conflicts**
- Happen when both branches changed the same lines differently.
- Resolution steps:
  1. Open conflicted files and manually keep / edit correct content.
  2. Mark as resolved:
     ```
     git add <resolved-file>
     git commit
     ```
`Imp for interview – branching strategy, merge, conflict handling`
---

## Remote Repositories & GitHub
### 1. Add a Remote
-`git remote add origin <url>` # origin is a conventional name

### 2. Push for the First Time
-`git push --set-upstream origin master` # or main

### 3. Push Subsequent Changes
-`git push origin <branch>` or simply
-`git push`

### 4. Pull vs Fetch
-`git fetch origin` # updates remote-tracking branches only
-`git pull origin <branch>` # fetch + merge into current branch
- `git pull = git fetch + git merge` (`Imp for interview`)
- Prefer `fetch` + manual `merge`/`rebase` when you want more control.

### 5. Remote Branches
-`git branch -a` # local + remote
-`git branch -r` # remote only
-`git checkout <remote-branch>` # creates local tracking branch
-`git push origin <branch>` # push local branch to GitHub

---

## Ignoring Files
Create a `.gitignore` file at repo root:
logs
logs/
*.log
temp
*.tmp
*.notes

**Notes**
- Prevents unintentional staging/committing of build/secret/temp files.
- Global ignore: configure `core.excludesfile` for patterns across all repos.
---

## Stash (Temporary Work)
Use when you want to save current changes and switch branches without committing.
-`git stash` # save tracked changes
-`git stash list` # show stashes
-`git stash pop` # restore top stash and remove it
-`git stash apply` # restore but keep in stash list
-`git stash drop` # delete top stash

**Use case example**
- In the middle of a feature, urgent bugfix on another branch:
  - `git stash`
  - `git checkout bugfix-branch`
  - After fix: `git checkout feature-branch && git stash pop`
`Imp for interview – explain stash use case`
---

## Undoing Changes
### 1. Revert (Safe, Preserves History)
-`git log --oneline`
-`git revert HEAD --no-edit` # revert last commit
-`git revert HEAD~2` # revert commit 2 steps before HEAD
-`git revert <commit-hash>`
- Creates a new commit that undoes the specified commit.
- Recommended for **public branches**. (`Imp for interview – revert vs reset`)

### 2. Reset (Moves Branch Pointer)
-`git reset <commit-hash>` # soft/mixed behavior depends on flags
-`git reset --hard <commit-hash>` # resets index + working tree
- Can discard commits and local changes.
- Use with care, especially if commits are already pushed.

### 3. Amend Last Commit
-`git commit --amend -m "New message" `
- Rewrites the last commit (content/message).
- Avoid amending commits already pushed/shared.

**Interview discussion: why sometimes avoid amend?**
- It rewrites history, which can confuse collaborators and obscure what happened.
- Safer to add a new commit if changes are already public.
---

## Advanced Commands
### 1. Rebase
-`git rebase <new-base>`
- Replays commits on top of a new base, producing a linear history.
- Alternative to merge; good for cleaning feature branch history.
- Avoid rebasing commits that others have already pulled.

### 2. Diffs & Logs for Investigation
-`git diff <branchB>...<branchA>` # changes in A not in B
-`git log <branchB>..<branchA>` # commits in A not in B
-`git log --follow <file>` # history across renames
-`git show <sha>` # show commit or object info
-`git diff-tree -r <hash>` # list changed files in commit
-`git diff-tree --no-commit-id --name-only -r <hash>`

### 3. Bisect (Find Bug-Introducing Commit)
-`git bisect start`
-`git bisect bad` # mark current as bad
-`git bisect good <hash-or-tag>` # mark known good commit

Git chooses a commit: 
 test and mark each:
-`git bisect good`
-`git bisect bad`
-`git bisect reset` # exit bisect mode

- Performs a binary search over history to find the first bad commit.
- Very powerful in regression debugging. (`Imp for interview`)

### 4. Cherry-pick Merge Commit
 - `git cherry-pick -m 1 <merge-commit-sha> `
- `-m 1` chooses which parent to base on when cherry-picking a merge.
---

## Hooks & Automation
Located in `.git/hooks/` in each repo, e.g.:
- `pre-receive`
- `update`
- `post-receive`
- `post-commit`

**Usage ideas**
- Enforce policies (style checks, tests before accepting pushes).
- Trigger CI pipelines or deployments.
- Send notifications on new commits.
`Imp for interview – how to run a script on every push`
---

## Git vs SVN / Git vs GitHub
### Git vs SVN (High-Level)
- Git is **distributed**; SVN is typically **centralized**.
- Git tags are generally immutable; SVN tags can be modified more freely.
- SVN can host multiple projects in a single repo more naturally.
- Git excels with branching/merging and offline workflows.

### Git vs GitHub
- **Git**: the actual version control tool (CLI, installed locally).
- **GitHub**: a remote hosting and collaboration platform built around Git.
`Very Imp for interview – conceptual questions`
---

## Interview-Focused Topics
These are frequently asked or important to explain clearly:
- What is Git? What is GitHub?
- What is a **repository**, **commit**, **branch**, **tag**, **HEAD**?
- **Working directory vs Staging area (Index) vs Repository** (`Imp for interview`).
- How to:
  - Initialize a repo and clone a repo.
  - Stage, commit, and view history.
  - Create, switch, and delete branches.
  - Merge branches and resolve conflicts.
  - Use `git stash` in real scenarios.
  - Undo changes using `revert`, `reset`, `commit --amend`.
  - Explain `git pull` vs `git fetch`.
  - Use `git bisect` to find a bad commit.
  - Use hooks to run scripts on push/commit.
- Conceptual:
  - Pros of distributed VCS.
  - Git vs SVN.
  - Git vs GitHub.
  - Safe operations on public vs local-only history.
---

## How to Use This Repository
- Clone the repo and keep this `README.md` as your **learning reference**.
- Practice each command in a throwaway repository:
  - Create branches, merge them, and intentionally cause conflicts.
  - Use `revert`, `reset`, and `stash` in small experiments.
- Before interviews, skim:
  - [Branching & Merging](#branching--merging)
  - [Remote Repositories & GitHub](#remote-repositories--github)
  - [Undoing Changes](#undoing-changes)
  - [Advanced Commands](#advanced-commands)
  - [Interview-Focused Topics](#interview-focused-topics)

Happy learning and contributing!
