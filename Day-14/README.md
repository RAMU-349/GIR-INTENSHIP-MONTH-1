# Day 14: NAT Gateway
**Roll Number:** STU-00061

---

### **1. Core Concepts — Simple Definitions & Examples**

#### What is a VPC (Virtual Private Cloud)?
A **VPC** is your own isolated, private network inside the AWS Cloud—like building a fenced office campus where you control the layout, subnets, and traffic rules.

#### Public Subnet vs. Private Subnet
- **Public Subnet:** Has a Route Table pointing `0.0.0.0/0` to an **Internet Gateway (IGW)**, allowing EC2 instances with a public IP to send and receive internet traffic.
- **Private Subnet:** Does **not** have a direct route to an Internet Gateway and has no public IP, keeping sensitive servers (like databases or backend apps) hidden from the public internet.

#### What is a NAT Gateway?
A **NAT (Network Address Translation) Gateway** sits inside a **Public Subnet** and lets EC2 instances in a **Private Subnet** reach the internet (for example, to run `sudo apt update` or download packages), while blocking anyone on the internet from starting a connection *in* to those private servers.
- **Simple Analogy:** Think of a NAT Gateway like a **one-way security gate**: people inside the private building can order deliveries out through the gate, but strangers outside cannot walk straight in to the private rooms.

---

### **2. Step-by-Step Guide (Images 5 to 36)**

#### 1. NAT Gateway Architecture Overview (`Images/5.png`)
Sir's whiteboard diagram explains the full setup: a **VPC** with an **Internet Gateway (IGW)**, a **Public Subnet** (housing the public EC2 jump host + NAT Gateway with its route table pointing to the IGW), and a **Private Subnet** (housing the private EC2 instance that routes outbound traffic safely through the NAT Gateway).

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="5 - Day 14 NAT Gateway Architecture Whiteboard" width="700">
</a>

---

#### 2. Create VPC (`my-vpc-NAT-61`) (`Images/6.png`)
In the AWS VPC console, I created a new VPC named **`my-vpc-NAT-61`** with IPv4 CIDR block **`10.0.0.0/24`**.

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="6 - Create VPC my-vpc-NAT-61" width="700">
</a>

---

#### 3. Create Internet Gateway (`my-IGW-NAT`) (`Images/7.png`)
Next, I created an Internet Gateway named **`my-IGW-NAT`** so the VPC can communicate with the internet.

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="7 - Create Internet Gateway my-IGW-NAT" width="700">
</a>

---

#### 4. Attach Internet Gateway to VPC (`Images/8.png`)
I attached **`igw-00db1bfd7660d08c7` (`my-IGW-NAT`)** directly to my new VPC **`vpc-07b6d6897622373f7`**.

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="8 - Attach Internet Gateway to VPC" width="700">
</a>

---

#### 5. Create Public Subnet (`public-1a-NAT-61`) (`Images/9.png`)
I started creating the first subnet, **`public-1a-NAT-61`**, in Availability Zone **`us-east-1a`** (using `10.0.0.0/25` inside the `10.0.0.0/24` VPC range).

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="9 - Create Public Subnet public-1a-NAT-61" width="700">
</a>

---

#### 6. Create Private Subnet (`private-1b-NAT-61`) (`Images/10.png`)
I created the second subnet, **`private-1b-NAT-61`**, in Availability Zone **`us-east-1b`** with CIDR block **`10.0.0.128/25`**.

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="10 - Create Private Subnet private-1b-NAT-61" width="700">
</a>

---

#### 7. Verify Both Subnets Are Available (`Images/11.png`)
In the Subnets dashboard, both **`public-1a-NAT-61`** (`subnet-08e25c2055ca2076a`) and **`private-1b-NAT-61`** (`subnet-00b8f1fe8319bf408`) showed **`Available`**.

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="11 - Verify Both Subnets Are Available" width="700">
</a>

