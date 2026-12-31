# Day 20 & 21: Jenkins Pipeline & Webhooks
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is a Complete CI/CD Pipeline?
In earlier labs we installed Jenkins and ran a simple echo pipeline. Now we build a **real end-to-end DevSecOps CI/CD pipeline** that takes our Spring Boot application (`workshop_app`) from GitHub all the way to a live running Docker container:
- **Git Checkout:** Pulls the latest source code from GitHub (`RAMU-349/workshop_app`).
- **Test (`mvn clean test`):** Runs unit tests automatically so broken code is caught early.
- **Build (`mvn clean package -DskipTests`):** Packages the Java app into an executable `.jar` file.
- **Docker Image (`docker build -t workshop-app:v1 .`):** Builds a lightweight container image.
- **Docker Deploy:** Runs the container and exposes the **Course Registration Portal** on port **`8081`**.

#### Why Do We Need a GitHub Webhook?
Without a webhook, a developer has to log in to Jenkins and click **Build Now** every time code changes. A **GitHub Webhook** automatically sends a notification (`HTTP POST`) to Jenkins (`http://<jenkins-ip>:8080/github-webhook/`) the moment someone pushes a commit—so Jenkins immediately triggers the pipeline.

#### Common Troubleshooting Fixes Covered in This Lab
- **`release version 21 not supported`:** Happens when only the Java Runtime (**JRE**) is installed. Installing the full **JDK** (`openjdk-25-jdk-headless`) fixes it.
- **`docker: not found`:** Fixed by installing Docker (`sudo apt install docker.io -y`).
- **`permission denied ... /var/run/docker.sock`:** Fixed by adding the `jenkins` user to the `docker` group (`sudo usermod -aG docker jenkins`) and restarting Jenkins (`sudo systemctl restart jenkins`).

---

### **2. Step-by-Step Guide**

#### 1. Verify `jenkins-master` EC2 Instance Is Running
In the AWS EC2 console, I confirmed **`jenkins-master`** (`i-09d9b3d6bee7234fc`, `m7i-flex.large`) is **Running** (`3/3 checks passed`) with Public IP **`3.92.23.243`** and Private IP **`172.31.22.96`**.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="1 - Verify jenkins-master EC2 Instance Running" width="700">
</a>

---

#### 2. Connect to the Server via SSH
Using Git Bash on Windows, I connected to the Ubuntu `26.04.1 LTS` instance using SSH:

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-3-92-23-243.compute-1.amazonaws.com
```

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="2 - SSH into jenkins-master EC2" width="700">
</a>

---

#### 3. Set Hostname to `Jenkinsmaster`
I changed the hostname to **`Jenkinsmaster`**, exited, and reconnected so the prompt clearly identifies the server:

```bash
sudo hostnamectl set-hostname Jenkinsmaster
exit
```

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="3 - Set Hostname to Jenkinsmaster" width="700">
</a>

---

#### 4. Update Ubuntu Package Lists
Before installing Java and Jenkins, I refreshed the package index:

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

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="7 - Add Jenkins Repo and Install Jenkins" width="700">
</a>

---

#### 8. Confirm Jenkins Installation & Service Setup
Jenkins finished installing and enabled the `jenkins.service` systemd symlink automatically.

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="8 - Jenkins Installation Complete" width="700">
</a>

---

#### 9. Verify Jenkins Service Status
Running **`sudo systemctl status jenkins`** confirmed Jenkins is **`active (running)`** on port **`8080`** and showed the path to `initialAdminPassword`.

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="9 - Verify Jenkins Service Active and Running" width="700">
</a>

---

#### 10. Open Jenkins in the Browser
I opened **`http://3.92.23.243:8080`** in Chrome and reached the **Unlock Jenkins** screen.

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="10 - Unlock Jenkins Browser Screen" width="700">
</a>

---

#### 11. Retrieve Initial Admin Password
As root (`sudo su`), I navigated to `/var/lib/jenkins/secrets` and displayed the password using **`cat initialAdminPassword`**. *(Security tip: blur or redact this password before pushing screenshots to a public repo.)*

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="11 - Read initialAdminPassword in Terminal" width="700">
</a>

---

#### 12. Unlock Jenkins with the Password
I pasted the initial administrator password into the **Administrator password** box and clicked **Continue**.

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="12 - Paste Initial Admin Password" width="700">
</a>

