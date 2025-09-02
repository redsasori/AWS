# AWS Important Services 
---

## 1. Compute Services
- **EC2 (Elastic Compute Cloud)**
  - Virtual machines in the cloud.
  - **Instance Types (Tiers):**
    - General Purpose → T2/T3/T4g (balanced)
    - Compute Optimized → C5/C6g (CPU-heavy tasks)
    - Memory Optimized → R5/R6g/X1 (in-memory DBs, caching)
    - Storage Optimized → I3/D2 (heavy disk I/O)
    - Accelerated Computing → P3/G4/F1 (GPU, ML, HPC)
  - **Use**: Run apps, websites, databases.

- **Lambda (Serverless Compute)**
  - Run code without managing servers. Pay per request.
  - **Use**: APIs, automation, event-driven tasks.

- **ECS / EKS**
  - ECS → AWS-managed container orchestration.
  - EKS → Managed Kubernetes.
  - **Use**: Run Docker containers at scale.

- **Elastic Beanstalk**
  - PaaS → Deploy apps (Java, Python, Node.js, etc.) without managing infra.
  - **Use**: Quick app hosting.

- **Lightsail**
  - Simplified VPS.
  - **Use**: Beginners, small projects, WordPress hosting.

---

## 2. Storage Services
- **S3 (Simple Storage Service)**
  - Object storage (files, media, backups).
  - **Storage Classes (Tiers):**
    - Standard → Frequently accessed.
    - IA (Infrequent Access) → Lower cost, occasional access.
    - One Zone-IA → Cheaper, 1 AZ only.
    - Glacier → Archival, retrieval minutes to hours.
    - Glacier Deep Archive → Cheapest, retrieval 12+ hours.
  - **Use**: Backups, websites, logs, big data storage.

- **EBS (Elastic Block Store)**
  - Block storage (attached to EC2).
  - **Types**: SSD (gp3, io2), HDD (st1, sc1).
  - **Use**: OS disk, databases.

- **EFS (Elastic File System)**
  - Managed shared file storage (NFS).
  - **Use**: Shared filesystem across multiple EC2s.

- **FSx**
  - Managed Windows File Server / Lustre.
  - **Use**: HPC, Windows workloads.

- **Storage Gateway**
  - Hybrid cloud storage (on-prem + cloud).
  - **Use**: Backup integration with AWS.

---

## 3. Database Services
- **RDS (Relational Database Service)**
  - Managed DB: MySQL, PostgreSQL, Oracle, SQL Server, MariaDB, Aurora.
  - **Use**: Web apps, ERP, transactional systems.

- **Aurora**
  - AWS-native DB (MySQL & PostgreSQL compatible).
  - Faster, auto-scaling, fault-tolerant.

- **DynamoDB**
  - NoSQL DB (key-value, document).
  - **Use**: Scalable apps, gaming, IoT.

- **Redshift**
  - Data warehouse.
  - **Use**: Analytics, BI, big data queries.

- **ElastiCache**
  - Managed Redis & Memcached.
  - **Use**: Caching, session storage.

- **Neptune**
  - Graph database.
  - **Use**: Social networks, fraud detection.

---

## 4. Networking & Content Delivery
- **VPC (Virtual Private Cloud)**
  - Isolated private network in AWS.
  - **Use**: Secure networking, subnets, firewalls.

- **Route 53**
  - DNS + domain registration.
  - **Use**: Domain routing, load balancing.

- **CloudFront**
  - CDN (Content Delivery Network).
  - **Use**: Faster delivery of static/dynamic content globally.

- **ELB (Elastic Load Balancer)**
  - **Types:**
    - ALB → Application (HTTP/HTTPS)
    - NLB → Network (TCP, high performance)
    - CLB → Classic (legacy)
  - **Use**: Distribute traffic across instances.

- **Direct Connect**
  - Dedicated network connection AWS ↔ On-Prem.
  - **Use**: Low latency, hybrid infra.

---

## 5. Security & Identity
- **IAM (Identity & Access Management)**
  - Users, groups, roles, policies.
  - **Use**: Manage access securely.

- **Cognito**
  - User sign-in, federation (Google, FB, etc.).
  - **Use**: App authentication.

- **KMS (Key Management Service)**
  - Encryption keys.
  - **Use**: Secure data encryption.

- **WAF (Web Application Firewall)**
  - Protect apps from SQLi, XSS.

- **Shield**
  - DDoS protection.

- **GuardDuty**
  - Threat detection (ML-based).

---

## 6. Management & Monitoring
- **CloudWatch**
  - Monitoring logs, metrics, alarms.

- **CloudTrail**
  - Audit logs of API calls.

- **Config**
  - Compliance and configuration tracking.

- **Systems Manager (SSM)**
  - Remote management of EC2 & hybrid infra.

- **Trusted Advisor**
  - Best practice recommendations.

---

## 7. Analytics & AI/ML
- **Athena**
  - Query S3 data with SQL.

- **Glue**
  - ETL (Extract, Transform, Load).

- **EMR**
  - Big data processing (Hadoop, Spark).

- **Kinesis**
  - Real-time data streaming.

- **SageMaker**
  - Build, train, deploy ML models.

---

## 8. Developer Tools
- **CodeCommit** → Git repo hosting.
- **CodeBuild** → CI build service.
- **CodeDeploy** → Automated deployments.
- **CodePipeline** → CI/CD pipelines.

---

## 9. Migration & Hybrid
- **DMS (Database Migration Service)**
  - Migrate DBs to AWS.

- **Snowball / Snowmobile**
  - Physical data transfer (TB → PB).

---

## 10. Cost & Billing
- **Cost Explorer**
  - Visualize AWS spend.

- **Budgets**
  - Alerts on overspending.

- **Savings Plans / Reserved Instances**
  - Cost optimization.

