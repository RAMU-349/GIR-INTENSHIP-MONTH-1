# Day 29 & 30: OWASP Dependency-Check (SCA), NVD API Key & Trivy Container Security Scanning
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Real-World Analogy**

#### What is Software Composition Analysis (SCA)?
Modern applications don't write every line of code from scratch—they rely on dozens of open-source libraries (Maven dependencies like Spring Boot, Tomcat, Jackson, and Apache Commons). **OWASP Dependency-Check** is an open-source **SCA tool** that inspects your project's dependencies, matches them against known vulnerabilities (**CVEs** from the **NVD** and **CISA KEV** databases), and can **fail the build** automatically when a critical vulnerability is found.

- **Real-World Analogy:** Think of **OWASP Dependency-Check** as an **ingredient safety inspector** checking every packaged ingredient you buy before you bake a cake, and **Trivy** as the **final health inspector** checking the finished cake (Docker image), its packaging (`Dockerfile`), and whether anything unsafe is baked inside.

#### NVD API Key & Shared Data Directory (`/opt/dc-data`)
- **NVD API Key:** The U.S. **National Vulnerability Database (NVD)** provides a free API key so Dependency-Check can download **~456,385+ vulnerability records** much faster without hitting strict public rate limits.
- **Shared Directory (`/opt/dc-data`):** Storing the downloaded database in `/opt/dc-data` (with group `jenkins` and permissions `2775`) allows both the `ubuntu` user and `jenkins` pipelines to reuse it offline with `-DautoUpdate=false`.

#### Trivy (`image` vs. `config`)
- **`trivy image`:** Scans both the **OS packages** inside a container (e.g., Alpine `3.24.4`) and **language-specific artifacts** (e.g., `app/app.jar`) for known CVEs and secrets.
- **`trivy config Dockerfile`:** Scans the **`Dockerfile`** itself for **security misconfigurations** (such as running as `root`, missing `HEALTHCHECK`, or using insecure permissions like `chmod 777`).

---

### **2. Step-by-Step Guide**

#### 1. Launch `jenkins-master` EC2 Instance
In the AWS EC2 console, I started launching an **Ubuntu Server 26.04 LTS** (`Free tier eligible`) instance named **`jenkins-master`**.

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="1 - Launch jenkins-master EC2 Instance" width="700">
</a>

---

#### 2. Configure Instance Type & Key Pair
I selected **`m7i-flex.large`** (`2 vCPU, 8 GiB Memory`) and the **`linux-server-key`** key pair.

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="2 - Select Instance Type and Key Pair" width="700">
</a>

---

#### 3. Configure VPC & Auto-Assign Public IP
Under **Network settings**, I used the default VPC (`vpc-0dc9dcc3d05c1cd6e`), enabled **Auto-assign public IP**, and created security group **`launch-wizard-4`**.

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="3 - Configure Network Settings and Public IP" width="700">
</a>

---

#### 4. Configure Security Group Rules & `80 GiB` Storage
I allowed **SSH (port `22`)** and **Custom TCP (port `8080`)** from `0.0.0.0/0` and configured **`80 GiB gp3`** root storage.

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="4 - Configure Inbound Rules and 80 GiB Storage" width="700">
</a>

---

#### 5. Verify `jenkins-master` Is Running
The EC2 dashboard confirmed **`jenkins-master`** (`i-09d9b3d6bee7234fc`) is **Running** (`3/3 checks passed`) with Public IP **`3.92.23.243`**.

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="5 - Verify jenkins-master Running" width="700">
</a>

---

#### 6. Open NVD API Key Request Page
In Chrome, I navigated to **`https://nvd.nist.gov/developers/request-an-api-key`** to request a free **National Vulnerability Database (NVD)** API key.

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="6 - NVD Request an API Key Page" width="700">
</a>

---

#### 7. Submit NVD API Key Request Form
I entered **`VARDHAMAN COLLEGE OF ENGINEERING`**, my email address, selected **`Academia`** as the Organization Type, agreed to the Terms of Use, and submitted the request.

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="7 - Fill Out NVD API Key Form" width="700">
</a>

---

#### 8. Receive Confirmation Email with UUID
NIST sent an activation email from **`nvd-noreply@nist.gov`** containing the confirmation URL and a single-use **UUID**.

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="8 - Receive NVD Confirmation Email with UUID" width="700">
</a>

---

#### 9. Confirm NVD API Key Request
I opened **`nvd.nist.gov/developers/confirm-api-key`**, entered my email and the **UUID**, and clicked **Confirm**.

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="9 - Confirm NVD API Key Request" width="700">
</a>

---

