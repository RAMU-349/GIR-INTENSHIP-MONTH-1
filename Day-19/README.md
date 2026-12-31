# Day 19: Jenkins Master Setup
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is Jenkins?
**Jenkins** is an open-source **automation server** used to build, test, and deploy software automatically (known as **CI/CD** — Continuous Integration and Continuous Delivery).
- **Simple Analogy:** Think of Jenkins like an **automated factory assembly line**. Instead of a developer manually pulling code, building it, running tests, and deploying it every time a change is made, Jenkins runs all those steps automatically in order.

#### Why Do We Need Jenkins Master?
- The **Jenkins Master (Controller)** is the main server that manages the Jenkins dashboard, stores pipeline configurations, schedules jobs, and tracks build history.
- For smoother builds, we generally use a larger instance type (like **`m7i-flex.large`**) with enough disk space (**`80 GiB`**) and open **Port `8080`** so we can access the web dashboard.

#### What is a Jenkins Pipeline (`Jenkinsfile`)?
A **Pipeline** is a set of automated steps written as code (using **Groovy** syntax) that tells Jenkins *how* to take your code from version control to deployment.
- **`pipeline { }`:** The outer container for the whole workflow.
- **`agent any`:** Tells Jenkins to run the job on any available machine/node.
- **`stages { }`:** Breaks the workflow into clear phases (**Git Checkout → Build → Test → Deploy**).
- **`steps { }`:** The actual commands executed inside each stage.

---

### **2. Step-by-Step Guide**

#### 1. Launch the `jenkins-master` EC2 Instance
In the AWS EC2 console, I started launching an Ubuntu Server **26.04 LTS** instance named **`jenkins-master`**.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="1 - Launch jenkins-master EC2 Instance" width="700">
</a>

---

#### 2. Select Instance Type & Key Pair
I chose **`m7i-flex.large`** as the instance type, selected the **`linux-server-key`** key pair, and enabled **Auto-assign public IP**.

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="2 - Select m7i-flex.large Instance Type and Key Pair" width="700">
</a>

---

#### 3. Configure VPC & Security Group
Under **Network settings**, I used the default VPC (`vpc-0dc9dcc3d05c1cd6e`) and created a new security group (`launch-wizard-4`) allowing SSH access.

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="3 - Configure VPC and Security Group" width="700">
</a>

---

#### 4. Open Port `8080` & Set Storage to `80 GiB`
Because Jenkins runs on port **`8080`**, I added an inbound **Custom TCP** rule for port **`8080`** (`0.0.0.0/0`) alongside **SSH (`22`)**, and configured the root volume to **80 GiB `gp3`**.

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="4 - Open Port 8080 and Set 80 GiB Storage" width="700">
</a>

---

#### 5. Verify `jenkins-master` Is Running
In the EC2 dashboard, **`jenkins-master`** (`i-09d9b3d6bee7234fc`) showed **`Running`** (`3/3 checks passed`) with Public IP **`3.92.23.243`** and Private IP **`172.31.22.96`**.

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="5 - Verify jenkins-master EC2 Is Running" width="700">
</a>

---

#### 6. Connect to the Server via SSH
Using Git Bash on Windows, I connected to the Ubuntu instance via SSH:

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-3-92-23-243.compute-1.amazonaws.com
```

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="6 - SSH into jenkins-master EC2" width="700">
</a>

---

#### 7. Set Server Hostname to `Jenkinsmaster`
To make the server easy to identify in the terminal, I changed its hostname, exited, and reconnected via SSH:

```bash
sudo hostnamectl set-hostname Jenkinsmaster
exit
```

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="7 - Set Hostname to Jenkinsmaster" width="700">
</a>

---

#### 8. Update System Packages
Before installing Java and Jenkins, I refreshed the Ubuntu package index:

```bash
sudo apt update
```

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="8 - Run sudo apt update" width="700">
</a>

---

#### 9. Install Java (`openjdk-25-jre-headless`)
Jenkins requires Java to run. After confirming Java was not installed (`java -v`), I installed OpenJDK:

```bash
sudo apt install openjdk-25-jre-headless
```

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="9 - Install OpenJDK 25 JRE Headless" width="700">
</a>

---

#### 10. Confirm Java Installation Completed
The Java installation finished cleanly with no services needing a restart.

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="10 - Java Installation Completed" width="700">
</a>

---

#### 11. Add Jenkins Repository & Install Jenkins
I downloaded the official Jenkins GPG keyring, added the Debian stable repository, updated `apt`, and installed Jenkins (`2.580.3`):

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  [https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key](https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key)
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  [https://pkg.jenkins.io/debian-stable](https://pkg.jenkins.io/debian-stable) binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins -y
```

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="11 - Add Jenkins Repository and Install Jenkins" width="700">
</a>

