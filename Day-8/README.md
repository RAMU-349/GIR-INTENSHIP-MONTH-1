# Day 8: Deploying a Spring Boot Application on AWS EC2
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is Spring Boot?
**Spring Boot** is a popular Java framework that makes it easy to build and run standalone web applications without complicated setup.
- **Simple Example:** Normally, to run a Java web app, you would have to install a separate web server (like Tomcat) and configure many XML files. Spring Boot packs the web server right inside your app's **`.jar` file**, so you can start your entire website with just one command: `java -jar workshop-app.jar`.

#### What is Apache Maven?
**Maven** is a build and dependency management tool for Java projects. It reads the `pom.xml` file in your project, automatically downloads all the libraries you need, runs your tests, and packages your code into a runnable `.jar` file.
- **Simple Example:** Think of Maven like a **smart recipe assistant**—you give it the shopping list (`pom.xml`), and it downloads the ingredients (dependencies), cooks the dish (compiles code), tastes it (runs tests), and packs it into a lunchbox (`workshop-app.jar`).

#### What is a JAR File (`.jar`)?
A **JAR (Java Archive)** file is a single packaged file that bundles all your compiled Java classes, web pages, and required libraries together so they can be easily run on any server with Java installed.

#### What is a Security Group & Port?
An **AWS Security Group** acts like a virtual firewall around your EC2 instance. A **Port** is like a specific door number where an app listens for traffic.
- **Port `22` (SSH):** Used by you to log into the Ubuntu server from your terminal.
- **Port `8081` (Custom TCP):** Used by the Spring Boot **Course Registration Portal** so users can open it in a web browser.

---

#### Important Commands Used Today

| Command | What It Does (In Simple Words) |
| :--- | :--- |
| `ssh -i "key.pem" ubuntu@<public-dns>` | Connects to your AWS EC2 Ubuntu server securely from your computer. |
| `git clone <repo-url>` | Downloads the Spring Boot project source code from GitHub onto the server. |
| `sudo apt update` | Refreshes Ubuntu's list of available software packages. |
| `sudo apt install -y openjdk-25-jdk-headless maven git` | Installs the Java JDK, Maven, and Git. |
| `mvn -v` | Checks the installed Apache Maven and Java versions. |
| `mvn clean install` | Cleans old builds, downloads dependencies, compiles code, runs tests, and builds the `.jar` file. |
| `java -jar workshop-app.jar` | Starts the Spring Boot web application on the server. |

---

### **2. Hands-On Lab Walkthrough (`DAY-8`)**

#### Step 1 – Launch EC2 Instance & Choose Ubuntu AMI
First, I opened the AWS EC2 console and started launching a new instance named **`DAY-8`**, selecting **`Ubuntu Server 26.04 LTS (HVM)`** (`ami-0bea84de378110048`) as the operating system.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="Launch EC2 Instance DAY-8 and Select Ubuntu 26.04 LTS" width="700">
</a>

---

#### Step 2 – Select Instance Type & Key Pair
Next, I chose the **`m7i-flex.large`** instance type (`2 vCPU`, `8 GiB Memory`), selected my existing key pair **`linux server key`**, and kept the default VPC network settings.

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="Select m7i-flex.large Instance Type and Key Pair" width="700">
</a>

---

#### Step 3 – Configure Firewall (SSH) & Storage
I enabled **Auto-assign public IP**, created a new security group **`launch-wizard-11`** allowing **SSH (TCP Port `22`)** from `0.0.0.0/0`, and set the root storage volume to **`80 GiB gp3`** before clicking **Launch instance**.

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="Configure Security Group SSH Rule and 80 GiB Storage" width="700">
</a>

---

#### Step 4 – Verify Running EC2 Instance
I verified in the EC2 dashboard that **`DAY-8`** (`i-0b1aab1f9076e2673`) entered the **Running** state (`3/3 checks passed`) in `us-east-1c` with a Public IPv4 address (`54.147.176.253`) and Private IPv4 address (`172.31.21.171`).

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="Verify EC2 Instance DAY-8 is Running" width="700">
</a>

---

#### Step 5 – Copy SSH Connection Command
I clicked **Connect → In SSH client** to copy the exact `chmod 400` and `ssh -i "linux-server-key.pem"` command needed to log into the Ubuntu server.

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="EC2 SSH Client Connection Instructions" width="700">
</a>

---

#### Step 6 – Create GitHub Repository (`GIR-INTENSHIP`)
I also created a new public GitHub repository named **`GIR-INTENSHIP`** under my account (`RAMU-349`) to store and document the internship work.

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="Create GitHub Repository GIR-INTENSHIP" width="700">
</a>

---

