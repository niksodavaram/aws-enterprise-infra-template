# AWS Enterprise Infrastructure Template
 
> Reusable Terraform template for provisioning production-grade AWS infrastructure — VPC, EKS, RDS, ALB, CDN, Bastion, and CI/CD pipelines for regulated environments.
 
![Architecture Diagram](https://github.com/user-attachments/assets/b6816a3a-8f7b-4a47-bbf5-4e72afdacdb8)
 
---
 
## Overview
 
This template provides a battle-tested, modular AWS infrastructure baseline designed for enterprise and regulated environments. It follows AWS Well-Architected Framework principles with a focus on security, high availability, and operational simplicity.
 
Built and maintained by [Nireekshan Sodavaram](https://github.com/niksodavaram) — Cloud Architect with 15 years of enterprise infrastructure experience across defence, banking, and regulated cloud environments.
 
---
 
## Architecture
 
The infrastructure is organised into isolated network layers:
 
```
Internet
    │
    ▼
┌─────────────────────────────────────┐
│           CDN (CloudFront)          │  Layer 10
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│        Application Load Balancer    │  Layer 06-app-alb
│        (Public Subnet)              │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         Web Frontend (EC2/EKS)      │  Layer 09-frontend
│         Auto Scaling Group          │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         Web ALB (Internal)          │  Layer 08-web-alb
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐  Private Subnet
│         Backend Services            │  Layer 07-backend
│         Auto Scaling Group + TG     │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         RDS MySQL                   │  Layer 04-db
│         DB Subnet (isolated)        │
└─────────────────────────────────────┘
 
Supporting layers:
  01-vpc       VPC, subnets, route tables, IGW, NAT
  02-sg        Security groups for all tiers
  03-bastion   Bastion host for admin access
  05-vpn       VPN connectivity
  07.1-acm     ACM certificate management
```
 
---
 
## Repository Structure
 
```
aws-enterprise-infra-template/
├── 01-vpc/              # VPC, subnets, route tables, IGW, NAT gateway
├── 02-sg/               # Security groups — web, backend, DB, bastion
├── 03-bastion/          # Bastion host for secure admin access
├── 04-db/               # RDS MySQL — DB subnet, parameter groups
├── 05-vpn/              # VPN configuration
├── 06-app-alb/          # Public Application Load Balancer
├── 07-backend/          # Backend EC2/EKS Auto Scaling Group
├── 07.1-acm/            # ACM SSL/TLS certificate provisioning
├── 08-web-alb/          # Internal Web Application Load Balancer
├── 09-frontend/         # Frontend EC2 Auto Scaling Group
├── 10-cdn/              # CloudFront CDN distribution
├── .gitignore           # Terraform state and secrets excluded
└── README.md
```
 
---
 
## Prerequisites
 
Before using this template you will need:
 
- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.3.0
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) >= 2.x configured with appropriate IAM permissions
- An AWS account with sufficient service limits
- An S3 bucket and DynamoDB table for remote Terraform state (recommended)
---
 
## Quick Start
 
### 1. Clone the repository
 
```bash
git clone https://github.com/niksodavaram/aws-enterprise-infra-template.git
cd aws-enterprise-infra-template
```
 
### 2. Configure your variables
 
Each module has a `variables.tf` file. Copy and customise for your environment:
 
```bash
# Example for VPC module
cd 01-vpc
cp variables.tf variables.auto.tfvars  # then edit with your values
```
 
Key variables to set:
 
| Variable | Description | Example |
|----------|-------------|---------|
| `aws_region` | Target AWS region | `ap-southeast-2` |
| `environment` | Environment name | `prod`, `staging`, `dev` |
| `vpc_cidr` | VPC CIDR block | `10.0.0.0/16` |
| `project_name` | Project identifier | `myapp` |
 
### 3. Initialise Terraform
 
```bash
terraform init
```
 
### 4. Plan and apply — layer by layer
 
Deploy in order to respect dependencies:
 
```bash
# Start with networking foundation
cd 01-vpc && terraform plan && terraform apply
cd ../02-sg && terraform plan && terraform apply
cd ../03-bastion && terraform plan && terraform apply
 
# Database layer
cd ../04-db && terraform plan && terraform apply
 
# Application layers
cd ../06-app-alb && terraform plan && terraform apply
cd ../07.1-acm && terraform plan && terraform apply
cd ../07-backend && terraform plan && terraform apply
cd ../08-web-alb && terraform plan && terraform apply
cd ../09-frontend && terraform plan && terraform apply
 
# CDN last
cd ../10-cdn && terraform plan && terraform apply
```
 
---
 
## Module Details
 
### `01-vpc` — Network Foundation
- VPC with public, private, and DB subnets across multiple AZs
- Internet Gateway for public subnets
- NAT Gateway for private subnet outbound traffic
- Route tables and subnet associations
### `02-sg` — Security Groups
- Layered security group rules following least-privilege principles
- Bastion → Backend, ALB → Frontend, Frontend → Backend, Backend → DB
- No direct public access to backend or database tiers
### `03-bastion` — Secure Admin Access
- Hardened bastion host in public subnet
- SSH access restricted to defined CIDR ranges
- Used as jump host for private subnet administration
### `04-db` — RDS MySQL
- Multi-AZ RDS MySQL instance in isolated DB subnet
- Automated backups and maintenance windows
- Encrypted at rest and in transit
### `06-app-alb` — Public Load Balancer
- Internet-facing Application Load Balancer
- HTTPS listener with ACM certificate
- HTTP to HTTPS redirect
### `07-backend` — Backend Services
- Auto Scaling Group in private subnet
- Target Group attached to internal ALB
- Launch template with user data bootstrapping
### `08-web-alb` — Internal Load Balancer
- Internal ALB routing frontend traffic to backend
- Health checks and connection draining configured
### `09-frontend` — Web Frontend
- Auto Scaling Group in public subnet
- Serves static/dynamic content behind CloudFront
### `10-cdn` — CloudFront CDN
- CloudFront distribution in front of ALB
- Custom domain support via ACM
- Cache behaviours for static assets
---
 
## Security Considerations
 
This template follows AWS security best practices:
 
- **No public access to backend or database tiers** — all private subnet resources accessible via bastion or ALB only
- **Security groups follow least privilege** — only necessary ports open between tiers
- **Database in isolated subnet** — no direct internet routing
- **HTTPS enforced** — ACM certificates on all public endpoints
- **Bastion access restricted** — SSH limited to defined IP ranges
- **State file security** — use S3 with versioning + DynamoDB locking for remote state
---
 
## Remote State Configuration (Recommended)
 
Add a `backend.tf` to each module:
 
```hcl
terraform {
  backend "s3" {
    bucket         = "your-terraform-state-bucket"
    key            = "aws-enterprise/01-vpc/terraform.tfstate"
    region         = "ap-southeast-2"
    dynamodb_table = "terraform-state-lock"
    encrypt        = true
  }
}
```
 
---
 
## CI/CD Integration
 
This template is designed to work with:
 
- **GitHub Actions** — `.github/workflows/` pipeline patterns
- **AWS CodePipeline** — native AWS CI/CD integration
- **GitLab CI** — `.gitlab-ci.yml` patterns
Each module can be independently planned and applied in a pipeline stage.
 
---
 
## Contributing
 
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request
---
 
## Author
 
**Nireekshan (Nik) Sodavaram**  
PhD | Cloud Architect | 15 Years Enterprise Infrastructure  
[LinkedIn](https://linkedin.com/in/nireekshan-sodavaram-phd) · [GitHub](https://github.com/niksodavaram) · [NovaStack Technologies](https://novastack.com.au)
 
---
 
## Licence
 
MIT Licence — free to use, modify, and distribute with attribution.