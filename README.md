![Outlier.org](https://i.imgur.com/vJowpL1.png)

---

# Outlier Engineering Git Challenge

At Outlier, you will be expected to be able to contribute features and fixes without causing conflicts and other version control headaches. An important tool for keeping codebases clean is `git rebase`. This challenge will test your understanding of a basic codebase and your ability to use `git rebase` properly.

## The Challenge

There are two pull requests open on this repo. Each change is in its own branch. The challenge is to use `git rebase` to add both changes to `master`. When you are finished, your `master` branch should have three commits in the following order:

```
* feat: add base64 endpoint
* feat: add user-agent endpoint
* init
```

_ Any errors, missing features, missing tests, or failing tests will disqualify the solution. _

## Instructions

How to attempt this challenge:

1) Create a new repo in your account and note the git url
2) Clone this repo
3) Solve the challenge
4) Set your new repo as the origin: `git remote set-url origin ${your repo url}`
5) Push your solution to your repo

You must follow these steps for your solution to be accepted -- forks or other methods will not be considered.

## Step-by-Step Solution Guide

### Step 1: Clone the Repository
```bash
git clone <this-repo-url>
cd challenge-git
```

### Step 2: Examine the Current State
```bash
# Check all branches including remote branches
git branch -a

# View the commit history
git log --oneline --all --graph
```

### Step 3: Checkout and Examine the Feature Branches
```bash
# Checkout the first feature branch
git checkout <branch-with-user-agent-feature>

# Review the changes
git log --oneline
git diff master

# Checkout the second feature branch
git checkout <branch-with-base64-feature>

# Review the changes
git log --oneline
git diff master
```

### Step 4: Plan the Rebase Strategy
You need to rebase both branches onto master in the correct order. The final commit history should be:
1. init (existing)
2. feat: add user-agent endpoint
3. feat: add base64 endpoint

### Step 5: Rebase the First Feature (user-agent)
```bash
# Checkout the user-agent feature branch
git checkout <user-agent-branch>

# Rebase onto master
git rebase master

# Checkout master
git checkout master

# Fast-forward merge the rebased branch
git merge <user-agent-branch>
```

### Step 6: Rebase the Second Feature (base64)
```bash
# Checkout the base64 feature branch
git checkout <base64-branch>

# Rebase onto the updated master (which now includes user-agent)
git rebase master

# Checkout master
git checkout master

# Fast-forward merge the rebased branch
git merge <base64-branch>
```

### Step 7: Verify the Solution
```bash
# Check the commit history
git log --oneline

# Should show:
# * feat: add base64 endpoint
# * feat: add user-agent endpoint
# * init

# Run tests to ensure everything works
npm install
npm test
```

### Step 8: Push to Your Repository
```bash
# Set your new repo as the origin
git remote set-url origin <your-repo-url>

# Push the solution
git push origin master
```

## Troubleshooting

### Merge Conflicts During Rebase
If you encounter conflicts during rebase:
```bash
# View the conflicted files
git status

# Edit the files to resolve conflicts
# Then stage the resolved files
git add <resolved-files>

# Continue the rebase
git rebase --continue
```

### Wrong Order
If commits are in the wrong order, you can use interactive rebase:
```bash
git rebase -i master~3
# This opens an editor where you can reorder commits
```

### Starting Over
If you make a mistake:
```bash
# Reset master to the initial state
git checkout master
git reset --hard origin/master

# Start the rebase process again
```

## Understanding Git Rebase

Git rebase rewrites commit history by moving commits from one branch onto another. Unlike merge, which creates a merge commit, rebase creates a linear history by replaying commits on top of another branch.

**Key Benefits:**
- Clean, linear history
- Easier to understand project evolution
- No unnecessary merge commits

**When to Use Rebase:**
- Before merging feature branches
- To incorporate upstream changes
- To clean up local commits before sharing