#### 10. Generate & Validate NVD API Key
The page generated and validated my personal **NVD API Key**. *(Security tip: blur or redact API keys before sharing screenshots publicly.)*

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="10 - Generated NVD API Key" width="700">
</a>

---

#### 11. Connect to `jenkinsmaster` via SSH
From Git Bash on Windows, I connected to **`jenkinsmaster`** via SSH:

```bash
ssh -i "linux-server-key.pem" ubuntu@ec2-52-20-194-181.compute-1.amazonaws.com
```

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="11 - SSH into jenkinsmaster EC2" width="700">
</a>

---

#### 12. Create Shared `/opt/dc-data` Directory
I created **`/opt/dc-data`** so both `ubuntu` and `jenkins` can share the local OWASP Dependency-Check vulnerability database:

```bash
sudo mkdir -p /opt/dc-data
sudo chown ubuntu:jenkins /opt/dc-data
sudo chmod 2775 /opt/dc-data
```

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="12 - Create /opt/dc-data Shared Directory" width="700">
</a>

---

#### 13. Export `NVD_API_KEY`, Clone `workshop_app` & Start DB Update
I exported **`NVD_API_KEY`**, cloned **`workshop_app`**, and launched the NVD database download in the background:

```bash
read -s -p "Paste your NVD API key: " NVD_API_KEY; echo
export NVD_API_KEY
git clone [https://github.com/chethan-vinayak/workshop_app.git](https://github.com/chethan-vinayak/workshop_app.git)
cd workshop_app/
nohup mvn -B dependency-check:update-only > ~/dc-update.log 2>&1 &
tail -f ~/dc-update.log
```

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="13 - Export NVD Key and Start DB Update" width="700">
</a>

---

#### 14. Confirm NVD & CISA KEV Database Update Succeeded
After processing all `229` batches and updating the **CISA Known Exploited Vulnerability** list, the job completed with **`BUILD SUCCESS`** (`03:15 min`).

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="14 - NVD Database Update BUILD SUCCESS" width="700">
</a>

---

#### 15. Run `mvn dependency:tree`
Inside `~/workshop_app`, I ran **`mvn dependency:tree`** to inspect all direct and transitive Java dependencies.

<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="15 - Run mvn dependency:tree" width="700">
</a>

---

#### 16. View Complete Dependency Tree
Maven listed the full dependency hierarchy and finished with **`BUILD SUCCESS`** (`17.564 s`).

<a href="Images/16.png" target="_blank">
  <img src="Images/16.png" alt="16 - Dependency Tree BUILD SUCCESS" width="700">
</a>

---

#### 17. Inspect `dependency-check-maven` Plugin Configuration
I inspected the OWASP Dependency-Check configuration inside `pom.xml`:

```bash
grep -A 25 "<artifactId>dependency-check-maven" pom.xml
```

It points to **`/opt/dc-data`**, reads **`NVD_API_KEY`** from the environment, fails the build on **`CVSS >= 9.0` (`<failBuildOnCVSS>9</failBuildOnCVSS>`)**, and outputs **HTML** and **JSON** reports.

<a href="Images/17.png" target="_blank">
  <img src="Images/17.png" alt="17 - Inspect dependency-check-maven Plugin Config" width="700">
</a>

---

#### 18. Run Offline OWASP Dependency-Check Scan
I ran the vulnerability scan using the local cached database:

```bash
mvn -B dependency-check:check -DautoUpdate=false
```

<a href="Images/18.png" target="_blank">
  <img src="Images/18.png" alt="18 - Run OWASP Dependency-Check Offline" width="700">
</a>

---

#### 19. Security Gate Blocks Build (`BUILD FAILURE`, CVSS ≥ 9.0)
The scan wrote `target/dependency-check-report.html` and `.json`, then intentionally failed the build (**`BUILD FAILURE`**, `13.398 s`) due to **CVSS ≥ 9.0 (CRITICAL)** vulnerabilities in:
- **`commons-text-1.9.jar`** (`CVE-2022-42889` — `9.8`)
- **`spring-core-6.2.19.jar`** (`CVE-2026-47884`, `CVE-2026-47892`, `CVE-2026-47891`, `CVE-2026-47890`, `CVE-2026-59313`, `CVE-2026-59283`)
- **`tomcat-embed-core-10.1.55.jar`** (`CVE-2026-65637`, `CVE-2026-65905`, `CVE-2026-53434`, `CVE-2026-55276`, `CVE-2026-59083`, `CVE-2026-59084`, `CVE-2026-65182`, `CVE-2026-68525`)

<a href="Images/19.png" target="_blank">
  <img src="Images/19.png" alt="19 - Dependency-Check Security Gate BUILD FAILURE" width="700">
