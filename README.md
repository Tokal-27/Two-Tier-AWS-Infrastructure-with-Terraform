# 🏗️ Two-Tier AWS Infrastructure with Terraform

![Two-Tier Architecture](https://imgur.com/X4dGBg6.gif)

## 📌 Overview

This project demonstrates a **Two-Tier architecture on AWS** using **Terraform** for Infrastructure as Code (IaC). It follows a modular and security-enhanced approach to create a **scalable, secure, and maintainable** infrastructure.

### ✅ Key Features

- **Modular Architecture** – Reusable Terraform modules for better management
- **Infrastructure as Code (IaC)** – Automate AWS resource provisioning
- **Security Best Practices** – IAM roles, policies, and WAF integration
- **Scalability & High Availability** – Auto Scaling, Load Balancing, and Route 53
- **Database Integration** – Managed Amazon RDS deployment
- **SSL & CDN Optimization** – Secure connections and content acceleration

## 🏗️ Architecture Components

### Network Layer
- Custom VPC with public/private subnets
- Internet Gateway and NAT Gateways
- Route tables and security groups

### Compute Layer
- Auto Scaling Group with EC2 instances
- Application Load Balancer
- Launch template with user data

### Database Layer
- Amazon Aurora RDS cluster
- Primary and read replica instances
- Private subnet deployment

### Security Layer
- IAM roles and policies
- Security groups with least privilege
- WAF rules for protection
- SSL/TLS certificates via ACM

### Delivery Layer
- CloudFront CDN integration
- Route 53 DNS management
- SSL certificate management

## 🚀 Getting Started

1. **Prerequisites**
   - AWS Account with configured credentials
   - Terraform (v0.13.0+)
   - AWS CLI

2. **Setup**
   ```bash
   git clone <repository-url>
   cd Two-Tier AWS Infrastructure with Terraform
   terraform init
   ```

3. **Configuration**
   - Update `variables.tfvars`
   - Verify S3 backend configuration

4. **Deployment**
   ```bash
   terraform plan -var-file="variables.tfvars"
   terraform apply -var-file="variables.tfvars"
   ```

## 📂 Project Structure

```
.
├── main.tf              # Main configuration
├── variables.tf         # Variable declarations
├── variables.tfvars     # Variable values
├── backend.tf          # Backend configuration
└── modules/            # Terraform modules
    ├── aws-vpc/
    ├── security-group/
    ├── aws-rds/
    ├── alb-tg/
    ├── aws-iam/
    ├── aws-autoscaling/
    └── aws-waf-cdn-acm-route53/
```

## 🔒 Security Features

- [x] WAF protection against web exploits
- [x] Private subnet isolation
- [x] Minimal-access security groups
- [x] SSL/TLS encryption
- [x] Least-privilege IAM roles

## 🛠️ Module Details

| Module | Purpose |
|--------|---------|
| VPC | Network infrastructure |
| Security Groups | Access control |
| RDS | Database management |
| ALB & TG | Load balancing |
| IAM | Access management |
| Autoscaling | EC2 scaling |
| WAF/CDN/ACM/Route53 | Security & delivery |

## 🧹 Cleanup

```bash
terraform destroy -var-file="variables.tfvars"
```

## ⚠️ Important Notes

> - Verify AWS credentials
> - Review variables before deployment
> - Monitor resource costs
> - Follow AWS best practices

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
