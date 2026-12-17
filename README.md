# Git & GitHub Complete Command Reference

A comprehensive Git handbook covering commands, flags, configurations, branching, merging, remote repositories, troubleshooting, and advanced version control workflows.

---

# 📑 Table of Contents

1. [Introduction to Git](#1-introduction-to-git)
2. [Git Installation & Version](#2-git-installation--version)
3. [Git Global Configuration](#3-git-global-configuration)
4. [Git Repository Commands](#4-git-repository-commands)
5. [Git Add Commands](#5-git-add-commands)
6. [Git Commit Commands](#6-git-commit-commands)
7. [Git Log Commands](#7-git-log-commands)
8. [Git Diff Commands](#8-git-diff-commands)
9. [Git Restore Commands](#9-git-restore-commands)
10. [Git Reset Commands](#10-git-reset-commands)
11. [Git Revert Commands](#11-git-revert-commands)
12. [Git Remove & Rename Commands](#12-git-remove--rename-commands)
13. [Git Branch Commands](#13-git-branch-commands)
14. [Git Switch vs Checkout](#14-git-switch-vs-checkout)
15. [Git Merge Commands](#15-git-merge-commands)
16. [Git Rebase Commands](#16-git-rebase-commands)
17. [Git Cherry-Pick Commands](#17-git-cherry-pick-commands)
18. [Git Stash Commands](#18-git-stash-commands)
19. [Git Remote Commands](#19-git-remote-commands)
20. [Git Fetch Commands](#20-git-fetch-commands)
21. [Git Pull Commands](#21-git-pull-commands)
22. [Git Push Commands](#22-git-push-commands)
23. [Git Tag Commands](#23-git-tag-commands)
24. [Git Show Command](#24-git-show-command)
25. [Git Blame Command](#25-git-blame-command)
26. [Git Grep Command](#26-git-grep-command)
27. [Git Clean Command](#27-git-clean-command)
28. [Git Reflog Commands](#28-git-reflog-commands)
29. [Git Bisect Commands](#29-git-bisect-commands)
30. [Git Archive Command](#30-git-archive-command)
31. [Git Worktree Commands](#31-git-worktree-commands)
32. [Git Submodule Commands](#32-git-submodule-commands)
33. [Git Hooks](#33-git-hooks)
34. [Git .gitignore Configuration](#34-git-gitignore-configuration)
35. [.gitattributes Configuration](#35-gitattributes-configuration)
36. [Git Aliases](#36-git-aliases)
37. [Git Global Options](#37-git-global-options)
38. [Git Authentication & SSH](#38-git-authentication--ssh)
39. [Git Credential Configuration](#39-git-credential-configuration)
40. [Git Conflict Resolution](#40-git-conflict-resolution)
41. [GitHub Pull Request Workflow](#41-github-pull-request-workflow)
42. [Important Git Workflows](#42-important-git-workflows)
43. [Git Troubleshooting](#43-git-troubleshooting)
44. [Advanced Git Commands](#44-advanced-git-commands)
45. [Git Environment Variables](#45-git-environment-variables)
46. [Important Git Configuration Reference](#46-important-git-configuration-reference)
47. [Git Command Safety Reference](#47-git-command-safety-reference)
48. [Git Help & Complete Command Discovery](#48-git-help--complete-command-discovery)
49. [Git Learning Checklist](#49-git-learning-checklist)
50. [Quick Command Cheat Sheet](#50-quick-command-cheat-sheet)

---

# 1. Introduction to Git

Git ek Distributed Version Control System (DVCS) hai jo source code aur files mein hone wale changes ko track karta hai.

### Git ke main concepts

| Concept | Description |
|---|---|
| Repository | Project ka version-controlled storage |
| Working Directory | Jahan hum actual files modify karte hain |
| Staging Area | Commit ke liye selected changes |
| Commit | Changes ka saved snapshot |
| Branch | Development ki separate line |
| Merge | Do branches ke changes combine karna |
| Remote | GitHub jaise server par hosted repository |
| HEAD | Current checkout location ko represent karta hai |
| Tag | Kisi specific commit ko naam dena |
| Stash | Temporary changes save karna |

### Git workflow

```text
Working Directory
       |
       | git add
       v
  Staging Area
       |
       | git commit
       v
 Local Repository
       |
       | git push
       v
 Remote Repository
       |
       | git fetch / pull
       v
 Local Repository
```

---

# 2. Git Installation & Version

### Git version check

```bash
git --version
```

### Git installation

**Ubuntu / Debian**

```bash
sudo apt update
sudo apt install git -y
```

**Fedora**

```bash
sudo dnf install git -y
```

**Windows**

Git for Windows: https://git-scm.com/downloads

**macOS**

```bash
brew install git
```

### Installation verify

```bash
git --version
which git
git --exec-path
```

---

# 3. Git Global Configuration

Git configuration teen levels par available hoti hai.

| Level | File | Scope |
|---|---|---|
| System | `/etc/gitconfig` | Entire system |
| Global | `~/.gitconfig` | Current user |
| Local | `.git/config` | Current repository |
| Worktree | `.git/config.worktree` | Individual worktree (when enabled) |

Priority:

```text
System < Global < Local < Worktree
```

### 3.1 User identity configure karna

```bash
git config --global user.name "Shivam Vashishtha"

git config --global user.email "your-email@example.com"
```

Ye identity commits ke author aur committer information mein use hoti hai.

### 3.2 Default branch configure karna

```bash
git config --global init.defaultBranch main
```

Ab naye repositories ki default branch `main` hogi.

### 3.3 Default editor

```bash
git config --global core.editor "code --wait"
```

Alternative:

```bash
git config --global core.editor "nano"
git config --global core.editor "vim"
```

### 3.4 Line ending configuration

```bash
# Windows
git config --global core.autocrlf true

# Linux
git config --global core.autocrlf input
```

### 3.5 Default pull strategy

```bash
git config --global pull.rebase false
```

Other options:

```bash
git config --global pull.rebase true
git config --global pull.ff only
```

- `false`: Pull par merge-based integration.
- `true`: Pull par rebase-based integration.
- `only`: Sirf fast-forward pull allow karega.

### 3.6 Default push behavior

```bash
git config --global push.default simple
```

### 3.7 Useful configuration

```bash
git config --global color.ui auto
git config --global init.defaultBranch main
git config --global fetch.prune true
git config --global rerere.enabled true
git config --global core.pager less
```

### 3.8 Configuration commands

```bash
# Saari configurations show karo
git config --list

# Configuration source ke saath show karo
git config --list --show-origin

# Configuration scope ke saath show karo
git config --list --show-scope

# Specific configuration read karo
git config user.name

# Global configuration read karo
git config --global user.email

# Configuration set karo
git config --global user.name "Shivam"

# Configuration remove karo
git config --global --unset user.name

# Configuration section remove karo
git config --global --remove-section alias

# Configuration file open karo
git config --global --edit

# Local repository configuration edit karo
git config --local --edit
```

### Configuration flags

| Flag | Meaning |
|---|---|
| `--global` | Current user ki configuration |
| `--system` | System-level configuration |
| `--local` | Repository-level configuration |
| `--worktree` | Worktree-level configuration |
| `--list` | Configurations list |
| `--show-origin` | Configuration ka source |
| `--show-scope` | Configuration ka scope |
| `--get` | Specific value read |
| `--get-all` | Multiple values read |
| `--add` | New value add |
| `--replace-all` | Existing matching values replace |
| `--unset` | Value remove |
| `--unset-all` | All matching values remove |
| `--edit` | Config file edit |

---

# 4. Git Repository Commands

## 4.1 Initialize repository

```bash
git init
```

Existing directory ko Git repository banata hai.

```bash
git init my-project
git init --initial-branch=main my-project
git init --bare my-repo.git
```

Important options:

| Option | Description |
|---|---|
| `-q` | Quiet mode |
| `--bare` | Bare repository create |
| `--initial-branch=NAME` | Initial branch specify |
| `--template=DIR` | Template directory use |
| `--separate-git-dir=DIR` | Git metadata separate location par |
| `--shared` | Shared repository permissions configure |

## 4.2 Clone repository

```bash
git clone REPOSITORY_URL
```

Examples:

```bash
git clone https://github.com/username/project.git

git clone https://github.com/username/project.git my-project

git clone git@github.com:username/project.git
```

Important options:

| Flag | Description |
|---|---|
| `-b, --branch` | Specific branch checkout |
| `--single-branch` | Sirf selected branch fetch |
| `--depth N` | Shallow clone |
| `--no-checkout` | Working tree checkout skip |
| `--bare` | Bare repository clone |
| `--mirror` | Complete mirror clone |
| `--recursive` | Submodules bhi clone |
| `--recurse-submodules` | Submodules initialize aur clone |
| `--filter=blob:none` | Blob data lazy fetch |
| `--origin NAME` | Remote ka custom name |
| `-o NAME` | Origin name specify |
| `--jobs N` | Parallel submodule operations |

Examples:

```bash
# Specific branch
git clone -b develop URL

# Shallow clone
git clone --depth 1 URL

# Single branch clone
git clone --single-branch -b main URL

# Submodules ke saath
git clone --recurse-submodules URL

# Custom directory
git clone URL my-project
```

## 4.3 Repository status

```bash
git status
```

Options:

```bash
git status -s
git status --short
git status -b
git status --branch
git status --ignored
git status --porcelain
git status --porcelain=v1
git status --porcelain=v2
git status -uno
```

| Flag | Meaning |
|---|---|
| `-s` | Short output |
| `-b` | Branch information |
| `--short` | Compact status |
| `--ignored` | Ignored files bhi show |
| `--porcelain` | Script-friendly output |
| `-uno` | Untracked files hide |
| `-uall` | Untracked files individually show |

## 4.4 Repository information

```bash
git rev-parse --show-toplevel
git rev-parse --show-prefix
git rev-parse --git-dir
git rev-parse HEAD
git remote -v
git branch --show-current
git log -1
```

---

# 5. Git Add Commands

`git add` working directory ke changes ko staging area mein add karta hai.

```bash
git add filename.java
git add README.md
git add .
git add -A
git add --all
git add -u
git add *.java
```

### Important flags

| Flag | Description |
|---|---|
| `-A` | All changes stage |
| `--all` | `-A` ka equivalent |
| `-u` | Modified aur deleted tracked files |
| `-p` | Changes ko chunks mein stage |
| `-i` | Interactive staging |
| `-n` | Dry run |
| `-v` | Verbose output |
| `-f` | Ignored files forcefully add |
| `--intent-to-add` | File addition ka intent record |
| `--renormalize` | Tracked files ke line endings normalize |

### Practical examples

```bash
# Current directory ke changes
git add .

# Entire repository ke changes
git add -A

# Sirf tracked files
git add -u

# Specific file
git add src/main.java

# Selected code changes
git add -p

# Ignored file forcefully add
git add -f config/example.txt
```

---

# 6. Git Commit Commands

Commit staged changes ka permanent snapshot create karta hai.

```bash
git commit -m "Initial commit"
```

### Important flags

| Flag | Description |
|---|---|
| `-m` | Commit message |
| `-a` | Modified tracked files automatically stage |
| `-am` | Stage modified tracked files and commit |
| `--amend` | Previous commit modify |
| `--no-edit` | Existing message retain |
| `--allow-empty` | Empty commit allow |
| `--no-verify` | Pre-commit aur commit-msg hooks skip |
| `--author` | Author override |
| `--date` | Author date override |
| `-S` | GPG/SSH signature sign |
| `--no-gpg-sign` | Signing disable |
| `--signoff` | Signed-off-by trailer add |
| `--dry-run` | Commit hone wale changes inspect |
| `-v` | Diff include in commit message editor |

### Examples

```bash
# Normal commit
git commit -m "Add logging"

# Automatically modified tracked files stage + commit
git commit -am "Update logging configuration"

# Previous commit amend
git commit --amend

# Previous commit message change
git commit --amend -m "Updated commit message"

# Empty commit
git commit --allow-empty -m "Trigger CI pipeline"

# Signed-off commit
git commit -s -m "Add feature"

# Signed commit
git commit -S -m "Add feature"
```

**Important:** `git commit -a` untracked files ko stage nahi karta.

---

# 7. Git Log Commands

Git history inspect karne ke liye.

```bash
git log
```

### Important flags

| Flag | Description |
|---|---|
| `--oneline` | One-line commits |
| `--graph` | Branch graph |
| `--all` | All refs |
| `--decorate` | Branch/tag names |
| `-n N` | Latest N commits |
| `-p` | Commit diff show |
| `--stat` | File change statistics |
| `--name-only` | Changed filenames |
| `--name-status` | Change status with filenames |
| `--author` | Author filter |
| `--since` | Starting date |
| `--until` | Ending date |
| `--grep` | Commit message search |
| `-S` | String occurrence changes search |
| `-G` | Regex diff search |
| `--follow` | File rename history follow |
| `--first-parent` | First-parent history |
| `--no-merges` | Merge commits hide |
| `--reverse` | Oldest first |
| `--pretty` | Custom formatting |

### Examples

```bash
git log --oneline

git log --oneline --graph --all --decorate

git log -5

git log --author="Shivam"

git log --since="2026-01-01"

git log --until="2026-12-31"

git log --grep="logging"

git log --stat

git log --name-status

git log -p

git log --follow -- src/main/java/App.java

git log --oneline --no-merges
```

### Custom log format

```bash
git log --pretty=format:"%h | %an | %ad | %s" --date=short
```

Useful placeholders:

| Placeholder | Meaning |
|---|---|
| `%H` | Full commit hash |
| `%h` | Short commit hash |
| `%an` | Author name |
| `%ae` | Author email |
| `%cn` | Committer name |
| `%ce` | Committer email |
| `%ad` | Author date |
| `%cd` | Committer date |
| `%s` | Commit subject |
| `%b` | Commit body |

---

# 8. Git Diff Commands

Changes compare karne ke liye.

```bash
git diff
```

### Important comparisons

```bash
# Working directory vs staging
git diff

# Staging vs latest commit
git diff --cached

# Working directory vs HEAD
git diff HEAD

# Two commits compare
git diff COMMIT1 COMMIT2

# Two branches compare
git diff main develop

# Specific file
git diff -- README.md
```

### Important flags

| Flag | Description |
|---|---|
| `--cached` | Staged changes |
| `--staged` | `--cached` ka alias |
| `--stat` | Summary statistics |
| `--name-only` | Only filenames |
| `--name-status` | File change status |
| `--color` | Colored output |
| `--word-diff` | Word-level difference |
| `--check` | Whitespace errors check |
| `-U N` | Context lines |
| `--ignore-space-change` | Whitespace changes ignore |
| `--ignore-all-space` | All whitespace ignore |
| `--binary` | Binary diff representation |
| `--no-index` | Do ordinary files compare |
| `--quiet` | No output |

---

# 9. Git Restore Commands

Working directory ya staging area ke changes restore karne ke liye.

```bash
git restore filename
```

### Important flags

| Flag | Description |
|---|---|
| `--staged` | Staging se changes remove |
| `--worktree` | Working tree restore |
| `-s, --source` | Source commit specify |
| `-p` | Interactive restore |
| `--ours` | Merge conflict mein ours version |
| `--theirs` | Merge conflict mein theirs version |
| `-W` | Worktree restore |
| `-S` | Index restore |

### Examples

```bash
# Unstaged changes discard
git restore README.md

# All tracked working tree changes restore
git restore .

# File unstage karo
git restore --staged README.md

# Staging aur working tree restore
git restore --staged --worktree README.md

# Specific commit se file restore
git restore --source=HEAD~1 README.md

# Interactive restore
git restore -p README.md
```

**Warning:** Restore karne se uncommitted changes permanently lose ho sakte hain.

---

# 10. Git Reset Commands

Git reset HEAD, staging area aur working directory ko reset karne ke liye use hota hai.

### Three reset modes

| Mode | HEAD | Staging | Working Directory |
|---|---|---|---|
| `--soft` | Reset | Preserve | Preserve |
| `--mixed` | Reset | Reset | Preserve |
| `--hard` | Reset | Reset | Reset |

### Examples

```bash
# Default mixed reset
git reset

# Last commit undo, changes staged rahenge
git reset --soft HEAD~1

# Last commit undo, changes unstaged rahenge
git reset --mixed HEAD~1

# Last commit aur changes discard
git reset --hard HEAD~1

# Specific file unstage
git reset HEAD README.md

# Specific commit par reset
git reset --hard COMMIT_HASH
```

### Important options

| Flag | Description |
|---|---|
| `--soft` | HEAD only |
| `--mixed` | HEAD + Index |
| `--hard` | HEAD + Index + Working Tree |
| `--merge` | Merge-aware reset |
| `--keep` | Local changes preserve karne ki koshish |
| `-p` | Interactive reset |
| `-q` | Quiet mode |
| `--recurse-submodules` | Submodule HEAD reset |

**Warning:** `--hard` uncommitted changes destroy kar sakta hai. Shared commits undo karne ke liye generally `git revert` safer option hai.

---

# 11. Git Revert Commands

Revert ek new commit create karta hai jo previous commit ke changes reverse karta hai.

```bash
git revert COMMIT_HASH
```

### Important flags

| Flag | Description |
|---|---|
| `--no-edit` | Default revert message use |
| `-m N` | Merge commit ka mainline parent |
| `--no-commit` | Revert changes apply, commit nahi |
| `--continue` | Revert continue |
| `--abort` | Revert operation abort |
| `--skip` | Current revert skip |
| `-n` | `--no-commit` ka short form |

### Examples

```bash
git revert HEAD

git revert --no-edit HEAD

git revert --no-commit HEAD

git revert -m 1 MERGE_COMMIT_HASH
```

### Reset vs Revert

| Reset | Revert |
|---|---|
| History move karta hai | New commit create karta hai |
| Local commits undo | Existing changes reverse |
| Shared history rewrite kar sakta hai | Shared branches ke liye safer |
| HEAD position change | HEAD forward move |

---

# 12. Git Remove & Rename Commands

### Remove files

```bash
git rm filename
git rm README.md
git rm -r folder/
git rm --cached config.properties
git rm -f file.txt
```

Important flags:

| Flag | Description |
|---|---|
| `-f` | Force removal |
| `-r` | Recursive removal |
| `--cached` | Git tracking remove, local file preserve |
| `-n` | Dry run |
| `-q` | Quiet |
| `--ignore-unmatch` | Missing file error ignore |

### Rename / Move

```bash
git mv old-name.txt new-name.txt

git mv old-folder new-folder
```

Options:

```bash
git mv -f old.txt new.txt
git mv -k old.txt new.txt
git mv -v old.txt new.txt
```

| Flag | Description |
|---|---|
| `-f` | Force |
| `-k` | Failed moves skip |
| `-v` | Verbose |

---

# 13. Git Branch Commands

Branches independent development lines create karti hain.

### Branch list

```bash
git branch
git branch -a
git branch -r
git branch -v
git branch -vv
```

### Create branch

```bash
git branch feature-logging
git branch develop
```

### Switch branch

```bash
git switch main
git switch develop
```

### Create and switch

```bash
git switch -c feature-logging
```

### Delete branch

```bash
git branch -d feature-logging
git branch -D feature-logging
```

### Rename branch

```bash
git branch -m old-name new-name
```

### Important flags

| Flag | Description |
|---|---|
| `-a` | Local + remote branches |
| `-r` | Remote branches |
| `-v` | Last commit information |
| `-vv` | Upstream information |
| `-d` | Safe delete |
| `-D` | Force delete |
| `-m` | Rename |
| `-M` | Force rename |
| `-c` | Copy branch |
| `-C` | Force copy |
| `--merged` | Already merged branches |
| `--no-merged` | Unmerged branches |
| `--sort` | Sort branches |
| `--show-current` | Current branch |

### Examples

```bash
# Merged branches
git branch --merged main

# Unmerged branches
git branch --no-merged main

# Last commit ke according sort
git branch --sort=-committerdate

# Current branch
git branch --show-current

# Remote tracking information
git branch -vv
```

---

# 14. Git Switch vs Checkout

Modern Git mein branch switching ke liye `git switch` preferred hai.

### Switch commands

```bash
git switch main
git switch develop
git switch -c feature
git switch -
git switch --detach COMMIT_HASH
```

### Checkout commands

```bash
git checkout main

git checkout -b feature

git checkout COMMIT_HASH

git checkout -- README.md
```

### Important checkout flags

| Flag | Description |
|---|---|
| `-b` | New branch create and switch |
| `-B` | Create/reset branch and switch |
| `-f` | Force checkout |
| `-d` | Detached HEAD checkout |
| `--track` | Tracking branch configure |
| `-p` | Interactive patch checkout |
| `--ours` | Conflict mein ours version |
| `--theirs` | Conflict mein theirs version |
| `--orphan` | New orphan branch |

**Note:** `git checkout` branch switching aur file restoration dono karta hai. `switch` aur `restore` in responsibilities ko separate karte hain.

---

# 15. Git Merge Commands

Do branches ke changes combine karne ke liye.

```bash
git switch main
git merge develop
```

### Important flags

| Flag | Description |
|---|---|
| `--no-ff` | Fast-forward disable |
| `--ff-only` | Only fast-forward |
| `--squash` | Changes combine, normal merge commit nahi |
| `--no-commit` | Merge ke baad commit pause |
| `--abort` | Merge abort |
| `--continue` | Conflict resolution ke baad continue |
| `-m` | Merge commit message |
| `-s` | Merge strategy |
| `-X` | Strategy option |
| `--no-edit` | Default message use |
| `--stat` | Merge statistics |

### Examples

```bash
# Normal merge
git merge feature

# Merge commit force
git merge --no-ff feature

# Only fast-forward
git merge --ff-only feature

# Squash merge
git merge --squash feature

# Commit se pehle inspect
git merge --no-commit feature

# Abort merge
git merge --abort
```

### Merge conflict resolution

```bash
# Conflict files identify
git status

# File manually edit karo

# Resolved files stage karo
git add filename

# Merge complete karo
git merge --continue
```

---

# 16. Git Rebase Commands

Rebase commits ko new base par replay karta hai.

```bash
git switch feature
git rebase main
```

### Important flags

| Flag | Description |
|---|---|
| `-i` | Interactive rebase |
| `--continue` | Rebase continue |
| `--abort` | Rebase abort |
| `--skip` | Current commit skip |
| `--onto` | New base specify |
| `--root` | Root commit se rebase |
| `--autosquash` | Fixup/squash commits arrange |
| `--autostash` | Changes temporarily stash |
| `--exec` | Har commit ke baad command run |
| `--rebase-merges` | Merge structure preserve |
| `--keep-base` | Original merge base retain |
| `--update-refs` | Related refs update |

### Examples

```bash
# Normal rebase
git rebase main

# Interactive rebase
git rebase -i HEAD~5

# Rebase abort
git rebase --abort

# Rebase continue
git rebase --continue

# Skip commit
git rebase --skip

# Autosquash
git rebase -i --autosquash HEAD~5

# Rebase with autostash
git rebase --autostash main
```

### Interactive rebase operations

| Operation | Meaning |
|---|---|
| `pick` | Commit retain |
| `reword` | Commit message change |
| `edit` | Commit modify |
| `squash` | Previous commit ke saath combine |
| `fixup` | Message discard karke combine |
| `drop` | Commit remove |
| `exec` | Command execute |
| `break` | Rebase pause |
| `label` | Current position label |
| `reset` | Position reset |
| `merge` | Merge recreate |

**Important:** Public/shared branch par already pushed commits rebase karne se pehle team coordination zaroori hai.

---

# 17. Git Cherry-Pick Commands

Kisi doosri branch ka selected commit current branch par apply karna.

```bash
git cherry-pick COMMIT_HASH
```

### Flags

| Flag | Description |
|---|---|
| `-n` | Commit create na karo |
| `-e` | Commit message edit |
| `-x` | Original commit reference add |
| `-s` | Sign-off |
| `-m N` | Merge commit mainline |
| `--continue` | Continue |
| `--abort` | Abort |
| `--skip` | Skip |
| `--no-commit` | Apply without commit |
| `-S` | Sign commit |

Examples:

```bash
git cherry-pick abc1234

git cherry-pick -x abc1234

git cherry-pick --no-commit abc1234

git cherry-pick A..B

git cherry-pick --continue
```

---

# 18. Git Stash Commands

Temporary changes save karne ke liye.

```bash
git stash
```

### Main commands

```bash
git stash push
git stash list
git stash show
git stash show -p
git stash apply
git stash pop
git stash drop
git stash clear
git stash branch feature
```

### Important flags

| Flag | Description |
|---|---|
| `-u` | Untracked files include |
| `-a` | Ignored files bhi include |
| `-m` | Stash message |
| `-p` | Interactive stash |
| `-k` | Index changes retain |
| `--staged` | Only staged changes stash |
| `--index` | Apply par staging restore |
| `--include-untracked` | Untracked files include |
| `--all` | Untracked + ignored include |

### Examples

```bash
# Named stash
git stash push -m "Work in progress"

# Untracked files ke saath
git stash push -u

# Ignored files bhi
git stash push -a

# Stash list
git stash list

# Latest stash apply
git stash apply

# Apply + stash remove
git stash pop

# Specific stash apply
git stash apply stash@{1}

# Stash inspect
git stash show -p stash@{0}

# Stash delete
git stash drop stash@{0}

# All stashes delete
git stash clear
```

---

# 19. Git Remote Commands

Remote repository ke saath connection manage karne ke liye.

### Remote list

```bash
git remote
git remote -v
```

### Remote add

```bash
git remote add origin https://github.com/username/project.git
```

### Remote rename

```bash
git remote rename origin upstream
```

### Remote remove

```bash
git remote remove origin
```

### Remote URL change

```bash
git remote set-url origin NEW_URL
```

### Remote inspect

```bash
git remote show origin
git remote get-url origin
git remote get-url --all origin
```

### Important flags

| Flag | Description |
|---|---|
| `-v` | URLs show |
| `--fetch` | Rename ke baad fetch |
| `--push` | Push URL show |
| `--all` | All URLs |
| `--add` | Additional URL |
| `--delete` | URL remove |
| `--prune` | Stale branches remove |

---

# 20. Git Fetch Commands

Remote changes download karta hai lekin current working branch automatically merge nahi karta.

```bash
git fetch
git fetch origin
git fetch origin main
```

### Important flags

| Flag | Description |
|---|---|
| `--all` | All remotes fetch |
| `-p` | Prune stale tracking refs |
| `--prune` | Deleted remote branches remove |
| `--tags` | All tags fetch |
| `--no-tags` | Automatic tag fetching disable |
| `--depth N` | Shallow fetch |
| `--unshallow` | Shallow history complete |
| `--dry-run` | Preview |
| `-v` | Verbose |
| `-q` | Quiet |
| `--force` | Ref updates force |
| `--recurse-submodules` | Submodules fetch |
| `--jobs N` | Parallel submodule fetch |

Examples:

```bash
git fetch origin

git fetch --all

git fetch --all --prune

git fetch origin main

git fetch --tags

git fetch --dry-run
```

---

# 21. Git Pull Commands

Remote changes fetch karke current branch mein integrate karta hai.

```bash
git pull
git pull origin main
```

### Important flags

| Flag | Description |
|---|---|
| `--rebase` | Rebase-based integration |
| `--no-rebase` | Merge-based integration |
| `--ff-only` | Only fast-forward |
| `--no-ff` | Merge commit prefer |
| `--no-commit` | Merge commit pause |
| `--no-edit` | Default message |
| `--autostash` | Local changes temporarily stash |
| `--all` | All remotes |
| `--prune` | Prune stale refs |
| `--tags` | Tags fetch |
| `-v` | Verbose |
| `-q` | Quiet |

Examples:

```bash
git pull origin main

git pull --rebase

git pull --no-rebase

git pull --ff-only

git pull --autostash
```

---

# 22. Git Push Commands

Local commits remote repository par upload karta hai.

```bash
git push
git push origin main
```

### Important flags

| Flag | Description |
|---|---|
| `-u` | Upstream set |
| `--set-upstream` | Upstream set |
| `-f` | Force push |
| `--force-with-lease` | Safer force push |
| `--all` | All branches push |
| `--tags` | All tags push |
| `--follow-tags` | Relevant annotated tags push |
| `--delete` | Remote branch delete |
| `--dry-run` | Preview |
| `--atomic` | Atomic ref update |
| `--prune` | Remote par stale refs delete |
| `--mirror` | Mirror refs |
| `--no-verify` | Pre-push hook skip |
| `-v` | Verbose |
| `-q` | Quiet |

Examples:

```bash
# Normal push
git push origin main

# First push with upstream
git push -u origin main

# All branches
git push --all origin

# All tags
git push --tags origin

# Delete remote branch
git push origin --delete feature

# Safer force push
git push --force-with-lease origin feature
```

**Warning:** `--force` shared branch history overwrite kar sakta hai. Prefer `--force-with-lease` when history rewrite is intentional.

---

# 23. Git Tag Commands

Specific commits ko version labels dene ke liye.

```bash
git tag
git tag v1.0.0
git tag -a v1.0.0 -m "Release 1.0"
git tag -d v1.0.0
```

### Important flags

| Flag | Description |
|---|---|
| `-a` | Annotated tag |
| `-s` | Signed tag |
| `-m` | Tag message |
| `-d` | Delete |
| `-l` | List |
| `-f` | Force update |
| `-v` | Verify signature |
| `--sort` | Sorting |
| `--contains` | Commits containing tag |
| `--points-at` | Tags pointing to commit |
| `--merged` | Merged tags |

Examples:

```bash
git tag -a v1.0.0 -m "First release"

git tag -l

git tag --sort=-version:refname

git show v1.0.0

git tag -d v1.0.0

git push origin v1.0.0

git push origin --delete v1.0.0
```

---

# 24. Git Show Command

Commit, tag aur Git objects ka detail inspect karne ke liye.

```bash
git show
git show HEAD
git show COMMIT_HASH
git show v1.0.0
git show --stat HEAD
git show --format=fuller HEAD
```

Useful options:

| Flag | Description |
|---|---|
| `--stat` | Statistics |
| `--summary` | Summary |
| `--format` | Custom output |
| `--pretty` | Pretty output |
| `--name-only` | Filenames |
| `--name-status` | File status |
| `-p` | Patch |
| `--no-patch` | Diff hide |
| `--raw` | Raw diff |
| `--first-parent` | First parent diff |

---

# 25. Git Blame Command

Kis line ko kis commit aur author ne modify kiya, ye pata karne ke liye.

```bash
git blame README.md
```

### Important flags

| Flag | Description |
|---|---|
| `-L` | Specific line range |
| `-w` | Whitespace ignore |
| `-M` | Moved lines detect |
| `-C` | Copied lines detect |
| `-e` | Author email |
| `-s` | Author name hide |
| `--show-stats` | Statistics |
| `--reverse` | Reverse history |

Examples:

```bash
git blame README.md

git blame -L 10,30 README.md

git blame -w README.md

git blame -e README.md
```

---

# 26. Git Grep Command

Tracked files mein text search karne ke liye.

```bash
git grep "logging"
```

### Important flags

| Flag | Description |
|---|---|
| `-n` | Line number |
| `-i` | Case insensitive |
| `-w` | Whole word |
| `-l` | Only filenames |
| `-c` | Match count |
| `-v` | Invert match |
| `-E` | Extended regex |
| `-F` | Fixed string |
| `-I` | Binary files ignore |
| `--cached` | Staging area search |
| `--untracked` | Untracked files search |
| `--recurse-submodules` | Submodules search |

Examples:

```bash
git grep -n "SpringBoot"

git grep -i "error"

git grep -l "password"

git grep -E "ERROR|WARN"
```

---

# 27. Git Clean Command

Untracked files aur directories remove karne ke liye.

```bash
git clean -n
```

### Important flags

| Flag | Description |
|---|---|
| `-n` | Dry run |
| `-f` | Force delete |
| `-d` | Untracked directories |
| `-x` | Ignored files bhi remove |
| `-X` | Sirf ignored files remove |
| `-i` | Interactive mode |
| `-q` | Quiet |

Examples:

```bash
# Preview
git clean -n

# Untracked files delete
git clean -f

# Untracked files and directories
git clean -fd

# Ignored files also
git clean -fdx

# Only ignored files
git clean -fdX

# Interactive
git clean -i
```

**Warning:** `git clean` permanently untracked files delete kar sakta hai. Pehle `-n` use karo.

---

# 28. Git Reflog Commands

Git HEAD aur references ki recent movement history inspect karne ke liye.

```bash
git reflog
```

Examples:

```bash
git reflog

git reflog --all

git reflog show HEAD

git reflog show main

git reflog expire --all
```

### Common recovery scenario

```bash
# Reflog check
git reflog

# Previous commit identify karo
# Example: abc1234

# Recovery branch create karo
git branch recovery abc1234
```

**Note:** Reflog local recovery mechanism hai. Expired aur garbage-collected objects recover karna possible nahi bhi ho sakta.

---

# 29. Git Bisect Commands

Bug introduce karne wala commit identify karne ke liye binary search approach use karta hai.

```bash
git bisect start
git bisect bad
git bisect good COMMIT_HASH
```

### Workflow

```bash
git bisect start

git bisect bad

git bisect good v1.0.0

# Current commit test karo
# Bad ya good mark karo

git bisect good
git bisect bad

# Process finish
git bisect reset
```

### Useful commands

```bash
git bisect log

git bisect replay bisect.log

git bisect skip

git bisect visualize

git bisect run ./test.sh
```

---

# 30. Git Archive Command

Repository snapshot archive generate karne ke liye.

```bash
git archive --format=zip HEAD -o project.zip

git archive --format=tar HEAD -o project.tar
```

Useful flags:

| Flag | Description |
|---|---|
| `--format` | Archive format |
| `-o` | Output file |
| `--prefix` | Archive directory prefix |
| `--remote` | Remote archive |
| `--worktree-attributes` | Working tree attributes |

Example:

```bash
git archive --format=zip --prefix=project/ HEAD -o project.zip
```

---

# 31. Git Worktree Commands

Same repository ke multiple working directories maintain karne ke liye.

```bash
git worktree list

git worktree add ../feature feature

git worktree add -b hotfix ../hotfix main

git worktree remove ../feature

git worktree prune
```

Important options:

| Flag | Description |
|---|---|
| `-b` | New branch |
| `-B` | Create/reset branch |
| `-d` | Detached HEAD |
| `--detach` | Detached worktree |
| `--force` | Force operation |
| `--lock` | Worktree lock |
| `--reason` | Lock reason |
| `--porcelain` | Machine-readable output |
| `--prune` | Stale worktrees clean |

---

# 32. Git Submodule Commands

Ek Git repository ke andar doosri Git repository manage karne ke liye.

```bash
git submodule add REPOSITORY_URL

git submodule init

git submodule update

git submodule update --init --recursive

git submodule status

git submodule deinit PATH
```

Useful flags:

| Flag | Description |
|---|---|
| `--init` | Initialize |
| `--recursive` | Nested submodules |
| `--remote` | Remote branch update |
| `--force` | Force update |
| `--depth N` | Shallow clone |
| `--merge` | Merge update |
| `--rebase` | Rebase update |
| `--checkout` | Checkout update |
| `--jobs N` | Parallel processing |

---

# 33. Git Hooks

Hooks automated scripts hain jo specific Git events par execute hote hain.

Hooks directory:

```bash
.git/hooks/
```

Common hooks:

| Hook | Execution |
|---|---|
| `pre-commit` | Commit se pehle |
| `prepare-commit-msg` | Commit message prepare hone par |
| `commit-msg` | Commit message validate |
| `post-commit` | Commit ke baad |
| `pre-push` | Push se pehle |
| `pre-rebase` | Rebase se pehle |
| `post-checkout` | Checkout ke baad |
| `post-merge` | Merge ke baad |
| `post-rewrite` | Rebase/amend ke baad |
| `post-update` | Server-side update ke baad |
| `pre-receive` | Server receive se pehle |
| `update` | Server par individual ref update |
| `post-receive` | Server receive ke baad |

### Hooks configuration

```bash
git config core.hooksPath .githooks
```

### Hook bypass

```bash
git commit --no-verify -m "message"

git push --no-verify
```

**Note:** `--no-verify` kuch client-side verification hooks bypass karta hai. Har hook bypass nahi hota.

---

# 34. Git .gitignore Configuration

`.gitignore` untracked files ko Git staging se exclude karta hai.

Example:

```gitignore
# Java build files
target/
*.class

# IDE files
.idea/
.vscode/
*.iml

# Logs
logs/
*.log

# Environment files
.env
.env.*

# OS files
.DS_Store
Thumbs.db

# Temporary files
*.tmp
*.bak

# Maven
dependency-reduced-pom.xml

# Build output
build/
dist/
```

### Important patterns

| Pattern | Meaning |
|---|---|
| `*.log` | All log files |
| `logs/` | Logs directory |
| `/target/` | Root target directory |
| `**/target/` | Any nested target directory |
| `!important.log` | Ignore rule exception |
| `temp?.txt` | Single-character wildcard |
| `temp*.txt` | Prefix wildcard |
| `folder/**` | Folder ke andar all contents |

### Important point

Agar file already Git mein tracked hai, `.gitignore` usko automatically untrack nahi karega.

```bash
git rm --cached filename
git commit -m "Stop tracking ignored file"
```

---

# 35. .gitattributes Configuration

File-specific Git behavior control karta hai.

Example `.gitattributes`:

```gitattributes
# Automatic line-ending normalization
* text=auto

# Java files
*.java text diff

# Markdown
*.md text diff

# Shell scripts
*.sh text eol=lf

# Windows batch files
*.bat text eol=crlf

# Binary files
*.png binary
*.jpg binary
*.jar binary
```

### Common attributes

| Attribute | Purpose |
|---|---|
| `text` | Text file handling |
| `eol` | Line-ending format |
| `binary` | Binary behavior |
| `diff` | Diff behavior |
| `merge` | Merge behavior |
| `filter` | Clean/smudge filter |
| `export-ignore` | Archive se exclude |
| `linguist-language` | GitHub language override |

---

# 36. Git Aliases

Frequently used commands ko short names dene ke liye.

### Alias configuration

```bash
git config --global alias.st status

git config --global alias.co checkout

git config --global alias.br branch

git config --global alias.cm commit

git config --global alias.last "log -1 HEAD"

git config --global alias.lg "log --oneline --graph --all --decorate"
```

Usage:

```bash
git st
git co main
git br
git cm -m "Add feature"
git last
git lg
```

### Useful aliases

```bash
git config --global alias.unstage "restore --staged"

git config --global alias.undo "reset --soft HEAD~1"

git config --global alias.visual "log --oneline --graph --all --decorate"
```

---

# 37. Git Global Options

Ye options Git ke multiple commands ke saath use ho sakte hain.

| Flag | Meaning |
|---|---|
| `-C PATH` | Specified directory se Git execute |
| `-c NAME=VALUE` | Command-level config override |
| `--git-dir=PATH` | Git directory specify |
| `--work-tree=PATH` | Working tree specify |
| `--namespace=NAME` | Ref namespace |
| `--exec-path` | Git executable path |
| `--version` | Git version |
| `--help` | Help |
| `--no-pager` | Pager disable |
| `--paginate` | Pager force |
| `--bare` | Bare repository mode |
| `--no-optional-locks` | Optional locks avoid |
| `--literal-pathspecs` | Pathspec wildcard interpretation disable |
| `--glob-pathspecs` | Glob pathspec enable |
| `--icase-pathspecs` | Case-insensitive pathspec |

Examples:

```bash
# Specific directory mein command run
git -C /home/gray/project status

# Single command ke liye config override
git -c user.name="Shivam" commit -m "Test"

# Pager disable
git --no-pager log --oneline

# Help
git --help
```

---

# 38. Git Authentication & SSH

GitHub ke saath SSH authentication setup karne ke liye.

### SSH key generate

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

### SSH agent start

```bash
eval "$(ssh-agent -s)"
```

### SSH key add

```bash
ssh-add ~/.ssh/id_ed25519
```

### Public key display

```bash
cat ~/.ssh/id_ed25519.pub
```

Is public key ko GitHub ke SSH Keys section mein add karo.

GitHub SSH settings:

https://github.com/settings/keys

### Connection test

```bash
ssh -T git@github.com
```

### Repository SSH URL

```bash
git remote set-url origin git@github.com:username/project.git
```

**Security:** Private SSH key (`id_ed25519`) kabhi GitHub par upload ya repository mein commit mat karna. Sirf `.pub` public key share karni hai.

---

# 39. Git Credential Configuration

HTTPS authentication ke liye credential helpers use kiye ja sakte hain.

```bash
# Available helper
git config --global --get-all credential.helper

# Helper configure
git config --global credential.helper cache

# Persistent store (plaintext risk)
git config --global credential.helper store

# Credential helper remove
git config --global --unset-all credential.helper
```

Common helpers:

| Helper | Purpose |
|---|---|
| `cache` | Temporary in-memory credentials |
| `store` | Credentials file mein store |
| `manager` | Git Credential Manager |
| `manager-core` | Older GCM configuration |

GitHub HTTPS authentication ke liye account password ki jagah Personal Access Token (PAT) ya supported credential manager use karo.

---

# 40. Git Conflict Resolution

Merge, rebase ya cherry-pick ke time conflicts aa sakte hain.

Conflict example:

```text
<<<<<<< HEAD
Current branch code
=======
Incoming branch code
>>>>>>> feature
```

### Conflict resolution workflow

```bash
# Conflicted files check
git status

# File manually resolve karo

# Resolved file stage
git add filename

# Merge continue
git merge --continue

# Rebase continue
git rebase --continue

# Cherry-pick continue
git cherry-pick --continue
```

### Conflict abort commands

```bash
git merge --abort

git rebase --abort

git cherry-pick --abort
```

### Conflict configuration

```bash
git config --global merge.conflictStyle zdiff3
```

Conflict styles:

- `merge`: Basic conflict markers.
- `diff3`: Base version bhi show.
- `zdiff3`: Improved diff3 format.

---

# 41. GitHub Pull Request Workflow

Pull Request GitHub ka feature hai, Git ka native command nahi.

Typical workflow:

```bash
# Main branch update
git switch main
git pull origin main

# Feature branch create
git switch -c feature/logging

# Changes stage
git add .

# Commit
git commit -m "Add application logging"

# Push
git push -u origin feature/logging
```

Ab GitHub par Pull Request create karo.

### Pull Request lifecycle

```text
Feature Branch
      |
      v
    Commit
      |
      v
     Push
      |
      v
 Pull Request
      |
      v
 Code Review
      |
      v
   Approval
      |
      v
    Merge
      |
      v
  Main Branch
```

---

# 42. Important Git Workflows

## 42.1 First-time GitHub repository setup

```bash
git init

git config user.name "Shivam Vashishtha"

git config user.email "your-email@example.com"

git add .

git commit -m "Initial commit"

git branch -M main

git remote add origin https://github.com/username/project.git

git push -u origin main
```

## 42.2 Daily development workflow

```bash
git status

git pull --rebase

git switch -c feature/new-feature

# Code changes

git add .

git diff --cached

git commit -m "Add new feature"

git push -u origin feature/new-feature
```

## 42.3 Existing project update

```bash
git status

git add .

git commit -m "Update project documentation"

git push
```

## 42.4 Feature branch merge

```bash
git switch main

git pull origin main

git merge feature/new-feature

git push origin main

git branch -d feature/new-feature
```

## 42.5 Last commit undo

```bash
# Changes staged rahenge
git reset --soft HEAD~1

# Changes unstaged rahenge
git reset HEAD~1

# Shared commit reverse
git revert HEAD
```

## 42.6 Remote branch update

```bash
git fetch --all --prune

git branch -a

git switch -c feature origin/feature
```

---

# 43. Git Troubleshooting

| Problem | Solution |
|---|---|
| Author identity unknown | `git config --global user.name` |
| Remote already exists | `git remote set-url origin URL` |
| Nothing to commit | `git status` |
| Push rejected | `git pull --rebase` |
| Non-fast-forward error | Fetch and integrate remote changes |
| Merge conflict | Manually resolve and continue |
| Wrong commit message | `git commit --amend` |
| File accidentally staged | `git restore --staged FILE` |
| Untracked files | `git status --short` |
| Wrong branch | `git switch BRANCH` |
| Deleted local branch | `git reflog` |
| Ignored file not added | `git add -f FILE` |
| Remote branch not visible | `git fetch --all` |
| Credential error | Check authentication / credential helper |
| Large repository | Consider shallow or partial clone |

### Useful diagnostics

```bash
git status

git remote -v

git branch -vv

git log --oneline --graph --all

git reflog

git config --list --show-origin

git fsck --full

git count-objects -vH

git check-ignore -v filename
```

---

# 44. Advanced Git Commands

Ye commands advanced troubleshooting, repository maintenance aur low-level inspection mein useful hain.

| Command | Purpose |
|---|---|
| `git fsck` | Repository integrity check |
| `git gc` | Repository cleanup |
| `git prune` | Unreachable objects cleanup |
| `git count-objects` | Object storage statistics |
| `git cat-file` | Git objects inspect |
| `git hash-object` | Object hash calculate/store |
| `git ls-files` | Tracked files list |
| `git ls-tree` | Tree contents inspect |
| `git ls-remote` | Remote refs list |
| `git rev-parse` | Commit/ref resolution |
| `git merge-base` | Common ancestor identify |
| `git name-rev` | Revision name |
| `git show-ref` | References list |
| `git symbolic-ref` | Symbolic references inspect |
| `git update-ref` | References update |
| `git for-each-ref` | Ref iteration |
| `git filter-repo` | Repository history rewrite (external tool) |
| `git notes` | Commits ke saath additional notes |
| `git replace` | Object replacement |
| `git rerere` | Reuse recorded conflict resolutions |
| `git maintenance` | Repository maintenance |
| `git verify-commit` | Commit signature verification |
| `git verify-tag` | Tag signature verification |
| `git bundle` | Repository transfer archive |
| `git request-pull` | Pull request summary generate |
| `git range-diff` | Commit series compare |
| `git shortlog` | Commit summary by author |

### Examples

```bash
# Integrity
git fsck --full

# Repository size
git count-objects -vH

# Tracked files
git ls-files

# Remote references
git ls-remote origin

# Common ancestor
git merge-base main develop

# Commit object details
git cat-file -p HEAD

# Maintenance
git maintenance run

# Conflict resolution reuse
git rerere
```

---

# 45. Git Environment Variables

Git behavior kuch environment variables se bhi control hota hai.

| Variable | Purpose |
|---|---|
| `GIT_DIR` | Git metadata directory |
| `GIT_WORK_TREE` | Working tree path |
| `GIT_INDEX_FILE` | Alternate index file |
| `GIT_AUTHOR_NAME` | Author name |
| `GIT_AUTHOR_EMAIL` | Author email |
| `GIT_COMMITTER_NAME` | Committer name |
| `GIT_COMMITTER_EMAIL` | Committer email |
| `GIT_EDITOR` | Commit editor |
| `GIT_PAGER` | Output pager |
| `GIT_TRACE` | Trace information |
| `GIT_TRACE_SETUP` | Repository setup tracing |
| `GIT_TRACE_PERFORMANCE` | Performance tracing |
| `GIT_SSH_COMMAND` | SSH command override |
| `GIT_CONFIG_GLOBAL` | Global config file override |
| `GIT_CONFIG_SYSTEM` | System config file override |
| `GIT_OPTIONAL_LOCKS` | Optional locking control |

Examples:

```bash
GIT_TRACE=1 git status

GIT_EDITOR=nano git commit

GIT_PAGER=cat git log
```

---

# 46. Important Git Configuration Reference

Frequently used configuration keys:

| Configuration | Purpose |
|---|---|
| `user.name` | Commit author name |
| `user.email` | Commit author email |
| `init.defaultBranch` | Default initial branch |
| `core.editor` | Default editor |
| `core.autocrlf` | Line ending handling |
| `core.filemode` | Executable permission tracking |
| `core.ignorecase` | Case sensitivity behavior |
| `core.hooksPath` | Hooks directory |
| `core.excludesFile` | Global ignore file |
| `color.ui` | Colored output |
| `pull.rebase` | Pull strategy |
| `pull.ff` | Fast-forward behavior |
| `push.default` | Default push behavior |
| `push.autoSetupRemote` | Automatic upstream setup |
| `fetch.prune` | Remove stale tracking refs |
| `fetch.pruneTags` | Prune stale tags |
| `merge.conflictStyle` | Conflict presentation |
| `merge.tool` | Merge tool |
| `diff.tool` | Diff tool |
| `rerere.enabled` | Reuse conflict resolution |
| `commit.gpgSign` | Automatic commit signing |
| `tag.gpgSign` | Automatic tag signing |
| `credential.helper` | Credential management |
| `gc.auto` | Automatic garbage collection |
| `advice.statusHints` | Git advice messages |
| `help.autocorrect` | Help command autocorrection |

### Example complete global config

```ini
[user]
    name = Shivam Vashishtha
    email = your-email@example.com

[init]
    defaultBranch = main

[core]
    editor = nano
    autocrlf = input
    excludesFile = ~/.gitignore_global

[color]
    ui = auto

[pull]
    rebase = false

[push]
    default = simple
    autoSetupRemote = true

[fetch]
    prune = true

[merge]
    conflictStyle = zdiff3

[rerere]
    enabled = true
```

Is configuration ko `~/.gitconfig` mein rakh sakte ho. Apni existing configuration ko overwrite karne ke bajaye carefully merge karna.

---

# 47. Git Command Safety Reference

Kuch commands use karte waqt extra caution zaroori hai.

| Command | Risk | Reason |
|---|---|---|
| `git reset --hard` | High | Local changes discard |
| `git clean -fdx` | High | Untracked + ignored files delete |
| `git push --force` | High | Remote history overwrite |
| `git branch -D` | Medium | Unmerged branch delete |
| `git rebase` | Medium | Commit history rewrite |
| `git commit --amend` | Medium | Previous commit replace |
| `git filter-repo` | High | Repository history rewrite |
| `git stash clear` | High | All stashes delete |
| `git reflog expire` | High | Recovery references expire |
| `git gc --prune=now` | High | Unreachable objects cleanup |

Golden rules:

1. Destructive command se pehle `git status` check karo.
2. Important changes ka backup rakho.
3. Shared branch par force push avoid karo.
4. `git clean` se pehle dry run karo.
5. Public history rewrite karne se pehle team ko inform karo.

---

# 48. Git Help & Complete Command Discovery

Git ke har installed command aur uske flags discover karne ke liye ye commands bahut important hain.

### All available commands

```bash
git help -a
```

### All available guides

```bash
git help -g
```

### Global help

```bash
git help
```

### Specific command help

```bash
git help commit

git help push

git help rebase

git help config
```

### Short command help

```bash
git commit -h

git push -h

git branch -h

git log -h
```

### Complete documentation

```bash
git help --all
```

### Configuration documentation

```bash
git help config
```

### Git reference documentation

https://git-scm.com/docs

### Official Git Book

https://git-scm.com/book/en/v2

**Important:** `git help -a` available commands discover karta hai, aur `git <command> -h` us command ke supported options dikhata hai. Installed Git version ke according options differ kar sakte hain.

---

# 49. Git Learning Checklist

## Beginner

- [ ] Git installation
- [ ] Git configuration
- [ ] git init
- [ ] git clone
- [ ] git status
- [ ] git add
- [ ] git commit
- [ ] git log
- [ ] git diff
- [ ] .gitignore

## Intermediate

- [ ] Branch management
- [ ] git switch
- [ ] git merge
- [ ] git rebase
- [ ] git stash
- [ ] git reset
- [ ] git revert
- [ ] Remote repositories
- [ ] git fetch
- [ ] git pull
- [ ] git push
- [ ] Merge conflict resolution
- [ ] Git tags

## Advanced

- [ ] Interactive rebase
- [ ] Cherry-pick
- [ ] Reflog recovery
- [ ] Bisect
- [ ] Git hooks
- [ ] Git aliases
- [ ] SSH authentication
- [ ] Git worktree
- [ ] Git submodules
- [ ] Git object model
- [ ] Repository maintenance
- [ ] Signed commits
- [ ] Advanced configuration

---

# 50. Quick Command Cheat Sheet

| Task | Command |
|---|---|
| Initialize | `git init` |
| Clone | `git clone URL` |
| Status | `git status` |
| Add all | `git add -A` |
| Commit | `git commit -m "message"` |
| History | `git log --oneline` |
| Difference | `git diff` |
| Unstage | `git restore --staged FILE` |
| Discard changes | `git restore FILE` |
| Branch list | `git branch -a` |
| New branch | `git switch -c NAME` |
| Switch branch | `git switch NAME` |
| Merge | `git merge BRANCH` |
| Rebase | `git rebase BRANCH` |
| Stash | `git stash` |
| Stash apply | `git stash pop` |
| Remote list | `git remote -v` |
| Fetch | `git fetch --all` |
| Pull | `git pull` |
| Push | `git push` |
| Set upstream | `git push -u origin BRANCH` |
| Tag | `git tag -a v1.0 -m "Release"` |
| Undo commit | `git reset --soft HEAD~1` |
| Reverse commit | `git revert HEAD` |
| Recovery | `git reflog` |
| Clean preview | `git clean -n` |
| Ignore check | `git check-ignore -v FILE` |

---

# Final Mental Model

Git ko effectively samajhne ke liye in five areas ko yaad rakho:

1. **Configuration:** Git ka behavior aur user identity control karna.
2. **Local Version Control:** Add, Commit, Log, Diff, Reset, Restore.
3. **Branch Management:** Branch, Switch, Merge, Rebase, Cherry-pick.
4. **Remote Collaboration:** Remote, Fetch, Pull, Push, Tags.
5. **Advanced Operations:** Stash, Reflog, Bisect, Hooks, Worktree, Submodules.

Git sirf code save karne ka tool nahi hai. Ye software development mein version control, collaboration, change tracking aur release management ka fundamental tool hai.

---

**Maintained by:** Shivam Vashishtha

**Category:** Development Tools | Version Control | Git & GitHub

**Purpose:** Practical Git command reference and continuous learning.