</a>

---

#### 20. Parse JSON Report with `jq`
I queried `target/dependency-check-report.json` with **`jq`** to view a clean table of vulnerable JARs, CVE IDs, severity levels, and CVSS v3 scores.

<a href="Images/20.png" target="_blank">
  <img src="Images/20.png" alt="20 - Parse Dependency-Check JSON Report with jq" width="700">
</a>

---

#### 21. Upgrade `commons-text` (`1.9` → `1.15.0`) & Backup `pom.xml`
I upgraded **`commons-text`** to **`1.15.0`**, checked the latest `10.1.x` releases of **`tomcat-embed-core`** (`10.1.63`), and created a backup copy (`pom.xml.bak`):

```bash
sed -i 's#<version>1.9</version>#<version>1.15.0</version>#' pom.xml
curl -s [https://repo1.maven.org/maven2/org/apache/tomcat/embed/tomcat-embed-core/maven-metadata.xml](https://repo1.maven.org/maven2/org/apache/tomcat/embed/tomcat-embed-core/maven-metadata.xml) | grep "<version>10.1" | tail -3
cp pom.xml pom.xml.bak
```

<a href="Images/21.png" target="_blank">
  <img src="Images/21.png" alt="21 - Upgrade commons-text and Check Tomcat Version" width="700">
</a>

---

#### 22. Pin Tomcat `10.1.63` & Create `dependency-check-suppressions.xml`
I pinned **`<tomcat.version>10.1.63</tomcat.version>`** in `pom.xml`, created a time-bound **`dependency-check-suppressions.xml`** (until `2027-01-15Z`) for the Spring Framework `6.2.x` CVEs that do not yet have a `6.2.x` patch, wired `<suppressionFiles>` into `pom.xml`, and verified the changes with **`diff pom.xml.bak pom.xml`**.

<a href="Images/22.png" target="_blank">
  <img src="Images/22.png" alt="22 - Pin Tomcat 10.1.63 and Add Suppressions XML" width="700">
</a>

---

#### 23. Re-Run Full Verify & Dependency-Check Scan
I re-ran Maven to rebuild with the upgraded libraries and re-check the security gate:

```bash
mvn -B clean verify dependency-check:check -DautoUpdate=false
```

<a href="Images/23.png" target="_blank">
  <img src="Images/23.png" alt="23 - Re-Run mvn clean verify dependency-check" width="700">
</a>

---

#### 24. Confirm OWASP Security Gate Passed (`BUILD SUCCESS`)
With `commons-text` and `tomcat-embed-core` upgraded and the Spring `6.2.x` items temporarily suppressed, the scan completed with **`BUILD SUCCESS`** (`31.560 s`).

<a href="Images/24.png" target="_blank">
  <img src="Images/24.png" alt="24 - Dependency-Check BUILD SUCCESS" width="700">
</a>

---

#### 25. Confirm Zero CRITICAL CVEs & Install Trivy APT Repo
I verified with **`jq`** that only LOW/MEDIUM/HIGH items remained, then installed **`wget`** and **`gnupg`** and added the official **Aqua Security Trivy** GPG key and APT repository.

<a href="Images/25.png" target="_blank">
  <img src="Images/25.png" alt="25 - Verify Zero CRITICAL and Add Trivy Repo" width="700">
</a>

---

#### 26. Verify Trivy `0.77.0` & Configure Docker Permissions
I verified **`trivy --version`** (`0.77.0`), added `$USER` to the `docker` group (`newgrp docker`), and confirmed **`docker version`** (`29.1.3`).

<a href="Images/26.png" target="_blank">
  <img src="Images/26.png" alt="26 - Verify Trivy 0.77.0 and Docker Permissions" width="700">
</a>

---

#### 27. Build `workshop-app:1.0` & Run First Trivy Image Scan
I built the hardened image **`workshop-app:1.0`** (`eclipse-temurin:21-jre-alpine`) and ran **`trivy image workshop-app:1.0`**, which downloaded the Trivy Java vulnerability database.

<a href="Images/27.png" target="_blank">
  <img src="Images/27.png" alt="27 - Build workshop-app 1.0 and Run Trivy Scan" width="700">
</a>

---

#### 28. Review Trivy Report Summary (`workshop-app:1.0`)
The initial **Report Summary** showed:
- **`workshop-app:1.0 (alpine 3.24.4)`:** **54** vulnerabilities (`13` LOW, `22` MEDIUM, `19` HIGH, `0` CRITICAL)
- **`app/app.jar`:** **21** vulnerabilities

