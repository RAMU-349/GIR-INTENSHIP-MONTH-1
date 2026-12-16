# Day 6: Git Branching & Merging
**Roll Number:** STU-00061

---

### **1. Git Branching & Merging — Theory & Concepts**

#### What is Git Branching?
A **Git Branch** is a separate, independent workspace inside your repository where you can write new code, add features, or fix bugs without touching your main working code (`main` branch).

#### Simple Real-World Analogy: The Class Notebook & Rough Sheet
Think of a Git repository like a **student's class notebook**:
- **`main` branch:** Your clean, fair notebook where only final, correct notes are written.
- **`dev` / feature branch:** A rough sheet where you solve problems and test new ideas first. Once everything works properly, you copy those final answers into your fair notebook (**Merging**). If a rough attempt goes wrong, you can tear up the rough sheet without spoiling your fair notebook.

---

#### What is Git Merging?
**Git Merging** is the process of taking the changes and new files you created inside one branch (like `dev`) and combining them back into another branch (like `main`) so both stay updated.

---

#### Advantages of Git Branching & Merging
1. **Safe Coding:** Your main code (`main`) stays clean and error-free while you test new changes in `dev`.
2. **Easy Teamwork:** Two or more students or developers can work on separate branches (`dev`, `feature/login`, `bugfix/header`) at the same time without overwriting each other's files.
3. **Quick Experimentation:** You can create a branch in seconds, try out an idea, and delete it (`git branch -d <branch>`) if you do not need it.
4. **Organized Releases:** Keeping `main` for final code and `dev` for daily work keeps your project neat and easy to manage.

---

#### Important Git Branching & Merging Commands

| Command | What It Does (In Simple Words) |
| :--- | :--- |
| `git init` | Starts a brand-new local Git repository in your project folder. |
| `git status` | Checks which files are new, modified, or staged for commit. |
| `git add .` | Moves all new and edited files into the Staging Area. |
| `git commit -m "message"` | Saves a permanent snapshot of your staged files with a message. |
| `git remote add origin <url>` | Connects your local project folder to your GitHub repository. |
| `git branch` | Lists all local branches (`*` shows the branch you are currently inside). |
| `git branch -a` | Shows both local branches and remote GitHub branches. |
| `git branch <branch-name>` | Creates a new branch without switching into it. |
| `git switch <branch-name>` | Switches you from your current branch to `<branch-name>`. |
| `git push -u origin <branch>` | Uploads your local branch and commits to GitHub. |
| `git pull` | Downloads the latest commits from GitHub and updates your current local branch. |
| `git merge <source-branch>` | Merges `<source-branch>` into your currently active branch. |

---

### **2. Hands-On Lab Walkthrough (`GIT-DEMO`)**

#### Step 1 – Create a Local Project Folder (`GIT-DEMO`)
First, I created a new folder named **`GIT-DEMO`** inside my `Downloads` directory (`C:\Users\RAM\Downloads`) to organize all the files for this lab.

<a href="Images/FOLDER.png" target="_blank">
  <img src="Images/FOLDER.png" alt="Create Local Project Folder GIT-DEMO in Downloads" width="700">
</a>

---

#### Step 2 – Create an Empty Repository (`GIT-DEMO`) on GitHub
Next, I opened GitHub and created a new public repository named **`GIT-DEMO`** under my account (`RAMU-349`) so I could push and store my local branches online.

<a href="Images/git.png" target="_blank">
  <img src="Images/git.png" alt="Create Remote Repository GIT-DEMO on GitHub" width="700">
</a>

---

#### Step 3 – Initialize Git & Stage Initial Files Locally
I opened Git Bash inside `~/Downloads/GIT-DEMO`, initialized Git using `git init` (which created the hidden `.git/` folder on the `main` branch), created two files (`README.md` and `file.txt`), checked `git status`, and staged both files using `git add .`.

```bash
git init
echo "This is a README File" > README.md
echo "This is a Sample File" > file.txt
git status
git add .
```

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="Initialize Git Repository and Stage README.md and file.txt" width="700">
</a>

---

#### Step 4 – Create Root Commit & Connect GitHub Remote (`origin`)
After checking that both files were staged in green with `git status`, I created my first commit (`dffab4d`, `"Initial Commit"`) and connected my local folder to GitHub using `git remote add origin`.

```bash
git commit -m "Initial Commit"
git status
git remote add origin [https://github.com/RAMU-349/GIT-DEMO.git](https://github.com/RAMU-349/GIT-DEMO.git)
```

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="Create Initial Commit and Add Remote Origin" width="700">
</a>

---

#### Step 5 – Verify Initial Push on GitHub (`main` Branch)
After pushing to GitHub, I refreshed my repository page and confirmed that both `README.md` and `file.txt` appeared inside the **`main`** branch (`1 Branch`).

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="Verify Initial Commit on GitHub main Branch" width="700">
</a>

---

#### Step 6 – Update `file.txt` & Commit Changes on `main`
I added a second line (`"This is a 2nd  File"`) to `file.txt`, verified the content using `cat file.txt`, staged the updated file with `git add file.txt`, and saved a second commit (`ad9d7cb`, `"Added new line"`).

```bash
echo "This is a 2nd  File" >> file.txt
cat file.txt
git add file.txt
git commit -m "Added new line"
```

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="Modify file.txt and Commit Added New Line on main" width="700">
</a>

---

