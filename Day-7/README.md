# Day 7: Git Merge Types, Branch Deletion & Merge Conflicts
**Roll Number:** STU-00061

---

### **1. Understanding Git Merge Types & Merge Conflicts (Student Guide)**

#### What is a Git Merge Conflict?
A **Merge Conflict** happens when two branches (like `branch-A` and `branch-B`) edit the **exact same line** in the same file (for example, `greetings.txt`). When you try to merge them together, Git stops and asks you to choose which change to keep because it cannot automatically decide which version is right.

#### Simple Real-World Example: Two Students Editing the Same Line
Imagine two students, **Student A (`branch-A`)** and **Student B (`branch-B`)**, both open the same shared file (`greetings.txt`) containing `Hello World!`:
- **Student A** edits Line 1 to `Hello World!-A` and saves it.
- **Student B** edits the same Line 1 to `Hello World!-B` and saves it.
- When you run `git merge branch-B` inside `branch-A`, Git sees two different answers on Line 1 and pauses so you can pick the right text and remove the conflict markers.

---

#### How Git Marks & Resolves Conflicts

When a conflict happens, Git inserts special markers inside the file so you can see both versions side-by-side:

```text
<<<<<<< HEAD
Code from your current branch (branch-A)
=======
Code from the incoming branch being merged (branch-B)
>>>>>>> branch-B
```

**4 Simple Steps to Fix Any Conflict:**
1. Open the conflicted file (`nano greetings.txt` or in VS Code).
2. Keep the text you want and delete the `<<<<<<<`, `=======`, and `>>>>>>>` markers.
3. Save the file and stage it using `git add <filename>`.
4. Complete the merge using `git commit -m "resolved Conflict"`.

---

#### Summary of Merge Scenarios Covered Today

| Merge Scenario | When It Happens | How Git Handles It |
| :--- | :--- | :--- |
| **Fast-Forward Merge** | Target branch (`main`) has **no new commits** after `dev` was created. | Git moves the `main` pointer directly forward to `dev`'s latest commit (`C1 → C2 → C3 → C4`) |
| **ORT (3-Way) Merge** | Both `main` and `fest` have **new commits in different files**. | Git uses its `'ort'` strategy to automatically join both histories with a new Merge Commit[: 23]. |
| **Merge Conflict** | Both `branch-A` and `branch-B` edit the **same line in the same file**. | Git pauses the merge (`branch-A|MERGING`) until you manually fix the file, `git add`, and `git commit` |

---

#### Important Git Commands Used Today

| Command | What It Does (In Simple Words) |
| :--- | :--- |
| `git merge <branch>` | Combines `<branch>` into your currently active branch. |
| `git branch -d <branch>` | Deletes a local branch after its changes have been merged. |
| `git branch -D --remote origin/<branch>` | Removes the local remote-tracking branch reference. |
| `git push origin --delete <branch>` | Deletes a branch from your remote GitHub repository. |
| `git status` | Shows unmerged/conflicted files during a merge conflict (`both modified:`). |
| `git log --oneline` | Displays a clean, one-line-per-commit history graph. |

---

### **2. Hands-On Lab Walkthrough (`GIT-DEMO`)**

#### Part A: Fast-Forward Merge & Deleting `dev` Branch

#### Step 1 – Verify `dev` Branch on GitHub Before Merging
Verified that both main and dev branches existed in the remote GitHub repository before performing the merge.

<a href="Images/dev present in Remote Repo.png" target="_blank">
  <img src="Images/dev present in Remote Repo.png" alt="Verify main and dev Branches in Remote GitHub Repository" width="700">
</a>

---

#### Step 2 – Understand Fast-Forward Merge Architecture
In class, we reviewed how a **Fast-Forward Merge** works: when `Main` is at `C1 - C2` and `Dev` adds `C3 - C4` without any new commits on `Main`, merging `Dev` into `Main` simply slides `Main` forward to `C4`, after which `Dev` can be safely deleted

<a href="Images/fastforward.png" target="_blank">
  <img src="Images/fastforward.png" alt="Fast Forward Merge Whiteboard Diagram" width="700">
</a>

---

#### Step 3 – Perform Fast-Forward Merge (`git merge dev` into `main`)
In Git Bash, I switched to `main` (`git switch main`) and ran `git merge dev`. Because `main` had no new diverging commits, Git performed a **Fast-Forward** update (`ad9d7cb..643e87c`), bringing `develop.txt` and `greetings.txt` into `main`.

```bash
git switch main
git merge dev
git log --oneline
```