<a href="Images/28.png" target="_blank">
  <img src="Images/28.png" alt="28 - Trivy Report Summary for workshop-app 1.0" width="700">
</a>

---

#### 29. Inspect Spring Framework CVEs in Trivy Output
Scrolling through the Trivy table revealed Spring Framework vulnerabilities inside `app.jar`, including **`CVE-2026-47884` (`CRITICAL`)**.

<a href="Images/29.png" target="_blank">
  <img src="Images/29.png" alt="29 - Trivy Spring Framework CRITICAL CVE Details" width="700">
</a>

---

#### 30. Review Hardened `Dockerfile` & Filter CRITICAL Findings
I inspected the hardened **`Dockerfile`** (Alpine JRE base image, non-root `app` user, `--chown=app:app`, `HEALTHCHECK`) and ran:

```bash
trivy image --severity CRITICAL workshop-app:1.0
```

<a href="Images/30.png" target="_blank">
  <img src="Images/30.png" alt="30 - Hardened Dockerfile and Trivy CRITICAL Filter" width="700">
</a>

---

#### 31. View Filtered `CRITICAL` Results (`0` OS, `5` JAR)
Filtering to **`CRITICAL`** confirmed the Alpine OS layer had **`0`** critical findings, while **`app/app.jar`** had **`5`** (`CVE-2026-59414`, `CVE-2026-47884`, etc.).

<a href="Images/31.png" target="_blank">
  <img src="Images/31.png" alt="31 - Trivy CRITICAL Findings Summary" width="700">
</a>

---

#### 32. Inspect `Dockerfile-bad` & Build `workshop-app:bad`
After checking totals for `workshop-app:1.0` (`HIGH: 19, CRITICAL: 0` on Alpine; `HIGH: 7, CRITICAL: 5` on `app.jar`), I inspected the intentionally insecure **`Dockerfile-bad`** (old `jdk-jammy` base, hardcoded AWS env keys, `chmod 777`, runs as `root`, no `HEALTHCHECK`) and built **`workshop-app:bad`**.

<a href="Images/32.png" target="_blank">
  <img src="Images/32.png" alt="32 - Inspect Dockerfile-bad and Build Bad Image" width="700">
</a>

---

#### 33. Compare `workshop-app:bad` vs. Hardened `Dockerfile`
`workshop-app:bad` ballooned to **`1GB`** and added **`4` CRITICAL** OS/secret findings (`Total: 11` + `12` + `4`). I then updated `Dockerfile` and ran **`trivy config Dockerfile`** to scan for misconfigurations.

<a href="Images/33.png" target="_blank">
  <img src="Images/33.png" alt="33 - Scan workshop-app bad and Run trivy config" width="700">
</a>

---

#### 34. Confirm `0` Dockerfile Misconfigurations & Build `workshop-app:2.0`
`trivy config Dockerfile` reported **`0 Misconfigurations`**. I then upgraded the base image to **`eclipse-temurin:25-jre-alpine`** and built **`workshop-app:2.0`**.

<a href="Images/34.png" target="_blank">
  <img src="Images/34.png" alt="34 - Zero Misconfigurations and Build workshop-app 2.0" width="700">
</a>

---

#### 35. Scan `workshop-app:2.0` & Verify Non-Root Execution (`whoami`)
The final checks confirmed **`workshop-app:2.0`** reduced Alpine `HIGH` vulnerabilities from **`19` → `15`** (`CRITICAL: 0`), kept image size lean (`371MB` vs `1GB` for `bad`), and ran safely as the unprivileged **`app`** user:

```bash
trivy image -q --severity HIGH,CRITICAL workshop-app:2.0 | grep Total
docker run --rm --entrypoint whoami workshop-app:2.0
```

<a href="Images/35.png" target="_blank">
  <img src="Images/35.png" alt="35 - Scan workshop-app 2.0 and Verify Non-Root User" width="700">
</a>

---

### **3. Learning Outcomes**
- Requested and configured a personal **NVD API key** and shared offline database in **`/opt/dc-data`** for **OWASP Dependency-Check**.
- Ran SCA scans that blocked builds on **CVSS ≥ 9.0**, parsed reports with **`jq`**, upgraded **`commons-text`** (`1.15.0`) and **`tomcat-embed-core`** (`10.1.63`), added time-bound suppressions, and passed with **`BUILD SUCCESS`**.
- Installed **Trivy `0.77.0`**, compared an insecure image (`workshop-app:bad`, `1GB`, extra `4` CRITICAL findings) against hardened images (`1.0` and `2.0`), passed **`trivy config Dockerfile`** with **`0` misconfigurations**, and verified non-root execution (`app`).