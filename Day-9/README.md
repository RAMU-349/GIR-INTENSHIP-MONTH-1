# Day 9: Maven Essentials
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is Apache Maven?
**Apache Maven** is a **build automation and dependency management tool** for Java projects. Instead of manually downloading `.jar` libraries, compiling code, running tests, and packaging files yourself, Maven automates the entire process using a single configuration file called **`pom.xml`** (Project Object Model).

#### Why Do We Use Maven?
- **Automatic Dependency Management:** You list the libraries you need inside `pom.xml`, and Maven downloads them automatically from Maven Central.
- **Standard Project Structure:** Every Maven project follows the same folder layout (`src/main`, `src/test`, `target/`), making it easy for teams to jump into any project.
- **Consistent Builds:** Whether you run a build on your laptop, an Ubuntu EC2 server, or a CI/CD pipeline, the same `mvn` commands produce predictable results.

#### What Does "BUILD" Mean in Software Development?
A **Build** is the complete process of turning human-readable source code into a runnable **artifact** (like a `.jar` file) ready to deploy:
1. **Compile:** Convert high-level Java code (`.java`) into binary bytecode (`.class`).
2. **Test:** Run automated unit and integration tests (like JUnit) to catch bugs early.
3. **Package:** Bundle compiled code and dependencies into a runnable `.jar` file.
4. **Deploy:** Publish the `.jar` artifact to a server or repository so users can run it.

#### Simple Real-World Example: The Smart Kitchen
Think of Maven like a **smart automated kitchen**:
- **`pom.xml`:** Your recipe card listing the ingredients (dependencies) and steps.
- **Local Repository (`~/.m2`):** Your home fridge where Maven caches downloaded ingredients so it doesn't have to buy them again.
- **Central / Remote Repository:** The supermarket where Maven fetches new ingredients.
- **`target/workshop-app.jar`:** The finished, packed meal box ready to serve.

---

#### The Maven Build Lifecycle

Maven runs builds through a strict sequence of phases. When you run a later phase (like `mvn package`), Maven automatically runs all earlier phases first:

| Phase / Command | What It Does (In Simple Words) |
| :--- | :--- |
| `mvn clean` | Deletes the `target/` folder so you start with a completely fresh build. |
| `mvn validate` | Checks that the project structure and `pom.xml` are valid and complete. |
| `mvn compile` | Compiles Java source code from `src/main/java` into bytecode in `target/classes`. |
| `mvn test` | Compiles test code and runs automated JUnit tests (via Surefire plugin). |
| `mvn package` | Packages the compiled code and dependencies into a runnable `.jar` file inside `target/`. |
| `mvn verify` | Runs extra quality and integration checks (like code coverage or security scans). |
| `mvn install` | Copies the packaged `.jar` into your local `~/.m2` repository for reuse. |
| `mvn deploy` | Uploads the final `.jar` to a remote/private repository (like Nexus) for team sharing. |

---

#### Running Apps in the Background (`nohup` & `&`)
When you start a Spring Boot app with `java -jar workshop-app.jar`, closing your SSH terminal stops the app. Using **`nohup`** (no hangup) with **`&`** keeps the app running safely in the background and saves all logs into a file:

```bash
nohup java -jar workshop-app.jar > app.log &
```

| Command | What It Does (In Simple Words) |
| :--- | :--- |
| `nohup <cmd> > app.log &` | Runs the app in the background even after you log out, saving logs to `app.log`. |
| `jobs` | Shows active background jobs running in the current terminal session. |
| `tail app.log` | Views the latest log lines at the bottom of `app.log`. |
| `cat app.log` | Displays the entire contents of `app.log`. |
| `ps` | Lists running processes along with their Process ID (`PID`). |

---

### **2. Class Notes & Architecture Diagrams**

#### Session Overview — Core Questions
Today's session started with three key questions to understand before running hands-on Maven commands: *What is Maven?*, *Why do we use Maven?*, and *What do you mean by BUILD in software development?*

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="Day 9 Maven Essentials Core Questions" width="700">
</a>

---

#### Maven as a Build Automation Tool & Core Phases
These whiteboard notes explain how Maven automates the software deployment phases: **Compile** (converting high-level code to binary bytecode), **Test** (JUnit, unit, and integration tests), **Package** (`mvn package` producing a `.jar` build artifact), and **Deploy**.

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="Maven Build Automation Tool and 4 Core Phases" width="700">
</a>

---

#### Maven Architecture
This diagram shows how Maven connects **`pom.xml`** (inside the Build System) with the **Local Repository (`.m2`)**, **Central Repository**, and **Remote/Private Repositories**, while Git/GitHub stores the project source code separately.

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="Maven Architecture Diagram with Local Central and Remote Repos" width="700">
</a>

---

#### Maven Site, Reports & Verification
Here we covered how Maven generates reports and documentation—including **test results**, **code coverage**, and **verification reports** (HTML/JSON formats used with tools like SonarQube and OWASP).

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="Maven Site Reporting and Verification Notes" width="700">
</a>

---

#### Maven Lifecycle Flow Diagram
This visual cycle shows the full order of the **Maven Lifecycle**: **VALIDATE → COMPILE → TEST → PACKAGE → INTEGRATION → VERIFY → INSTALL → DEPLOY**.

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="Maven Lifecycle Flow Diagram" width="700">
</a>

---

