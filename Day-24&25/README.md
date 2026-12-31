# Day 24 & 25: Node & Nexus
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is a Parameterized Jenkins Pipeline?
Instead of hardcoding an image name and version tag (`workshop-app:v1`) inside the `Jenkinsfile`, a **parameterized pipeline** lets you enter them dynamically right before running a build using **Build with Parameters**.
- In this lab, we define two string parameters:
  - **`ImageName`** (default: `workshop-app`)
  - **`ImageTag`** (default: `1.0`)
- These are mapped into environment variables (`IMAGE_NAME`, `IMAGE_TAG`) so every stage—build, deploy, push, and cleanup—uses whatever name and tag you pass in (such as `intenship-61:1.0`).

#### What is a `post` Block in Jenkins?
A **`post`** block runs automatically at the very end of the pipeline depending on the outcome:
- **`success`:** Runs only when every stage passes (here it prints a success message and cleans up the local image with `docker rmi -f ${IMAGE_NAME}:${IMAGE_TAG} || true`).
- **`failure`:** Runs only if any stage fails (prints `Pipeline failed`).
- **`always`:** Runs every single time regardless of pass or fail (prints `Pipeline completed`).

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

#### 18. Open `Intenship-pipeline-61` Job Configuration
On the Jenkins dashboard (`52.20.194.181:8080`), I opened **`Intenship-pipeline-61`** (Pipeline job).

<a href="Images/18.png" target="_blank">
  <img src="Images/18.png" alt="18 - Open Intenship-pipeline-61 Pipeline Job" width="700">
</a>

---

#### 19. Write Parameterized `jenkinsfile` in VS Code (Part 1)
In VS Code, I updated **`jenkinsfile`** to run on **`slave-1`**, added **`tools`** (`m1`, `JDK25-local`), **`parameters`** (`ImageName`, `ImageTag`), **`environment`** variables, and stages for **Git Checkout**, **Test**, **Build**, **Docker Image**, and **Docker Deploy**:

```groovy
pipeline {
    agent { label 'slave-1' }

    tools {
        maven 'm1'
        jdk 'JDK25-local'
    }

    parameters {
        string(name: 'ImageName', defaultValue: 'workshop-app')
        string(name: 'ImageTag', defaultValue: '1.0')
    }

    environment {
        IMAGE_NAME = "${params.ImageName}"
        IMAGE_TAG  = "${params.ImageTag}"
    }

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
                sh "docker rmi -f ${IMAGE_NAME}:${IMAGE_TAG} || true"
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }
        stage("Docker Deploy") {
            steps {
                sh "docker run -d --name ${IMAGE_NAME} -p 8081:8081 ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }
```

<a href="Images/19.png" target="_blank">
  <img src="Images/19.png" alt="19 - Parameterized jenkinsfile Part 1 in VS Code" width="700">
</a>

---

#### 20. Write Parameterized `jenkinsfile` in VS Code (Part 2)
The bottom half of **`jenkinsfile`** adds the **`Docker push`** stage (using **`withCredentials`**) and the **`post`** block (`success`, `failure`, and `always`):

```groovy
        stage("Docker push") {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-cred',
                    usernameVariable: 'Docker_User',
                    passwordVariable: 'Docker_Pass'
                )]) {
                    sh "docker login -u $Docker_User -p $Docker_Pass"
                    sh "docker tag ${IMAGE_NAME}:${IMAGE_TAG} $Docker_User/${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker push $Docker_User/${IMAGE_NAME}:${IMAGE_TAG}"
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully."
            sh "docker rmi -f ${IMAGE_NAME}:${IMAGE_TAG} || true"
        }
        failure {
            echo "Pipeline failed"
        }
        always {
            echo "Pipeline completed"
        }
    }
}
```

<a href="Images/20.png" target="_blank">
  <img src="Images/20.png" alt="20 - Parameterized jenkinsfile Part 2 with Post Block" width="700">
</a>

---

#### 21. Paste Updated Pipeline Script into Jenkins & Save
Inside **`Intenship-pipeline-61 → Configure → Pipeline`**, I pasted the parameterized script, kept **Use Groovy Sandbox** checked, and clicked **Save**.

<a href="Images/21.png" target="_blank">
  <img src="Images/21.png" alt="21 - Save Parameterized Pipeline Script in Jenkins" width="700">
</a>

---

#### 22. Build `#11` Fails at `Docker Deploy`
Running **Build `#11`** passed **Declarative: Tool Install**, **Git Checkout**, **Test**, **Build**, and **Docker Image**, then failed at **Docker Deploy** and skipped **Docker push**, while **Declarative: Post Actions** still ran.

