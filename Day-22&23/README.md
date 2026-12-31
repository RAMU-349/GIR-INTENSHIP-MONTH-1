# Day 22 & 23: Jenkins Node & Docker push
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is an Elastic IP in AWS?
When you stop and start an EC2 instance, AWS normally changes its **Public IP address**. An **Elastic IP** is a **static (permanent) public IPv4 address** that stays the same even if you stop and restart your `jenkins-master` server.
- **Simple Analogy:** Instead of changing your phone number every time you restart your phone, an Elastic IP gives your server one permanent phone number.

#### Why Push Docker Images to Docker Hub?
Building a Docker image on one server only stores it locally. Pushing it to **Docker Hub** (`ramu34/workshop-app:v1`) stores it in a cloud registry so any server, agent, or team member can pull and run the exact same image.
- To do this securely in Jenkins, we save our Docker Hub username and password in **Jenkins Credentials** (`docker-cred-61`) and reference them using **`withCredentials`** instead of hardcoding passwords in the pipeline script.

#### What is Jenkins Master-Slave (Agent) Architecture?
Running every build, test, and Docker push on a single server eventually exhausts its CPU, RAM, and disk space.
- **Jenkins Master (Controller):** Manages the web dashboard, schedules jobs, stores credentials, and listens for GitHub webhooks.
- **Jenkins Slave / Agent (`jenkins-slave-1`):** A separate worker EC2 instance connected via **SSH** that actually runs the heavy build, test, Docker build, deploy, and push stages.

---

### **2. Step-by-Step Guide**

#### 1. Verify `jenkins-master` EC2 Instance Is Running
In the AWS EC2 console, I confirmed **`jenkins-master`** (`i-09d9b3d6bee7234fc`, `m7i-flex.large`) is **Running** (`3/3 checks passed`) with Public IP **`3.92.23.243`**.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="1 - Verify jenkins-master EC2 Instance Running" width="700">
</a>

---

#### 2. Connect to `jenkins-master` via SSH
Using Git Bash on Windows, I connected to the Ubuntu `26.04.1 LTS` server using SSH:

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-3-92-23-243.compute-1.amazonaws.com
```

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="2 - SSH into jenkins-master EC2" width="700">
</a>

---

#### 3. Set Hostname to `Jenkinsmaster`
I changed the hostname to **`Jenkinsmaster`**, exited, and reconnected so the prompt clearly identifies the controller node:

```bash
sudo hostnamectl set-hostname Jenkinsmaster
exit
```

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="3 - Set Hostname to Jenkinsmaster" width="700">
</a>

---

#### 4. Update Ubuntu Package Lists
I refreshed the Ubuntu package index before installing Java and Jenkins:

```bash
sudo apt update
```

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="4 - Update Ubuntu Packages" width="700">
</a>

---

#### 5. Install OpenJDK 25 JRE Headless
After checking `java -v`, I installed **`openjdk-25-jre-headless`**:

```bash
sudo apt install openjdk-25-jre-headless
```

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="5 - Install OpenJDK 25 JRE Headless" width="700">
</a>

---

#### 6. Confirm Java Installation Completed
The Java installation finished cleanly with no services needing a restart.

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="6 - Java Installation Completed" width="700">
</a>

---

#### 7. Add Jenkins Repository & Install Jenkins
I downloaded the official Jenkins GPG keyring, added the Debian stable repository, updated `apt`, and installed **`jenkins (2.580.3)`**:

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  [https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key](https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key)
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  [https://pkg.jenkins.io/debian-stable](https://pkg.jenkins.io/debian-stable) binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins -y
```

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="7 - Add Jenkins Repo and Install Jenkins" width="700">
</a>

---

#### 8. Confirm Jenkins Installation Completed
Jenkins finished unpacking and enabled the `jenkins.service` systemd symlink automatically.

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="8 - Jenkins Installation Complete" width="700">
</a>

---

#### 9. Verify Jenkins Service Status
Running **`sudo systemctl status jenkins`** confirmed Jenkins is **`active (running)`** on port **`8080`**.

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="9 - Verify Jenkins Service Active and Running" width="700">
</a>

