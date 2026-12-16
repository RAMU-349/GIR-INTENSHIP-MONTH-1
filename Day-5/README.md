# Day 5 – AWS VPC Network
**Roll Number:** STU-00061

### **1. Virtual Private Cloud (VPC)**

#### Definition
**Amazon VPC (Virtual Private Cloud)** is a logically isolated virtual network within the AWS Cloud where you launch and manage AWS resources—such as EC2 instances, databases, and load balancers—with complete control over IP address ranges, subnets, route tables, and security gateways.

#### Real-World Example: The Gated Community Analogy
Think of an **AWS VPC** as a secured **Gated Community**:

- **VPC Boundary (The Outer Compound Wall):** Isolates your private cloud environment from the rest of the AWS public network.
- **Internet Gateway / IGW (The Main Security Gate):** The single controlled entry and exit point connecting the VPC to the external internet (visitors outside the gate).
- **Public Subnets (`Public A` & `Public B`):** Shared common areas like the **Park / Community Hall** and **Gym / Pools** that visitors can access directly through the Main Gate (`IGW`).
- **Private Subnets (`Private A` & `Private B`):** Restricted residential zones like **Apartments** and **Flats** that are isolated from direct outside access for security—only authorized internal traffic can reach them.

<a href="Images/vpc1.png" target="_blank">
  <img src="Images/vpc1.png" alt="AWS VPC Gated Community Analogy" width="700">
</a>

---

### **2. IP Address **

#### What is an IP Address?
An **IP (Internet Protocol) Address** is a unique numerical label assigned to every device or server connected to a network so that data packets can be accurately routed and delivered between sources and destinations.

#### Types of IP Addresses

| Category | Type | Description & Example |
| :--- | :--- | :--- |
| **By Version** | **IPv4** | 32-bit numeric address written in dotted-decimal format (e.g., `192.168.1.10`). Supports ~4.3 billion addresses. |
| **By Version** | **IPv6** | 128-bit hexadecimal address written in colon-separated groups (e.g., `2001:0db8:85a3::8a2e:0370:7334`). Created to solve IPv4 exhaustion. |
| **By Visibility** | **Public IP** | Globally unique address routable over the internet (used by resources in Public Subnets to communicate externally). |
| **By Visibility** | **Private IP** | Internal address used only inside a private network/VPC; not directly reachable from the internet (e.g., `10.0.1.5`). |
| **By Assignment** | **Static / Elastic IP** | Fixed IP address that stays the same even if an instance stops or restarts. |
| **By Assignment** | **Dynamic IP** | Temporary IP address assigned automatically that changes when a server restarts. |

---

#### How an IPv4 Address is Divided into Octets

An **IPv4 address** is **32 bits** long in binary and is divided into **4 equal parts** separated by dots (`.`). Each part contains **8 bits** (`1 byte`), which is why each segment is called an **Octet**.

- **Total Size:** `4 Octets × 8 Bits = 32 Bits`
- **Value Range per Octet:** Since each octet has 8 binary bits ($2^8 = 256$ combinations), its decimal value always ranges from **`0` to `255`**.

#### Brief Example (`192.168.1.10`)

```text
Decimal IP :      192     .     168     .      1      .     10
Binary IP  :   11000000   .  10101000   .  00000001   .  00001010
               └─Octet 1─┘   └─Octet 2─┘   └─Octet 3─┘   └─Octet 4─┘
                 (8 bits)      (8 bits)      (8 bits)      (8 bits)
```
### **3. CIDR Notation & IP Address Calculation**

#### Definition
**CIDR (Classless Inter-Domain Routing)** is a method used to allocate IP addresses and define network boundaries in AWS VPCs and subnets. It appends a slash (`/n`) to an IPv4 address to indicate how many bits are locked (reserved) for the network portion.

#### IP Calculation Formula
$$\text{Total IP Addresses} = 2^{(32 - n)}$$

- **`32`:** Total number of bits in an IPv4 address (4 octets × 8 bits).
- **`n`:** Subnet mask / prefix length (number of network bits held or utilized).
- **`32 - n`:** Remaining host bits available to assign to devices/instances.

#### Worked Example (`108.0.0.0/24`)
- **Base IP Address:** `108.0.0.0`
- **Subnet Mask Bits (`n`):** `24` bits locked for the network (the first 3 octets: `108.0.0`).
- **Available Host Bits (`32 - n`):** `32 - 24 = 8` bits remaining in the 4th octet.
- **Total IP Calculation:**
  $$2^{(32 - 24)} = 2^8 = 256\text{ IPs}$$