---

#### 8. Create Public Route Table (`PUBLIC-NAT-61`) (`Images/12.png`)
I created a route table named **`PUBLIC-NAT-61`** inside **`vpc-07b6d6897622373f7` (`my-vpc-NAT-61`)**.

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="12 - Create Public Route Table PUBLIC-NAT-61" width="700">
</a>

---

#### 9. Add Internet Gateway Route to `PUBLIC-NAT-61` (`Images/13.png`)
I edited the routes of **`PUBLIC-NAT-61`** and added destination **`0.0.0.0/0`** pointing to Internet Gateway **`igw-00db1bfd7660d08c7`**.

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="13 - Add Default Route to Internet Gateway" width="700">
</a>

---

#### 10. Confirm `PUBLIC-NAT-61` Routes Are Active (`Images/14.png`)
After saving, **`rtb-04fd8797bd6401b8e` / `PUBLIC-NAT-61`** showed both routes as **`Active`**: `10.0.0.0/24 → local` and `0.0.0.0/0 → igw-00db1bfd7660d08c7`.

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="14 - Confirm Public Route Table Routes Active" width="700">
</a>

---

#### 11. Associate Public Subnet with `PUBLIC-NAT-61` (`Images/15.png`)
I linked subnet **`public-1a-NAT-61`** (`10.0.0.0/25`) explicitly to **`PUBLIC-NAT-61`** so it becomes a true public subnet.

<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="15 - Associate Public Subnet with Public Route Table" width="700">
</a>

---

#### 12. Create Private Route Table (`PRIVATE-NAT-61`) (`Images/16.png`)
Next, I created a separate route table named **`PRIVATE-NAT-61`** inside **`my-vpc-NAT-61`** for the private subnet.

<a href="Images/16.png" target="_blank">
  <img src="Images/16.png" alt="16 - Create Private Route Table PRIVATE-NAT-61" width="700">
</a>

---

#### 13. Create NAT Gateway (`MY-NAT-61`) (`Images/17.png`)
I created a **Public** NAT Gateway named **`MY-NAT-61`** inside **`public-1a-NAT-61`** and attached Elastic IP allocation **`eipalloc-0945e04ee7979b514`**.

<a href="Images/17.png" target="_blank">
  <img src="Images/17.png" alt="17 - Create NAT Gateway MY-NAT-61" width="700">
</a>

---

#### 14. Confirm NAT Gateway Creation (`Images/18.png`)
AWS confirmed **`nat-0fcab0a1d78aca441` / `MY-NAT-61`** was created successfully and entered the **`Pending`** provisioning state.

<a href="Images/18.png" target="_blank">
  <img src="Images/18.png" alt="18 - Confirm NAT Gateway Created" width="700">
</a>

---

#### 15. Add NAT Gateway Route to `PRIVATE-NAT-61` (`Images/19.png`)
I edited **`rtb-0921881af7ff45f4b` / `PRIVATE-NAT-61`** and added destination **`0.0.0.0/0`** pointing to NAT Gateway **`nat-0fcab0a1d78aca441`**.

<a href="Images/19.png" target="_blank">
  <img src="Images/19.png" alt="19 - Add Default Route to NAT Gateway in Private Route Table" width="700">
</a>

---

#### 16. Confirm `PRIVATE-NAT-61` Routes Are Active (`Images/20.png`)
After saving, **`PRIVATE-NAT-61`** showed both routes as **`Active`**: `10.0.0.0/24 → local` and `0.0.0.0/0 → nat-0fcab0a1d78aca441`.

<a href="Images/20.png" target="_blank">
  <img src="Images/20.png" alt="20 - Confirm Private Route Table Routes Active" width="700">
</a>

---

#### 17. Launch Public EC2 Instance (`my-nat-61-public`) (`Images/21.png`)
I began launching **`my-nat-61-public`** using **Ubuntu Server 26.04 LTS** and **`t3.micro`**.