<a href="Images/22.png" target="_blank">
  <img src="Images/22.png" alt="22 - Build 11 Failed at Docker Deploy Stage" width="700">
</a>

---

#### 23. Inspect Build `#11` Console Output
The console log showed a container name conflict on **`slave-1`** because a previous **`/workshop-app`** container already existed:

```text
docker: Error response from daemon: Conflict. The container name "/workshop-app" is already in use by container "249897715cea..."
ERROR: script returned exit code 125
Finished: FAILURE
```

<a href="Images/23.png" target="_blank">
  <img src="Images/23.png" alt="23 - Build 11 Console Output Container Conflict" width="700">
</a>

---

#### 24. Clean Up Old Containers & Images on `slave-1`
On the **`slave-1`** terminal, I checked all containers (`docker ps -a`), force-removed the old exited containers (`docker rm -f`), and removed old images (`docker rmi -f`) until only **`eclipse-temurin:21-jre-alpine`** remained:

```bash
docker ps -a
docker rm -f 249897715cea 63ebf4d55bcc ad7c2931d036
docker rmi -f workshop-app:v1 workshop-app:1.0 ramu34/workshop-app:v1 ramu34/intenship:1.0 ramu34/intenship-app:1.0
docker images
docker ps -a
```

<a href="Images/24.png" target="_blank">
  <img src="Images/24.png" alt="24 - Clean Up Old Containers and Images on slave-1" width="700">
</a>

---

#### 25. Run `Build with Parameters` (`intenship-61:1.0`)
Back in Jenkins, I clicked **`Build with Parameters`**, entered **`ImageName: intenship-61`** and **`ImageTag: 1.0`**, and clicked **`Build`**.

<a href="Images/25.png" target="_blank">
  <img src="Images/25.png" alt="25 - Trigger Build with Parameters intenship-61" width="700">
</a>

---

#### 26. Build `#12` Passes All 8 Stages!
The **Stage View** confirmed **Build `#12`** passed every single stage in green (**Declarative: Tool Install → Git Checkout → Test → Build → Docker Image → Docker Deploy → Docker push → Declarative: Post Actions**)!

<a href="Images/26.png" target="_blank">
  <img src="Images/26.png" alt="26 - Build 12 Passes All 8 Stages" width="700">
</a>

---

#### 27. Verify `Declarative: Post Actions` Stage Logs
Opening **Stage Logs (`Declarative: Post Actions`)** confirmed our `post` block executed cleanly:
- `Print Message: Pipeline completed`
- `Print Message: Pipeline completed successfully.`
- `Shell Script: docker rmi -f intenship-61:1.0 || true`

<a href="Images/27.png" target="_blank">
  <img src="Images/27.png" alt="27 - Verify Post Actions Stage Logs" width="700">
</a>

---

#### 28. Verify Live Application on Port `8081`
Opening **`http://100.55.130.32:8081`** in the browser loaded the **Course Registration Portal** live from our deployed container!

<a href="Images/28.png" target="_blank">
  <img src="Images/28.png" alt="28 - Live Course Registration Portal on Port 8081" width="700">
</a>

---

#### 29. Verify Repository Pushed to Docker Hub
Opening **`https://hub.docker.com/repositories/ramu34`** showed the newly created public repository **`ramu34/intenship-61`** (*Last Pushed: 3 minutes ago*).

<a href="Images/29.png" target="_blank">
  <img src="Images/29.png" alt="29 - Verify ramu34 intenship-61 Repository on Docker Hub" width="700">
</a>

---

#### 30. Verify Tag `1.0` Inside `ramu34/intenship-61`
Opening **`ramu34/intenship-61 → General`** confirmed the image tag **`1.0`** (`98.8 MB`) was successfully pushed to Docker Hub!

<a href="Images/30.png" target="_blank">
  <img src="Images/30.png" alt="30 - Verify Tag 1.0 in Docker Hub Repository" width="700">
</a>

---

### **3. Learning Outcomes**
- Converted the pipeline into a **parameterized CI/CD pipeline** (`ImageName`, `ImageTag`) using `parameters` and `environment` blocks so any image name/version can be built without editing code.
- Added a **`post`** block (`success`, `failure`, `always`) to report pipeline status and automatically clean up local Docker images after a successful push.
- Troubleshot and resolved a container name conflict on **`slave-1`**, ran **`Build with Parameters`** for **`intenship-61:1.0`**, and verified both the live **Course Registration Portal** (`:8081`) and the pushed **`ramu34/intenship-61:1.0`** image on **Docker Hub**.