---

#### 10. Open Jenkins in the Browser
I opened **`http://3.92.23.243:8080`** and reached the **Unlock Jenkins** screen (`/var/lib/jenkins/secrets/initialAdminPassword`).

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="10 - Unlock Jenkins Browser Screen" width="700">
</a>

---

#### 11. Retrieve Initial Admin Password
As root (`sudo su`), I navigated to `/var/lib/jenkins/secrets` and read the password with **`cat initialAdminPassword`**. *(Security tip: blur or redact this password before pushing screenshots to a public repo.)*

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="11 - Read initialAdminPassword in Terminal" width="700">
</a>

---

#### 12. Paste Password to Unlock Jenkins
I pasted the initial administrator password into the **Administrator password** box and clicked **Continue**.

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="12 - Paste Initial Admin Password" width="700">
</a>

---

#### 13. Install Suggested Plugins
I selected **Install suggested plugins** and waited for Jenkins `2.580.3` to finish installing core plugins.

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="13 - Install Suggested Plugins" width="700">
</a>

---

#### 14. Create First Admin User
I created my admin account (**Username:** `RAM`, **Full name:** `MUDAVATH RAMU`, **Email:** `ramunaik6644@gmail.com`) and clicked **Save and Continue**.

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="14 - Create First Admin User" width="700">
</a>

---

#### 15. Confirm Jenkins Instance URL
I kept the default URL (**`http://3.92.23.243:8080/`**) and clicked **Save and Finish**.

<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="15 - Confirm Jenkins Instance URL" width="700">
</a>

---

#### 16. Jenkins Setup Complete
The wizard confirmed **Jenkins is ready!** and I clicked **Start using Jenkins**.

<a href="Images/16.png" target="_blank">
  <img src="Images/16.png" alt="16 - Jenkins Is Ready Screen" width="700">
</a>

---

#### 17. Jenkins Dashboard Home
I arrived at the **Welcome to Jenkins!** dashboard ready to create a new pipeline job via **`+ New Item`**.

<a href="Images/17.png" target="_blank">
  <img src="Images/17.png" alt="17 - Jenkins Dashboard Home" width="700">
</a>

---

#### 18. Create New Pipeline Job (`Intenship-pipeline-61`)
On the Jenkins dashboard (`52.20.194.181:8080`), I clicked **New Item**, entered **`Intenship-pipeline-61`**, selected **Pipeline**, and clicked **OK**.

<a href="Images/18.png" target="_blank">
  <img src="Images/18.png" alt="18 - Create Intenship-pipeline-61 Job" width="700">
</a>

---

#### 19. Allocate an Elastic IP Address in AWS EC2
Under **EC2 → Elastic IP addresses → Allocate Elastic IP address**, I selected **`us-east-1`** and clicked **Allocate** so my Jenkins Master keeps a permanent public IP.

<a href="Images/19.png" target="_blank">
  <img src="Images/19.png" alt="19 - Allocate Elastic IP Address" width="700">
</a>

---

#### 20. Associate Elastic IP with `jenkins-master`
I associated Elastic IP **`184.195.83.208`** with instance **`i-09d9b3d6bee7234fc`** (private IP **`172.31.22.96`**).

<a href="Images/20.png" target="_blank">
  <img src="Images/20.png" alt="20 - Associate Elastic IP with jenkins-master" width="700">
</a>

---

#### 21. Add Credentials in Jenkins
Under **Manage Jenkins → Credentials → + Add Credentials**, I selected **Username with password** to store my Docker Hub login securely.

<a href="Images/21.png" target="_blank">
  <img src="Images/21.png" alt="21 - Select Username with password Credential Type" width="700">
</a>

---

#### 22. Configure Docker Hub Credentials (`docker-cred-61`)
I set **Scope:** `Global`, **Username:** `ramu34`, entered the Docker Hub password, set **ID:** **`docker-cred-61`**, and clicked **Create**.

<a href="Images/22.png" target="_blank">
  <img src="Images/22.png" alt="22 - Create docker-cred-61 Credentials" width="700">
