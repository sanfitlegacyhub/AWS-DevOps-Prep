# Git Interview Questions - Complete Guide

## Table of Contents
1. [Basic Git Questions](#basic-git-questions)
2. [Intermediate Git Questions](#intermediate-git-questions)
3. [Advanced Git Questions](#advanced-git-questions)
4. [Scenario-Based Questions](#scenario-based-questions)
5. [Git Workflow Questions](#git-workflow-questions)
6. [Git Best Practices Questions](#git-best-practices-questions)
7. [Troubleshooting Questions](#troubleshooting-questions)

---

## Basic Git Questions

### Q1: What is Git and why is it used?
**Answer:**
Git is a distributed version control system used to track changes in source code during software development. It enables:
- Multiple developers to work on the same project
- Version history tracking
- Branching and merging
- Collaboration and code review
- Backup and recovery

### Q2: What is the difference between Git and GitHub?
**Answer:**
- **Git**: A version control system (software) that runs locally on your machine
- **GitHub**: A cloud-based hosting service for Git repositories (platform)
- Other alternatives: GitLab, Bitbucket, Azure DevOps

### Q3: Explain the three states in Git.
**Answer:**
1. **Working Directory**: Where you modify files
2. **Staging Area (Index)**: Where you prepare files for commit
3. **Repository (.git directory)**: Where Git stores committed snapshots

```bash
Working Directory → (git add) → Staging Area → (git commit) → Repository
```

### Q4: What is the difference between `git pull` and `git fetch`?
**Answer:**
- **`git fetch`**: Downloads changes from remote but doesn't merge them
  ```bash
  git fetch origin
  ```
- **`git pull`**: Downloads and automatically merges changes (fetch + merge)
  ```bash
  git pull origin main
  # Equivalent to:
  git fetch origin
  git merge origin/main
  ```

### Q5: What is a Git repository?
**Answer:**
A Git repository is a storage location for a project that contains:
- All files and folders
- Complete version history
- Branches and tags
- Configuration files
- Located in the `.git` directory

### Q6: How do you initialize a Git repository?
**Answer:**
```bash
# Initialize new repository
git init

# Clone existing repository
git clone https://github.com/user/repo.git
```

### Q7: What is the purpose of `git status`?
**Answer:**
Shows the current state of the working directory and staging area:
- Modified files
- Staged files
- Untracked files
- Current branch
```bash
git status
```

### Q8: How do you stage files in Git?
**Answer:**
```bash
# Stage specific file
git add filename.txt

# Stage all files
git add .

# Stage all files with specific extension
git add *.js

# Stage all modified and deleted files (not new files)
git add -u
```

### Q9: What is a commit in Git?
**Answer:**
A commit is a snapshot of your repository at a specific point in time. It includes:
- Changes made to files
- Commit message
- Author information
- Timestamp
- Unique SHA-1 hash

```bash
git commit -m "Add user authentication feature"
```

### Q10: How do you view commit history?
**Answer:**
```bash
# Basic log
git log

# Compact view
git log --oneline

# With graph
git log --graph --oneline --all

# Last n commits
git log -n 5

# Specific file history
git log filename.txt
```

---

## Intermediate Git Questions

### Q11: What is a branch in Git?
**Answer:**
A branch is a pointer to a specific commit, allowing parallel development. The default branch is usually `main` or `master`.

```bash
# Create branch
git branch feature-branch

# Switch to branch
git checkout feature-branch
# OR
git switch feature-branch

# Create and switch
git checkout -b feature-branch
```

### Q12: Explain the difference between `git merge` and `git rebase`.
**Answer:**

**Git Merge:**
- Creates a new merge commit
- Preserves complete history
- Non-destructive operation
```bash
git checkout main
git merge feature-branch
```

**Git Rebase:**
- Rewrites commit history
- Creates linear history
- Cleaner history but rewrites commits
```bash
git checkout feature-branch
git rebase main
```

**When to use:**
- **Merge**: For public branches, preserving history
- **Rebase**: For local branches, cleaning up history before pushing

### Q13: What is a merge conflict and how do you resolve it?
**Answer:**
A merge conflict occurs when Git cannot automatically merge changes because the same lines were modified in different branches.

**Resolution steps:**
```bash
# 1. Attempt merge
git merge feature-branch
# Conflict occurs

# 2. Check conflicted files
git status

# 3. Open files and look for conflict markers
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> feature-branch

# 4. Edit file to resolve conflict

# 5. Stage resolved files
git add resolved-file.txt

# 6. Complete merge
git commit
```

### Q14: What is `git stash` and when would you use it?
**Answer:**
`git stash` temporarily saves uncommitted changes so you can work on something else.

```bash
# Save current work
git stash
git stash save "Work in progress on feature X"

# List stashes
git stash list

# Apply most recent stash
git stash pop

# Apply specific stash
git stash apply stash@{2}

# Delete stash
git stash drop stash@{0}
```

**Use cases:**
- Switch branches without committing
- Pull latest changes
- Quick context switching

### Q15: What is the difference between `git reset` and `git revert`?
**Answer:**

**Git Reset:**
- Moves HEAD to a previous commit
- Can discard commits
- Three modes: soft, mixed, hard
```bash
git reset --soft HEAD~1   # Keep changes staged
git reset --mixed HEAD~1  # Keep changes unstaged (default)
git reset --hard HEAD~1   # Discard all changes
```

**Git Revert:**
- Creates a new commit that undoes changes
- Preserves history
- Safe for public branches
```bash
git revert commit-hash
```

### Q16: What is a remote repository?
**Answer:**
A remote repository is a version of your project hosted on the internet or network.

```bash
# Add remote
git remote add origin https://github.com/user/repo.git

# View remotes
git remote -v

# Push to remote
git push origin main

# Pull from remote
git pull origin main
```

### Q17: What is `git cherry-pick`?
**Answer:**
Applies a specific commit from one branch to another.

```bash
# Cherry-pick single commit
git cherry-pick abc123

# Cherry-pick multiple commits
git cherry-pick abc123 def456

# Cherry-pick without committing
git cherry-pick -n abc123
```

**Use case:** Apply a bug fix from one branch to another without merging entire branch.

### Q18: What is a Git tag?
**Answer:**
A tag is a reference to a specific commit, typically used for releases.

```bash
# Lightweight tag
git tag v1.0.0

# Annotated tag (recommended)
git tag -a v1.0.0 -m "Version 1.0.0 release"

# List tags
git tag

# Push tags
git push origin v1.0.0
git push origin --tags

# Delete tag
git tag -d v1.0.0
git push origin --delete v1.0.0
```

### Q19: What is `.gitignore`?
**Answer:**
A file that specifies which files/directories Git should ignore.

```gitignore
# Example .gitignore
node_modules/
*.log
.env
.DS_Store
dist/
build/
```

### Q20: How do you undo the last commit?
**Answer:**
```bash
# Keep changes (uncommit but keep files staged)
git reset --soft HEAD~1

# Keep changes unstaged
git reset HEAD~1

# Discard changes completely
git reset --hard HEAD~1

# If already pushed (creates new commit)
git revert HEAD
```

---

## Advanced Git Questions

### Q21: What is `git reflog` and when would you use it?
**Answer:**
`git reflog` shows a log of all reference updates (HEAD movements), useful for recovering lost commits.

```bash
# View reflog
git reflog

# Recover lost commit
git reflog
git checkout abc123
git branch recovered-branch
```

**Use cases:**
- Recover deleted branches
- Undo hard reset
- Find lost commits

### Q22: Explain Git's internal object model.
**Answer:**
Git stores four types of objects:

1. **Blob**: File content
2. **Tree**: Directory structure
3. **Commit**: Snapshot with metadata
4. **Tag**: Named reference to commit

All objects are stored in `.git/objects/` and identified by SHA-1 hash.

```bash
# View object type
git cat-file -t abc123

# View object content
git cat-file -p abc123
```

### Q23: What is a detached HEAD state?
**Answer:**
When HEAD points directly to a commit instead of a branch.

```bash
# Causes detached HEAD
git checkout abc123

# Fix: Create branch from detached HEAD
git checkout -b new-branch

# Or return to branch
git checkout main
```

### Q24: What is `git bisect`?
**Answer:**
Binary search tool to find which commit introduced a bug.

```bash
# Start bisect
git bisect start

# Mark current commit as bad
git bisect bad

# Mark known good commit
git bisect good abc123

# Git will checkout middle commit
# Test and mark as good or bad
git bisect good  # or git bisect bad

# Continue until bug is found

# End bisect
git bisect reset
```

### Q25: What is a submodule in Git?
**Answer:**
A repository embedded inside another repository.

```bash
# Add submodule
git submodule add https://github.com/user/repo.git path/to/submodule

# Clone repository with submodules
git clone --recursive https://github.com/user/repo.git

# Update submodules
git submodule update --init --recursive

# Update to latest
git submodule update --remote
```

### Q26: What is the difference between `git rebase -i` and regular rebase?
**Answer:**
**Interactive rebase** allows you to modify commits:

```bash
git rebase -i HEAD~3
```

Options:
- **pick**: Keep commit
- **reword**: Change commit message
- **edit**: Modify commit
- **squash**: Combine with previous commit
- **fixup**: Like squash but discard message
- **drop**: Remove commit

### Q27: How do you sign commits in Git?
**Answer:**
```bash
# Configure GPG key
git config --global user.signingkey YOUR_GPG_KEY

# Sign single commit
git commit -S -m "Signed commit"

# Sign all commits by default
git config --global commit.gpgsign true

# Verify signature
git log --show-signature
```

### Q28: What is `git worktree`?
**Answer:**
Allows multiple working directories for the same repository.

```bash
# Add worktree
git worktree add ../feature-branch feature-branch

# List worktrees
git worktree list

# Remove worktree
git worktree remove ../feature-branch
```

**Use case:** Work on multiple branches simultaneously without stashing.

### Q29: How do you handle large files in Git?
**Answer:**
Use **Git LFS (Large File Storage)**:

```bash
# Install Git LFS
git lfs install

# Track large files
git lfs track "*.psd"
git lfs track "*.mp4"

# Add .gitattributes
git add .gitattributes

# Commit and push
git commit -m "Add large files"
git push
```

### Q30: What is `git filter-branch`?
**Answer:**
Rewrites Git history (use with caution).

```bash
# Remove file from all history
git filter-branch --tree-filter 'rm -f passwords.txt' HEAD

# Change author email
git filter-branch --env-filter '
if [ "$GIT_AUTHOR_EMAIL" = "old@email.com" ]; then
    export GIT_AUTHOR_EMAIL="new@email.com"
fi' HEAD
```

**Note:** Use BFG Repo-Cleaner for better performance.

---

## Scenario-Based Questions

### Q31: You accidentally committed sensitive data (passwords). How do you remove it?
**Answer:**
```bash
# Method 1: If not pushed yet
git reset --soft HEAD~1
# Remove sensitive data from files
git add .
git commit -m "Remove sensitive data"

# Method 2: If already pushed
# Use BFG Repo-Cleaner
java -jar bfg.jar --delete-files passwords.txt
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Force push (coordinate with team)
git push --force
```

### Q32: How do you sync a forked repository with the original?
**Answer:**
```bash
# Add upstream remote
git remote add upstream https://github.com/original/repo.git

# Fetch upstream changes
git fetch upstream

# Merge upstream changes
git checkout main
git merge upstream/main

# Push to your fork
git push origin main
```

### Q33: Multiple developers are working on the same file. How do you minimize conflicts?
**Answer:**
**Strategies:**
1. **Pull frequently**: `git pull origin main`
2. **Small, focused commits**: Easier to merge
3. **Communication**: Coordinate who works on what
4. **Feature branches**: Isolate work
5. **Code reviews**: Catch conflicts early
6. **Rebase before merge**: `git pull --rebase`

### Q34: You need to apply a hotfix to production while working on a feature. What do you do?
**Answer:**
```bash
# Save current work
git stash save "WIP: Feature X"

# Switch to main branch
git checkout main

# Create hotfix branch
git checkout -b hotfix/critical-bug

# Make fix and commit
git add .
git commit -m "Fix critical bug"

# Merge to main
git checkout main
git merge hotfix/critical-bug

# Push to production
git push origin main

# Return to feature work
git checkout feature-branch
git stash pop
```

### Q35: How do you squash multiple commits into one?
**Answer:**
```bash
# Interactive rebase
git rebase -i HEAD~3

# In editor, change 'pick' to 'squash' for commits to combine
pick abc123 First commit
squash def456 Second commit
squash ghi789 Third commit

# Save and edit commit message
```

### Q36: A team member force-pushed and overwrote your commits. How do you recover?
**Answer:**
```bash
# Find your lost commits
git reflog

# Create branch from your commit
git checkout -b recovery abc123

# Or cherry-pick your commits
git cherry-pick abc123 def456 ghi789

# Communicate with team about force push
```

### Q37: How do you maintain a clean commit history?
**Answer:**
**Best practices:**
```bash
# 1. Rebase before merging
git checkout feature-branch
git rebase main

# 2. Squash commits
git rebase -i HEAD~5

# 3. Amend last commit
git commit --amend

# 4. Use meaningful commit messages
git commit -m "feat: Add user authentication"

# 5. Avoid merge commits in feature branches
git pull --rebase
```

### Q38: How do you handle a situation where `git pull` fails due to local changes?
**Answer:**
```bash
# Option 1: Stash changes
git stash
git pull
git stash pop

# Option 2: Commit changes
git add .
git commit -m "WIP"
git pull

# Option 3: Rebase
git pull --rebase

# Option 4: Discard local changes (careful!)
git reset --hard HEAD
git pull
```

### Q39: How do you revert a merge commit?
**Answer:**
```bash
# Revert merge commit (specify parent)
git revert -m 1 merge-commit-hash

# -m 1: Keep changes from first parent (main branch)
# -m 2: Keep changes from second parent (merged branch)
```

### Q40: How do you split a large commit into smaller ones?
**Answer:**
```bash
# Reset to before the commit (keep changes)
git reset HEAD~1

# Stage and commit in smaller chunks
git add file1.js
git commit -m "Add feature A"

git add file2.js
git commit -m "Add feature B"

git add file3.js
git commit -m "Add feature C"
```

---

## Git Workflow Questions

### Q41: Explain Git Flow workflow.
**Answer:**
**Git Flow** is a branching model with specific branch types:

```
main (production)
├── develop (integration)
│   ├── feature/user-auth
│   ├── feature/payment
│   └── feature/dashboard
├── release/v1.0.0
└── hotfix/critical-bug
```

**Branch types:**
- **main**: Production-ready code
- **develop**: Integration branch
- **feature/***: New features
- **release/***: Release preparation
- **hotfix/***: Production fixes

### Q42: Explain GitHub Flow workflow.
**Answer:**
**GitHub Flow** is simpler:

```
main (production)
├── feature/add-login
├── feature/update-ui
└── bugfix/fix-crash
```

**Process:**
1. Create branch from main
2. Make changes and commit
3. Open pull request
4. Review and discuss
5. Merge to main
6. Deploy

### Q43: What is trunk-based development?
**Answer:**
Developers work on short-lived branches (or directly on main) and merge frequently.

**Benefits:**
- Faster integration
- Fewer merge conflicts
- Continuous integration
- Simpler workflow

**Requirements:**
- Feature flags
- Good CI/CD
- Automated testing

### Q44: How do you handle release branches?
**Answer:**
```bash
# Create release branch
git checkout -b release/v1.0.0 develop

# Bug fixes on release branch
git commit -m "Fix bug in release"

# Merge to main
git checkout main
git merge release/v1.0.0
git tag v1.0.0

# Merge back to develop
git checkout develop
git merge release/v1.0.0

# Delete release branch
git branch -d release/v1.0.0
```

### Q45: What is a pull request (PR)?
**Answer:**
A pull request is a request to merge changes from one branch to another, enabling:
- Code review
- Discussion
- Automated testing
- Approval workflow

**Best practices:**
- Small, focused PRs
- Clear description
- Link to issues
- Request specific reviewers
- Respond to feedback

---

## Git Best Practices Questions

### Q46: What makes a good commit message?
**Answer:**
**Format:**
```
<type>: <subject>

<body>

<footer>
```

**Types:**
- feat: New feature
- fix: Bug fix
- docs: Documentation
- style: Formatting
- refactor: Code restructuring
- test: Tests
- chore: Maintenance

**Example:**
```
feat: Add user authentication module

Implemented JWT-based authentication with refresh tokens.
Added login, logout, and token refresh endpoints.

Closes #123
```

### Q47: How often should you commit?
**Answer:**
**Best practices:**
- Commit frequently (logical units of work)
- Each commit should be atomic (one logical change)
- Commit working code
- Don't commit half-done work (use stash)
- Commit before switching tasks

### Q48: Should you commit directly to main/master?
**Answer:**
**Generally NO**, except for:
- Hotfixes (in some workflows)
- Small projects
- Solo projects

**Better approach:**
- Use feature branches
- Pull requests for review
- Protected main branch
- CI/CD checks before merge

### Q49: How do you protect sensitive data in Git?
**Answer:**
**Strategies:**
1. **Use .gitignore**
```gitignore
.env
*.key
*.pem
config/secrets.yml
```

2. **Environment variables**
```bash
# Don't commit
DATABASE_PASSWORD=secret123

# Commit template
DATABASE_PASSWORD=${DB_PASSWORD}
```

3. **Git-secrets tool**
```bash
git secrets --install
git secrets --register-aws
```

4. **Pre-commit hooks**
```bash
#!/bin/bash
if grep -r "password\s*=\s*['\"]" .; then
    echo "Potential password found!"
    exit 1
fi
```

### Q50: What are Git hooks and how do you use them?
**Answer:**
Git hooks are scripts that run automatically on Git events.

**Common hooks:**
- **pre-commit**: Before commit
- **commit-msg**: Validate commit message
- **pre-push**: Before push
- **post-merge**: After merge

**Example pre-commit hook:**
```bash
#!/bin/bash
# .git/hooks/pre-commit

# Run tests
npm test
if [ $? -ne 0 ]; then
    echo "Tests failed. Commit aborted."
    exit 1
fi

# Run linter
npm run lint
if [ $? -ne 0 ]; then
    echo "Linting failed. Commit aborted."
    exit 1
fi
```

---

## Troubleshooting Questions

### Q51: How do you fix "fatal: refusing to merge unrelated histories"?
**Answer:**
```bash
git pull origin main --allow-unrelated-histories
```

### Q52: How do you resolve "Your branch and 'origin/main' have diverged"?
**Answer:**
```bash
# Option 1: Rebase
git pull --rebase origin main

# Option 2: Merge
git pull origin main

# Option 3: Reset to remote (lose local commits)
git reset --hard origin/main
```

### Q53: How do you fix "error: failed to push some refs"?
**Answer:**
```bash
# Pull first
git pull origin main

# If still fails, force push (careful!)
git push --force origin main

# Better: force with lease (safer)
git push --force-with-lease origin main
```

### Q54: How do you recover a deleted branch?
**Answer:**
```bash
# Find commit hash
git reflog

# Recreate branch
git checkout -b recovered-branch abc123
```

### Q55: How do you fix "detached HEAD" state?
**Answer:**
```bash
# Create branch from current position
git checkout -b new-branch

# Or return to branch
git checkout main
```

---

## Summary

### Key Points for Interviews

1. **Understand Git fundamentals**: Three states, basic commands
2. **Know branching strategies**: Git Flow, GitHub Flow
3. **Master merge vs rebase**: When to use each
4. **Handle conflicts**: Resolution strategies
5. **Use Git safely**: Avoid force push, protect main branch
6. **Write good commits**: Clear messages, atomic changes
7. **Collaborate effectively**: Pull requests, code reviews
8. **Troubleshoot issues**: Common problems and solutions
9. **Security awareness**: Protect sensitive data
10. **Best practices**: Clean history, frequent commits

### Practice Commands
```bash
# Daily workflow
git status
git add .
git commit -m "message"
git push origin branch-name
git pull origin main

# Branching
git checkout -b feature-branch
git merge feature-branch
git branch -d feature-branch

# Troubleshooting
git log --oneline
git reflog
git stash
git reset --hard HEAD
```

---

**Prepared for DevOps/Software Engineering Interviews | Last Updated: 2026**