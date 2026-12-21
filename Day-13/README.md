# Day 13: SonarQube
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is SonarQube?
**SonarQube** is an automatic **code inspection tool** that scans your source code to find bugs, security vulnerabilities, duplicate code, and messy patterns before you deploy your application.
- **Simple Analogy (Sonar Waves):** Just like a submarine uses **sonar waves** underwater to detect hidden objects and measure their distance, SonarQube scans thousands of lines of code to detect hidden issues before they cause crashes or security breaches.

#### SAST vs. DAST
- **SAST (Static Application Security Testing):** Scans your **source code while it is not running** (static / not live). SonarQube is a SAST tool.
- **DAST (Dynamic Application Security Testing):** Tests your **running, interactive web app** (dynamic / live) to find vulnerabilities through buttons, forms, and URLs.

#### What is a Vulnerability?
A **vulnerability** is a weakness in your application code or configuration that attackers could exploit to break in, steal data, or disrupt your service.

---

#### The 6 Key SonarQube Identifiers / Features

| Feature | What It Detects (In Simple Words) |
| :--- | :--- |
| **1. Security (Vulnerabilities)** | Weaknesses in code that hackers could exploit. |
| **2. Reliability (Bugs)** | Coding mistakes that can cause wrong behavior or crashes. |
| **3. Maintainability (Code Smells)** | Messy or confusing code that is hard for developers to read and update. |
| **4. Duplicates** | Repeated blocks of code copied in multiple places. |
| **5. Security Hotspots** | Sensitive code areas that need an immediate human review/decision. |
| **6. Coverage** | How much of your code is tested by automated tests (generated via `mvn verify`). |

---

### **2. Step-by-Step Guide (Images 1 to 16)**

#### 1. Introduction to SonarQube, SAST vs. DAST (`Images/1.png`)
Sir introduced **Day 13: SonarQube**, explaining **SAST** (Static — code not live) vs. **DAST** (Dynamic — live interactive app), what a **vulnerability** (weakness of an app) is, and used the **sonar waves** analogy to show how SonarQube continuously inspects code.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="1 - SonarQube SAST vs DAST Whiteboard Notes" width="700">
</a>

---

#### 2. SonarQube's 6 Identifiers / Features (`Images/2.png`)
In this live slide, Sir listed the **6 things SonarQube checks**:
1. **Security** (Vulnerabilities)
2. **Reliability** (Bugs)
3. **Maintainability** (Code Smells)
4. **Duplicates**
5. **Hotspots** (Immediate / Human decision)
6. **Coverage** (Test results & code coverage from `mvn verify`)

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="2 - SonarQube 6 Identifiers and Features" width="700">
</a>

---

#### 3. Verify Running EC2 Instance (`DAY-13`) (`Images/3.png`)
I opened the AWS EC2 console and confirmed that my **`DAY-13`** instance (`i-05fc9cf15e39d874d`) was **Running** (`3/3 checks passed`) in `us-east-1c` with Public IPv4 **`32.200.78.73`** and Private IPv4 **`172.31.17.200`**.

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="3 - Verify EC2 Instance DAY-13 is Running" width="700">
</a>

---

#### 4. SSH into EC2 & Run SonarQube Container (`Images/4.png`)
I connected to the Ubuntu EC2 server via SSH and launched SonarQube Community Edition as a Docker container mapped to port **`9000`** (`-d` runs it in the background, `-p 9000:9000` maps the port):

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-52-90-97-146.compute-1.amazonaws.com
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="4 - SSH into EC2 and Run SonarQube Docker Container" width="700">
</a>

---

#### 5. Open Port `9000` in AWS Security Group (`Images/5.png`)
To access the SonarQube web dashboard from a browser, I edited the inbound rules of security group **`sg-0e80b8f304b380ce0`** and added a **Custom TCP** rule for **Port `9000`** (`0.0.0.0/0`), alongside SSH (`22`) and `8081`.

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="5 - Open Port 9000 in AWS EC2 Security Group" width="700">
</a>

---

#### 6. Verify SonarQube Image & Running Container (`Images/6.png`)
After reconnecting via SSH, I ran **`docker images`** and **`docker ps`** to confirm that `sonarqube:community` (`2.41GB` disk usage) was actively running (`Up 9 minutes`) on `0.0.0.0:9000->9000/tcp`.

```bash
docker images
docker ps
```

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="6 - Verify sonarqube Container is Running on Port 9000" width="700">
</a>

---

#### 7. Open SonarQube Login Page (`Images/7.png`)
I opened **`http://52.90.97.146:9000`** in my browser and reached the **SonarQube Server** login page (default login: `admin` / `admin`, followed by setting a new password).

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="7 - SonarQube Server Login Page" width="700">
</a>

---

#### 8. Create a Local Project in SonarQube (`Images/8.png`)
After logging in to **SonarQube Community Build (`v26.12.0.136340`)**, I navigated to the project setup page and chose **`Create a local project`**.

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="8 - SonarQube Create Local Project Screen" width="700">
</a>

---

