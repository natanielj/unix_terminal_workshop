# UNIX Terminal Workshop — Hands-On Challenge (Levels 1–3)

This workshop is designed to build **practical UNIX terminal fluency** through guided, real-world tasks.  
Complete the challenges in order. Each level builds on the previous one.

> Rules:
> - Use the terminal for all tasks (no GUI file managers).
> - Use `man` pages and `--help` freely.
> - Avoid copy-pasting commands without understanding them.

---

## 🟢 Level 1: Terminal Fundamentals

### Challenge 1 — Navigation Warm-Up
1. Print your current working directory.
2. List all files, including hidden ones.
3. Move into your home directory.
4. Move back to the previous directory using a shortcut.
5. Create a directory named `workshop`.

**Goal:** Demonstrate confident filesystem navigation.

---

### Challenge 2 — File Creation & Inspection
1. Inside `workshop`, create:
   - A file named `notes.txt`
   - A directory named `data`
2. Add at least three lines of text to `notes.txt`.
3. View the file without opening an editor.
4. View only the first and last line of the file.

**Goal:** Understand file creation and safe inspection.

---

### Challenge 3 — Permissions Basics
1. Check the permissions of `notes.txt`.
2. Make the file read-only.
3. Attempt to edit the file and observe the result.
4. Restore write permissions.

**Goal:** Understand UNIX permission bits and enforcement.

---

### Challenge 4 — Finding Files
1. Create three `.txt` files in different directories.
2. Locate all `.txt` files inside `workshop`.
3. Search for a specific word inside `notes.txt`.

**Goal:** Efficient file and content searching.

---

## 🟡 Level 2: Productivity & Power Skills

### Challenge 5 — Pipes & Redirection
1. List all files in `workshop`.
2. Save the output to a file called `file_list.txt`.
3. Append the output again (without overwriting).
4. Display the contents of the file.

**Goal:** Redirect and persist command output.

---

### Challenge 6 — Text Processing
Given a file `data/log.txt`:
1. Display only lines containing the word `ERROR`.
2. Count how many error lines exist.
3. Extract only the second column of the file.
4. Sort the file alphabetically and remove duplicates.

**Goal:** Transform and analyze text streams.

---

### Challenge 7 — Archives & Compression
1. Archive the entire `workshop` directory.
2. Compress the archive.
3. Extract it into a new directory called `restore`.

**Goal:** Package and restore directory structures.

---

### Challenge 8 — Monitoring Changes
1. Create a file called `events.log`.
2. In one terminal, monitor the file in real time.
3. In another terminal, append lines to the file.

**Goal:** Observe live file updates.

---

## 🟠 Level 3: System Awareness & Control

### Challenge 9 — Process Management
1. List all running processes.
2. Identify the process using the most CPU.
3. Start a background process (e.g., sleep command).
4. Bring it back to the foreground.
5. Terminate it safely.

**Goal:** Control and reason about running processes.

---

### Challenge 10 — Environment Variables
1. Print all environment variables.
2. Create a custom variable named `WORKSHOP_LEVEL`.
3. Verify it exists in the current shell.
4. Start a new shell and check if it persists.

**Goal:** Understand shell environments and scope.

---

### Challenge 11 — Disk Usage Investigation
1. Check overall disk usage.
2. Identify the largest directory inside `workshop`.
3. Find the five largest files on your system (excluding permission errors).

**Goal:** Analyze disk usage and resource constraints.

---

## 🧠 Reflection (Optional but Recommended)

- Which commands replaced GUI actions?
- Which pipelines felt most powerful?
- What surprised you about how UNIX tools compose?

---

## ✔ Completion Criteria

You have completed the workshop if you can:
- Navigate and manipulate files confidently
- Search and transform text using pipelines
- Monitor and control system processes
- Reason about disk usage and environment state

---

**Tip:**  
Mastery comes from *composing* commands, not memorizing them.


