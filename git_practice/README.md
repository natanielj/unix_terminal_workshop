# Level 4 — Git with the UNIX Terminal

This section introduces Git as a **terminal-first tool**.
All tasks must be completed using the command line — no GUI clients.

---

## Objectives

By the end of this level, you should be able to:
- Explain Git’s core data model
- Create clean commits from the terminal
- Use branches safely
- Recover from common mistakes
- Work confidently with remotes

---

## Prerequisites

- Comfortable navigating the filesystem
- Familiarity with files, permissions, and processes
- A `workshop/` directory from earlier levels

---

## Challenge 12 — Initialize a Repository

### Tasks
1. Navigate into `workshop/`
2. Initialize a Git repository
3. Check the repository status
4. Identify untracked files
5. Create a `.gitignore` to ignore:
   - `*.log`
   - `*.tar.gz`

### Concepts
- Repository initialization
- Tracked vs untracked files

---

## Challenge 13 — Staging & Committing

### Tasks
1. Modify an existing file
2. Stage only that file
3. Commit with a descriptive message
4. View the commit history in:
   - Compact form
   - Detailed form

### Concepts
- Staging area
- Commits as snapshots
- Commit intent

---

## Challenge 14 — Inspecting Changes

### Tasks
1. Modify a committed file
2. View unstaged changes
3. Stage the change
4. View staged differences
5. Unstage the file

### Concepts
- Diffing
- Staged vs unstaged changes

---

## Challenge 15 — Undoing Safely

### Tasks
1. Discard changes to a file
2. Undo staging without deleting work
3. Amend the previous commit
4. Verify history after amendment

### Concepts
- Safe undo
- History integrity
- Commit amendment

---

## Challenge 16 — Branching Workflow

### Tasks
1. Create a new branch
2. Switch to it
3. Make and commit a change
4. Switch back to main
5. Merge the branch
6. Delete the merged branch

### Concepts
- Branches as pointers
- Parallel development
- Merging timelines

---

## Challenge 17 — Merge Conflicts (Intentional)

### Tasks
1. Create conflicting changes on two branches
2. Attempt a merge
3. Inspect conflict markers
4. Resolve the conflict manually
5. Complete the merge

### Concepts
- Conflict detection
- Manual resolution
- Merge completion

---

## Challenge 18 — Working with Remotes

### Tasks
1. Add a remote repository
2. Push local commits
3. Pull remote updates
4. Verify branch synchronization

### Concepts
- Local vs remote history
- Push and pull mechanics

---

## Reflection

Answer briefly:
- What does `git status` tell you before every action?
- When would you create a new branch?
- What Git command helped you most when something went wrong?

---

## Completion Criteria

You can:
- Use Git confidently without a GUI
- Explain what each Git command changes
- Recover from mistakes without deleting history
- Read and reason about project history

---

## Reminder

> Always read `git status` before and after every Git command.