<a href="Images/21.png" target="_blank">
  <img src="Images/21.png" alt="21 - Launch Public EC2 Instance my-nat-61-public" width="700">
</a>

---

#### 18. Configure Network Settings for `my-nat-61-public` (`Images/22.png`)
I placed `my-nat-61-public` inside **`my-vpc-NAT-61` → `public-1a-NAT-61`**, set **Auto-assign public IP** to **Enable**, selected `linux-server-key`, and allowed **SSH (Port 22)**.

<a href="Images/22.png" target="_blank">
  <img src="Images/22.png" alt="22 - Configure Public EC2 Network Settings" width="700">
</a>

---

#### 19. Start Launching Private EC2 Instance (`my-NAT-61-private`) (`Images/23.png`)
I opened the EC2 launch wizard for **`my-NAT-61-private`** (Ubuntu 26.04 LTS, `t3.micro`).

<a href="Images/23.png" target="_blank">
  <img src="Images/23.png" alt="23 - Start Launching Private EC2 Instance" width="700">
</a>

---

#### 20. Confirm `my-nat-61-public` Is Running (`Images/24.png`)
In the EC2 dashboard, **`my-nat-61-public`** (`i-002e5393af9f7d086`) showed **`Running`** (`3/3 checks passed`) with Public IP **`35.172.231.47`** and Private IP **`10.0.0.14`**.

<a href="Images/24.png" target="_blank">
  <img src="Images/24.png" alt="24 - Confirm Public EC2 Instance Is Running" width="700">
</a>

---

#### 21. Copy Local SSH Key (`Images/25.png`)
I viewed my local **`linux-server-key.pem`** file in Git Bash (`cat linux-server-key.pem`) to copy it onto the public jump host so I can SSH into the private EC2 instance later. *(Note: blur or redact private keys before pushing screenshots to a public repo.)*

<a href="Images/25.png" target="_blank">
  <img src="Images/25.png" alt="25 - View Local linux-server-key.pem" width="700">
</a>

---

#### 22. Paste SSH Key on Public EC2 Instance (`Images/26.png`)
Inside the public instance (`10.0.0.14`), I opened `nano linux-server-key.pem` and pasted the private key.

<a href="Images/26.png" target="_blank">
  <img src="Images/26.png" alt="26 - Save SSH Key on Public EC2 Instance" width="700">
</a>

---

#### 23. Verify Internet Access on Public EC2 (`Images/27.png`)
Connected via SSH to **`ubuntu@35.172.231.47`**, I ran **`ping google.com`** and confirmed **0% packet loss** (4 packets transmitted, 4 received).

<a href="Images/27.png" target="_blank">
  <img src="Images/27.png" alt="27 - Verify Public EC2 Internet Access with ping" width="700">
</a>

---

#### 24. Associate Private Subnet with `PRIVATE-NAT-61` (`Images/28.png`)
I selected **`private-1b-NAT-61`** (`10.0.0.128/25`) to associate with **`PRIVATE-NAT-61`** (`rtb-0921881af7ff45f4b`).

<a href="Images/28.png" target="_blank">
  <img src="Images/28.png" alt="28 - Associate Private Subnet with Private Route Table" width="700">
</a>

---

#### 25. Confirm Private Subnet Association (`Images/29.png`)
AWS confirmed **`private-1b-NAT-61`** is explicitly associated with **`PRIVATE-NAT-61`**.

<a href="Images/29.png" target="_blank">
  <img src="Images/29.png" alt="29 - Confirm Private Subnet Association" width="700">
</a>

---

#### 26. Launch `my-NAT-61-private` EC2 Instance (`Images/30.png`)
I launched **`my-NAT-61-private`** using **Ubuntu Server 26.04 LTS** and **`t3.micro`**.

<a href="Images/30.png" target="_blank">
  <img src="Images/30.png" alt="30 - Launch Private EC2 Instance my-NAT-61-private" width="700">
