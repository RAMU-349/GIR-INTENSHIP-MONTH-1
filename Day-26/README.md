# Day 26: Nexus
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Real-World Analogy**

#### What is Sonatype Nexus Repository Manager?
**Sonatype Nexus Repository Manager** is a centralized artifact repository that stores, versions, and distributes build artifacts such as Maven `.jar` files, `.pom` descriptors, checksums, and metadata.

- **Real-World Analogy:** Think of **GitHub** as the **library of source code** (recipes), and **Nexus** as the **warehouse of finished products** (packaged `.jar` files) ready for deployment or reuse by other teams.

#### `maven-releases` vs. `maven-snapshots`
- **`maven-releases`:** Stores **stable, production-ready versions** (like `1.0.0` or `1.0.1`). Release artifacts are typically immutable once published.
- **`maven-snapshots`:** Stores **work-in-progress / development versions** (ending in `-SNAPSHOT`) that can be overwritten during active development.

#### How Maven Connects to Nexus
Two XML files work together to publish artifacts to Nexus:
1. **`pom.xml` (`<distributionManagement>`):** Tells Maven **where** to upload the artifacts (the Nexus repository URLs for releases and snapshots).
2. **`~/.m2/settings.xml` (`<servers>`):** Tells Maven **how to authenticate** (the username and password matching the `<id>` in `pom.xml`).

---

### **2. Step-by-Step Guide**

#### 1. Launch `Day-26-Nexus` EC2 Instance
In the AWS EC2 console, I started launching a new **Ubuntu Server 26.04 LTS** (`Free tier eligible`) instance named **`Day-26-Nexus`**.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="1 - Launch Day-26-Nexus EC2 Instance" width="700">
</a>

---

#### 2. Configure Instance Type, Key Pair & SSH Rule
I selected instance type **`m7i-flex.large`** (`2 vCPU, 8 GiB Memory`), key pair **`linux-server-key`**, and allowed **SSH** traffic from `0.0.0.0/0`.

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="2 - Configure Instance Type and Key Pair" width="700">
</a>

---

#### 3. Configure Root Storage Volume (`20 GiB gp3`)
I set the root EBS storage volume to **`20 GiB gp3`** before launching the instance.

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="3 - Configure Storage 20 GiB gp3" width="700">
</a>

---

