# Day 4 – Git Fundamentals — Four Stages
**Roll Number:** STU-00061

### **1. Version Control**

### Definition
**Version Control** (also known as Source Control) is a system that records changes to files and code over time so that specific versions can be recalled, compared, or restored later. It allows multiple developers to collaborate safely without overwriting each other's work.

### Types of Version Control Systems

#### 1. Local Version Control System (LVCS)
Stores file changes and revision history in a local database on a single user's computer.
- **How it works:** Tracks patches (differences between file versions) on the local disk.
- **Limitation:** Difficult to collaborate with other developers, and carries risk of losing history if the local drive fails.
- **Examples:** RCS (Revision Control System), SCCS (Source Code Control System).

#### 2. Centralized Version Control System (CVCS)
Uses a single central server that stores all versioned files, while developers check out files to their local machines from that server.
- **How it works:** Everyone connects to one central repository to commit or pull updates.
- **Limitation:** Single point of failure—if the central server goes down, developers cannot collaborate or save versioned changes remotely.
- **Examples:** Apache Subversion (SVN), Perforce (Helix Core), CVS (Concurrent Versions System).

#### 3. Distributed Version Control System (DVCS)
Gives every developer a complete local copy (clone) of the entire repository, including its full commit history, in addition to syncing with a remote repository.
- **How it works:** Developers can commit, branch, and view history offline locally, then push or pull changes to a shared remote server.
- **Advantage:** High speed, offline capability, and built-in redundancy since every clone contains the full project history.
- **Examples:** Git, Mercurial, Bazaar.

---

### **2. Introduction to Git and GitHub**

### What is Git?
**Git** is a free, open-source **Distributed Version Control System (DVCS)** installed locally on your computer. It tracks changes in source code, manages commit history, and enables developers to branch, merge, and revert files offline.

### What is GitHub?
**GitHub** is a cloud-based hosting platform for Git repositories. It provides a web interface and collaboration tools—such as Pull Requests, Issues, and GitHub Actions—allowing developers to store code remotely and work together from anywhere.

### Difference Between Git and GitHub

| Feature | Git | GitHub |
| :--- | :--- | :--- |
| **Definition** | Distributed version control software | Cloud-based Git repository hosting service |
| **Installation** | Installed locally on your system | Hosted on the web (accessible via browser) |
| **Primary Purpose** | Tracks file changes and manages local history | Facilitates remote code sharing and team collaboration |
| **Internet Requirement** | Works offline for local commits and branching | Requires internet to push, pull, or review online |
| **Creator / Owner** | Created by Linus Torvalds (open-source) | Owned by Microsoft |

---

### **3. The Four Stages of Git (Hands-On Workflow)**

Git manages code movement across four distinct stages from local editing to remote sharing:

`Working Directory` ──(`git add`)──> `Staging Area` ──(`git commit`)──> `Local Repository` ──(`git push`)──> `Remote Repository`

#### Stage 1 – Working Directory (Workspace)
- **What it is:** The local project folder (`git-demo-61`) on your computer where you initialize the repository and create or modify files.
- **Commands Executed:**
  - `mkdir git-demo-61 && cd git-demo-61` – Created and entered the project directory.
  - `git init` – Initialized an empty Git repository (`.git/`).
  - `echo "Welcome to my web" > index.html` – Created a new file in the workspace.
  - `git status` – Verified that `index.html` appears as an **untracked file**.

<a href="Images/git1.png" target="_blank">
  <img src="Images/git1.png" alt="Stage 1 - Working Directory and Untracked Files" width="700">
</a>

#### Stage 2 – Staging Area (Index)
- **What it is:** A pre-commit holding area where specific file changes are prepared and reviewed before creating a commit snapshot.
- **Commands Executed:**
  - `git add index.html` – Staged a single file (`index.html`).
  - `git add .` – Staged all remaining untracked/modified files (`dash.html`, `index.html`, `login.html`).
  - `git status` – Confirmed all three files are highlighted in green under **Changes to be committed**.

<a href="Images/git2.png" target="_blank">
  <img src="Images/git2.png" alt="Stage 2 - Staging Area with git add" width="700">
</a>

#### Stage 3 – Local Repository (`.git` Directory)
- **What it is:** The hidden `.git` database on your local machine that permanently records committed snapshots of your project history.
- **Commands Executed:**
  - `git commit -m "Initial commit"` – Recorded the staged files into the local repository (`559b75b`).
  - `git branch -M main` – Renamed the active branch to `main`.
  - `git log --oneline` – Verified the commit history in the local repository.

<a href="Images/git3.png" target="_blank">
  <img src="Images/git3.png" alt="Stage 3 - Local Repository Commit and Log" width="700">
</a>