#### Handwritten Maven Lifecycle & Command Mapping
These notes map each lifecycle phase directly to its CLI command (`mvn validate`, `mvn compile`, `mvn test`, `mvn package`, `mvn verify`, `mvn install`, and deploying artifacts to a remote/private Nexus repository).

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="Maven Lifecycle Phases and CLI Commands Notes" width="700">
</a>

---

### **3. Hands-On Lab Walkthrough (`workshop_app` on EC2)**

#### Step 1 – Verify Running EC2 Instance (`DAY-8`)
First, I checked the AWS EC2 console and confirmed that my **`DAY-8`** instance (`i-0b1aab1f9076e2673`) was **Running** (`3/3 checks passed`) in `us-east-1c` with Public IPv4 **`32.199.168.172`** and Private IPv4 **`172.31.21.171`**.

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="Verify EC2 Instance DAY-8 is Running with Public IP 32.199.168.172" width="700">
</a>

---

#### Step 2 – SSH into EC2 & Clean Previous Build (`mvn clean`)
I connected to the EC2 server via SSH, moved into `~/workshop_app`, and ran **`mvn clean`**. Maven deleted the old `target/` folder cleanly (`BUILD SUCCESS` in `0.600 s`).

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-32-199-168-172.compute-1.amazonaws.com
cd workshop_app/
mvn clean
```

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="SSH into EC2 and Run mvn clean in workshop_app" width="700">
</a>

---

#### Step 3 – Validate & Compile Project (`mvn validate` & `mvn compile`)
Next, I ran **`mvn validate`** (`BUILD SUCCESS` in `0.543 s`) to verify the project structure and `pom.xml`, followed by **`mvn compile`**, which compiled 15 Java source files into `target/classes` (`BUILD SUCCESS` in `2.618 s`).

```bash
mvn validate
mvn compile
```

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="Run mvn validate and mvn compile Successfully" width="700">
</a>

---

#### Step 4 – Run Automated Unit Tests (`mvn test`)
I ran **`mvn test`**, which compiled 4 test source files and started the automated Spring Boot (`v3.5.16`) test suite—beginning with `WebLayerTests` via `maven-surefire-plugin`.

```bash
mvn test
```

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="Run mvn test and Start WebLayerTests" width="700">
</a>

---

#### Step 5 – Confirm All 11 Tests Passed
Maven finished running `RegistrationServiceTests`, `CourseRepositoryTests`, and `WorkshopApplicationTests`, reporting **`Tests run: 11, Failures: 0, Errors: 0, Skipped: 0`** (`BUILD SUCCESS` in `14.017 s`).

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="All 11 Spring Boot Tests Passed with BUILD SUCCESS" width="700">
</a>

---

#### Step 6 – Package the Application (`mvn package`)
Next, I ran **`mvn package`** to bundle the compiled code and tests into a runnable JAR artifact. Maven automatically ran the earlier phases first and re-executed the test suite.

```bash
mvn package
```

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="Run mvn package to Build workshop-app JAR" width="700">
</a>

---

#### Step 7 – Start App in Background with `nohup`
`mvn package` succeeded in `13.255 s`, creating `/home/ubuntu/workshop_app/target/workshop-app.jar`. I moved into `target/` and started the app in the background with **`nohup java -jar workshop-app.jar > app.log &`**, then checked `jobs` to confirm it was running (`PID 4145`).

```bash
cd target
ls
nohup java -jar workshop-app.jar > app.log &
jobs
```

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="Build Success and Start App in Background Using nohup" width="700">
</a>

---

#### Step 8 – Confirm Security Group Allows Port `8081`
I checked the inbound rules for security group **`sg-0971d3bb7f3898d6a`** to confirm **SSH (Port `22`)** and **Custom TCP (Port `8081`)** were open for `0.0.0.0/0`.

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="Verify EC2 Security Group Inbound Rules for Ports 22 and 8081" width="700">
</a>

---

#### Step 9 – Verify Live App in Browser
I opened **`http://32.199.168.172:8081`** in my browser and verified that the **Course Registration Portal** loaded cleanly while running in the background on EC2.

<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="Live Course Registration Portal Running on Port 8081" width="700">
</a>

---

#### Step 10 – Inspect Logs (`tail`, `cat`) & Process (`ps`)
Finally, I inspected **`app.log`** using `tail app.log` and `cat app.log` to confirm Tomcat started on port `8081` (`Started WorkshopApplication in 4.458 seconds`), and ran **`ps`** to confirm the `java` process (`PID 4145`) was actively running.

```bash
tail app.log
cat app.log
ps
```

<a href="Images/16.png" target="_blank">
  <img src="Images/16.png" alt="Inspect app.log with tail and cat and Verify Java Process with ps" width="700">
</a>

---

### **4. Learning Outcomes**
- Understood what **Apache Maven** is, why Java teams use it, and what a software **Build** means.
- Learned the **Maven Architecture** (`pom.xml`, Local `.m2`, Central, and Remote repositories) and the complete **Maven Lifecycle** (`clean`, `validate`, `compile`, `test`, `package`, `verify`, `install`, `deploy`).
- Practiced running each Maven phase step-by-step on an AWS EC2 Ubuntu server and confirmed all 11 Spring Boot tests passed.
- Deployed `workshop-app.jar` in the background using **`nohup ... > app.log &`**, verified it live in a browser on port `8081`, and monitored it using `jobs`, `tail`, `cat`, and `ps`.