#### 4. Connect to `Day-26-Nexus` via SSH
From Git Bash on Windows, I connected to the Ubuntu `26.04.1 LTS` server using SSH:

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-3-94-110-250.compute-1.amazonaws.com
```

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="4 - SSH into Day-26-Nexus EC2" width="700">
</a>

---

#### 5. Update Ubuntu Package Lists
I refreshed the Ubuntu package index before downloading Nexus:

```bash
sudo apt update
```

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="5 - Update Ubuntu Packages" width="700">
</a>

---

#### 6. Download & Extract Sonatype Nexus `3.92.2-01`
Inside `/opt`, I downloaded **`nexus-3.92.2-01-linux-x86_64.tar.gz`** and extracted it:

```bash
cd /opt
sudo wget [https://download.sonatype.com/nexus/3/nexus-3.92.2-01-linux-x86_64.tar.gz](https://download.sonatype.com/nexus/3/nexus-3.92.2-01-linux-x86_64.tar.gz)
sudo tar -zxvf nexus-3.92.2-01-linux-x86_64.tar.gz
```

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="6 - Download and Extract Nexus Archive" width="700">
</a>

---

#### 7. Rename Directory, Create `nexus` User & Set Ownership
I renamed `/opt/nexus-3.92.2-01` to **`/opt/nexus`**, created a dedicated system user **`nexus`**, and assigned ownership of `/opt/nexus` and `/opt/sonatype-work`:

```bash
sudo mv /opt/nexus-3.92.2-01 /opt/nexus
sudo useradd -r -d /opt/nexus -s /bin/false nexus
sudo chown -R nexus:nexus /opt/nexus
sudo chown -R nexus:nexus /opt/sonatype-work
ls -la
```

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="7 - Create nexus User and Set Permissions" width="700">
</a>

---

#### 8. Verify `nexus` User & Open `nexus.service`
I confirmed the **`nexus`** user existed via `getent passwd` and opened **`/etc/systemd/system/nexus.service`** in `nano`:

```bash
getent passwd
sudo nano /etc/systemd/system/nexus.service
```

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="8 - Verify nexus User and Open systemd Service File" width="700">
</a>

---

#### 9. Write Systemd Service Unit for Nexus
I configured `/etc/systemd/system/nexus.service` so Nexus runs as the **`nexus`** user and starts/stops cleanly with `systemctl`:

```ini
[Unit]
Description=Nexus Repository Manager
After=network.target

[Service]
Type=forking
LimitNOFILE=65536
User=nexus
Group=nexus
ExecStart=/opt/nexus/bin/nexus start
ExecStop=/opt/nexus/bin/nexus stop
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="9 - Configure nexus.service Unit File" width="700">
</a>

---

#### 10. Start & Verify `nexus.service`
I reloaded systemd, enabled Nexus on boot, started the service, and confirmed it was **`active (running)`**:

```bash
sudo systemctl daemon-reload
sudo systemctl enable nexus
sudo systemctl start nexus
sudo systemctl status nexus
```

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="10 - Start and Verify nexus.service Running" width="700">
</a>

---

#### 11. Clone `workshop_app` Repository
Back on the EC2 instance, I cloned **`workshop_app`** and opened `src/main/resources/application.properties` in `nano`:

```bash
git clone [https://github.com/chethan-vinayak/workshop_app.git](https://github.com/chethan-vinayak/workshop_app.git)
cd workshop_app/
nano src/main/resources/application.properties
```

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="11 - Clone workshop_app Repository" width="700">
</a>

---

#### 12. Update Application Port to `8083` in `application.properties`
Inside `~/workshop_app/src/main/resources/application.properties`, I changed **`server.port=8083`** so the Spring Boot app does not conflict with Nexus running on port **`8081`**. *(Security tip: blur or redact any AWS access keys shown in this file before sharing screenshots publicly.)*

<a href="Images/40.jpeg" target="_blank">
  <img src="Images/40.jpeg" alt="12 - Update server.port to 8083 in application.properties" width="700">
</a>

---

#### 13. Allow Custom TCP Ports `8083` and `8081`
I added Custom TCP inbound rules for ports **`8083`** (Spring Boot app) and **`8081`** (Nexus web UI) from **`Anywhere-IPv4` (`0.0.0.0/0`)** and clicked **Save rules**.

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="13 - Add Inbound Rules for Ports 8083 and 8081" width="700">
</a>

---

#### 14. Open Security Group Inbound Rules
In the AWS EC2 console, I opened the **`launch-wizard-9` (`sg-0ad3d6f6827202bee`)** security group and clicked **Edit inbound rules**.

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="14 - Open Security Group Edit Inbound Rules" width="700">
</a>

---

#### 15. Open Sonatype Nexus Web UI
I opened **`http://32.201.33.177:8081/#/login`** in Chrome and reached the **Sonatype Nexus Repository** login page pointing to `/opt/sonatype-work/nexus3/admin.password`.

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="15 - Sonatype Nexus Login Screen" width="700">
</a>

---

#### 16. Retrieve Initial Admin Password
In the terminal, I verified Nexus status and printed the initial generated admin password:

```bash
cat /opt/sonatype-work/nexus3/admin.password
```

*(Security tip: blur or redact this password before pushing screenshots to a public repo.)*

<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="16 - Read Nexus Initial Admin Password" width="700">
</a>

---

#### 17. Complete Nexus Setup Wizard
After signing in and updating the admin password, I reached **Setup Complete (6 of 6)** and clicked **Finish**.

<a href="Images/16.png" target="_blank">
  <img src="Images/16.png" alt="17 - Nexus Setup Complete Wizard" width="700">
</a>

---

#### 18. View Nexus Dashboard & Usage Center
The **Dashboard / Usage Center** confirmed the instance is healthy and ready (**`Usage below limits`**).

<a href="Images/17.png" target="_blank">
  <img src="Images/17.png" alt="18 - Nexus Dashboard Usage Center" width="700">
</a>

---

#### 19. Inspect `maven-releases` Repository
Under **Browse → `maven-releases`**, the repository was currently empty and ready to receive Maven artifacts.

<a href="Images/18.png" target="_blank">
  <img src="Images/18.png" alt="19 - Empty maven-releases Repository" width="700">
</a>

---

#### 20. Prepare `<distributionManagement>` XML Snippet
I prepared the Maven **`<distributionManagement>`** block pointing to my Nexus **`maven-releases`** and **`maven-snapshots`** repositories:

```xml
<distributionManagement>
    <repository>
        <id>nexus-releases</id>
        <name>Nexus Release Repository</name>
        <url>[http://32.201.33.177:8081/repository/maven-releases/](http://32.201.33.177:8081/repository/maven-releases/)</url>
    </repository>

    <snapshotRepository>
        <id>nexus-snapshots</id>
        <name>Nexus Snapshot Repository</name>
        <url>[http://32.201.33.177:8081/repository/maven-snapshots/](http://32.201.33.177:8081/repository/maven-snapshots/)</url>
    </snapshotRepository>
</distributionManagement>
```

<a href="Images/19.png" target="_blank">
  <img src="Images/19.png" alt="20 - Prepare distributionManagement XML Block" width="700">
</a>

---

#### 21. Add `<distributionManagement>` to `pom.xml`
Inside `~/workshop_app/pom.xml`, I added the **`<distributionManagement>`** section using `nano`.

<a href="Images/20.png" target="_blank">
  <img src="Images/20.png" alt="21 - Add distributionManagement to pom.xml" width="700">
</a>

---

#### 22. Prepare Maven `settings.xml` Credentials Block
I drafted the **`<servers>`** configuration for `settings.xml` matching the `<id>` values (`nexus-releases` and `nexus-snapshots`) with username **`admin`**. *(Security tip: blur or redact passwords before sharing screenshots publicly.)*

<a href="Images/21.png" target="_blank">
  <img src="Images/21.png" alt="22 - Prepare Maven settings.xml Servers Block" width="700">
</a>

---

#### 23. Run `mvn clean install`
Inside `~/workshop_app`, I ran **`mvn clean install`** to build the project and initialize the local `~/.m2` directory.

<a href="Images/22.png" target="_blank">
  <img src="Images/22.png" alt="23 - Run mvn clean install" width="700">
</a>

---

#### 24. Confirm `BUILD SUCCESS` & `.m2` Directory Created
Maven completed with **`BUILD SUCCESS`** (`29.883 s`), and `ls -la` in `/home/ubuntu` confirmed the **`.m2`** directory existed.

<a href="Images/23.png" target="_blank">
  <img src="Images/23.png" alt="24 - Confirm mvn clean install and .m2 Directory" width="700">
</a>

---

#### 25. Save Credentials into `~/.m2/settings.xml`
I opened **`/home/ubuntu/.m2/settings.xml`** in `nano` and pasted the **`<servers>`** XML configuration.

<a href="Images/24.png" target="_blank">
  <img src="Images/24.png" alt="25 - Edit ~/.m2/settings.xml in nano" width="700">
</a>

---

#### 26. Verify Saved `~/.m2/settings.xml`
I ran **`cat ~/.m2/settings.xml`** to double-check the XML structure and repository server IDs.

<a href="Images/25.png" target="_blank">
  <img src="Images/25.png" alt="26 - Verify ~/.m2/settings.xml Contents" width="700">
</a>

---

#### 27. Run `mvn clean deploy -DskipTests`
Inside `~/workshop_app`, I ran **`mvn clean deploy -DskipTests`** to package and upload the artifact to Nexus.

<a href="Images/26.png" target="_blank">
  <img src="Images/26.png" alt="27 - Run mvn clean deploy -DskipTests" width="700">
</a>

---

#### 28. Confirm Artifacts Uploaded to `nexus-releases`
Maven uploaded **`workshop-app-1.0.0.pom`**, **`workshop-app-1.0.0.jar`**, and **`maven-metadata.xml`** to `http://32.201.33.177:8081/repository/maven-releases/` and finished with **`BUILD SUCCESS`** (`5.806 s`).

<a href="Images/27.png" target="_blank">
  <img src="Images/27.png" alt="28 - mvn clean deploy BUILD SUCCESS" width="700">
</a>

---

#### 29. Verify Artifacts in Nexus `maven-releases` UI
Refreshing **Browse → `maven-releases`** in the Nexus web UI confirmed **`com/workshop/workshop-app/1.0.0`** was stored along with the `.jar`, `.pom`, `maven-metadata.xml`, and `.md5`/`.sha1` checksums.

<a href="Images/28.png" target="_blank">
  <img src="Images/28.png" alt="29 - Verify Artifacts in Nexus maven-releases" width="700">
</a>

---

#### 30. Add Nexus Credential Type in Jenkins
In Jenkins (**`Manage Jenkins → Credentials → System → Global → + Add Credentials`**), I selected **`Username with password`**.

<a href="Images/29.png" target="_blank">
  <img src="Images/29.png" alt="30 - Select Username with password in Jenkins" width="700">
</a>

---

#### 31. Create `nexus-credentials-id` in Jenkins
I entered **Scope:** `Global`, **Username:** `admin`, the Nexus password, **ID:** **`nexus-credentials-id`**, and clicked **`Create`**.

<a href="Images/30.png" target="_blank">
  <img src="Images/30.png" alt="31 - Create nexus-credentials-id Credential" width="700">
</a>

---

#### 32. Confirm `nexus-credentials-id` Is Saved
The global credentials list confirmed **`nexus-credentials-id`** (`admin/******`) is saved and ready for pipeline use.

<a href="Images/31.png" target="_blank">
  <img src="Images/31.png" alt="32 - Confirm nexus-credentials-id Saved" width="700">
</a>

---

#### 33. Add `NEXUS_URL` to `jenkinsfile` in VS Code
In VS Code, I added **`NEXUS_URL = 'http://32.201.33.177:8081/repository/maven-releases/'`** to the **`environment`** block of **`jenkinsfile`**.

<a href="Images/32.png" target="_blank">
  <img src="Images/32.png" alt="33 - Add NEXUS_URL to jenkinsfile in VS Code" width="700">
</a>

---

#### 34. Save Updated Pipeline Script in Jenkins
Inside **`Intenship-pipeline-61 → Configure → Pipeline`**, I added **`NEXUS_URL`** and saved the updated pipeline configuration.

<a href="Images/33.png" target="_blank">
  <img src="Images/33.png" alt="34 - Save NEXUS_URL in Jenkins Pipeline" width="700">
</a>

---

#### 35. Trigger `Build with Parameters` (`Nexus-pipeline:1.0`)
I clicked **`Build with Parameters`**, entered **`ImageName: Nexus-pipeline`** and **`ImageTag: 1.0`**, and clicked **`Build`**.

<a href="Images/34.png" target="_blank">
  <img src="Images/34.png" alt="35 - Trigger Build with Parameters Nexus-pipeline" width="700">
</a>

---

#### 36. Edit `pom.xml` for Version Bump
In `~/workshop_app/pom.xml`, I checked and updated the POM configuration (note: `<distributionManagement>` appeared twice here—keep only one inside `<project>` for clean XML).

<a href="Images/35.png" target="_blank">
  <img src="Images/35.png" alt="36 - Update pom.xml in nano" width="700">
</a>

---

#### 37. Validate `pom.xml` with `mvn validate`
Running **`mvn validate`** confirmed **`workshop-app 1.0.1`** passed validation with **`BUILD SUCCESS`** (`0.484 s`).

<a href="Images/36.png" target="_blank">
  <img src="Images/36.png" alt="37 - mvn validate BUILD SUCCESS for 1.0.1" width="700">
</a>

---

#### 38. Pipeline Build `#17` Passes `Deploy to Nexus`
In the **`Intenship-pipeline-61` Stage View**, **Build `#17`** turned green across every stage including **`Docker Push`**, **`Deploy to Nexus`** (`14s`), and **`Declarative: Post Actions`**.

<a href="Images/37.png" target="_blank">
  <img src="Images/37.png" alt="38 - Stage View Build 17 Passing Deploy to Nexus" width="700">
</a>

---

#### 39. Verify Build `#17` Console Output (`Finished: SUCCESS`)
The console output for **Build `#17`** confirmed `maven-metadata.xml` was uploaded to `nexus-releases` (**`BUILD SUCCESS`** in `8.793 s`), the local image `nexus-534:1.0` was untagged/cleaned up, and the run ended with **`Finished: SUCCESS`**.

<a href="Images/38.png" target="_blank">
  <img src="Images/38.png" alt="39 - Build 17 Console Output Finished SUCCESS" width="700">
</a>

---

#### 40. Verify `Declarative: Post Actions` Stage Logs
Opening **Stage Logs (`Declarative: Post Actions`)** for **Build `#17`** confirmed the final cleanup and notifications ran successfully:
- `Print Message -- Pipeline execution completed.`
- `Print Message -- Pipeline completed successfully.`
- `Shell Script -- docker rmi -f nexus-534:1.0 || true`

<a href="Images/39.png" target="_blank">
  <img src="Images/39.png" alt="40 - Verify Build 17 Post Actions Stage Logs" width="700">
</a>

---

### **3. Learning Outcomes**
- Installed and configured **Sonatype Nexus Repository Manager `3.92.2-01`** as a dedicated `systemd` service on Ubuntu EC2 (`Day-26-Nexus`).
- Configured Maven **`pom.xml`** (`<distributionManagement>`) and **`~/.m2/settings.xml`** (`<servers>`) to publish **`workshop-app-1.0.0.jar`** and metadata to **`maven-releases`**.
- Integrated Nexus authentication (`nexus-credentials-id`) and **`NEXUS_URL`** into the parameterized **Jenkins CI/CD pipeline**, achieving a full green **Build `#17`** including **`Deploy to Nexus`** and automated post-build cleanup.