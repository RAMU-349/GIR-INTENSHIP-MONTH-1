# Day 18: Jenkins Theory
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Analogies**

#### What is Jenkins?
**Jenkins** is an open-source automation server written in **Java** that helps teams automate building, testing, and deploying software. It acts as the central engine of DevSecOps pipelines and can be extended with **1,800+ plugins** to connect with tools like GitHub, Maven, SonarQube, and Docker.

#### Why Do We Need Automation? (Wooden Toy Analogy)
Building software is just like making a wooden toy:
- **Raw Wood → Source Code** (`Git / GitHub`)
- **Cut & Shape → Build & Compilation** (`Maven / Gradle`)
- **Strength & Quality → Automated Testing** (`JUnit / SAST`)
- **Sell to Store → Deployment to Production**

Doing everything manually works for **1 toy**, gets tiring at **100**, and breaks down at **10,000**. Automation with Jenkins keeps builds fast, repeatable, and consistent around the clock.

#### Continuous Integration (CI) vs. Continuous Delivery & Deployment (CD)
- **Continuous Integration (CI):** Developers frequently push code to a shared repository (GitHub), automatically triggering builds, tests, and code-quality scans (SonarQube) so bugs are caught in minutes instead of days (**Shift Left**).
- **Continuous Delivery (CD):** Code is automatically built, tested, and pushed to **Staging**—a human gives the final manual approval before releasing to **Production**.
- **Continuous Deployment (CD):** Every commit that passes all automated checks goes straight to **Production** automatically without manual intervention.

---

### **2. Topic-Wise Notes**

#### 1. What is Jenkins?
Jenkins automates repetitive parts of software development, orchestrates CI/CD workflows, and serves as the central automation engine. It is open-source, community-driven, written in Java, and supports 1,800+ plugins for faster delivery, consistent builds, and early bug detection.

<a href="Images/1.webp" target="_blank">
  <img src="Images/1.webp" alt="1 - What is Jenkins Overview" width="700">
</a>

---

#### 2. The CI/CD Tool Landscape
Jenkins is the open-source, self-hosted standard with a massive plugin ecosystem, compared alongside other industry platforms:
- **GitHub Actions:** Cloud-native, event-driven, tightly integrated with GitHub repositories.
- **GitLab CI/CD:** All-in-one DevOps platform with built-in repository and pipeline management.
- **Travis CI:** Hosted CI service popular for open-source project automation.
- **AWS CodePipeline:** Cloud-native continuous delivery service managed on AWS.
- **Azure DevOps / Pipelines:** Enterprise-grade pipeline automation integrated with Azure.

<a href="Images/2.webp" target="_blank">
  <img src="Images/2.webp" alt="2 - CI/CD Tools Landscape Jenkins vs Alternatives" width="700">
</a>

---

#### 3. Why Automate? The Wooden Toy Manufacturing Analogy
This diagram maps physical manufacturing directly to the Software Development Life Cycle (SDLC): gathering raw wood (**Source Code**), cutting and shaping (**Build**), checking strength and quality (**Automated Testing**), and delivering to stores (**Production Deployment**).

<a href="Images/3.webp" target="_blank">
  <img src="Images/3.webp" alt="3 - Wooden Toy Manufacturing Analogy" width="700">
</a>

---

#### 4. The Cost of Scaling Manual Work: Human vs. Machine
While one artisan can build a single doll manually, scaling to **100 dolls** introduces fatigue and delays, and **10,000 dolls** becomes error-prone and expensive. In software development, replacing manual builds and tests with Jenkins automation delivers speed, scalability, and predictable quality.

<a href="Images/4.webp" target="_blank">
  <img src="Images/4.webp" alt="4 - Scaling Manual Work Human vs Machine" width="700">
</a>

---

#### 5. Continuous Integration (CI) Workflow
A standard CI workflow runs through 7 stages whenever developers merge code into a shared repository:
1. **Developer** writes code, fixes bugs, and tests locally.
2. **Code Commit** (`git commit` & `git push`).
3. **Version Control (GitHub)** receives the remote push.
4. **Automated Build** (`Maven / Gradle`) compiles code and resolves dependencies.
5. **Automated Testing** (`JUnit`) runs unit and integration tests.
6. **SAST / Code Quality** (`SonarQube`) scans for bugs and security vulnerabilities.
7. **Build Artifact / Container Image** (`Docker`) packages the runnable artifact.