</a>

---

#### 23. Verify `docker-cred-61` Is Saved
The credentials list confirmed **`docker-cred-61`** (`ramu34/******`) is saved under **System → Global**.

<a href="Images/23.png" target="_blank">
  <img src="Images/23.png" alt="23 - Verify docker-cred-61 Saved" width="700">
</a>

---

#### 24. Add `Docker push` Stage to Pipeline Script
Inside **`Intenship-pipeline-61 → Configure → Pipeline`**, I added the **`Docker push`** stage using `withCredentials` (`docker-cred-61`):

```groovy
stage("Docker push") {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'docker-cred-61',
            usernameVariable: 'Docker_User',
            passwordVariable: 'Docker_Pass'
        )]) {
            sh "docker login -u $Docker_User -p $Docker_Pass"
            sh "docker tag workshop-app:v1 $Docker_User/workshop-app:v1"
            sh "docker push $Docker_User/workshop-app:v1"
        }
    }
}
```

<a href="Images/24.png" target="_blank">
  <img src="Images/24.png" alt="24 - Add Docker push Stage withCredentials" width="700">
</a>

---

#### 25. First Run of `Intenship-pipeline-61` (`#1`)
Build **`#1`** passed **Git Checkout**, **Test**, **Build**, and **Docker Image**, then failed at **Docker Deploy** and **Docker push**.

<a href="Images/25.png" target="_blank">
  <img src="Images/25.png" alt="25 - Build 1 Failed at Docker Deploy" width="700">
</a>

---

#### 26. Inspect `Docker Deploy` Failure Log
The stage log showed a container name conflict because an older container named **`/workshop-app`** already existed:

```text
docker: Error response from daemon: Conflict. The container name "/workshop-app" is already in use by container "aad824f44749..."
```

<a href="Images/26.png" target="_blank">
  <img src="Images/26.png" alt="26 - Docker Deploy Container Name Conflict Error" width="700">
</a>

---

#### 27. Remove Old Exited Container on `jenkins-master`
I checked all containers with **`sudo docker ps -a`**, removed the exited container with **`sudo docker rm aad824f44749`**, and verified images using **`sudo docker images`**.

<a href="Images/27.png" target="_blank">
  <img src="Images/27.png" alt="27 - Remove Old Exited Container" width="700">
</a>

---

#### 28. Add Image Cleanup Before Build
In **`Intenship-pipeline-61 → Configure → Pipeline`**, I added **`sh "docker rmi -f workshop-app:v1"`** before `docker build` so stale images are cleaned up automatically before each build.

<a href="Images/28.png" target="_blank">
  <img src="Images/28.png" alt="28 - Add docker rmi Before Build" width="700">
</a>

---

#### 29. Build `#2` Passes All 6 Stages
Re-running the pipeline produced a clean green **Build `#2`** across all 6 stages (**Git Checkout → Test → Build → Docker Image → Docker Deploy → Docker push**)!

<a href="Images/29.png" target="_blank">
  <img src="Images/29.png" alt="29 - Build 2 Passes All 6 Stages" width="700">
</a>

---

#### 30. Launch `slave-1` EC2 Instance for Jenkins Agent
In the EC2 console, I started launching a new Ubuntu Server **26.04 LTS** instance named **`slave-1`** to act as our Jenkins build agent (worker node).

<a href="Images/30.png" target="_blank">
  <img src="Images/30.png" alt="30 - Launch slave-1 EC2 Instance" width="700">
</a>

---

#### 31. Configure Key Pair, Security Group & Storage for `slave-1`
I chose **`t3.small`**, key pair **`linux-server-key`**, existing security group **`launch-wizard-4` (`sg-08a51f5596b40e27c`)**, and **`20 GiB gp3`** storage.

<a href="Images/31.png" target="_blank">
  <img src="Images/31.png" alt="31 - Configure slave-1 Key Pair and Storage" width="700">
</a>

---

#### 32. Verify Both `jenkins-master` and `slave-1` Are Running
In the EC2 dashboard, both **`jenkins-master`** (`52.20.194.181`) and **`slave-1`** (`13.220.248.152`, `i-072d8e758d266b498`) showed **`Running`** (`3/3 checks passed`).

