# Day 12: Docker Push
**Roll Number:** STU-00061

---

### **1. Simple Concept Overview**

#### What is Docker Hub?
**Docker Hub** is like **GitHub, but for Docker Images**.
- On **GitHub**, you use `git push` and `git pull` to save and share **code**.
- On **Docker Hub**, you use `docker push` and `docker pull` to save and share **Docker Images**.

#### Why Do We Use `docker tag`?
Before pushing an image, you must add your Docker Hub username so Docker knows where to upload it:
```text
<username>/<repository-name>:<tag>
```
Example: `ramu34/workshop-app:v2`

---

### **2. Step-by-Step Guide (Images 1 to 11)**

#### 1. Dockerfile Recap (`Images/1.png`)
Think of a **Dockerfile** like writing a simple letter of instructions to Docker. Sir recapped the main instructions used to build `workshop-app.jar`:
- `FROM`: Picks a starting base image from Docker Hub.
- `LABEL`: Adds the creator's name (`Ramu`).
- `WORKDIR /APP`: Sets the working folder inside the container.
- `COPY <src> <target>`: Copies your project files (`src/`, `pom.xml`) into the container.
- `RUN mvn clean package -DskipTests`: Builds the `.jar` file inside the image without running tests.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="1 - Dockerfile Recap Whiteboard Notes" width="700">
</a>

---

#### 2. Docker Push & Docker Hub (`Images/2.png`)
Sir explained how **Docker Hub** works using a simple Git comparison:
- **Git / GitHub:** Local Repo ↔ Remote Repo on GitHub (`git push` / `git pull`).
- **Docker / Docker Hub:** Local Images ↔ Repositories on Docker Hub (`docker push` / `docker pull`).
- One repository on Docker Hub can store multiple versions (tags) of your image.

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="2 - Docker Push and Docker Hub Analogy" width="700">
</a>

---

#### 3. Verify Running EC2 Instance (`Images/4.png`)
In the AWS EC2 console, I checked that my **`DAY-8`** instance (`i-0b1aab1f9076e2673`) was **Running** (`3/3 checks passed`) with Public IPv4 **`44.222.254.46`**.


<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="3 - SSH into Ubuntu EC2 Instance" width="700">
</a>

---

#### 4. Connect to EC2 via SSH (`Images/3.png`)
I opened Git Bash (`~/Downloads`) and connected to my Ubuntu EC2 server using my `.pem` key:

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-44-222-254-46.compute-1.amazonaws.com
```
<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="4 - Verify EC2 Instance DAY-8 is Running" width="700">
</a>

---

#### 5. Check Containers & Login to Docker Hub (`Images/5.png`)
I checked existing containers using `docker ps` and `docker ps -a`, then logged in to my Docker Hub account (`ramu34`) with:

```bash
docker ps
docker ps -a
docker login -u ramu34
```
The terminal printed **`Login Succeeded`**.

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="5 - Check Containers and Docker Login" width="700">
</a>

---

#### 6. Clean Up, Tag & Push Image to Docker Hub (`Images/6.png`)
I deleted two old images (`workshop-app:v3` and `workshop-app:v4`), tagged `workshop-app:v2` with my Docker Hub username, pushed it online, and also created a second tag (`ramu34/intenship-day-12`):

```bash

docker tag workshop-app:v2 ramu34/workshop-app:v2
docker push ramu34/workshop-app:v2
docker tag workshop-app:v2 ramu34/intenship-day-12
```

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="6 - Tag and Push Image to Docker Hub" width="700">
</a>

---

#### 7. Remove Local Tags & Pull Back from Docker Hub (`Images/7.png`)
To make sure the image works from Docker Hub, I removed the local tags, pulled the image back down from Docker Hub, and checked `docker images`:

```bash
docker rmi ramu34/intenship-day-12:latest
docker rmi ramu34/workshop-app:v2
docker pull ramu34/intenship-day-12:latest
docker images
```

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="7 - Remove Local Tags and Pull Image" width="700">
</a>

---

#### 8. Clean Up Unused Images (`Images/8.png`)
I removed unused local images and verified the remaining ones with `docker images`. Docker kept `hello-world:latest` and `workshop:v1` because stopped containers were still using them.

```bash
docker rmi $(docker images)
docker images
```

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="8 - Clean Up Unused Images" width="700">
</a>

---

#### 9. Container Management Commands (`Images/9.png`)
In this live slide, Sir reviewed the everyday commands used to control containers:
- `docker logs <container-ID>` — View logs of a running container.
- `docker stop <container-ID>` — Stop a running container.
- `docker start <container-ID>` — Start a stopped container again.
- `docker rm <container-ID>` — Delete a stopped container.
- `docker rmi <image-name>` — Delete a Docker image.
- `docker exec -it <container-ID> /bin/bash` — Open a terminal shell inside a running container.

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="9 - Container Management Commands" width="700">
</a>

---

#### 10. Full Docker Recap (`Images/10.png`)
This final slide summarizes everything learned so far:
- `sudo apt install docker.io -y` — Install Docker on Ubuntu.
- `sudo usermod -aG docker ubuntu` — Run Docker without `sudo`.
- `Dockerfile` → `docker build -t <img-name>` — Build a custom image.
- `docker run -d -p out:in <img-name>` — Run a container in the background with port mapping.
- `docker images`, `docker ps`, `docker ps -a` — List images, running containers, and all containers.

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="10 - Full Docker Recap Notes" width="700">
</a>

---

#### 11. Final Result: Pushed Repositories on Docker Hub (`Images/11.png`)
Finally, I opened **`hub.docker.com/repositories/ramu34`** in my browser and confirmed both **`ramu34/intenship-day-12`** and **`ramu34/workshop-app`** are uploaded as public repositories on Docker Hub.

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="11 - Final Result Repositories on Docker Hub" width="700">
</a>

---

### **3. Learning Outcomes**
- Understood that **Docker Hub** stores Docker images the same way **GitHub** stores code.
- Practiced logging in (`docker login`), tagging (`docker tag`), pushing (`docker push`), pulling (`docker pull`), and cleaning up images (`docker rmi`).
- Learned key container commands (`docker logs`, `docker stop`, `docker start`, `docker rm`, `docker exec -it`).
- Confirmed the pushed images live on **Docker Hub**.