---

#### 12. Jenkins Installation Complete
The package manager finished unpacking and setting up **`jenkins (2.580.3)`** and enabled its systemd service symlink.

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="12 - Jenkins Installation Complete" width="700">
</a>

---

#### 13. Check Jenkins Service Status
I verified that Jenkins was **`active (running)`** on port **`8080`**:

```bash
sudo systemctl status jenkins
```

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="13 - Verify Jenkins Service Is Active and Running" width="700">
</a>

---

#### 14. Open Jenkins in the Browser
I opened **`http://3.92.23.243:8080`** and reached the **Unlock Jenkins** screen, which asks for the initial administrator password stored at `/var/lib/jenkins/secrets/initialAdminPassword`.

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="14 - Unlock Jenkins Browser Screen" width="700">
</a>

---

#### 15. Retrieve Initial Admin Password
Back in the terminal, I switched to root (`sudo su`), navigated to `/var/lib/jenkins/secrets`, and displayed the password with **`cat initialAdminPassword`**. *(Security tip: blur or redact this password before pushing screenshots to a public repo.)*

<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="15 - Read initialAdminPassword from Terminal" width="700">
</a>

---

#### 16. Paste Password to Unlock Jenkins
I pasted the initial admin password into the **Administrator password** field and clicked **Continue**.

<a href="Images/16.png" target="_blank">
  <img src="Images/16.png" alt="16 - Enter Initial Admin Password" width="700">
</a>

---

#### 17. Install Suggested Plugins
I selected **Install suggested plugins** and waited for Jenkins `2.580.3` to download essential plugins (Folders, OWASP Markup Formatter, Build Timeout, Credentials Binding, Timestamper, Git, Pipeline, etc.).

<a href="Images/17.png" target="_blank">
  <img src="Images/17.png" alt="17 - Install Suggested Jenkins Plugins" width="700">
</a>

---

#### 18. Create First Admin User
I created my admin account (**Username:** `RAM`, **Full name:** `MUDAVATH RAMU`, **Email:** `ramunaik6644@gmail.com`) and clicked **Save and Continue**.

<a href="Images/18.png" target="_blank">
  <img src="Images/18.png" alt="18 - Create First Admin User in Jenkins" width="700">
</a>

---

#### 19. Confirm Instance URL Configuration
On the **Instance Configuration** screen, I kept the Jenkins URL as **`http://3.92.23.243:8080/`** and clicked **Save and Finish**.

<a href="Images/19.png" target="_blank">
  <img src="Images/19.png" alt="19 - Confirm Jenkins Instance URL" width="700">
</a>

---

#### 20. Jenkins Is Ready!
The setup wizard completed with **Jenkins is ready!** — I clicked **Start using Jenkins**.

<a href="Images/20.png" target="_blank">
  <img src="Images/20.png" alt="20 - Jenkins Setup Complete Screen" width="700">
</a>

---

#### 21. Jenkins Dashboard Home
I arrived at the **Welcome to Jenkins!** dashboard (`Build Executor Status: 0/2`), ready to create my first pipeline job.

<a href="Images/21.png" target="_blank">
  <img src="Images/21.png" alt="21 - Jenkins Dashboard Home" width="700">
</a>

---

#### 22. Create a New Pipeline Job (`Intenship-pipeline`)
I clicked **New Item**, entered the name **`Intenship-pipeline`**, selected **Pipeline**, and clicked **OK**.

<a href="Images/22.png" target="_blank">
  <img src="Images/22.png" alt="22 - Create New Jenkins Pipeline Job" width="700">
</a>

---

#### 23. Write the `jenkinsfile` in VS Code
In VS Code, I wrote a simple 4-stage declarative **`jenkinsfile`** (**Git Checkout → Build → Test → Deploy**):