#### Stage 4 – Remote Repository (GitHub)
- **What it is:** The shared repository hosted on GitHub (`https://github.com/RAMU-349/INTENSHIP.git`) where local commits are uploaded for backup and collaboration.
- **Commands Executed:**
  - `git push -u origin main` – Pushed local commits from the `main` branch to the remote `origin` repository on GitHub.
  - Verified in the browser that `dash.html`, `index.html`, and `login.html` appear inside the `INTENSHIP` repository on GitHub[cite: 24, 25, 26, 27, 28].

<a href="Images/git4.png" target="_blank">
  <img src="Images/git4.png" alt="Stage 4 - Pushing Local Commits to GitHub" width="700">
</a>

####  RESULT (GitHub)
<a href="Images/git5.png" target="_blank">
  <img src="Images/git5.png" alt="Stage 4 - Files Verified in Remote GitHub Repository" width="700">
</a>

### Learning Outcomes
- Understood the differences between Local, Centralized, and Distributed Version Control Systems.
- Differentiated between **Git** (local version control tool) and **GitHub** (remote cloud hosting platform).
- Practiced moving files across all four stages of Git using `git init`, `git status`, `git add`, `git commit`, `git log`, and `git push`.

### **4. Git Branching **

#### Git Branching
**Git Branching** is the practice of creating an independent, parallel line of development so you can build features or fix bugs safely without affecting the main codebase.

**Key Commands:**
- `git branch` – Lists all branches.
- `git checkout -b <branch-name>` – Creates and switches to a new branch.
- `git merge <branch-name>` – Merges a branch into the current active branch.

**Example:**
```bash
git checkout -b feature-about
echo "<h1>About Us</h1>" > about.html
git add about.html
git commit -m "Add about page"
git push -u origin feature-about
```

### **5. Pull Request (PR)**

#### Definition
A **Pull Request (PR)** is a GitHub collaboration feature that lets you notify teammates about changes you have pushed to a branch in a repository. It serves as a formal request to review, discuss, and merge your feature branch (e.g., `feature-about`) into the target branch (e.g., `main`).

#### Why Use a Pull Request?
- **Code Review:** Teammates can inspect every line added or deleted (`git diff`) before it reaches the main codebase.
- **Discussion & Feedback:** Reviewers can leave inline comments, request changes, or approve the code.
- **Safe Merging:** Prevents broken or untested code from being pushed directly into `main`.

#### Real-World Example
1. You create a branch `feature-about`, add `about.html`, commit it, and push it to GitHub (`git push -u origin feature-about`).
2. On GitHub (`RAMU-349/INTENSHIP`), you click **Compare & pull request**.
3. You set **base:** `main` ← **compare:** `feature-about`, add the title `"Add about page"`, and click **Create pull request**.
4. Once reviewed and approved, you click **Merge pull request** to safely combine `about.html` into `main`.


### **6. Git Branching Strategies**

#### Definition
A **Git Branching Strategy** is a workflow rulebook that defines how teams create, name, test, and merge branches to keep releases organized and minimize merge conflicts.

#### 1. Git Flow
- **Definition:** A release-driven workflow using two permanent branches (`main` for production and `develop` for integration) alongside `feature/*`, `release/*`, and `hotfix/*` branches.
- **Example:** Creating `feature/login` from `develop`, merging it back into `develop`, preparing `release/v1.0`, and finally merging into `main` for a scheduled release.

#### 2. GitHub Flow
- **Definition:** A lightweight workflow where developers branch directly off a deployable `main` branch, open a Pull Request, review, and merge straight back into `main`.
- **Example:** Creating `feature-about` from `main`, pushing to GitHub, opening a Pull Request, and merging into `main` for immediate deployment.

#### 3. GitLab Flow
- **Definition:** Combines GitHub Flow with environment or release branches (`main` → `staging` → `production`) so code flows downstream through testing environments before going live.
- **Example:** Merging `feature-api` into `main`, promoting `main` into `staging` for QA testing, and finally merging into `production`.

#### 4. Trunk-Based Development
- **Definition:** A high-speed CI/CD workflow where developers integrate small commits directly into a single shared branch (`main`/`trunk`) or via short-lived branches merged within a day.
- **Example:** Committing small, frequent updates (protected by feature flags) directly to `main` multiple times per day.

#### Strategy Comparison

| Strategy | Core Branches | Release Style | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Git Flow** | `main`, `develop` | Scheduled / Versioned | Large enterprise & mobile apps |
| **GitHub Flow** | `main` | Continuous | Web apps & agile teams |
| **GitLab Flow** | `main`, `staging`, `production` | Environment-driven | Multi-environment CI/CD pipelines |
| **Trunk-Based** | `main` (trunk) | Rapid / Daily CI/CD | Experienced DevOps teams |


### Learning Outcomes
- Understood popular team workflows including **Git Flow**, **GitHub Flow**, **GitLab Flow**, and **Trunk-Based Development**.