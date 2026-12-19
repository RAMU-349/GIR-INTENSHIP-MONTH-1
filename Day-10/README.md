# Day 10: Docker Fundamentals & Docker Run
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is Docker?
**Docker** is a containerization platform used to package, deploy, scale, and manage applications along with everything they need to run (code, runtime, libraries, and settings).
- **Simple Example:** In **Day 9**, Maven packaged our Java code into a runnable `.jar` file. In **Day 10**, Docker takes that `.jar` file, packs it with Java 21 into a **Docker Image**, and runs it anywhere as a lightweight **Container**—solving the *"it works on my machine"* problem.

#### Docker vs. Virtual Machine (VM)
- **Virtual Machine (VM):** Uses a **Hypervisor** to run multiple separate Guest Operating Systems on top of a host server. Because each VM needs its own full OS, it is heavier and slower to start.
- **Docker Container:** Shares the host machine's **Operating System** and isolates only the application and its dependencies inside containers. This makes containers lightweight, fast, and easy to move.

#### Key Docker Terms
- **`Dockerfile`:** A simple text file containing step-by-step instructions to build a Docker Image.
- **Docker Image:** A read-only template/blueprint created from a `Dockerfile` (for example, `workshop:v1`).
- **Docker Container:** A live, running instance of a Docker Image.
- **Docker Registry (Docker Hub):** An online library where public and private Docker Images (like `hello-world`, `ubuntu`, or `eclipse-temurin`) are stored and pulled from.

---

#### Important Docker Commands Used Today

| Command | What It Does (In Simple Words) |
| :--- | :--- |
| `docker -v` | Checks the installed Docker version. |
| `sudo apt install docker.io -y` | Installs Docker on an Ubuntu EC2 server. |
| `docker images` | Lists all Docker Images downloaded or built on your machine. |
| `docker ps` | Shows currently **running** containers. |
| `docker ps -a` | Shows **all** containers (both running and stopped). |
| `docker build -t <name>:<tag> .` | Builds a Docker Image from the `Dockerfile` in the current folder. |
| `docker run -d -p 8081:8081 --name <name> <image>` | Runs a container in the background (`-d`), maps host port to container port (`-p`), and gives it a custom name. |
| `docker stop <container-id>` | Stops a running container cleanly. |
| `docker rm <container-id>` | Deletes a stopped container. |
| `docker rmi <image-id>` | Deletes a Docker Image. |

---

### **2. Important Topics Explained by Sir (Class Notes & Diagrams)**

#### Image 1 – Docker vs. Virtual Machine
**Important Topics Covered:**
- **Virtual Machine Stack:** `Infrastructure (Host Server)` → **`Hypervisor`** → multiple full Guest Operating Systems (`VM1`, `VM2`, `VM3`).
- **Docker Stack:** `Infrastructure (Host Server)` → single shared **`Operating System`** → **`Container Software`** → lightweight isolated **Containers**.
- **Key Takeaway:** Containers are faster and use far less memory than VMs because they share the host OS kernel instead of running a separate OS for every app.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="Docker vs Virtual Machine Architecture Comparison" width="700">
</a>

---

#### Image 2 – What is Docker? (Java `.jar` to Docker Image)
**Important Topics Covered:**
- **Definition:** Docker is a platform that uses container technology to automate **deployment, scaling, and management** of applications using containerization.
- **Packaging Concept:**
  - Just as **Maven (`mvn`)** compiles Java code into a runnable **`.jar` (exe)** file,
  - **Docker** packages the application + executable file into a **Docker Image**,
  - And runs that Image as a **Container**.

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="Docker Fundamentals and Packaging Applications into Containers" width="700">
</a>

---

#### Image 3 – Docker Architecture
**Important Topics Covered:**
- **Docker Client:** Where you type commands (`docker build`, `docker pull`, `docker run`).
- **Docker Host & Daemon:** The **Docker daemon** listens for Client requests and manages both **Images** and running **Containers**.
- **Docker Registry (Docker Hub):** Online storage for base and pre-built images (like Ubuntu, Nginx, Redis, etc.). When you run `docker pull` or `docker run`, the daemon fetches the image from the Registry if it is not already stored locally.

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="Docker Architecture Client Host Daemon Images Containers and Registry" width="700">
</a>

---

#### Image 4 (Slide) – Docker Build-to-Run Workflow (`Images/7.png`)
**Important Topics Covered:**
- **Core Pipeline:** `Developer` → writes **`Dockerfile`** → **`Build`** (`docker build`) → **`Docker Image`** → **`Run`** (`docker run`) → **`Docker Container`**.
- **Key Takeaway:** The `Dockerfile` is the recipe, the **Image** is the built package, and the **Container** is the live running application.

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="Dockerfile to Docker Image to Docker Container Workflow" width="700">
</a>

---

### **3. Hands-On Lab Walkthrough (`workshop_app` in Docker)**

#### Step 1 – Verify Running EC2 Instance (`DAY-8`)
First, I opened the AWS EC2 console and confirmed that my **`DAY-8`** instance (`i-0b1aab1f9076e2673`) was **Running** (`3/3 checks passed`) in `us-east-1c` with Public IPv4 **`13.218.217.61`** and Private IPv4 **`172.31.21.171`**.

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="Verify EC2 Instance DAY-8 is Running with Public IP 13.218.217.61" width="700">
</a>

---