<a href="Images/32.png" target="_blank">
  <img src="Images/32.png" alt="32 - Both Master and Slave EC2 Instances Running" width="700">
</a>

---

#### 33. Create & Configure `jenkins-slave-1` Node in Jenkins
Under **Manage Jenkins → Nodes**, I created **`jenkins-slave-1`** with:
- **Number of executors:** `1`
- **Remote root directory:** `/home/ubuntu`
- **Labels:** `slave-1`
- **Usage:** `Only build jobs with label expressions matching this node`

<a href="Images/33.png" target="_blank">
  <img src="Images/33.png" alt="33 - Configure jenkins-slave-1 Node Settings" width="700">
</a>

---

#### 34. Add SSH Credential Type for Agent Connection
To let `jenkins-master` connect to `slave-1` via SSH, I clicked **+ Add** under **Credentials** and selected **SSH Username with private key**.

<a href="Images/34.png" target="_blank">
  <img src="Images/34.png" alt="34 - Select SSH Username with private key" width="700">
</a>

---

#### 35. Enter `ubuntu` Username & Private Key
I entered **`ubuntu`** as the username, selected **Enter directly** under **Private Key**, pasted the `.pem` key content, and clicked **Create**. *(Security tip: blur or redact private keys before sharing screenshots publicly.)*

<a href="Images/35.png" target="_blank">
  <img src="Images/35.png" alt="35 - Add SSH Private Key for slave-1" width="700">
</a>

---

#### 36. Configure SSH Launch Method for `jenkins-slave-1`
I set:
- **Launch method:** `Launch agents via SSH`
- **Host:** `172.31.1.36` (private IP of `slave-1`)
- **Credentials:** `ubuntu`
- **Host Key Verification Strategy:** `Non verifying Verification Strategy`
- **Availability:** `Keep this agent online as much as possible`

<a href="Images/36.png" target="_blank">
  <img src="Images/36.png" alt="36 - Configure SSH Launch Method for slave-1" width="700">
</a>

---