</a>

---

#### 27. Configure Network Settings for `my-NAT-61-private` (`Images/31.png`)
I placed `my-NAT-61-private` inside **`my-vpc-NAT-61` → `private-1b-NAT-61`**, set **Auto-assign public IP** to **Disable**, selected `linux-server-key`, and allowed **SSH (Port 22)** for internal access from the public jump host.

<a href="Images/31.png" target="_blank">
  <img src="Images/31.png" alt="31 - Configure Private EC2 Network Settings" width="700">
</a>

---

#### 28. Confirm Both EC2 Instances Are Running (`Images/32.png`)
The EC2 dashboard confirmed both **`my-nat-61-public`** (`35.172.231.47`) and **`my-NAT-61-private`** (no public IP) were **`Running`**.

<a href="Images/32.png" target="_blank">
  <img src="Images/32.png" alt="32 - Confirm Both Public and Private EC2 Instances Running" width="700">
</a>

---

#### 29. SSH into Private EC2 from Public EC2 (`Images/33.png`)
On the public instance (`10.0.0.14`), I restricted key permissions with **`chmod 400 "linux-server-key.pem"`** and connected to the private instance using its private IP:

```bash
chmod 400 "linux-server-key.pem"
ssh -i "linux-server-key.pem" ubuntu@10.0.0.149
```

<a href="Images/33.png" target="_blank">
  <img src="Images/33.png" alt="33 - SSH into Private EC2 Instance from Public Jump Host" width="700">
</a>

---

#### 30. Verify Private EC2 Reaches Internet via NAT Gateway (`Images/34.png`)
From inside the **private instance (`10.0.0.149`)**, **`ping google.com`** succeeded with **0% packet loss** and **`sudo apt update`** downloaded package lists cleanly—proving outbound internet traffic was flowing through the **NAT Gateway**.

<a href="Images/34.png" target="_blank">
  <img src="Images/34.png" alt="34 - Private EC2 ping google.com and sudo apt update Succeed" width="700">
</a>

---

#### 31. Remove the NAT Gateway Route to Test Isolation (`Images/35.png`)
To prove the NAT Gateway was what enabled internet access, I opened **`PRIVATE-NAT-61` (`rtb-0921881af7ff45f4b`)** and removed the `0.0.0.0/0 → nat-0fcab0a1d78aca441` route, leaving only **`10.0.0.0/24 → local`**.

<a href="Images/35.png" target="_blank">
  <img src="Images/35.png" alt="35 - Remove NAT Gateway Route from Private Route Table" width="700">
</a>

---

#### 32. Confirm Private EC2 Loses Internet Without NAT Gateway (`Images/36.png`)
Immediately after removing the NAT route, running **`ping google.com`** on the private instance (`10.0.0.149`) hung with **no replies**—confirming that the private subnet is completely isolated from the internet unless routed through the **NAT Gateway**.

<a href="Images/36.png" target="_blank">
  <img src="Images/36.png" alt="36 - Private EC2 Loses Internet Access After Removing NAT Route" width="700">
</a>

---

### **3. Learning Outcomes**
- Understood the difference between a **Public Subnet** (routed to an Internet Gateway) and a **Private Subnet** (isolated from direct internet traffic).
- Built a complete AWS VPC (**`my-vpc-NAT-61`**, `10.0.0.0/24`) with an Internet Gateway, public and private subnets, separate route tables, and a **Public NAT Gateway (`MY-NAT-61`)**.
- Used a public EC2 instance (`my-nat-61-public`) as a jump host to SSH into a private EC2 instance (`my-NAT-61-private`, `10.0.0.149`) with `chmod 400`.
- Verified **with** and **without** the NAT route that the NAT Gateway enables outbound internet access (`ping google.com` and `sudo apt update`) for private instances while keeping them shielded from direct inbound access.