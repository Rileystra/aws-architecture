# aws-architecture



# ☁️ AWS Cloud Architecture – Scalable Digital Media Platform

A production-ready **AWS cloud infrastructure** design for a scalable digital media platform — built with security, availability and cost efficiency as core requirements from day one.

---

## 📌 What It Does

This project designs and documents a full AWS infrastructure capable of hosting a digital media platform at scale, including:

- Serving and storing media files reliably to large numbers of concurrent users
- Securing access at every layer using IAM and network controls
- Monitoring system health and performance in real time via CloudWatch
- Controlling and optimising cloud spend with AWS Cost Explorer
- Surviving availability zone failures without downtime

---

## 🛠️ Tech Stack

| Service | Purpose |
|---|---|
| **Amazon EC2** | Compute — application and web servers |
| **Amazon S3** | Object storage — media file storage and delivery |
| **Amazon VPC** | Network — isolated, segmented cloud environment |
| **AWS IAM** | Identity — least-privilege access control |
| **Amazon CloudWatch** | Observability — metrics, alarms and logging |
| **AWS Cost Explorer** | FinOps — spend tracking and optimisation |
| **Elastic Load Balancer** | Traffic distribution across availability zones |
| **Auto Scaling Group** | Dynamic compute scaling under load |

---

## 🏗️ Architecture Overview

```
                        Internet
                           │
                    ┌──────▼──────┐
                    │  CloudFront  │  ← CDN / edge caching
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │     ELB     │  ← Load balancer (public subnet)
                    └──────┬──────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
   ┌──────▼──────┐  ┌──────▼──────┐        │
   │  EC2 (AZ-1) │  │  EC2 (AZ-2) │        │  ← Auto Scaling Group
   └──────┬──────┘  └──────┬──────┘        │    (private subnets)
          │                │               ─┘
          └────────┬───────┘
                   │
            ┌──────▼──────┐
            │   Amazon S3  │  ← Media storage (private, bucket policy)
            └─────────────┘

   CloudWatch ──── monitors all layers ────▶ Alarms & Dashboards
   IAM        ──── controls all access ────▶ Roles, Policies, MFA
   Cost Explorer ─ tracks all spend ──────▶ Budgets & Alerts
```

---

## 🔐 Security Design

Security is applied at every layer — not bolted on at the end.

**Network segmentation:**
- Public subnets: load balancer only
- Private subnets: EC2 instances — no direct internet access
- S3 bucket: no public read; accessed via IAM roles only

**IAM (Identity & Access Management):**
- Least-privilege principle throughout — every role has only the permissions it needs
- EC2 instances use instance profiles — no access keys stored on servers
- MFA enforced for all console access
- S3 bucket policies restrict access to authorised roles only

**In transit & at rest:**
- HTTPS enforced at the load balancer (ACM certificate)
- S3 server-side encryption enabled (SSE-S3)
- CloudWatch log data encrypted

---

## 📊 Observability

CloudWatch is configured to monitor:

| Metric | Alarm Threshold |
|---|---|
| EC2 CPU Utilisation | > 80% for 5 mins → scale out |
| ELB 5XX Error Rate | > 1% → alert |
| S3 Request Errors | > 0.5% → alert |
| Estimated Charges | > budget threshold → alert |

All alarms route to SNS for email/SMS notification.

---

## 💰 Cost Optimisation

AWS Cost Explorer was used throughout to:

- Identify the most cost-effective EC2 instance types for the expected workload
- Set budget alerts to prevent unexpected spend
- Analyse S3 storage class options (Standard vs Infrequent Access)
- Model reserved instance savings vs on-demand pricing

---

## 🚀 Getting Started

### Prerequisites

- AWS account with appropriate IAM permissions
- AWS CLI installed and configured (`aws configure`)
- Terraform installed (if deploying via IaC)

### Deploying the Infrastructure

```bash
git clone https://github.com/YOUR-USERNAME/aws-cloud-architecture.git
cd aws-cloud-architecture

# Review and update variables
cp terraform.tfvars.example terraform.tfvars

# Initialise and deploy
terraform init
terraform plan
terraform apply
```

---

## 📂 Project Structure

```
aws-cloud-architecture/
│
├── architecture/
│   └── diagram.png         # Full architecture diagram
├── terraform/
│   ├── main.tf             # Core infrastructure definition
│   ├── vpc.tf              # VPC, subnets, routing
│   ├── ec2.tf              # Compute and auto scaling
│   ├── s3.tf               # Storage and bucket policies
│   ├── iam.tf              # Roles, policies, instance profiles
│   ├── cloudwatch.tf       # Metrics, alarms, dashboards
│   └── variables.tf        # Configurable parameters
├── terraform.tfvars.example
└── README.md
```

---

## 📈 Future Improvements

- [ ] Add Amazon RDS (managed database) with Multi-AZ failover
- [ ] Integrate AWS WAF for application-layer protection
- [ ] Add CloudFront distribution for global media delivery
- [ ] Implement S3 lifecycle policies to move old media to Glacier
- [ ] Add VPC Flow Logs for network traffic auditing

---

## 💡 Why This Project

Designing infrastructure for a media platform means handling real trade-offs: availability vs cost, security vs convenience, flexibility vs simplicity. This project was built to practise making those decisions deliberately — choosing each service for a reason and documenting the thinking behind it.

---

## 👤 Author

**Uriel Djantou Fanja**
📧 urieldjantou@gmail.com
🔗 [GitHub](https://github.com/YOUR-USERNAME)

---

## 📄 Licence

MIT — free to use, modify and distribute.