---

#### 13. Install Suggested Plugins
I selected **Install suggested plugins** and waited for Jenkins `2.580.3` to finish installing core plugins (Folders, Credentials Binding, Timestamper, Git, Pipeline, etc.).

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
I landed on the **Welcome to Jenkins!** dashboard (`Build Executor Status: 0/2`).

<a href="Images/17.png" target="_blank">
  <img src="Images/17.png" alt="17 - Jenkins Dashboard Home" width="700">
</a>

---

#### 18. Create Pipeline Job (`Intenship-pipeline`)
I clicked **New Item**, named the job **`Intenship-pipeline`**, selected **Pipeline**, and clicked **OK**.

<a href="Images/18.png" target="_blank">
  <img src="Images/18.png" alt="18 - Create Intenship-pipeline Job" width="700">
</a>

---

#### 19. Write Full CI/CD `jenkinsfile` in VS Code
In VS Code, I wrote the declarative pipeline for **`RAMU-349/workshop_app`** with 4 stages (**Git Checkout → Test → Build → Docker Image**):

```groovy
pipeline {
    agent any
    stages {
        stage("Git Checkout") {
            steps {
                git branch: 'main', url: '[https://github.com/RAMU-349/workshop_app.git](https://github.com/RAMU-349/workshop_app.git)'
            }
        }
        stage("Test") {
            steps {
                sh "mvn clean test"
            }
        }
        stage("Build") {
            steps {
                sh "mvn clean package -DskipTests"
            }
        }
        stage("Docker Image") {
            steps {
                sh "docker build -t workshop-app:v1 ."
            }
        }
    }
}
```

<a href="Images/19.png" target="_blank">
  <img src="Images/19.png" alt="19 - Write CI/CD jenkinsfile in VS Code" width="700">
</a>

---

#### 20. Paste Pipeline Script into Jenkins Configure
Inside **`Intenship-pipeline → Configure → Pipeline`** (on the restarted instance IP **`54.172.185.142:8080`**), I pasted the script, kept **Use Groovy Sandbox** checked, and saved.

<a href="Images/20.png" target="_blank">
  <img src="Images/20.png" alt="20 - Paste Pipeline Script in Jenkins" width="700">
</a>

---

#### 21. Troubleshoot Stage Failure: Missing JDK (`release version 21 not supported`)
Inspecting **Stage Logs (Test)** showed Maven failed because the JRE alone cannot compile Java 21 source code:

```text
Fatal error compiling: error: release version 21 not supported
```

<a href="Images/21.png" target="_blank">
  <img src="Images/21.png" alt="21 - Test Stage Failed Missing JDK Error" width="700">
</a>

---

#### 22. Troubleshoot Stage Failure: `docker: not found`
Inspecting **Stage Logs (Docker Image)** showed Docker was not installed yet on the server:

```text
docker: not found
```

<a href="Images/22.png" target="_blank">
  <img src="Images/22.png" alt="22 - Docker Image Stage Failed docker not found" width="700">
</a>

---

#### 23. Install Full JDK (`openjdk-25-jdk-headless`)
After checking Java (`openjdk 25.0.5.1`) and Maven (`3.9.12`), I installed **`openjdk-25-jdk-headless`** so Maven gets `javac` and can compile the project:

```bash
sudo apt install openjdk-25-jdk-headless
```

<a href="Images/23.png" target="_blank">
  <img src="Images/23.png" alt="23 - Install OpenJDK 25 JDK Headless" width="700">
</a>

---

#### 24. Stage View After Installing JDK
After installing the JDK, Builds **`#8`** and **`#9`** passed **Git Checkout**, **Test**, and **Build**, failing only at **Docker Image** because Docker wasn't installed yet.

<a href="Images/24.png" target="_blank">
  <img src="Images/24.png" alt="24 - Stage View Passing Through Build" width="700">
</a>

---

#### 25. Compare Failed Build `#7` vs. Build `#8`
Stage View clearly showed the improvement from Build **`#7`** (failed at **Test**) to Build **`#8`** (passed **Test** and **Build**).

<a href="Images/25.png" target="_blank">
  <img src="Images/25.png" alt="25 - Compare Build 7 and Build 8 in Stage View" width="700">
</a>

---

#### 26. Install Docker on `jenkins-master`
Next, I installed Docker so Jenkins can build container images:

```bash
sudo apt install docker.io -y
```

