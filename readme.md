# Terraform 3-Tier Architecture

This project builds a **3-tier architecture** using **Terraform** on AWS.  
It includes:
- VPC with public and private subnets  
- Internet Gateway* and NAT Gateway  
- Route Tables and Security Groups  
- Two EC2 instances (Public and Private)  

---

#Architecture Overview

The architecture consists of:
1. Presentation Layer (Public EC2) — web or bastion instance  
2. Application Layer (Private EC2) — backend services  
3. Data Layer (Private Subnet) — secured for databases  

---

##Screenshots

| Component | Screenshot |
|------------|-------------|
| Internet Gateway | ![IGW](screenshots/igw.png) |
| Route Tables | ![Route Tables](screenshots/rout%20tables.png) |
| Security Groups | ![Security Groups](screenshots/security%20groups.png) |

---

##How to Deploy

1. Initialize Terraform  
   ```bash
   terraform init
2.validate the configuration
'''bash 
terraform validate
3. apply thr cofiguration
'''bash
terraform apply
4.Confirm reasources in AWS console