#### 37. Connect to `slave-1` via SSH
From Git Bash, I connected to **`slave-1`** so I could install Java and Docker on the worker node:

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-13-220-248-152.compute-1.amazonaws.com
```

<a href="Images/37.png" target="_blank">
  <img src="Images/37.png" alt="37 - SSH into slave-1 EC2" width="700">
</a>

---

#### 38. Adjust Node Monitor Thresholds
Under **Manage Jenkins → Nodes → Configure Node Monitors**, I lowered the **Free Space Threshold** to **`100MiB`** and **Free Space Warning Threshold** to **`200MiB`** for both Free Disk Space and Free Temp Space so the agent stays online on smaller volumes.

<a href="Images/38.png" target="_blank">
  <img src="Images/38.png" alt="38 - Configure Node Monitors Thresholds" width="700">
</a>

---

#### 39. Verify `jenkins-slave-1` Log (`Agent successfully connected and online`)
Opening **`Nodes → jenkins-slave-1 → Log`** showed Jenkins copying `remoting.jar`, launching the Unix agent via SSH, and ending with **`Agent successfully connected and online`**.

<a href="Images/39.png" target="_blank">
  <img src="Images/39.png" alt="39 - Agent Successfully Connected and Online" width="700">
</a>

---

#### 40. Confirm `jenkins-slave-1` Status Page
The **`Agent jenkins-slave-1`** page confirmed the node is online (`Build Executor Status: 0/1`, **Labels:** `slave-1`) with **System Information** and **Disconnect** controls available.

<a href="Images/40.png" target="_blank">
  <img src="Images/40.png" alt="40 - Agent jenkins-slave-1 Online Status Page" width="700">
</a>

---

#### 41. Configure JDK Tool in Jenkins (`Manage Jenkins → Tools`)
Under **JDK installations**, I added a JDK named **`JDK`**, checked **Install automatically**, and selected **Install from adoptium.net** (`jdk-25.0.5.1+2`).

<a href="Images/41.png" target="_blank">
  <img src="Images/41.png" alt="41 - Configure JDK Installation in Jenkins Tools" width="700">
</a>

---

#### 42. Configure Maven Tool in Jenkins (`m1`)
Under **Maven installations**, I added Maven named **`m1`**, checked **Install automatically**, and selected **Install from Apache** version **`3.10.3`**, then clicked **Save**.

<a href="Images/42.png" target="_blank">
  <img src="Images/42.png" alt="42 - Configure Maven m1 in Jenkins Tools" width="700">
</a>

---s

#### 43. Verify `Eclipse Temurin installer Plugin` Is Installed
Under **Manage Jenkins → Plugins → Installed plugins**, I confirmed **`Eclipse Temurin installer Plugin`** (`167.vf71ff2140e23`) is installed and enabled for automatic Adoptium JDK installs.

<a href="Images/43.png" target="_blank">
  <img src="Images/43.png" alt="43 - Verify Eclipse Temurin Installer Plugin" width="700">
</a>

---

#### 44. Enable Log Rotation on `Intenship-pipeline-61`
Under **`Intenship-pipeline-61 → Configure → General`**, I checked **`Discard old builds`** (`Log Rotation`, **Max # of builds to keep:** `2`).

<a href="Images/44.png" target="_blank">
  <img src="Images/44.png" alt="44 - Configure Discard Old Builds" width="700">
</a>

---

#### 45. Switch Pipeline to Run on `slave-1` with `tools` Block
Under **Triggers**, I enabled **`GitHub hook trigger for GITScm polling`**, and updated the top of the pipeline script to run on **`slave-1`** using our configured **`m1`** Maven and **`JDK`** tools:

```groovy
pipeline {
    agent { label 'slave-1' }

    tools {
        maven 'm1'
        jdk 'JDK'
    }
    ...
}
```

<a href="Images/45.png" target="_blank">
  <img src="Images/45.png" alt="45 - Configure Pipeline to Run on slave-1" width="700">
</a>

---

#### 46. Install Java 21 JDK & Docker on `slave-1`
On the **`slave-1`** terminal, I updated packages and installed **`openjdk-21-jdk`** and **`docker.io`**:

```bash
sudo apt update -y
sudo apt install openjdk-21-jdk docker.io -y
```

<a href="Images/46.png" target="_blank">
  <img src="Images/46.png" alt="46 - Install OpenJDK 21 JDK and Docker on slave-1" width="700">
</a>

---

#### 47. Confirm Installation & Agent Files on `slave-1`
The installation completed cleanly, and running **`ls`** in `/home/ubuntu` confirmed the Jenkins agent files (`caches`, `remoting`, `remoting.jar`, `tools`, `workspace`) are present on **`slave-1`**.

<a href="Images/47.png" target="_blank">
  <img src="Images/47.png" alt="47 - Verify Agent Files on slave-1" width="700">
</a>

---

#### 48. Build `#10` Passes All 7 Stages on `slave-1`!
The final **Stage View** for **`Intenship-pipeline-61`** shows **Build `#10`** passing every single stage in green on our remote **`slave-1`** agent (**Declarative: Tool Install → Git Checkout → Test → Build → Docker Image → Docker Deploy → Docker push**)!

<a href="Images/48.png" target="_blank">
  <img src="Images/48.png" alt="48 - Build 10 Passes All 7 Stages on slave-1" width="700">
</a>

---

### **3. Learning Outcomes**
- Configured a permanent **AWS Elastic IP** (`184.195.83.208`) for `jenkins-master` so the server URL stays consistent across restarts.
- Stored **Docker Hub** credentials securely in Jenkins (`docker-cred-61`) and automated pushing **`ramu34/workshop-app:v1`** via `withCredentials`.
- Launched a second EC2 instance (**`slave-1`**), connected it to Jenkins Master over **SSH**, installed **OpenJDK 21 JDK** and **Docker**, configured global **JDK** and **Maven (`m1`)** tools, and executed a complete **7-stage CI/CD pipeline** remotely on the agent node.