#### Step 2 – SSH into EC2 & Check Docker
I connected to the EC2 server via SSH from Git Bash (`~/Downloads`) and ran **`docker -v`**, which showed that Docker was not installed yet on the server.

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-13-218-217-61.compute-1.amazonaws.com
docker -v
```

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="SSH into EC2 and Check Docker Version" width="700">
</a>

---

#### Step 3 – Install Docker on Ubuntu EC2
Next, I installed Docker using **`sudo apt install docker.io -y`**, which downloaded and set up `docker.io` along with dependencies like `containerd`, `runc`, `bridge-utils`, and `pigz`.

```bash
sudo apt install docker.io -y
```

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="Install docker.io on Ubuntu EC2 Instance" width="700">
</a>

---

#### Step 4 – Inspect the `Dockerfile` & Run `hello-world`
I moved into `~/workshop_app`, viewed the hardened **`Dockerfile`** (`cat Dockerfile` using `eclipse-temurin:21-jre-alpine`, non-root user `app`, `EXPOSE 8081`, `HEALTHCHECK`, and `ENTRYPOINT`), and ran **`sudo docker run hello-world`** to test Docker.

```bash
cd workshop_app/
cat Dockerfile
sudo docker run hello-world
```

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="View Hardened Dockerfile and Pull hello-world Image" width="700">
</a>

---

#### Step 5 – Confirm `Hello from Docker!` & Allow Non-`sudo` Docker Access
Docker printed **`Hello from Docker!`**, confirming the installation worked. To run Docker commands without typing `sudo` every time, I added `ubuntu` to the `docker` group and refreshed the group session with `newgrp docker`, then tested **`docker ps`**.

```bash
sudo usermod -aG docker ubuntu
newgrp docker
docker ps
```

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="Hello from Docker Output and Add ubuntu to docker Group" width="700">
</a>

---

#### Step 6 – Build the Custom Docker Image (`workshop:v1`)
Next, I built our Spring Boot application image using **`docker build -t workshop:v1 .`**. Docker executed all 8 steps from the `Dockerfile`—pulling `eclipse-temurin:21-jre-alpine`, creating the `app` user, copying `target/workshop-app.jar`, exposing port `8081`, and setting the entrypoint.

```bash
docker build -t workshop:v1 .
```

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="Build workshop:v1 Docker Image from Dockerfile" width="700">
</a>

---

#### Step 7 – List Images & Run `workshop:v1` Container
After the build succeeded (`Successfully tagged workshop:v1`), I ran **`docker images`** to verify `workshop:v1` (`352MB`) was listed, then launched it using **`docker run workshop:v1`**. Spring Boot started inside the container on port **`8081`**.

```bash
docker images
docker run workshop:v1
```

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="Verify docker images and Run workshop:v1 Container" width="700">
</a>

---

#### Step 8 – Test Browser Without Port Mapping (`ERR_TIMED_OUT`)
When I tried opening **`http://13.218.217.61`** without mapping the container port (`-p 8081:8081`) or specifying `:8081`, the browser returned **`This site can't be reached (ERR_TIMED_OUT)`**.

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="Browser ERR_TIMED_OUT Without Port Mapping" width="700">
</a>

---

#### Step 9 – Run Container in Detached Mode with Port Mapping (`-d -p 8081:8081`)
To make the app reachable from the browser and keep it running in the background, I ran **`docker run -d -p 8081:8081 --name workshop-container workshop:v1`**. I also practiced checking active and stopped containers with **`docker ps`** and **`docker ps -a`**, stopping containers with **`docker stop`**, and running another named container (`workshop_app`).

```bash
docker run -d -p 8081:8081 --name workshop-container workshop:v1
docker ps
docker ps -a
docker stop <container-id>
docker run --name workshop_app -d -p 8081:8081 workshop:v1
```

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="Run Container in Detached Mode with Port 8081 Mapping and Manage with docker ps and stop" width="700">
</a>

---

#### Step 10 – Final Result: Verify Live Containerized App in Browser
With the container running and port `8081:8081` mapped, I opened **`http://13.218.217.61:8081`** in my browser and confirmed the **Course Registration Portal** loaded live from the Docker container!

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="Live Course Registration Portal Running Inside Docker Container on Port 8081" width="700">
</a>

---

### **4. Command Summary (As Explained by Sir)**

#### Image 15 – Final Result: Essential Docker CLI Commands
**Important Commands Highlighted by Sir:**
- **Inspecting & Checking:** `docker -v`, `docker images`, `docker ps` (running containers), `docker ps -a` (all containers including stopped ones).
- **Stopping & Cleanup:** `docker stop <ID>`, `docker rm <ID>` (remove stopped container), `docker rmi <ID>` (remove image).
- **Building & Running:** `docker build -t <name> .` and `docker run -d -p 8081:8081 --name <name> workshop-app:v1`.

<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="Final Result Essential Docker CLI Commands Summary Notes" width="700">
</a>

---

### **5. Learning Outcomes**
- Understood what **Docker** is, how containers differ from **Virtual Machines**, and how the **Docker Architecture** (Client, Daemon, Host, Images, Containers, Registry) works.
- Installed **`docker.io`** on an Ubuntu EC2 server, tested it with `hello-world`, and configured non-`sudo` access for the `ubuntu` user.
- Built a custom Spring Boot image (**`workshop:v1`**) from a hardened `Dockerfile` using **`docker build -t workshop:v1 .`**.
- Learned why **`-p 8081:8081`** port mapping and **`-d`** detached mode are needed, ran and managed containers using **`docker run`**, **`docker ps`**, **`docker ps -a`**, **`docker images`**, and **`docker stop`**, and verified the live app in a browser.