#### Step 7 – SSH into EC2 & Clone the Spring Boot Repository
From Git Bash (`~/Downloads`), I connected to the EC2 server via SSH, cloned the Spring Boot sample app (`workshop_app`), and moved into the project folder.

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-32-199-168-172.compute-1.amazonaws.com
git clone [https://github.com/chethan-vinayak/workshop_app.git](https://github.com/chethan-vinayak/workshop_app.git)
cd workshop_app/
```

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="SSH into EC2 and Clone workshop_app Repository" width="700">
</a>

---

#### Step 8 – Check Java & Update Ubuntu Package List
Inside `~/workshop_app`, I checked the files (`ls`) and ran `java --version`, which showed Java was not installed yet. Running `sudo apt install maven` failed before updating, so I ran **`sudo apt update`** to refresh Ubuntu's package list.

```bash
ls
java --version
sudo apt update
```

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="Check Java Version and Run sudo apt update" width="700">
</a>

---

#### Step 9 – Install Apache Maven
After updating the package list, I ran **`sudo apt install maven`** and pressed **`y`** to download and install Maven along with its Java runtime dependencies.

```bash
sudo apt install maven
```

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="Install Apache Maven on Ubuntu EC2" width="700">
</a>

---

#### Step 10 – Confirm Maven Installation Finished
Once the installation completed, the terminal confirmed that **`maven (3.9.12-1)`** and **`default-jre-headless`** were set up successfully.

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="Confirm Maven 3.9.12 Installation Complete" width="700">
</a>

---

#### Step 11 – Verify Maven Version & Start First Build
I ran **`mvn -v`** to confirm Apache Maven `3.9.12` and Java `25.0.5.1` were active, then started **`mvn clean install`** to download the Spring Boot project dependencies from Maven Central.

```bash
mvn -v
mvn clean install
```

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="Verify Maven Version and Run mvn clean install" width="700">
</a>

---

#### Step 12 – Install Full Java JDK (`openjdk-25-jdk-headless`)
Because the initial build hit a `MojoExecutionException` (only the JRE was installed, not the full compiler JDK), I installed the complete JDK using **`sudo apt install -y openjdk-25-jdk-headless maven git`**.

```bash
sudo apt install -y openjdk-25-jdk-headless maven git
```

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="Install openjdk-25-jdk-headless Maven and Git" width="700">
</a>

---

#### Step 13 – Re-run `mvn clean install` & Compile Source Code
With the full JDK installed, I ran **`mvn clean install`** again. Maven cleaned the `target` folder and successfully compiled 15 main source files and 4 test source files with `javac`.

```bash
mvn clean install
```

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="Maven Compiling Spring Boot Source and Test Files" width="700">
</a>

---

#### Step 14 – Automated Spring Boot Tests Run
During the build, Spring Boot (`v3.5.16`) automatically ran unit and integration tests—including **`WebLayerTests`** (`Tests run: 7, Failures: 0, Errors: 0`) and **`RegistrationServiceTests`**.

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="Spring Boot Automated Tests Passing During Maven Build" width="700">
</a>

---

#### Step 15 – Build Success (`workshop-app-1.0.0.jar` Created)
Maven finished packaging the application with **`BUILD SUCCESS`** in `20.624 s` and saved the runnable JAR file at `/home/ubuntu/workshop_app/target/workshop-app.jar`.

<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="Maven BUILD SUCCESS and JAR Creation" width="700">
</a>

---

#### Step 16 – Run the Spring Boot Application (`java -jar`)
I navigated into the `target` folder (`cd target`) and started the app with **`java -jar workshop-app.jar`**. The embedded Apache Tomcat server started up on **port `8081`** (`Started WorkshopApplication in 4.447 seconds`).

```bash
cd target
ls
java -jar workshop-app.jar
```

<a href="Images/16.png" target="_blank">
  <img src="Images/16.png" alt="Start Spring Boot App on Port 8081 with java -jar" width="700">
</a>

---

#### Step 17 – Open Port `8081` in AWS Security Group
To allow browser access from the internet, I edited the inbound rules of security group **`sg-0971d3bb7f3898d6a`** and added a **Custom TCP** rule for **Port `8081`** with source **`0.0.0.0/0`**, then clicked **Save rules**.

<a href="Images/17.png" target="_blank">
  <img src="Images/17.png" alt="Add Inbound Security Group Rule for Custom TCP Port 8081" width="700">
</a>

---

#### Step 18 – Verify Live Spring Boot App in Browser
Finally, I opened **`http://32.199.168.172:8081`** in my browser and confirmed that the **Course Registration Portal** loaded live with the available courses table and registration form.

<a href="Images/18.png" target="_blank">
  <img src="Images/18.png" alt="Live Course Registration Portal Running on EC2 Port 8081" width="700">
</a>

---

### **3. Learning Outcomes**
- Understood what **Spring Boot**, **Apache Maven**, and runnable **`.jar` files** are and how they work together to deploy Java web applications.
- Learned how to set up an Ubuntu EC2 server from scratch by installing **Java JDK (`openjdk-25-jdk-headless`)**, **Maven (`3.9.12`)**, and **Git**.
- Practiced cloning a GitHub repository, building and testing a Spring Boot app with **`mvn clean install`**, and running it on an embedded Tomcat server using **`java -jar workshop-app.jar`**.
- Configured an AWS **Security Group inbound rule** for **Custom TCP Port `8081`** and verified the live **Course Registration Portal** in a web browser.