#### 9. Generate a SonarQube User Token (`Images/9.png`)
Under **`My account / Security`** (`http://32.200.78.73:9000/account/security`), I generated a new user token named **`SonarToken`** so Maven can securely authenticate and upload scan reports to SonarQube.

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="9 - Generate SonarQube User Token" width="700">
</a>

---

#### 10. Set `SONAR_HOST_URL` & `SONAR_TOKEN` in Terminal (`Images/10.png`)
Back in the EC2 terminal, I exported the SonarQube server URL and securely read the token into an environment variable (using `read -s -p` so the secret token doesn't show on screen):

```bash
export SONAR_HOST_URL=[http://32.200.78.73:9000](http://32.200.78.73:9000)
read -s -p "Paste SonarQube token: " SONAR_TOKEN; echo
echo "URL=$SONAR_HOST_URL  TOKEN=${SONAR_TOKEN:0:4}..."
```

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="10 - Export SONAR_HOST_URL and SONAR_TOKEN" width="700">
</a>

---

#### 11. Run Maven Build & SonarQube Scan (`Images/11.png`)
After noticing I needed to be inside `~/workshop_app` (where `pom.xml` lives), I moved into the project folder, set the URL and token again, and ran the Maven SonarQube scan command:

```bash
cd ~/workshop_app
mvn -B clean verify sonar:sonar \
  -Dsonar.projectKey=workshop-app \
  -Dsonar.projectName=workshop-app \
  -Dsonar.host.url=$SONAR_HOST_URL \
  -Dsonar.token=$SONAR_TOKEN
```

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="11 - Run mvn clean verify sonar:sonar in workshop_app" width="700">
</a>

---

#### 12. Automated Tests Running During Verification (`Images/12.png`)
As part of `mvn clean verify`, Spring Boot (`v3.5.16`) automatically ran its unit and integration tests—including **`WebLayerTests`** (`Tests run: 7, Failures: 0, Errors: 0`) and **`RegistrationServiceTests`**.

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="12 - Spring Boot Automated Tests Passing During verify" width="700">
</a>

---

#### 13. SonarQube Analysis Successful (`BUILD SUCCESS`) (`Images/13.png`)
SonarScanner analyzed the project files, checked for secrets, code duplication, and coverage, uploaded the report to SonarQube, and finished with **`ANALYSIS SUCCESSFUL`** and **`BUILD SUCCESS`** in `30.821 s`! The live dashboard link is:
`http://32.200.78.73:9000/dashboard?id=workshop-app`

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="13 - SonarQube Analysis Successful and BUILD SUCCESS" width="700">
</a>

---

#### 14. Review Detected Security Issues (Trainer Live Screen) (`Images/14.png`)
In this live session, Sir opened the **Issues** tab in SonarQube to show how findings are flagged directly by file and line number—including cryptographic protocol warnings in `PartnerApiConfig.java` (Security: High) and SQL query formatting warnings in `StudentRepository.java` (Security: Medium, Maintainability: Low).

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="14 - SonarQube Detected Issues in PartnerApiConfig and StudentRepository" width="700">
</a>

---

#### 15. Final Project Dashboard & Quality Gate Passed (`Images/15.png`)
After opening `http://52.90.97.146:9000/projects`, **`workshop-app`** showed a **`Passed`** Quality Gate across **374 lines of Java code** with **`A` ratings** (0 Security, 0 Reliability, 0 Maintainability issues), **`80.4%` test coverage**, and **`0.0%` duplications**.

<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="15 - SonarQube workshop-app Quality Gate Passed Dashboard" width="700">
</a>

---

#### 16. Complete Steps Recap (Trainer Live Screen) (`Images/16.png`)
This final whiteboard slide from Sir summarizes all 8 steps of Day 13:
1. `docker run -d --name sonarqube -p 9000:9000 sonarqube:community`
2. `docker ps`
3. Open `http://<server-ip>:9000` (login: `admin` / `admin`)
4. Update to a new password
5. Generate a Sonar Token
6. Export Host URL (`SONAR_HOST_URL`) on Ubuntu
7. Set Token (`SONAR_TOKEN`)
8. Run `mvn clean verify sonar:sonar` with `-Dsonar.projectKey`, `-Dsonar.projectName`, `-Dsonar.host.url`, and `-Dsonar.token` → **`BUILD SUCCESS`**

<a href="Images/16.png" target="_blank">
  <img src="Images/16.png" alt="16 - Trainer Live Screen SonarQube 8-Step Recap" width="700">
</a>

---

### **3. Learning Outcomes**
- Understood what **SonarQube** is, the difference between **SAST** and **DAST**, and what a **vulnerability** is.
- Learned the **6 key SonarQube identifiers**: Security, Reliability, Maintainability, Duplicates, Hotspots, and Coverage.
- Deployed **SonarQube Community Edition** as a Docker container on EC2 port **`9000`** and opened it in AWS Security Groups.
- Generated a secure token, configured `SONAR_HOST_URL` and `SONAR_TOKEN`, ran **`mvn -B clean verify sonar:sonar`**, and achieved **`ANALYSIS SUCCESSFUL`** and **`BUILD SUCCESS`**.
- Reviewed real code findings in the **Issues** tab and verified the **`workshop-app`** Quality Gate (**`Passed`**, **80.4% coverage**, **0.0% duplications**).