- **IP Range:** `108.0.0.0` to `108.0.0.255`

*(Note: In AWS VPC subnets, AWS reserves **5 IP addresses** in every subnet—the first 4 and the last 1—so a `/24` subnet provides **251 usable IP addresses** for EC2 instances and resources.)*

<a href="Images/vpc2.png" target="_blank">
  <img src="Images/vpc2.png" alt="CIDR IP Calculation Formula and Example" width="700">
</a>

#### How IP Addresses Increment Across Octets (Right-to-Left Rule)

IPv4 addresses count upward starting from the **rightmost octet (Octet 4)** toward the **leftmost octet (Octet 1)**. Whenever an octet reaches its maximum value of **`255`**, it resets to **`0`** and increments the next octet to the left by **`1`**.

#### Step-by-Step Progression Example (`108.0.0.0/24` → Expanding Beyond 256 IPs)

1. **First `/24` Block (`108.0.0.0` to `108.0.0.255`):**
   - **1st IP:** `108.0.0.0`
   - **2nd IP:** `108.0.0.1`
   - ...
   - **256th IP:** `108.0.0.255` *(Total = **256 IPs**)*

2. **Rolling Over to the Next Block (`108.0.1.0` to `108.0.1.255`):**
   - Once the 4th octet hits `255`, it rolls over to `0` and increments the 3rd octet (`0` → `1`):
   - `108.0.1.0`, `108.0.1.1`, `108.0.1.2`, ..., up to `108.0.1.255` *(Another **256 IPs**)*
   - Combining both blocks (`108.0.0.0` – `108.0.1.255`) gives **`256 + 256 = 512 IPs`** (which corresponds to a `/23` CIDR block).

3. **Continuing Across the 3rd Octet (`108.0.2.0` up to `108.0.255.255`):**
   - After `108.0.1.255`, the 3rd octet increments to `2` (`108.0.2.0` – `108.0.2.255`), continuing block by block until it reaches `108.0.255.0` – `108.0.255.255` (a full `/16` network of **65,536 IPs**).

<a href="Images/vpc3.png" target="_blank">
  <img src="Images/vpc3.png" alt="IPv4 Octet Increment and Block Progression" width="700">
</a>

### **4. VPC Routing, Internet Gateway (IGW) & Public vs. Private Subnets**

#### Key Components in the Architecture
- **VPC (`108.0.0.0/24`):** The isolated network boundary containing all subnets, route tables, and instances.
- **Internet Gateway (IGW):** A horizontally scaled, redundant VPC component that enables two-way communication between instances in your VPC and the external internet (e.g., `www.exam.com`).
- **Route Table (RT):** A set of rules (routes) that determines where network traffic from a subnet is directed.
- **Subnets (`Pub 1`, `Pub 2`, `Pvt 1`, `Pvt 2`):** Smaller network segments inside the VPC where AWS resources like EC2 instances are launched.

#### Default Behavior vs. Public Subnet Configuration
1. **All Subnets Are Private by Default:** When you create a new subnet in a VPC, it has no direct route to the internet.
2. **Default Route Tables Are Private:** By default, a Route Table only routes traffic locally inside the VPC (`local` route), keeping attached subnets (`Pvt 1`, `Pvt 2`) private.
3. **How a Subnet Becomes Public (`RT → IGW`):**
   - Attach an **Internet Gateway (IGW)** to the VPC.
   - Create or edit a **Public Route Table** and add a route directing internet-bound traffic (`0.0.0.0/0`) to the **IGW**.
   - Associate the target subnets (`Pub 1`, `Pub 2`) with that Public Route Table.

#### Traffic Flow Example (`www.exam.com` → `EC2` in `Pub 1`)
- **Source:** External user or website (`www.exam.com`) sends a request over the internet.
- **Entry Point:** Traffic enters the VPC through the **Internet Gateway (IGW)**.
- **Routing Decision:** The **Public Route Table** (`RT → IGW`) forwards the traffic into **Public Subnet 1 (`Pub 1`)**.
- **Destination:** The request reaches the **EC2 instance** hosted inside `Pub 1`, whereas instances inside `Pvt 1` and `Pvt 2` remain isolated because their Route Table has no route to the IGW.

