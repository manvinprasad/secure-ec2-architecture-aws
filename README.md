# **End-to-End Secure EC2 Architecture in AWS Using Custom VPC & Bastion Host**

This project demonstrates a **fully secure, production-grade EC2 deployment** on AWS using a custom VPC, public and private subnets, bastion host access, IAM roles, S3 logging, and CloudWatch monitoring.

This architecture reflects real-world standards for secure cloud deployments.

---

## 🚀 **Project Purpose**

Build a secure, isolated EC2 environment inside a custom VPC where:

* Private EC2 instances have **no public exposure**
* A **bastion host** manages secure SSH access
* Outbound access flows through **NAT Gateway**
* IAM roles allow controlled access to AWS services
* Logs are stored in **S3**, and metrics monitored via **CloudWatch**

(Ref: Page 1 of the project document )

---

## 📌 **Architecture Diagram**

> Add your architecture diagram with this exact placeholder once uploaded:

```md
![EC2 Architecture](secure-ec2-architecture-aws/Architecture_Diagram.png)
```

---

# ⭐ **Key Features**

## 🔐 **1. Custom VPC Networking (Highly Secure)**

Includes:

* VPC CIDR: **10.0.0.0/16**
* **Public Subnet**: 10.0.1.0/24
* **Private Subnet**: 10.0.2.0/24
* **Internet Gateway** for outbound public access
* **NAT Gateway** to provide secure outbound internet for private EC2
* Dedicated route tables for public & private subnets

(Ref: Pages 1–2 )

---

## 🛡️ **2. Secure EC2 Deployment**

### **Bastion Host (Public Subnet)**

Used to SSH into the private EC2.

* AMI: Amazon Linux 2
* Type: t2.micro
* Security Group:

  * Inbound SSH (22) → *My IP only*

(Ref: Page 3 )

### **Application Server (Private Subnet)**

* No Public IP
* SSH allowed only from bastion-host SG
* Outbound allowed for updates & logs

(Ref: Page 3–4 )

---

## 🔒 **3. IAM Role for Secure Access**

EC2 IAM Role provides:

* S3 log uploads
* CloudWatch metrics publishing

Policies included:

* `AmazonS3FullAccess`
* `CloudWatchAgentServerPolicy`

Role Name: **EC2-logging-role**

(Ref: Page 4 )

---

## 📂 **4. S3 Logging Setup**

S3 Bucket: `app-logs-secure`
Config includes:

* Block Public Access: **Enabled**
* **Versioning** enabled
* **SSE-S3 encryption**

(Ref: Page 5 )

---

## 📊 **5. CloudWatch Monitoring & Alarms**

Monitored metrics:

* CPU Utilization
* Disk Read/Write
* Network In/Out
* Memory (via CloudWatch Agent)

Example alarms:

* CPU > 80%
* StatusCheckFailed > 0
* Low Disk Space

CloudWatch Dashboard includes:

* CPU graphs
* Disk metrics
* Network charts
* Log streams

(Ref: Pages 5–6 )

---

## 🧾 **6. Security Hardening Checklist**

* SSH only via bastion
* No public IP for app server
* MFA enabled for IAM
* IAM uses least privilege
* S3 public access blocked
* CloudWatch alarms for anomaly detection

(Ref: Page 6 )

---

# 🧩 **AWS Services Used**

* Amazon VPC
* Public & Private Subnets
* Internet Gateway (IGW)
* NAT Gateway
* Amazon EC2 (Bastion + Private App Server)
* AWS IAM Roles & Policies
* Amazon S3 (Logging)
* Amazon CloudWatch
* CloudWatch Agent
* Security Groups

---

# 📁 **Project Structure**

```
.
├── README.md
├── secure-ec2-architecture-aws/
│   ├── End-to-End Secure EC2 Architecture in AWS
│   └── Architecture_Diagram.png
```

---

# 🛠️ **High-Level Implementation Steps**

### **1. Custom VPC Setup**

* Create VPC, subnets, route tables
* Attach IGW
* Deploy NAT Gateway

### **2. Bastion Host Setup (Public Subnet)**

* SSH access restricted to your IP

### **3. Private EC2 Setup**

* No public access
* SSH only from bastion

### **4. IAM & Logging**

* Attach EC2 role
* Create S3 logging bucket

### **5. Monitoring**

* Install CloudWatch Agent
* Configure metrics
* Create alarms & dashboard

---

# 🎯 **What I Learned**

* Designing secure VPC architectures
* Implementing bastion-based SSH access
* Enforcing subnet-level isolation
* Using IAM roles for EC2 service access
* CloudWatch observability integration
* Centralized S3 logging
* NAT vs IGW usage in private networking

---

# 🧹 **Cleanup Instructions**

To avoid AWS costs:

* Terminate EC2 instances
* Delete NAT Gateway (not free!)
* Remove S3 bucket
* Detach/Delete IAM roles
* Delete VPC, subnets, route tables
* Remove CloudWatch alarms & dashboards
