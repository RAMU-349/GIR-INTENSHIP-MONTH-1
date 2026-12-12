# Day 2 – AWS EC2 & Linux System Fundamentals
# Roll Number : STU-00061

## 1. AWS EC2 Pricing Models

<a href="Images/pricing-models.png" target="_blank">
  <img src="Images/pricing-models.png" alt="AWS EC2 Pricing Models" width="700">
</a>

### Session Overview
Learned about AWS EC2 pricing models and their role in managing cloud infrastructure costs.

### Topics Covered
- On-Demand Instances
- Spot Instances
- Reserved Instances
- Savings Plans

### Learning Outcomes
- Understood different EC2 pricing options and their cost benefits.

---

## 2. Launching an EC2 Spot Instance

### Step 1 – Launch Instance
Opened the AWS Management Console, navigated to EC2, and initiated the instance launch process.

<a href="Images/instance.png" target="_blank">
  <img src="Images/instance.png" alt="Launch Instance" width="700">
</a>

### Step 2 – Select Instance Type
Selected Ubuntu as the Amazon Machine Image (AMI) and configured the instance type as `t3.micro`.

<a href="Images/instance-type.png" target="_blank">
  <img src="Images/instance-type.png" alt="Instance Type" width="700">
</a>

### Step 3 – Create Key Pair
Created an RSA key pair in `.pem` format and downloaded the private key for secure SSH authentication.

<a href="Images/key-pair.png" target="_blank">
  <img src="Images/key-pair.png" alt="Key Pair Creation" width="700">
</a>

### Step 4 – Configure Storage Volume
Configured the root EBS volume with a storage capacity of 20 GB.

<a href="Images/volume.png" target="_blank">
  <img src="Images/volume.png" alt="EBS Volume Configuration" width="700">
</a>

### Step 5 – Select Spot Purchasing Option
Selected the Spot Instance purchasing option to utilize available spare AWS computing capacity at a potentially lower cost.

<a href="Images/spot-inst.png" target="_blank">
  <img src="Images/spot-inst.png" alt="Spot Instance Option" width="700">
</a>

### Step 6 – Launch and Verify
Reviewed the configurations, launched the EC2 Spot Instance named `spot-instance-61`, and verified its status through the EC2 dashboard.

<a href="Images/verify.png" target="_blank">
  <img src="Images/verify.png" alt="Instance Status Verification" width="700">
</a>

### Step 7 – Connect to EC2 Instance

Established a secure SSH connection to the Ubuntu EC2 instance using the downloaded `.pem` private key.


ssh -i "spot-instance-61-key.pem" ubuntu@ec2-184-73-116-229.compute-1.amazonaws.com


<a href="Images/ub.png" target="_blank">
  <img src="Images/ub.png" alt="SSH Connection to Ubuntu Instance" width="700">
</a>


### Learning Outcomes

- Learned to launch and configure an AWS EC2 Spot Instance.
- Practiced selecting Ubuntu AMI and configuring instance types.
- Understood key pair creation and EBS storage configuration.
- Gained experience connecting to an EC2 instance using SSH.
- Learned to verify instance status through the AWS Management Console.


## 3. Linux System Fundamentals

### Overview
Explored essential Linux commands for directory navigation, system inspection, privilege escalation, file management, text editing, and permissions.

### 3.1 Navigation, System Inspection & Privilege Escalation

- `pwd` – Displays the current working directory.
- `ls` – Lists files and directories.
- `ls -a` – Displays hidden files and directories.
- `ls -la` – Displays detailed file information, including hidden files and permissions.
- `ll` – Lists files in long format (available as an alias in many Linux environments).
- `cd` – Changes the current directory.
- `cd ..` – Moves to the parent directory.
- `man ls` – Displays the manual page for the `ls` command.
- `sudo -i` – Opens an interactive root shell with administrative privileges.

<a href="Images/u1.png" target="_blank">
  <img src="Images/u1.png" alt="Linux Navigation and Sudo Commands" width="700">
</a>

### 3.2 Exploring System Directories & Filtering Output

- `cd /tmp` – Navigates to the temporary files directory.
- `cd /bin` – Navigates to the directory containing essential user commands.
- `ls | grep <pattern>` – Uses a pipe (`|`) to pass command output to `grep` for filtering specific results.

<a href="Images/u2.png" target="_blank">
  <img src="Images/u2.png" alt="Exploring Linux System Directories" width="700">
</a>

<a href="Images/u3.png" target="_blank">
  <img src="Images/u3.png" alt="Filtering Output Using Grep" width="700">
</a>

### 3.3 File & Directory Management

- `touch devsecops.txt` – Creates an empty file.
- `touch text1 text2` – Creates multiple empty files.
- `mkdir Intenship` – Creates a new directory.
- `echo "Hello " > hello.txt` – Writes text into a file, overwriting existing content.
- `echo "Students" >> hello.txt` – Appends text to the end of a file.
- `cat <filename>` – Displays the contents of a file.

<a href="Images/u4.png" target="_blank">
  <img src="Images/u4.png" alt="Linux File and Directory Management" width="700">
</a>

### 3.4 Terminal Text Editors (vi & nano)

- `vi devsecops.txt` – Opens a file using the Vi text editor.
- `:wq!` – Saves changes and exits the Vi editor.
- `nano intenship.txt` – Opens a file using the Nano text editor.

<a href="Images/vi.png" target="_blank">
  <img src="Images/vi.png" alt="Editing Files Using Vi" width="700">
</a>

<a href="Images/nano.png" target="_blank">
  <img src="Images/nano.png" alt="Editing Files Using Nano" width="700">
</a>

### 3.5 File & Directory Permissions (chmod)

- `chmod u-x Intenship` – Removes execute permission from the owner.
- `chmod g+x Intenship` – Adds execute permission for the group.
- `chmod o=w Intenship` – Sets write-only permission for others.
- `chmod 755 Intenship` – Sets `rwxr-xr-x` permissions:
  - Owner: Read, write, execute (7).
  - Group: Read and execute (5).
  - Others: Read and execute (5).
- `ls -l` – Displays file and directory permissions.

<a href="Images/u5.png" target="_blank">
  <img src="Images/u5.png" alt="Linux File and Directory Permissions" width="700">
</a>

---

## Learning Outcomes

- Understood AWS EC2 pricing models and their cost benefits.
- Gained hands-on experience launching and configuring an EC2 Spot Instance.
- Learned to connect to an Ubuntu EC2 instance using SSH authentication.
- Practiced Linux directory navigation and system inspection.
- Explored privilege escalation and command output filtering.
- Practiced file creation, directory management, and text editing.
- Learned Linux file and directory permissions using `chmod`.