<a href="Images/26.png" target="_blank">
  <img src="Images/26.png" alt="26 - Install Docker on jenkins-master" width="700">
</a>

---

#### 27. Verify `jenkins` System User
I ran **`getent passwd`** to verify the `jenkins` user account exists on the Ubuntu server.

<a href="Images/27.png" target="_blank">
  <img src="Images/27.png" alt="27 - Verify jenkins User with getent passwd" width="700">
</a>

---

#### 28. Add `jenkins` User to the `docker` Group
I added `jenkins` to the **`docker`** group, verified membership with **`groups jenkins`**, and navigated to `/var/lib/jenkins/jobs/Intenship-pipeline/builds/9`:

```bash
sudo usermod -aG docker jenkins
groups jenkins
```

<a href="Images/28.png" target="_blank">
  <img src="Images/28.png" alt="28 - Add jenkins User to docker Group" width="700">
</a>

---

#### 29. Inspect Build `#9` Logs (Git Checkout)
Running **`cat log`** inside `/var/lib/jenkins/jobs/Intenship-pipeline/builds/9` confirmed Jenkins checked out the latest commit from **`https://github.com/RAMU-349/workshop_app.git`**.

<a href="Images/29.png" target="_blank">
  <img src="Images/29.png" alt="29 - Inspect Build 9 Log Git Checkout" width="700">
</a>

---

#### 30. Fix Docker Socket Permission & Restart Jenkins
At the bottom of Build `#9` logs, Maven showed **`BUILD SUCCESS`**, while Docker reported **`permission denied while trying to connect to the docker API at unix:///var/run/docker.sock`**. I restarted Jenkins so the new `docker` group membership takes effect:

```bash
sudo systemctl restart jenkins
```

<a href="Images/30.png" target="_blank">
  <img src="Images/30.png" alt="30 - Docker Permission Denied and Restart Jenkins" width="700">
</a>

---

#### 31. Build `#11` Passes All 4 Stages
After restarting Jenkins, **Build `#11`** turned green across all 4 stages (**Git Checkout → Test → Build → Docker Image**)!

<a href="Images/31.png" target="_blank">
  <img src="Images/31.png" alt="31 - Build 11 Passes All 4 Stages" width="700">
</a>

---

#### 32. Verify Docker Images & Jenkins Workspace
On the server, **`sudo docker images`** confirmed **`workshop-app:v1`** and **`eclipse-temurin:21-jre-alpine`** were built, and listing `/var/lib/jenkins/workspace/Intenship-pipeline` showed the project files (`Dockerfile`, `pom.xml`, `src`, `target`).

<a href="Images/32.png" target="_blank">
  <img src="Images/32.png" alt="32 - Verify Docker Images and Workspace" width="700">
</a>

---

#### 33. Open GitHub Webhooks Settings
To trigger Jenkins automatically on every push, I opened **`RAMU-349/workshop_app → Settings → Webhooks`** and clicked **Add webhook**.

<a href="Images/33.png" target="_blank">
  <img src="Images/33.png" alt="33 - Open GitHub Repository Webhooks Settings" width="700">
</a>

---

#### 34. Configure the GitHub Webhook
I set:
- **Payload URL:** `http://54.172.185.142:8080/github-webhook/`
- **Content type:** `application/json`
- **Events:** Send me everything (Active checked)

<a href="Images/34.png" target="_blank">
  <img src="Images/34.png" alt="34 - Configure GitHub Webhook Payload URL" width="700">
</a>

---

#### 35. Confirm Webhook Delivery Succeeded
GitHub confirmed the webhook was created with a green checkmark (**Last delivery was successful**).

<a href="Images/35.png" target="_blank">
  <img src="Images/35.png" alt="35 - Confirm GitHub Webhook Created Successfully" width="700">
</a>

---

#### 36. Enable GitHub Hook Trigger in Jenkins
Inside **`Intenship-pipeline → Configure → Triggers`**, I checked **`GitHub hook trigger for GITScm polling`** so Jenkins listens for incoming GitHub webhook events.

<a href="Images/36.png" target="_blank">
  <img src="Images/36.png" alt="36 - Enable GitHub Hook Trigger in Jenkins" width="700">
</a>

---

