---
name: git-push
description: Check for local Git changes, commit and push to remote GitHub repository upon getting user's choices for staging and commit message.
---

# Git Push Skill

## Purpose
Automates pushing local changes to remote GitHub repository by reviewing changes, obtaining user inputs and approval during file staging and commit messages, processing to make the push to remote repository.

## When to use
- User wants to commit and push local changes to remote repository
- User wants to view changes, modified, tracked and untracked files.
- User wants to view already staged files.

## Workflow
- Use Claude Code's `AskUserQuestion` tool, to get user's choices during file staging and commit messages and follow the below workflow-

1. Execute `git remote -v` to verify that the remote repository is set up correctly.
   If not, initialise remote repository using below commands:
    - `git init`
    - `git remote add origin <remote-repository-url>`
    - `git branch -M main`
    - `git add .`
    - `git commit -m "Initial commit"`
    - `git push -u origin main`

2. View the current remote branch  using `git branch`.

3. Check for any file changes that needs to be stashed/committed using 'git status' and `git diff --cached`.
Summarise the files changed, tracked, untracked or already stagged.
If there are no changes to commit, then STOP.

4. If there are changes, ask user with clear choices such as specific files, all listed changes, or cancel using Claude Code's `AskUserQuestion` tool. 
Wait for user's input, and then proceed accordingly.
Use `git add .` or `git add <specific-file>`, based on users' selection.
If the user selects files that are already staged, preserve them and explain what will be included.

5. Show a concise summary on what will be committed.

6. Propose a commit message for the changes. Wait for user approval or ask them to provide a commit message, using Claude Code's `AskUserQuestion` tool.

7. Once both staged contents and commit message are approved, commit using the approved message.Do not amend, force push, or commit unrelated staged changes. If unrelated changes were staged before this workflow, stop and ask how to handle them rather than silently including or unstaging them.

8. Commit the changes to the current branch using `git commit -m "<commit-message>"` and push to branch's upstream. Report the current remote state and upstream to user and ask for approval before proceeding.  

## Output
- Report the commit ID, number of committed files, and remote/branch pushed to on successful push.
- On failure, display the error message and suggest possible fixes (e.g., authentication issues, merge conflicts, etc.) to the user.

## Constraints
- Donot change any existing git configuration
- Never include ignored files or files containing secrets and credentials for staging.
- Never include files mentioned under '.gitignore' for staging.
- Inspect files if its content is unclear, and ask user's choice for staging it
- Donot use 'git add .' as an alternative for the users' selection.
- Donot force push or commit any unstagged files
- Never assume branch will always be `main`
- Donot perform rebase or reset automictically.