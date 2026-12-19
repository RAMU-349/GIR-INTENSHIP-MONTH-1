# Day 11: Writing a Custom Dockerfile & Running Containers
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is a Dockerfile?
A **Dockerfile** is a plain text file containing step-by-step instructions that tell Docker how to build a **Docker Image** automatically.
- **Simple Example:** Think of a `Dockerfile` like a **recipe card** for your application. Instead of manually installing Java, Maven, copying code, and running `mvn clean package` every time you set up a new server, you write those steps once in a `Dockerfile`, and Docker builds the exact same runnable image (`workshop-app:v2`) every time.

#### Why Do We Need a Dockerfile?
- **Automation:** Replaces manual setup steps (`git clone`, `sudo apt install`, `mvn clean package`, `java -jar`) with a single `docker build` command.
- **Consistency:** Ensures your app runs with the exact same Java and Maven versions across your laptop, EC2 servers, and teammate machines.
- **Version Control:** You can save your `Dockerfile` in Git alongside your source code so changes to your environment are tracked.

---

#### Essential Dockerfile Instructions Used Today

| Instruction | What It Does (In Simple Words) |
| :--- | :--- |
| `FROM <image>` | Chooses the starting base image from Docker Hub (e.g., `maven:4.0.0-rc-7-eclipse-temurin-25-noble`). |
| `LABEL maintainer="Ramu"` | Adds metadata (like the author's name) to the image. |
| `WORKDIR /APP` | Sets the working directory inside the container where following commands run. |
| `COPY . .` | Copies project files from your EC2 folder into the container's `/APP` directory. |
| `RUN <command>` | Executes a command **during image build** (e.g., `RUN mvn clean package`). |
| `EXPOSE 8081` | Documents the port (`8081`) that the app listens on inside the container. |
| `ENTRYPOINT ["java", "-jar", "workshop-app.jar"]` | Sets the main command that runs automatically when the container starts. |

---

#### Important Docker Commands Used Today

| Command | What It Does (In Simple Words) |
| :--- | :--- |
| `mv Dockerfile Dockerfile-org` | Backs up the original `Dockerfile` before writing a custom one. |
| `docker build -t workshop-app:v2 .` | Builds a new Docker image named `workshop-app:v2` from the `Dockerfile` in the current directory (`.`). |
| `docker images` | Lists all Docker images available locally with their tags, IDs, and sizes. |
| `docker run -d -p 8081:8081 workshop-app:v2` | Starts a container in the background (`-d`) and maps EC2 port `8081` to container port `8081`. |
| `docker ps` | Shows currently running containers and their IDs, ports, and names. |
| `docker exec -it <container-id> /bin/bash` | Opens an interactive Bash shell **inside** a running container. |
| `exit` | Leaves the container's shell and returns to your EC2 host terminal. |
| `docker stop <container-id>` | Stops a running container cleanly (run this on the **host**, not inside the container). |
| `docker rm <container-id>` | Removes a stopped container to free up resources. |

---

### **2. Important Topics Explained by Sir (Class Notes & Diagrams)**

####  1 – Why We Need a Dockerfile & Build-to-Run Flow
**Important Topics Covered:**
- **Topic:** `DAY-11 Dockerfile — Why we need a Dockerfile?`
- **Build-to-Run Pipeline:** `Developer` → writes **`Dockerfile`** → **`docker build`** creates **`Docker Image`** → **`docker run`** starts **`Docker Container`**.
- **Key Takeaway:** A `Dockerfile` acts as the single blueprint that packages an application (whether a Java app or an ML model) together with all its dependencies so it runs reliably anywhere as a container.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="Day 11 Dockerfile Build to Run Pipeline" width="700">
</a>

---

####  2 – Manual Java App Deployment Steps vs. Dockerfile
**Important Topics Covered:**
- **Tools & Tech Needed:** **Maven** and **Java 25** (installed manually via `sudo apt install` on EC2).
- **Manual Deployment Workflow (`workshop-app` on EC2):**
  1. `git clone` the repository onto EC2.
  2. `cd workshop_app` (contains source code: `pom.xml`, `src/`, etc.).
  3. Run `mvn clean package` to generate the runnable **`.jar` file**.
  4. `cd target` and run `java -jar workshop-app.jar`.
- **Why Use a Dockerfile Instead:** Instead of repeating these manual setup steps on every server, we pull a **Base Image from Docker Hub** inside a `Dockerfile` and automate the entire setup.

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="Manual Java App Deployment Steps vs Dockerfile Notes" width="700">
</a>

---

####  3 – `ENTRYPOINT` Array & Core Docker CLI Commands
**Important Topics Covered:**
- **`ENTRYPOINT` Syntax:**
  - `ENTRYPOINT ["java", "-jar", "workshop-app.jar"]`
  - **1:** `"java"` (runtime executable)
  - **2:** `"-jar"` (flag to run a JAR file)
  - **3:** `"workshop-app.jar"` (the packaged application file)
- **Essential Commands Practiced:**
  - `docker build -t <name> .` (`.` tells Docker where the `Dockerfile` is located).
  - `docker run <img-name>` → upgraded to **`docker run -d -p 8081:8081 workshop-app:v2`** (detached mode + port mapping).
  - `docker exec -it <cont-id> /bin/bash` (opens an interactive `$` shell inside the running container).

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="ENTRYPOINT and Essential Docker Build Run Exec Commands Notes" width="700">
</a>

---

#### 4 – Intermediate Build Containers vs. Live Container
**Important Topics Covered:**
- **How `docker build` Works Internally:**
  1. Starts from your project folder (`workshop`: `pom.xml`, `src/` source files).
  2. For each instruction (`COPY`, `RUN mvn clean package`, `RUN cp target/workshop-app.jar /App`), Docker creates a temporary **intermediate / isolated container** to run that step, saves the result as a layer, and removes the temp container.
  3. Copies the built `.jar` from `/target/workshop-app.jar` into `/App`.
- **Build vs. Run:** **`docker build`** produces the image using temporary containers; **`docker run`** launches the final **Live Container** with `/App/workshop-app.jar`.

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="Docker Intermediate Build Containers vs Live Container Diagram" width="700">
</a>

---

### **3. Hands-On Lab Walkthrough (`workshop-app:v2`)**

#### Step 1 – Verify Running EC2 Instance (`DAY-8`)
First, I opened the AWS EC2 console and confirmed that my **`DAY-8`** instance (`i-0b1aab1f9076e2673`) was **Running** (`3/3 checks passed`) in `us-east-1c` with Public IPv4 **`13.218.217.61`** and Private IPv4 **`172.31.21.171`**.

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="Verify EC2 Instance DAY-8 is Running" width="700">
</a>

---

#### Step 2 – SSH into EC2 & Back Up Original `Dockerfile`
After connecting via SSH into the EC2 server, I moved into `~/workshop_app/`, backed up the existing `Dockerfile` to **`Dockerfile-org`**, and began creating a custom `Dockerfile` using `nano Dockerfile`.

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-18-212-211-236.compute-1.amazonaws.com
cd workshop_app/
mv Dockerfile Dockerfile-org
nano Dockerfile
```

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="SSH into EC2 and Backup Original Dockerfile to Dockerfile-org" width="700">
</a>

---

#### Step 3 – Inspect Custom `Dockerfile` & Start Building `workshop-app:v2`
I viewed the custom `Dockerfile` with `cat Dockerfile` (using `maven:4.0.0-rc-7-eclipse-temurin-25-noble`), checked existing images with `docker images`, and ran **`docker build -t workshop-app:v2 .`** to pull the base image and begin the 8-step build.

```bash
cat Dockerfile
docker images
docker build -t workshop-app:v2 .
```

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="View Custom Dockerfile and Start docker build workshop-app:v2" width="700">
</a>

---

#### Step 4 – Edit & Finalize Custom `Dockerfile` in `nano`
Inside `nano Dockerfile` on `ip-172-31-21-171`, I finalized the exact case-consistent paths (`WORKDIR /APP` and `RUN cp target/workshop-app.jar /APP`):

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-noble
LABEL maintainer="Ramu"
WORKDIR /APP
COPY . .
RUN mvn clean package
RUN cp target/workshop-app.jar /APP
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="Final Custom Dockerfile Content in nano Editor" width="700">
</a>

---

#### Step 5 – Build Success, Run Container & Exec into `/bin/bash`
Once `docker build -t workshop-app:v2 .` finished (`Successfully tagged workshop-app:v2`, size `1.03GB`), I launched the container with **`docker run -d -p 8081:8081 workshop-app:v2`** (`93b826b8d037` / `peaceful_almeida`), verified it with **`docker ps`**, and entered the container shell using **`docker exec -it 93b826b8d037 /bin/bash`**. (Note: a space is required between the container ID and `/bin/bash`.)

```bash
docker images
docker run -d -p 8081:8081 workshop-app:v2
docker ps
docker exec -it 93b826b8d037 /bin/bash
```

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="Build Success Run workshop-app:v2 and Enter Container with docker exec" width="700">
</a>

---

#### Step 6 – Inspect Container Files, Port Conflict & Clean Up
While testing, trying to launch a second container on the same port (`8081:8081`) gave a **`port is already allocated`** error because `93b826b8d037` was already using port `8081`. Inside container `93b826b8d037` (`/APP`), I ran `ls` and `ls -la` to confirm `workshop-app.jar` and the project files were present. After seeing `docker: command not found` when running `docker stop` *inside* the container, I ran **`exit`** to return to the EC2 host, stopped the container with **`docker stop 93b826b8d037`**, and removed it with **`docker rm 93b826b8d037`**.

```bash
# Inside container
ls -la
exit

# Back on EC2 host
docker stop 93b826b8d037
docker rm 93b826b8d037
```

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="Inspect Files Inside Container Exit and Stop Remove Container on Host" width="700">
</a>

---

### **4. Learning Outcomes**
- Understood why we write a **`Dockerfile`** to automate manual Java/Maven deployment steps into a repeatable image build.
- Learned the core Dockerfile instructions (`FROM`, `LABEL`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, and `ENTRYPOINT`) and how intermediate build containers create the final image.
- Built **`workshop-app:v2`** from a custom `Dockerfile`, ran it on port `8081`, and entered the running container with **`docker exec -it <id> /bin/bash`**.
- Learned to troubleshoot common Docker errors: missing the space before `/bin/bash` in `docker exec`, port `8081` allocation conflicts, and running `docker stop` / `docker rm` on the host instead of inside the container.