#### Step 7 – Push Updated `main` Branch to GitHub
I checked `git status` (which showed local `main` was ahead of `origin/main` by 1 commit) and pushed the update to GitHub using `git push -u origin main`.

```bash
git status
git push -u origin main
```

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="Push Second Commit to Remote origin/main" width="700">
</a>

---

#### Step 8 – Create & Switch to a New Branch (`dev`) Locally
To start working on a separate branch, I checked existing branches (`git branch -a`), created a new branch named **`dev`** using `git branch dev`, switched into it using `git switch dev`, and ran `git log` to verify `HEAD -> dev` was pointing to commit `ad9d7cb`.

```bash
git branch -a
git branch dev
git switch dev
git log
```

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="Create and Switch to dev Branch Locally" width="700">
</a>

---

#### Step 9 – Verify Both Branches (`main` & `dev`) on GitHub
After pushing the `dev` branch to GitHub, I opened the branch dropdown menu and verified that `RAMU-349/GIT-DEMO` showed **`2 Branches`** (`main` as default and `dev`) along with the **Compare & pull request** option.

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="Verify main and dev Branches on GitHub" width="700">
</a>

---

#### Step 10 – Create & Commit `develop.txt` Directly in `dev` on GitHub
On GitHub, I switched to the `dev` branch, created a new file named **`develop.txt`** containing `## Develop Branch File`, and committed it directly to `dev` (`"Add develop.txt for develop branch documentation"`).

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="Commit develop.txt Directly to dev Branch on GitHub" width="700">
</a>

---

#### Step 11 – Verify `dev` Branch is Ahead of `main` on GitHub
Looking at the `dev` branch page on GitHub (`github.com/RAMU-349/GIT-DEMO/tree/dev`), it showed **"This branch is 2 commits ahead of main"** (`4 Commits` total), with `develop.txt` and `greetings.txt` added inside `dev` while `main` stayed untouched.

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="Verify dev Branch is 2 Commits Ahead of main on GitHub" width="700">
</a>

---

#### Step 12 – Push Local `dev` Changes & Fast-Forward Pull Remote Commits
Back in Git Bash on the `dev` branch, I pushed my local changes (`git push -u origin dev`) and ran `git pull` to download `develop.txt` from GitHub. Git updated my local branch using a **Fast-Forward** merge (`ce940ce..643e87c`), and I verified the file using `cat develop.txt`.

```bash
git switch dev
git push -u origin dev
git pull
ls
cat develop.txt
```

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="Push Local dev Branch and Fast-Forward Pull develop.txt" width="700">
</a>

---

### **3. Types of Merging in Git & Merge Conflicts**

When you finish working on a branch like `dev` and want to combine its changes back into `main`, Git primarily uses two types of merges:

#### 1. Fast-Forward Merge
- **When it happens:** You created `dev` from `main`, added new commits (`3` and `4`) on `dev`, and **nobody added any new commits to `main`** in the meantime.
- **How it works:** Since `main` has not moved forward, Git simply slides the `main` pointer ahead to match `dev`'s latest commit. No extra merge commit is created, keeping the commit history completely straight.

```text
Before Fast-Forward Merge:
Main ──► [1] ──► [2]
                   └──► [3] ──► [4] (Dev)

After Fast-Forward Merge:
Main / Dev ──► [1] ──► [2] ──► [3] ──► [4]
```

#### 2. ORT Merge (3-Way Merge)
- **When it happens:** You created `dev` from `main`, and **both `main` and `dev` received new commits separately**.
- **How it works:** Git cannot simply slide the pointer forward anymore. Instead, Git uses its default **ORT (Ostensibly Recursive's Twin)** strategy to compare three points—the common starting commit (`2`), the tip of `main`, and the tip of `dev`—and creates a **new Merge Commit** that joins both branches together.

```text
          ┌──► [3] ──► [4] (Dev) ──┐
Main ──► [1] ──► [2] ──► [5] ──────┴──► [6] (New Merge Commit)
```

#### Visual Diagram: Branching & Merge Types (`Fast-Forward` vs. `ORT`)
This diagram from our session shows how **`Main Branch`** and **`Dev`** share commits `1` and `2`, how `Dev` progresses through commits `3` and `4`, and the two merge types: **1) Fast Forward** and **2) ORT**:

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="Git Branching and Merge Types - Fast Forward and ORT" width="700">
</a>

---

#### What is a Merge Conflict?
A **Merge Conflict** happens when two branches edit the **exact same line** in the same file (or one branch deletes a file that another branch modifies). Because Git cannot guess which version is right, it pauses the merge and marks the conflicting lines inside the file:

```text
<<<<<<< HEAD
Code from your current branch (main)
=======
Code from the incoming branch (dev)
>>>>>>> dev
```

- **How to Fix It:** Open the file, keep the correct code, delete the `<<<<<<<`, `=======`, and `>>>>>>>` markers, stage the file (`git add <file>`), and complete the merge (`git commit`).

---

### **4. Learning Outcomes**
- Understood why **Git Branches** (`main` and `dev`) are used to build and test new changes safely without affecting main project files.
- Practiced the complete local-to-GitHub workflow: `git init`, `git add`, `git commit`, `git remote add origin`, `git branch`, `git switch`, `git push`, and `git pull`.
- Learned how **Fast-Forward Merge** (when `main` has no new commits) and **ORT / 3-Way Merge** (when both branches have new commits) work, as well as how to resolve **Merge Conflicts**.