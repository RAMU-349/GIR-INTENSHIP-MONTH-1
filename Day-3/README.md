# Day 3 – AWS S3 Bucket
**Roll Number:** STU-00061

### **1. S3 – Simple Storage Service**

### Definition
**Amazon S3 (Simple Storage Service)** is a cloud object storage service by AWS that stores files as **objects** inside containers called **buckets**.

### Purpose of Amazon S3
To provide secure, scalable, and durable cloud storage accessible from anywhere via the internet, eliminating physical hardware management.

### Key Advantages
- **High Durability:** Protects data across multiple Availability Zones with 99.999999999% (11 nines) durability.
- **Unlimited Scalability:** Automatically expands or shrinks storage based on data needs.
- **Cost-Effective:** Offers multiple storage tiers (Standard, Glacier) to pay only for what you use.
- **Strong Security:** Secures files using encryption and IAM access policies.
- **Versioning:** Saves multiple versions of a file to recover from accidental deletion.
- **AWS Integration:** Connects easily with EC2, Lambda, and CloudFront.

### Common Applications & Use Cases
- **Backup & Recovery:** Stores safe off-site copies of critical files and databases.
- **Static Website Hosting:** Hosts HTML, CSS, and JS files directly from a bucket.
- **Data Lakes:** Acts as a central hub for raw data used in big data analytics.
- **Media Hosting:** Stores and streams images, videos, and software downloads globally.
- **Data Archiving:** Keeps long-term compliance records cheaply using S3 Glacier.

### **2. Creating a Bucket with Account Regional Namespace**

### Overview
Amazon S3 **Account Regional Namespace** automatically appends your AWS Account ID and Region as a suffix to your bucket name prefix, ensuring the bucket name is globally unique and cannot be claimed by another AWS account.

### Step-by-Step Process

### Step 1 – General Configuration & Bucket Naming
1. Open the **Amazon S3** console and click **Create bucket**.
2. Under **Bucket type**, keep **General purpose** selected.
3. Under **Bucket namespace**, select **Account Regional namespace**.
4. Enter a lowercase bucket name prefix (e.g., `aws-s3`), which automatically generates the full bucket name (`aws-s3-563605820832-us-east-1-an`).

<a href="Images/1.png" target="_blank">
  <img src="Images/1.png" alt="General Configuration and Account Regional Namespace" width="700">
</a>

### Step 2 – Object Ownership, Public Access & Versioning
1. Keep **Object Ownership** set to the default **ACLs disabled (recommended)**.
2. Leave **Block all public access** enabled to keep the bucket private and secure.
3. Keep **Bucket Versioning** set to **Disable** (default).

<a href="Images/2.png" target="_blank">
  <img src="Images/2.png" alt="Object Ownership, Block Public Access, and Versioning" width="700">
</a>

### Step 3 – Encryption, Storage Class & Create Bucket
1. Keep **Default encryption** set to **Server-side encryption with Amazon S3 managed keys (SSE-S3)** and **Bucket Key** enabled.
2. Leave **Default storage class** set to **Standard**.
3. Click **Create bucket** to finalize and provision the S3 bucket.

<a href="Images/3.png" target="_blank">
  <img src="Images/3.png" alt="Default Encryption, Storage Class, and Create Bucket" width="700">
</a>

### Learning Outcomes
- Understood how **Account Regional Namespace** prevents bucket naming collisions across AWS accounts.
- Configured and created a private general-purpose S3 bucket using AWS recommended default security and encryption settings.


### **3. Creating a Bucket with Global Namespace**

### Overview
Amazon S3 **Global Namespace** places your bucket name in a single shared naming pool across all AWS accounts worldwide. Unlike Account Regional Namespace, AWS does not append an account or region suffix, so you must enter a globally unique bucket name following S3 naming rules (lowercase letters, numbers, hyphens, and periods only—no spaces).

### Step-by-Step Process

### Step 1 – General Configuration & Globally Unique Bucket Name
1. Open the **Amazon S3** console in `US East (N. Virginia) us-east-1` and click **Create bucket**.
2. Under **Bucket type**, keep **General purpose** selected.
3. Under **Bucket namespace**, select **Global namespace**.
4. Enter a globally unique lowercase bucket name using hyphens instead of spaces (e.g., `ramu-13-12-2026`).

<a href="Images/4.png" target="_blank">
  <img src="Images/4.png" alt="General Configuration and Global Namespace" width="700">
</a>

### Step 2 – Object Ownership, Public Access & Versioning
1. Keep **Object Ownership** set to **ACLs disabled (recommended)** (`Bucket owner enforced`).
2. Leave **Block all public access** checked to keep the bucket private.
3. Keep **Bucket Versioning** set to **Disable** (default).

<a href="Images/5.png" target="_blank">
  <img src="Images/5.png" alt="Global Namespace Object Ownership, Public Access, and Versioning" width="700">
</a>

### Step 3 – Encryption, Storage Class & Advanced Settings
1. Keep **Default encryption** set to **Server-side encryption with Amazon S3 managed keys (SSE-S3)** and **Bucket Key** set to **Disable**.
2. Leave **Default storage class** as **Standard** and **Object Lock** under **Advanced settings** as **Disable**.
3. Click **Create bucket** to provision the Global Namespace bucket.

<a href="Images/6.png" target="_blank">
  <img src="Images/6.png" alt="Global Namespace Encryption, Storage Class, and Advanced Settings" width="700">
</a>