```groovy
pipeline {
    agent any
    stages {
        stage("Git Checkout") {
            steps {
                echo "Git Checkout"
            }
        }
        stage("Build") {
            steps {
                echo "Build"
            }
        }
        stage("Test") {
            steps {
                echo "Test"
            }
        }
        stage("Deploy") {
            steps {
                echo "Deploy"
            }
        }
    }
}
```

<a href="Images/23.png" target="_blank">
  <img src="Images/23.png" alt="23 - Write jenkinsfile in VS Code" width="700">
</a>

---

#### 24. Paste Pipeline Script into Jenkins
Inside **`Intenship-pipeline → Configure → Pipeline`**, I pasted the script into the **Script** box (keeping **Use Groovy Sandbox** checked), then clicked **Apply** and **Save**.

<a href="Images/24.png" target="_blank">
  <img src="Images/24.png" alt="24 - Paste Pipeline Script into Jenkins Configure" width="700">
</a>

---

#### 25. Trigger the First Build (`Build Now`)
On the **`Intenship-pipeline`** page, I clicked **Build Now** to schedule the first pipeline run (confirmed by the **Build scheduled** toast notification).

<a href="Images/25.png" target="_blank">
  <img src="Images/25.png" alt="25 - Trigger Build Now in Jenkins" width="700">
</a>

---

#### 26. Verify Console Output (`Finished: SUCCESS`)
Opening **Build `#1` → Console Output** confirmed all 4 stages (`Git Checkout`, `Build`, `Test`, and `Deploy`) ran cleanly and ended with **`Finished: SUCCESS`**.

<a href="Images/26.png" target="_blank">
  <img src="Images/26.png" alt="26 - Console Output Finished SUCCESS" width="700">
</a>

---

#### 27. Open `Manage Jenkins`
To install a visual plugin for pipeline stages, I opened **Manage Jenkins** from the dashboard gear icon.

<a href="Images/27.png" target="_blank">
  <img src="Images/27.png" alt="27 - Open Manage Jenkins" width="700">
</a>

---

#### 28. Install `Pipeline: Stage View` Plugin
Under **Manage Jenkins → Plugins → Available plugins**, I searched for **`stage view`**, checked **`Pipeline: Stage View` (`2.41`)**, and clicked **Install**.

<a href="Images/28.png" target="_blank">
  <img src="Images/28.png" alt="28 - Select Pipeline Stage View Plugin" width="700">
</a>

---

#### 29. Verify Plugin Download Progress
On the **Download progress** screen, all dependencies and plugins reported green **Success** checkmarks.

<a href="Images/29.png" target="_blank">
  <img src="Images/29.png" alt="29 - Plugin Download Progress All Success" width="700">
</a>

---

#### 30. Verify Pipeline Status on Dashboard
Back on the **Jenkins Dashboard**, **`Intenship-pipeline`** showed a green checkmark (**Last Success:** `#1`, **Last Duration:** `2.6 sec`, **Last Failure:** `N/A`).

<a href="Images/30.png" target="_blank">
  <img src="Images/30.png" alt="30 - Jenkins Dashboard Showing Pipeline Success" width="700">
</a>

---

#### 31. View Pipeline in Stage View
Finally, I opened **`Intenship-pipeline`** and confirmed the **Stage View** plugin displayed Build **`#1`** with all four stages passing in green (total run time **`~2s`**): **Git Checkout** (`121ms`), **Build** (`95ms`), **Test** (`78ms`), and **Deploy** (`78ms`).

<a href="Images/31.png" target="_blank">
  <img src="Images/31.png" alt="31 - Jenkins Pipeline Stage View All Stages Passed" width="700">
</a>

---

### **3. Learning Outcomes**
- Launched an Ubuntu EC2 server (**`jenkins-master`**), opened port **`8080`** in Security Groups, and set its hostname to **`Jenkinsmaster`**.
- Installed **Java (`openjdk-25-jre-headless`)** and **Jenkins (`2.580.3`)**, retrieved the initial admin password, installed suggested plugins, and created the admin user (**`RAM`**).
- Built a 4-stage declarative **`jenkinsfile`** (**Git Checkout → Build → Test → Deploy**), ran **`Intenship-pipeline`**, and confirmed **`Finished: SUCCESS`**.
- Installed the **`Pipeline: Stage View`** plugin, checked the dashboard status, and verified the visual **Stage View** grid showing execution times for all four pipeline stages.