#### 37. Enable Log Rotation (`Discard old builds`)
To keep disk usage clean on `jenkins-master`, I checked **`Discard old builds`** (`Log Rotation`, **Max # of builds to keep:** `2`).

<a href="Images/37.png" target="_blank">
  <img src="Images/37.png" alt="37 - Configure Discard Old Builds" width="700">
</a>

---

#### 38. Remove Old Docker Image Before Redeploy
Before testing the full deploy stage, I removed the previous image:

```bash
sudo docker rmi workshop-app:v1
```

<a href="Images/38.png" target="_blank">
  <img src="Images/38.png" alt="38 - Remove Old workshop-app Docker Image" width="700">
</a>

---

#### 39. Build `#12` Passes All 5 Stages Including Docker Deploy
With the **Docker Deploy** stage added, **Build `#12`** passed all 5 stages (**Git Checkout → Test → Build → Docker Image → Docker Deploy**) in about 27 seconds.

<a href="Images/39.png" target="_blank">
  <img src="Images/39.png" alt="39 - Build 12 Passes All 5 Stages" width="700">
</a>

---

#### 40. Open Port `8081` in EC2 Security Group
Because the Spring Boot container runs on port **`8081`**, I edited inbound rules on **`sg-08a51f5596b40e27c` (`launch-wizard-4`)** to allow **Custom TCP `8081`** from `0.0.0.0/0` alongside ports `22` and `8080`.

<a href="Images/40.png" target="_blank">
  <img src="Images/40.png" alt="40 - Open Port 8081 in Security Group" width="700">
</a>

---

#### 41. Verify Live Application in Browser
Opening **`http://54.172.185.142:8081`** loaded the **Course Registration Portal** live—confirming Jenkins successfully built and deployed our Dockerized Spring Boot app!

<a href="Images/41.png" target="_blank">
  <img src="Images/41.png" alt="41 - Live Course Registration Portal on Port 8081" width="700">
</a>

---

#### 42. Test Automated CI Failure on Bad Commit (`#13`)
When I updated `WebLayerTests.java` in GitHub (`54c4235`), the **GitHub Webhook** automatically triggered **Build `#13`**. Jenkins caught the failing test at the **Test** stage (`17s`) and stopped the pipeline before building or deploying broken code!

<a href="Images/42.png" target="_blank">
  <img src="Images/42.png" alt="42 - Build 13 Automatically Triggered and Caught Test Failure" width="700">
</a>

---

#### 43. Fix Test in GitHub & Watch Auto-Recovery (`#14`)
I updated the expected content in the home page test on GitHub, and the webhook immediately triggered **Build `#14`**—passing **Git Checkout**, **Test**, **Build**, **Docker Image**, and **Docker Deploy**.

<a href="Images/43.png" target="_blank">
  <img src="Images/43.png" alt="43 - Build 14 Triggered Automatically After Fix" width="700">
</a>

---

#### 44. Clean Up Running Container & Image
On the server, I checked the running container (`sudo docker ps`), force-removed it (`sudo docker rm -f 832fafffa08f`), and removed the image (`sudo docker rmi workshop-app:v1`) to verify a clean container state.

<a href="Images/44.png" target="_blank">
  <img src="Images/44.png" alt="44 - Verify and Clean Up Docker Container and Image" width="700">
</a>

---

#### 45. Final Pipeline Stage View
The final **Stage View** shows the complete story:
- **Build `#12`:** Passed all 5 stages manually.
- **Build `#13`:** Auto-triggered by GitHub webhook and caught a failing unit test.
- **Build `#14`:** Auto-triggered after fixing the test and deployed all 5 stages cleanly in green!

<a href="Images/45.png" target="_blank">
  <img src="Images/45.png" alt="45 - Final Stage View Builds 12 13 14" width="700">
</a>

---

### **3. Learning Outcomes**
- Set up **Jenkins Master** on Ubuntu EC2 (`m7i-flex.large`), installed **JDK 25**, **Maven 3.9.12**, and **Docker**, and resolved real-world errors (`release version 21 not supported`, `docker: not found`, and `docker.sock` permissions).
- Built a complete **5-stage CI/CD pipeline** (**Git Checkout → Test → Build → Docker Image → Docker Deploy**) and verified the live **Course Registration Portal** on port **`8081`**.
- Connected **GitHub Webhooks** to Jenkins so every push automatically runs the pipeline—demonstrating both **automated failure detection** (Build `#13`) and **automated recovery/deployment** (Build `#14`).