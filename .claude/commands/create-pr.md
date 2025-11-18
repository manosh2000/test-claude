---
description: Create PR implementing critical and high priority fixes.
allowed-tools: [Github, Read, Write, Edit, Bash, Glob, Grep, SlashCommand]
---

# Create PR

Implements Critical and High priority fixes from story review feedback.

## Usage

```bash
/create-pr [source-branch-name] [target-branch-name (optional)]
```

Example: `/create-pr test-branch` creates a PR from `test-branch` to `main` (default).

## Process

### Step 1: 
   - If the target branch is not provided or branch doesnt exists, set it to `main`. 
   - Ensure the source branch exists and is up to date with the latest changes.
   - If source branch does not exist, return error message and exit.


### Step 2: 
 Create a PR to the target branch from the source branch. Look through the PR changes and add PR description including:
- Summary of changes made
- List of critical and high priority issues addressed
- Any important notes for reviewers/exit