### Learning Outcomes
- Learned the difference between **Account Regional Namespace** (auto-suffixed with Account ID and Region) and **Global Namespace** (requires a manually chosen globally unique name).
- Applied S3 bucket naming rules (lowercase letters, numbers, and hyphens with no spaces) and verified default security, encryption, and advanced settings.


### **4. Bucket-Level Permissions for the Global Namespace Bucket**

### Overview
By default, Amazon S3 blocks all public access to new buckets and objects. When attempting to open an uploaded file's **Object URL** directly in a web browser, AWS returns an `AccessDenied` error until public access settings, object ownership, and Access Control Lists (ACLs) are configured.

### Step-by-Step Process

### Step 1 – Observe Default Access Denied Error
1. Upload an object (e.g., `robot.png`) to the Global Namespace bucket (`ramu-13-12-2026`) and copy its **Object URL**.
2. Open the Object URL in a browser—AWS blocks the request and displays an XML `AccessDenied` message.

<a href="Images/7.png" target="_blank">
  <img src="Images/7.png" alt="Access Denied Error on Object URL" width="700">
</a>

### Step 2 – Disable Block Public Access Settings
1. Open the `ramu-13-12-2026` bucket and navigate to the **Permissions** tab.
2. Under **Block public access (bucket settings)**, click **Edit**.
3. Uncheck **Block all public access** and click **Save changes** (confirm when prompted).

<a href="Images/8.png" target="_blank">
  <img src="Images/8.png" alt="Disable Block All Public Access" width="700">
</a>

<a href="Images/9.png" target="_blank">
  <img src="Images/9.png" alt="Enable ACLs and Select Object Writer" width="700">
</a>

### Step 3 – Enable ACLs Under Object Ownership
1. Scroll to **Object Ownership** and click **Edit**.
2. Select **ACLs enabled**, check **I acknowledge that ACLs will be restored**, choose **Object writer**, and click **Save changes**.

<a href="Images/10.png" target="_blank">
  <img src="Images/10.png" alt="Enable ACLs and Select Object Writer" width="700">
</a>

### Step 4 – Grant Public List & Read Permissions via ACL
1. Under **Access control list (ACL)**, click **Edit**.
2. In the **Everyone (public access)** row, check **List** (under Objects) and **Read** (under Bucket ACL).
3. Check **I understand the effects of these changes on my objects and buckets** and click **Save changes**.

<a href="Images/11.png" target="_blank">
  <img src="Images/11.png" alt="Edit Access Control List for Public Access" width="700">
</a>

### Step 5 – Verify Updated Bucket Permissions
1. Return to the **Permissions** tab and verify the green confirmation banner (`Successfully edited access control list`).
2. Confirm that **Block all public access** now displays **Off**.



### Learning Outcomes
- Understood why newly uploaded S3 objects return an `AccessDenied` XML error by default.
- Learned how to disable **Block all public access**, restore **ACLs** with **Object writer** ownership, and configure **Bucket-level ACL** permissions for public access[cite: 15, 16, 17, 18, 19].



### **5. Object-Level Permissions for the Global Namespace Bucket**

### Overview
Enabling bucket-level ACLs grants permission to list the bucket, but individual objects remain private by default. To make a specific file publicly viewable via its **Object URL**, read permissions must also be granted at the object level.

### Step-by-Step Process

### Step 1 – Open Object Permissions
1. Inside the Global Namespace bucket (`ramu-13-12-2026`), click on the uploaded object (`robot.png`).
2. Navigate to the **Permissions** tab and click **Edit** under **Access control list (ACL)**.

<a href="Images/12.png" target="_blank">
  <img src="Images/12.png" alt="Object Permissions Tab and ACL Overview" width="700">
</a>

### Step 2 – Grant Public Read Access via Object ACL
1. Under **Everyone (public access)**, check **Read** (under Objects) and **Read** (under Object ACL).
2. Check **I understand the effects of these changes on this object**.
3. Click **Save changes**.

<a href="Images/13.png" target="_blank">
  <img src="Images/13.png" alt="Edit Object Access Control List for Public Read" width="700">
</a>

### Step 3 – Refresh Browser & Verify Public Access
1. Switch back to the browser tab with the `robot.png` **Object URL** (`https://ramu-13-12-2026.s3.us-east-1.amazonaws.com/robot.png`) and refresh the page.
2. Confirm that the `AccessDenied` error is resolved and the image loads directly in the browser[cite: 20, 21].

<a href="Images/14.png" target="_blank">
  <img src="Images/14.png" alt="Object URL Loading Successfully in Browser" width="700">
</a>

### Learning Outcomes
- Understood that S3 enforces permissions at both the bucket level and the individual object level.
- Learned how to grant public **Read** access using an object-level ACL and verify public accessibility via the Object URL.


### **6. S3 Security and Data Protection**

### Overview
Amazon S3 buckets are private by default and provide four core layers of security and data protection to safeguard stored objects.


<a href="Images/15.png" target="_blank">
  <img src="Images/15.png" alt="S3 Security and Data Protection" width="700">
</a>

### Key Concepts
- **Block Public Access:** Enabled by default on new buckets to prevent unintended public exposure unless hosting a public site.
- **Encryption:** Automatically encrypts new objects at rest using keys managed by S3 (SSE-S3) or AWS KMS (SSE-KMS).
- **Access Control:** Manages permissions using IAM policies for users/roles and Bucket Policies for bucket-level rules.
- **Versioning:** Keeps multiple variants (`V1`, `V2`, `V3`) of an object to easily recover from accidental overwrites or deletions[cite: 23].