<a href="Images/git fastforward.png" target="_blank">
  <img src="Images/git fastforward.png" alt="Fast Forward Merge of dev into main in Git Bash" width="700">
</a>

---

#### Step 4 – Delete `dev` Branch Locally & From GitHub
After merging `dev` into `main`, I cleaned up the `dev` branch from my local repository, remote-tracking list, and GitHub using these commands:

```bash
git branch -d dev
git branch -D --remote origin/dev
git push origin --delete dev
```

<a href="Images/after dev branch deleted.png" target="_blank">
  <img src="Images/after dev branch deleted.png" alt="Delete dev Branch Locally and on Remote GitHub" width="700">
</a>

---

#### Step 5 – Confirm `dev` Branch is Deleted on GitHub
I refreshed GitHub (`RAMU-349/GIT-DEMO`) and verified that `dev` was completely removed, leaving only **`1 Branch` (`main`)**.

<a href="Images/deleting dev branch from github.png" target="_blank">
  <img src="Images/deleting dev branch from github.png" alt="Verify dev Branch Deleted from GitHub" width="700">
</a>

---

#### Part B: ORT (3-Way) Merge with `fest` Branch

#### Step 6 – Create `fest` Branch & Commit New Files (`file11.txt`, `file12.txt`)
Next, I created a new branch (`git branch Fest`), switched to `fest` (`git switch fest`), created two new files (`file11.txt` and `file12.txt`), staged them, and committed (`250ebd9`, `"Added new Branches"`).

```bash
git branch Fest
git switch fest
echo "This is a Fest Branch" > file11.txt
echo "This is a Fest Branch 2" > file12.txt
git add .
git commit -m "Added new Branches"
```

<a href="Images/creating fest branch.png" target="_blank">
  <img src="Images/creating fest branch.png" alt="Create fest Branch and Commit file11.txt and file12.txt" width="700">
</a>

---

#### Step 7 – Make a Separate Commit (`F1.txt`) on `main`
I switched back to `main` (`git switch main`), created `F1.txt`, staged it, and committed (`1f342c0`, `"Added new F1 file"`) so that both `main` and `fest` had separate new commits.

```bash
git switch main
echo "This is a Random File" > F1.txt
git add F1.txt
git commit -m "Added new F1 file"
```

<a href="Images/fest operations.png" target="_blank">
  <img src="Images/fest operations.png" alt="Create and Commit F1.txt on main Branch" width="700">
</a>

---

#### Step 8 – Merge `fest` into `main` Using the `'ort'` Strategy
When I ran `git merge fest` on `main`, Git automatically merged both branches using the **`'ort'` strategy** because the changes were in different files, creating merge commit `627cf03` (`"Merge branch fest to main branch"`).

```bash
git merge fest
git log --oneline
```

<a href="Images/ort.png" target="_blank">
  <img src="Images/ort.png" alt="Merge fest into main Using Git ORT Strategy" width="700">
</a>

---

#### Part C: Creating & Resolving a Git Merge Conflict (`branch-A` vs `branch-B`)

#### Step 9 – Clean Up `fest` & Create Two New Branches (`branch-A` & `branch-B`)
I deleted the merged `fest` branch (`git branch -d fest`), created two new branches **`branch-A`** and **`branch-B`**, switched to `branch-A`, and pushed `main` to GitHub.

```bash
git branch -d fest
git branch branch-A
git branch branch-B
git switch branch-A
git push -u origin main
```

<a href="Images/creating 2 branches.png" target="_blank">
  <img src="Images/creating 2 branches.png" alt="Delete fest and Create branch-A and branch-B" width="700">
</a>

---

#### Step 10 – Understand Merge Conflict Concept (Whiteboard Diagram)
As shown in the class diagram, a **Conflict** happens when `Branch 1` and `B-2` both edit the **same line** inside the same file (for example, `test 1` vs `test 2`).

<a href="Images/new concept conflict.png" target="_blank">
  <img src="Images/new concept conflict.png" alt="Git Merge Conflict Whiteboard Explanation" width="700">
</a>

---

#### Step 11 – Edit `greetings.txt` on `branch-A` in VS Code
I opened `GIT-DEMO` in VS Code on **`branch-A`**, viewed `greetings.txt` (`Hello World!`), edited it, and staged the change with `git add greetings.txt`.

<a href="Images/Screenshot 2026-12-17 002701.png" target="_blank">
  <img src="Images/Screenshot 2026-12-17 002701.png" alt="Edit and Stage greetings.txt on branch-A in VS Code" width="700">
</a>

---