<a href="Images/vpc4.png" target="_blank">
  <img src="Images/vpc4.png" alt="VPC Routing, Internet Gateway, and Public vs Private Subnets" width="700">
</a>\

### **Subnetting a VPC CIDR Block (Dividing `108.0.0.0/24` into 4 Subnets)**

#### Definition
**Subnetting** is the process of dividing a larger VPC network (`108.0.0.0/24`) into smaller, isolated sub-networks (subnets) so you can organize public and private workloads across Availability Zones while controlling IP allocation.

#### Step-by-Step Calculation (`108.0.0.0/24` → `/26` Subnets)
1. **Total VPC IP Pool:**
   - VPC CIDR: `108.0.0.0/24` → $2^{(32 - 24)} = 2^8 = \mathbf{256\text{ IPs}}$ (`108.0.0.0` to `108.0.0.255`)
2. **Subnet Size with `/26` Prefix:**
   - Subnet CIDR Prefix (`n`): `26`
   - Available Host Bits (`32 - 26`): `6` bits
   - IPs per Subnet:
     $$2^{(32 - 26)} = 2^6 = \mathbf{64\text{ IPs per subnet}}$$
3. **Total Number of Subnets Created:**
   $$\frac{256\text{ Total VPC IPs}}{64\text{ IPs per Subnet}} = \mathbf{4\text{ Subnets}}$$

#### Breakdown of the 4 Subnets (`64 IPs` Each)

