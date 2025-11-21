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
Validate input branches:
- If `{source-branch-name}` is not provided, return error message and exit.
- If `{source-branch-name}` is provided and does not exist, return error message and exit.
- If `{target-branch-name}` is not provided, set it to `main`.
- If `{target-branch-name}` is provided and does not exist, return error message and exit.
- If source branch is the same as target branch, return error message and exit.

### Step 2: 
 Create a PR to the target branch from the source branch. Look through the PR changes and add PR description including:
- Summary of changes made
- List of critical and high priority issues addressed
- Any important notes for reviewers/exit