#### Step 12 – Commit `branch-A` & Switch to `branch-B`
I committed the change on `branch-A` (`f664a7d`, `"Updated greetings .txt"`), switched to **`branch-B`** (`git checkout branch-B`), and opened `greetings.txt` using `nano greetings.txt`.

```bash
git commit -m "Updated greetings .txt"
git checkout branch-B
nano greetings.txt
```

<a href="Images/Screenshot 2026-12-17 003050.png" target="_blank">
  <img src="Images/Screenshot 2026-12-17 003050.png" alt="Commit greetings.txt on branch-A and Switch to branch-B" width="700">
</a>

---

#### Step 13 – Modify the Same Line in `greetings.txt` on `branch-B`
Inside `nano greetings.txt` on **`branch-B`**, I edited Line 1 to **`Hello World!-B`** and saved the file (`Ctrl + O`, `Enter`, `Ctrl + X`).

<a href="Images/Screenshot 2026-12-17 002859.png" target="_blank">
  <img src="Images/Screenshot 2026-12-17 002859.png" alt="Edit greetings.txt to Hello World!-B in nano on branch-B" width="700">
</a>

---

#### Step 14 – Commit `branch-B` & Trigger Merge Conflict on `branch-A`
I staged and committed `greetings.txt` on `branch-B` (`6eae037`), switched back to **`branch-A`**, and ran `git merge branch-B`. Git immediately stopped with **`CONFLICT (content): Merge conflict in greetings.txt`** and entered `(branch-A|MERGING)` mode.

```bash
git add greetings.txt
git commit -m "Updated greetings.txt in branch-B"
git checkout branch-A
git merge branch-B
```

<a href="Images/Screenshot 2026-12-17 004145.png" target="_blank">
  <img src="Images/Screenshot 2026-12-17 004145.png" alt="Trigger Merge Conflict When Merging branch-B into branch-A" width="700">
</a>

---

#### Step 15 – Inspect Unmerged Paths & View Merge Log
Running `git status` showed `both modified: greetings.txt` under **Unmerged paths**, and `git log` displayed the merge history joining `branch-A` (`f664a7d`) and `branch-B` (`6eae037`).

<a href="Images/Screenshot 2026-12-17 004200.png" target="_blank">
  <img src="Images/Screenshot 2026-12-17 004200.png" alt="Check Unmerged Paths with git status and Inspect Merge Log" width="700">
</a>

---

#### Step 16 – Resolve Conflict in `nano` & Commit the Fix
I opened `nano greetings.txt`, removed the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) to keep **`Hello World!-B`**, staged the resolved file with `git add greetings.txt`, and committed with `git commit -m "resoved Conflict"` (`d861541`).

```bash
nano greetings.txt
git add greetings.txt
git commit -m "resoved Conflict"
```

<a href="Images/Screenshot 2026-12-17 004208.png" target="_blank">
  <img src="Images/Screenshot 2026-12-17 004208.png" alt="Resolve Merge Conflict in greetings.txt and Commit" width="700">
</a>

---

#### Step 17 – Push Resolved `branch-A` to GitHub
Next, I checked my local branches (`git branch`) and pushed **`branch-A`** to GitHub using `git push -u origin branch-A`.

```bash
git branch
git push -u origin branch-A
```

<a href="Images/Screenshot 2026-12-17 004454.png" target="_blank">
  <img src="Images/Screenshot 2026-12-17 004454.png" alt="Push Resolved branch-A to Remote GitHub Repository" width="700">
</a>

---

#### Step 18 – Verify Resolved `branch-A` on GitHub
Finally, I opened `github.com/RAMU-349/GIT-DEMO/tree/branch-A` in my browser and confirmed that `greetings.txt` with commit **`resoved Conflict` (`d861541`)** was pushed cleanly (`4 commits ahead of main`).

<a href="Images/Screenshot 2026-12-17 004444.png" target="_blank">
  <img src="Images/Screenshot 2026-12-17 004444.png" alt="Verify Resolved Conflict Commit on GitHub branch-A" width="700">
</a>

---

### **3. Learning Outcomes**
- Practiced **Fast-Forward Merging** (`git merge dev`) and cleaning up merged branches locally (`git branch -d`) and remotely (`git push origin --delete`).
- Observed how Git's **`'ort'` strategy** automatically merges diverging branches (`main` and `fest`) when edits are in different files
- Created a real **Git Merge Conflict** between `branch-A` and `branch-B` on `greetings.txt`, manually resolved the conflict markers in `nano`, committed the fix, and pushed the resolved branch to GitHub.