<a href="Images/5.webp" target="_blank">
  <img src="Images/5.webp" alt="5 - Continuous Integration CI Workflow" width="700">
</a>

---

#### 6. Manual Detection vs. Automated Feedback (Shift Left)
In a manual workflow, bugs are often discovered days later, making fixes slow and costly. With automated CI, a webhook triggers the build, tests, and SAST scans immediately after commit—notifying developers within minutes so issues are fixed before reaching staging or production.

<a href="Images/6.webp" target="_blank">
  <img src="Images/6.webp" alt="6 - Manual Detection vs Automated Feedback" width="700">
</a>

---

#### 7. Continuous Delivery (CD) vs. Continuous Deployment (CD)
Software typically moves through three environments: **Testing (QA)** → **Staging (pre-production mirror)** → **Production (live users)**.
- **Continuous Delivery:** Automates everything up to Staging, then waits for a **manual approval gate** before releasing to Production.
- **Continuous Deployment:** Automates the entire path straight to Production whenever all automated checks pass.

<a href="Images/7.webp" target="_blank">
  <img src="Images/7.webp" alt="7 - Continuous Delivery vs Continuous Deployment" width="700">
</a>

---

#### 8. The Jenkins Train Analogy: Pipeline Anatomy
A helpful way to remember how Jenkins orchestration works:
- **The Engine:** Jenkins Server (orchestrates schedules, power, and movement).
- **The Station:** GitHub (where code changes wait to board).
- **The Passengers:** Source code / developers' commits.
- **The Ticket:** `Jenkinsfile` (defines stages, steps, environment, and triggers).
- **The Cars / Compartments:** Pipeline stages (**Build → SAST → Test → Container → Deploy**).

<a href="Images/8.webp" target="_blank">
  <img src="Images/8.webp" alt="8 - Jenkins Train Analogy Pipeline Anatomy" width="700">
</a>

---

#### 9. Automated Pipeline Triggering: Webhooks
Instead of Jenkins constantly checking GitHub, a **GitHub Webhook** sends an instant **HTTP POST** payload to the Jenkins server the moment a developer pushes new code. Jenkins receives the notification, reads the `Jenkinsfile`, and kicks off the pipeline automatically.

<a href="Images/9.webp" target="_blank">
  <img src="Images/9.webp" alt="9 - Automated Pipeline Triggering Webhooks" width="700">
</a>

---

#### 10. Jenkins Distributed Architecture: Master-Slave (Agent) Model
Running every build on a single Jenkins server eventually exhausts its CPU, RAM, and disk space. In a **Master-Slave (Agent)** setup:
- **Jenkins Master (Controller):** Schedules jobs, receives webhooks, monitors resources, and delegates tasks without running heavy builds itself.
- **Slave Nodes / Agents (Workers):** Execute the heavy work in parallel—for example, **Node 1** runs Maven builds, **Node 2** runs SonarQube SAST scans, **Node 3** runs JUnit tests, and **Node 4** handles Docker packaging and deployment.

<a href="Images/10.webp" target="_blank">
  <img src="Images/10.webp" alt="10 - Jenkins Master-Slave Agent Architecture" width="700">
</a>

---

#### 11. Jenkins Extensibility: Plugins & Stage View
Plugins extend Jenkins so it can integrate directly with **Git / GitHub**, **Maven / Gradle**, **SonarQube / SAST**, **JUnit**, and **Docker**. Using the **Pipeline Stage View** plugin displays each build iteration as a visual grid showing which stages passed, are in progress, or are pending—along with the exact duration of every stage.

<a href="Images/11.webp" target="_blank">
  <img src="Images/11.webp" alt="11 - Jenkins Plugins and Stage View" width="700">
</a>

---

### **3. Learning Outcomes**
- Understood what **Jenkins** is and how it compares to other CI/CD tools like GitHub Actions, GitLab CI/CD, Travis CI, AWS CodePipeline, and Azure DevOps.
- Learned why automation beats manual work at scale and how **CI**, **Continuous Delivery**, and **Continuous Deployment** differ.
- Grasped **Jenkins pipeline anatomy** (Train analogy), **GitHub Webhooks**, **Master-Slave (Agent) architecture**, and how **plugins & Stage View** extend and visualize pipelines.