| Subnet | CIDR Block | Starting IP | Ending IP | Total IPs | Usable AWS IPs (`-5`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1st Subnet** | `108.0.0.0/26` | `108.0.0.0` | `108.0.0.63` | `64` | `59` |
| **2nd Subnet** | `108.0.0.64/26` | `108.0.0.64` | `108.0.0.127` | `64` | `59` |
| **3rd Subnet** | `108.0.0.128/26` | `108.0.0.128` | `108.0.0.191` | `64` | `59` |
| **4th Subnet** | `108.0.0.192/26` | `108.0.0.192` | `108.0.0.255` | `64` | `59` |

<a href="Images/vpc5.png" target="_blank">
  <img src="Images/vpc5.png" alt="Dividing 108.0.0.0/24 into Four /26 Subnets" width="700">
</a>


### **6. Hands-On AWS VPC Lab Implementation (`MY-VPC-61`)**

#### Architecture Summary
Using the `108.0.0.0/24` CIDR block in **US East (N. Virginia) `us-east-1`**, a custom isolated VPC (`MY-VPC-61`) was built first, followed by creating and attaching an Internet Gateway (`MY-IGW-61`), dividing the address space into four `/26` subnets across two Availability Zones, configuring dedicated Public (`MY-PUB-RT-61`) and Private (`MY-PRVT-RT-61`) Route Tables, and launching an Ubuntu EC2 instance (`VPC-61`) verified via SSH.

---

#### Step 1 – Create Custom VPC (`MY-VPC-61`)
1. Navigated to **VPC → Your VPCs → Create VPC** in **US East (N. Virginia) `us-east-1`**.
2. Selected **VPC only**, entered Name tag **`MY-VPC-61`**, and specified IPv4 CIDR block **`108.0.0.0/24`** (`256` total IP addresses).
3. Clicked **Create VPC** and verified **`MY-VPC-61`** (`vpc-036bf4547c31bd7e7`) reached **Available** state, displaying its Resource Map across subnets, route tables, and network connections.

<a href="Images/MY-VPC-61.png" target="_blank">
  <img src="Images/MY-VPC-61.png" alt="Create Custom VPC MY-VPC-61" width="700">
</a>

---

#### Step 2 – Create & Attach Internet Gateway (`MY-IGW-61`)
1. Navigated to **VPC → Internet gateways → Create internet gateway**, entered Name tag **`MY-IGW-61`**, and created `igw-04451a2d716b7771e` to serve as the external internet gateway for the VPC.

<a href="Images/IGW.png" target="_blank">
  <img src="Images/IGW.png" alt="Create Internet Gateway MY-IGW-61" width="700">
</a>

2. Clicked **Attach to a VPC** and attached **`MY-IGW-61`** (`igw-04451a2d716b7771e`) to **`MY-VPC-61`** (`vpc-036bf4547c31bd7e7`) so public subnets can communicate with the external internet.

<a href="Images/ATTACH-IGW.png" target="_blank">
  <img src="Images/ATTACH-IGW.png" alt="Attach MY-IGW-61 to MY-VPC-61" width="700">
</a>

---

#### Step 3 – Create Four `/26` Subnets Across Two Availability Zones
Navigated to **VPC → Subnets → Create subnet** inside **`MY-VPC-61`** (`108.0.0.0/24`) and divided the address space into four `/26` subnets (`64` total IPs each, `59` usable AWS IPs after AWS reserves 5 IPs per subnet):

| Subnet Name | Subnet ID | Availability Zone | IPv4 CIDR Block | Usable IPs |
| :--- | :--- | :--- | :--- | :--- |
| **`PUBLIC-SUB-1`** | `subnet-0c26b5dfc4d47470c` | `us-east-1a` | `108.0.0.0/26` | `59` |
| **`PUBLIC-SUB-2`** | `subnet-0dba622f0aefc4eb` | `us-east-1b` | `108.0.0.64/26` | `59` |
| **`PRIVATE-SUB-1`** | `subnet-04908cf93ace6084f` | `us-east-1a` | `108.0.0.128/26` | `59` |
| **`PRIVATE-SUB-2`** | `subnet-034a84998cd0b028a` | `us-east-1b` | `108.0.0.192/26` | `59` |

1. **Create `PUBLIC-SUB-1`:** Configured the first public subnet in Availability Zone **`us-east-1a`** with IPv4 CIDR **`108.0.0.0/26`** (`64` IPs).

<a href="Images/PUB-1.png" target="_blank">
  <img src="Images/PUB-1.png" alt="Create PUBLIC-SUB-1 in us-east-1a" width="700">
</a>

2. **Create `PUBLIC-SUB-2`:** Configured the second public subnet in Availability Zone **`us-east-1b`** with IPv4 CIDR **`108.0.0.64/26`** for multi-AZ high availability.

<a href="Images/PUB-2.png" target="_blank">
  <img src="Images/PUB-2.png" alt="Create PUBLIC-SUB-2 in us-east-1b" width="700">
</a>

3. **Create `PRIVATE-SUB-1`:** Configured the first isolated private subnet in **`us-east-1a`** with IPv4 CIDR **`108.0.0.128/26`**.

<a href="Images/PRI-1.png" target="_blank">
  <img src="Images/PRI-1.png" alt="Create PRIVATE-SUB-1 in us-east-1a" width="700">
</a>

4. **Create & Verify `PRIVATE-SUB-2`:** Configured the second private subnet in **`us-east-1b`** with IPv4 CIDR **`108.0.0.192/26`** and verified **`59` available IPv4 addresses** in its subnet details.

<a href="Images/PRI-2.png" target="_blank">
  <img src="Images/PRI-2.png" alt="PRIVATE-SUB-2 Subnet Details" width="700">
</a>

5. **Verify All Subnets:** Confirmed all four subnets (`PUBLIC-SUB-1`, `PUBLIC-SUB-2`, `PRIVATE-SUB-1`, and `PRIVATE-SUB-2`) are listed as **Available** under `MY-VPC-61`.

<a href="Images/ALL-SUB.png" target="_blank">
  <img src="Images/ALL-SUB.png" alt="All Four Subnets Created and Available" width="700">
</a>

---

#### Step 4 – Create Route Tables, Add Internet Route & Associate Subnets
1. **Create Public Route Table (`MY-PUB-RT-61`):** Navigated to **VPC → Route tables → Create route table** inside **`MY-VPC-61`** and created **`MY-PUB-RT-61`** (`rtb-075f60556a173967c`) to manage external internet routing.

<a href="Images/PUB-RT.png" target="_blank">
  <img src="Images/PUB-RT.png" alt="Create Public Route Table MY-PUB-RT-61" width="700">
</a>

2. **Create Private Route Table (`MY-PRVT-RT-61`):** Created **`MY-PRVT-RT-61`** inside **`MY-VPC-61`** to keep private subnets isolated with only the default `108.0.0.0/24 → local` route.

<a href="Images/PRIV-RT.png" target="_blank">
  <img src="Images/PRIV-RT.png" alt="Create Private Route Table MY-PRVT-RT-61" width="700">
</a>

3. **Add Internet Gateway Route (`0.0.0.0/0`):** Opened **`MY-PUB-RT-61` → Routes → Edit routes**, added destination **`0.0.0.0/0`** pointing to Target **Internet Gateway (`igw-04451a2d716b7771e`)**, and clicked **Save changes**.

<a href="Images/RT-CON-IGW.png" target="_blank">
  <img src="Images/RT-CON-IGW.png" alt="Add 0.0.0.0/0 Route to Internet Gateway in MY-PUB-RT-61" width="700">
</a>

4. **Associate Public Subnets:** Opened **`MY-PUB-RT-61` → Subnet associations → Edit subnet associations**, selected **`PUBLIC-SUB-1`** and **`PUBLIC-SUB-2`**, and clicked **Save associations**.

<a href="Images/RT-CON-SUB.png" target="_blank">
  <img src="Images/RT-CON-SUB.png" alt="Associate PUBLIC-SUB-1 and PUBLIC-SUB-2 with MY-PUB-RT-61" width="700">
</a>

---

#### Step 5 – Configure & Launch EC2 Instance (`VPC-61`)
1. **Instance Name & AMI:** Navigated to **EC2 → Instances → Launch an instance**, named the server **`VPC-61`**, and selected **`Ubuntu Server 26.04 LTS (HVM)`** (`ami-0bea84de378110048`) with instance type **`t3.micro`**.

<a href="Images/INST.png" target="_blank">
  <img src="Images/INST.png" alt="Configure EC2 Instance Name and Ubuntu 26.04 AMI" width="700">
</a>

2. **Key Pair & VPC Network Settings:** Selected key pair **`linux server key`**, chose **`MY-VPC-61`** (`vpc-036bf4547c31bd7e7`), placed the instance in **`PUBLIC-SUB-1`** (`subnet-0c26b5dfc4d47470c` | `108.0.0.0/26`), and enabled **Auto-assign public IP**.

<a href="Images/KEY-PAIR.png" target="_blank">
  <img src="Images/KEY-PAIR.png" alt="Select Key Pair, MY-VPC-61, PUBLIC-SUB-1, and Enable Public IP" width="700">
</a>

3. **Security Group & Storage:** Created security group **`launch-wizard-7`** allowing **SSH (TCP Port `22`)** from `0.0.0.0/0`, configured **`20 GiB gp3`** root storage, and clicked **Launch instance**.

<a href="Images/RULES.png" target="_blank">
  <img src="Images/RULES.png" alt="Configure Security Group SSH Rule and 20 GiB Storage" width="700">
</a>

---

#### Step 6 – Verify Running Server & SSH Connectivity
1. **Instance Running Check:** Verified **`VPC-61`** (`i-0c92b6d15d621ef30`) entered **Running** state (`3/3 checks passed`) in `us-east-1a` with **Public IPv4:** `100.61.131.70` and **Private IPv4:** `108.0.0.39` (allocated from `PUBLIC-SUB-1`'s `108.0.0.0/26` range).

<a href="Images/VPC-61.png" target="_blank">
  <img src="Images/VPC-61.png" alt="Verify Running EC2 Instance VPC-61 Details" width="700">
</a>

2. **SSH Login & Internet Ping Test:** Connected from Git Bash (`~/Downloads`) using `linux-server-key.pem` and verified outbound internet connectivity through `MY-IGW-61` via `ping -c 4 google.com` (`0% packet loss`).
<a href="Images/UBUNTU.png" target="_blank">
  <img src="Images/UBUNTU.png" alt="Verify Running EC2 Instance VPC-61 Details" width="700">
</a>

```bash
ssh -i "linux-server-key.pem" ubuntu@100.61.131.70
ping -c 4 google.com
```
### Learning Outcomes
- Understood what an **Amazon VPC** is and how public and private network isolation works using the **Gated Community** example.
- Learned about **IP addresses** (IPv4, IPv6, Public, Private, Static, Dynamic) and how a 32-bit IPv4 address is divided into **4 octets**.
- Practiced calculating total IP addresses using $2^{(32 - n)}$ and divided a `/24` network (`108.0.0.0/24` with 256 IPs) into four `/26` subnets (`64 IPs` each, `59` usable AWS IPs).
- Built a custom VPC (`MY-VPC-61`), created and attached an Internet Gateway (`MY-IGW-61`), and configured separate Public (`MY-PUB-RT-61`) and Private (`MY-PRVT-RT-61`) Route Tables.
- Launched an Ubuntu EC2 instance (`VPC-61`) inside `PUBLIC-SUB-1` with Auto-assign Public IP enabled and verified live internet access via SSH and `ping`.