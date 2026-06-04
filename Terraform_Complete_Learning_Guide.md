# 🚀 Terraform Complete Learning Guide - From Scratch to Advanced

## Learn Infrastructure as Code (IaC) with Terraform

---

## 📋 Table of Contents

1. [What is Terraform?](#what-is-terraform)
2. [Why Learn Terraform?](#why-learn-terraform)
3. [Prerequisites](#prerequisites)
4. [Installation](#installation)
5. [Terraform Basics](#terraform-basics)
6. [Core Concepts](#core-concepts)
7. [Hands-On Projects](#hands-on-projects)
8. [Best Practices](#best-practices)
9. [Advanced Topics](#advanced-topics)
10. [Real-World Scenarios](#real-world-scenarios)

---

## What is Terraform?

### Simple Definition

**Terraform** is a tool that lets you write code to create and manage cloud infrastructure (like AWS EC2, VPC, databases) instead of clicking in the console.

### Think of it Like:

```
Without Terraform (Manual):
👉 Login to AWS Console
👉 Click buttons to create VPC
👉 Click buttons to create EC2
👉 Click buttons to create database
👉 Repeat for every environment (dev, staging, prod)
❌ Time-consuming, error-prone, hard to track changes

With Terraform (Automated):
👉 Write code once
👉 Run one command
👉 Everything created automatically
👉 Reuse for multiple environments
✅ Fast, consistent, version-controlled
```

### Real Example

**Manual Way (AWS Console):**
- 30 minutes to create infrastructure
- Hard to replicate
- No history of changes

**Terraform Way:**
```hcl
# This code creates the same infrastructure in 2 minutes
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```

---

## Why Learn Terraform?

### 1. **Industry Standard**
```
Companies using Terraform:
- Netflix
- Uber
- Airbnb
- Slack
- Adobe
- 1000s more...
```

### 2. **High Demand**
```
Job Market:
💰 Average Salary: $120,000 - $180,000/year
📈 Job Postings: 50,000+ positions
🔥 Skill Demand: Top 5 DevOps skill
```

### 3. **Multi-Cloud Support**
```
Works with:
☁️ AWS
☁️ Azure
☁️ Google Cloud
☁️ DigitalOcean
☁️ 100+ other providers
```

### 4. **Career Benefits**
```
✅ DevOps Engineer
✅ Cloud Engineer
✅ Infrastructure Engineer
✅ Site Reliability Engineer (SRE)
✅ Platform Engineer
```

---

## Prerequisites

### What You Need to Know:

```
✅ Basic Linux commands (cd, ls, mkdir)
✅ Basic understanding of cloud (AWS preferred)
✅ Text editor (VS Code recommended)
✅ Terminal/Command line basics
✅ Basic networking concepts (IP, ports)

❌ You DON'T need:
   - Programming experience
   - Advanced cloud knowledge
   - DevOps experience
```

### What You Need to Have:

```
✅ Computer (Windows/Mac/Linux)
✅ AWS Account (Free tier)
✅ Internet connection
✅ 2-3 hours per week for learning
```

---

## Installation

### Step 1: Install Terraform

#### **Windows:**

1. **Download Terraform**
   - Go to: https://www.terraform.io/downloads
   - Download Windows 64-bit version
   - Extract the ZIP file

2. **Add to PATH**
   - Move `terraform.exe` to `C:\terraform\`
   - Add `C:\terraform\` to System PATH
   - Open Command Prompt
   - Type: `terraform version`

#### **Mac:**

```bash
# Using Homebrew (easiest)
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Verify installation
terraform version
```

#### **Linux (Ubuntu/Debian):**

```bash
# Add HashiCorp GPG key
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Add HashiCorp repository
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

# Install Terraform
sudo apt update && sudo apt install terraform

# Verify
terraform version
```

### Step 2: Install AWS CLI

#### **Windows:**

```powershell
# Download and install from:
https://aws.amazon.com/cli/

# Verify
aws --version
```

#### **Mac:**

```bash
brew install awscli
aws --version
```

#### **Linux:**

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

### Step 3: Configure AWS Credentials

```bash
# Run this command
aws configure

# Enter your details:
AWS Access Key ID: YOUR_ACCESS_KEY
AWS Secret Access Key: YOUR_SECRET_KEY
Default region name: us-east-1
Default output format: json
```

**How to get AWS credentials:**
1. Login to AWS Console
2. Go to IAM → Users → Your user
3. Security credentials tab
4. Create access key
5. Download and save securely!

### Step 4: Install VS Code (Recommended)

1. Download from: https://code.visualstudio.com/
2. Install Terraform extension:
   - Open VS Code
   - Extensions (Ctrl+Shift+X)
   - Search "HashiCorp Terraform"
   - Install

---

## Terraform Basics

### Understanding Terraform Workflow

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  1. WRITE                                               │
│     └─ Write .tf files (Terraform configuration)       │
│                                                         │
│  2. INIT                                                │
│     └─ terraform init (Download providers)             │
│                                                         │
│  3. PLAN                                                │
│     └─ terraform plan (Preview changes)                │
│                                                         │
│  4. APPLY                                               │
│     └─ terraform apply (Create infrastructure)         │
│                                                         │
│  5. DESTROY                                             │
│     └─ terraform destroy (Delete infrastructure)       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Your First Terraform File

Create a file named `main.tf`:

```hcl
# This is a comment in Terraform

# Configure the AWS Provider
provider "aws" {
  region = "us-east-1"  # AWS region
}

# Create an EC2 instance
resource "aws_instance" "my_first_server" {
  ami           = "ami-0c55b159cbfafe1f0"  # Amazon Linux 2 AMI
  instance_type = "t2.micro"                # Free tier eligible
  
  tags = {
    Name = "MyFirstTerraformServer"
  }
}
```

### Understanding the Code

```hcl
provider "aws" {
  # Provider = Which cloud (AWS, Azure, GCP)
  region = "us-east-1"  # Where to create resources
}

resource "aws_instance" "my_first_server" {
  # resource = What to create
  # "aws_instance" = Type (EC2 instance)
  # "my_first_server" = Name you give it (for reference)
  
  ami           = "ami-xxx"      # Which OS image
  instance_type = "t2.micro"     # Size of server
  
  tags = {
    Name = "MyServer"  # Name shown in AWS Console
  }
}
```

### Running Your First Terraform Code

```bash
# Step 1: Initialize Terraform
terraform init
# Output: Downloads AWS provider plugin

# Step 2: Preview what will be created
terraform plan
# Output: Shows what Terraform will create

# Step 3: Create the infrastructure
terraform apply
# Type: yes
# Output: Creates EC2 instance in AWS!

# Step 4: Check AWS Console
# Go to EC2 → Instances
# You'll see your server!

# Step 5: Destroy when done (to avoid charges)
terraform destroy
# Type: yes
# Output: Deletes everything
```

---

## Core Concepts

### 1. Providers

**What:** Plugins that let Terraform talk to cloud platforms

```hcl
# AWS Provider
provider "aws" {
  region = "us-east-1"
}

# Azure Provider
provider "azurerm" {
  features {}
}

# Google Cloud Provider
provider "google" {
  project = "my-project"
  region  = "us-central1"
}
```

**Common Providers:**
- AWS (most popular)
- Azure
- Google Cloud
- Kubernetes
- Docker
- GitHub
- 3000+ more!

### 2. Resources

**What:** Things you want to create (EC2, VPC, S3, etc.)

```hcl
# EC2 Instance
resource "aws_instance" "web" {
  ami           = "ami-xxx"
  instance_type = "t2.micro"
}

# S3 Bucket
resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-unique-bucket-name"
}

# VPC
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}
```

**Syntax:**
```hcl
resource "PROVIDER_TYPE" "NAME" {
  # Configuration
}
```

### 3. Variables

**What:** Make your code reusable and flexible

**Define variables (variables.tf):**
```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
}

variable "region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Environment name"
  type        = string
}
```

**Use variables (main.tf):**
```hcl
provider "aws" {
  region = var.region  # Using variable
}

resource "aws_instance" "web" {
  ami           = "ami-xxx"
  instance_type = var.instance_type  # Using variable
  
  tags = {
    Environment = var.environment  # Using variable
  }
}
```

**Pass values (terraform.tfvars):**
```hcl
instance_type = "t2.small"
region        = "us-west-2"
environment   = "production"
```

### 4. Outputs

**What:** Display information after creation

```hcl
output "instance_ip" {
  description = "Public IP of EC2 instance"
  value       = aws_instance.web.public_ip
}

output "instance_id" {
  description = "ID of EC2 instance"
  value       = aws_instance.web.id
}
```

**After `terraform apply`:**
```
Outputs:
instance_ip = "54.123.45.67"
instance_id = "i-0123456789abcdef"
```

### 5. Data Sources

**What:** Query existing resources

```hcl
# Get latest Amazon Linux 2 AMI
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

# Use it
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t2.micro"
}
```

### 6. State File

**What:** Terraform's memory of what it created

```
terraform.tfstate
├─ Tracks all resources
├─ Maps code to real infrastructure
├─ Critical - never delete!
└─ Should be stored remotely (S3) in production
```

**Important:**
- ⚠️ Never edit manually
- ⚠️ Never delete
- ⚠️ Add to .gitignore
- ✅ Store in S3 for teams

---

## Hands-On Projects

### Project 1: Single EC2 Instance (Beginner)

**Goal:** Create one EC2 instance

**File: main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  
  tags = {
    Name        = "MyWebServer"
    Environment = "Learning"
    ManagedBy   = "Terraform"
  }
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

**Commands:**
```bash
terraform init
terraform plan
terraform apply
# Check AWS Console
terraform destroy
```

### Project 2: EC2 with Security Group (Intermediate)

**Goal:** Create EC2 with web access

**File: main.tf**
```hcl
provider "aws" {
  region = "us-east-1"
}

# Security Group
resource "aws_security_group" "web_sg" {
  name        = "web-server-sg"
  description = "Allow HTTP and SSH"
  
  # Allow HTTP
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  # Allow SSH
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  # Allow all outbound
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = {
    Name = "WebServerSG"
  }
}

# EC2 Instance
resource "aws_instance" "web" {
  ami                    = "ami-0c55b159cbfafe1f0"
  instance_type          = "t2.micro"
  vpc_security_group_ids = [aws_security_group.web_sg.id]
  
  user_data = <<-EOF
              #!/bin/bash
              yum update -y
              yum install -y httpd
              systemctl start httpd
              systemctl enable httpd
              echo "<h1>Hello from Terraform!</h1>" > /var/www/html/index.html
              EOF
  
  tags = {
    Name = "TerraformWebServer"
  }
}

output "web_url" {
  value = "http://${aws_instance.web.public_ip}"
}
```

**Test:**
```bash
terraform apply
# Wait 2 minutes
# Open the URL from output in browser
# You'll see "Hello from Terraform!"
```

### Project 3: Complete VPC Setup (Advanced)

**Goal:** Create VPC, subnets, EC2

**File: main.tf**
```hcl
provider "aws" {
  region = "us-east-1"
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name = "terraform-vpc"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = {
    Name = "terraform-igw"
  }
}

# Public Subnet
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true
  
  tags = {
    Name = "terraform-public-subnet"
  }
}

# Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  
  tags = {
    Name = "terraform-public-rt"
  }
}

# Route Table Association
resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

# Security Group
resource "aws_security_group" "web" {
  name        = "terraform-web-sg"
  description = "Allow web traffic"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# EC2 Instance
resource "aws_instance" "web" {
  ami                    = "ami-0c55b159cbfafe1f0"
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]
  
  user_data = <<-EOF
              #!/bin/bash
              yum update -y
              yum install -y httpd
              systemctl start httpd
              echo "<h1>VPC Created with Terraform!</h1>" > /var/www/html/index.html
              EOF
  
  tags = {
    Name = "terraform-web-server"
  }
}

# Outputs
output "vpc_id" {
  value = aws_vpc.main.id
}

output "public_ip" {
  value = aws_instance.web.public_ip
}

output "web_url" {
  value = "http://${aws_instance.web.public_ip}"
}
```

---

## Best Practices

### 1. File Organization

```
project/
├── main.tf           # Main resources
├── variables.tf      # Variable definitions
├── outputs.tf        # Output definitions
├── terraform.tfvars  # Variable values
├── providers.tf      # Provider configuration
└── .gitignore        # Ignore state files
```

### 2. Naming Conventions

```hcl
# Good naming
resource "aws_instance" "web_server" { }
resource "aws_s3_bucket" "app_logs" { }
variable "instance_type" { }

# Bad naming
resource "aws_instance" "x" { }
resource "aws_s3_bucket" "bucket1" { }
variable "it" { }
```

### 3. Use Variables

```hcl
# ❌ Bad - Hardcoded
resource "aws_instance" "web" {
  instance_type = "t2.micro"
  ami           = "ami-0c55b159cbfafe1f0"
}

# ✅ Good - Variables
resource "aws_instance" "web" {
  instance_type = var.instance_type
  ami           = var.ami_id
}
```

### 4. Tag Everything

```hcl
resource "aws_instance" "web" {
  # ... other config ...
  
  tags = {
    Name        = "WebServer"
    Environment = var.environment
    ManagedBy   = "Terraform"
    Project     = "MyApp"
    Owner       = "DevOps Team"
  }
}
```

### 5. Use Remote State

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}
```

### 6. Version Control

**.gitignore:**
```
# Terraform files to ignore
*.tfstate
*.tfstate.*
.terraform/
*.tfvars
crash.log
override.tf
```

---

## Advanced Topics

### 1. Modules

**What:** Reusable Terraform code

**Create module (modules/ec2/main.tf):**
```hcl
variable "instance_type" {}
variable "ami_id" {}

resource "aws_instance" "this" {
  ami           = var.ami_id
  instance_type = var.instance_type
}

output "instance_id" {
  value = aws_instance.this.id
}
```

**Use module (main.tf):**
```hcl
module "web_server" {
  source        = "./modules/ec2"
  instance_type = "t2.micro"
  ami_id        = "ami-xxx"
}

output "web_instance_id" {
  value = module.web_server.instance_id
}
```

### 2. Count and For_Each

**Count (create multiple):**
```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-xxx"
  instance_type = "t2.micro"
  
  tags = {
    Name = "WebServer-${count.index + 1}"
  }
}
```

**For_Each (create from map):**
```hcl
variable "instances" {
  default = {
    web  = "t2.micro"
    app  = "t2.small"
    db   = "t2.medium"
  }
}

resource "aws_instance" "servers" {
  for_each      = var.instances
  ami           = "ami-xxx"
  instance_type = each.value
  
  tags = {
    Name = each.key
  }
}
```

### 3. Conditionals

```hcl
variable "create_instance" {
  default = true
}

resource "aws_instance" "web" {
  count         = var.create_instance ? 1 : 0
  ami           = "ami-xxx"
  instance_type = "t2.micro"
}
```

### 4. Dynamic Blocks

```hcl
variable "ingress_rules" {
  default = [
    { port = 80, protocol = "tcp" },
    { port = 443, protocol = "tcp" },
    { port = 22, protocol = "tcp" }
  ]
}

resource "aws_security_group" "web" {
  name = "web-sg"
  
  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = ingress.value.protocol
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

### 5. Workspaces

```bash
# Create workspaces for different environments
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# Switch between workspaces
terraform workspace select dev
terraform apply

terraform workspace select prod
terraform apply

# List workspaces
terraform workspace list
```

---

## Real-World Scenarios

### Scenario 1: Deploy Web Application

**Requirements:**
- VPC with public/private subnets
- Load Balancer
- Auto Scaling Group
- RDS Database
- S3 for static files

**Solution Structure:**
```
project/
├── main.tf
├── vpc.tf
├── alb.tf
├── asg.tf
├── rds.tf
├── s3.tf
├── variables.tf
└── outputs.tf
```

### Scenario 2: Multi-Environment Setup

**Requirements:**
- Same infrastructure for dev, staging, prod
- Different sizes for each environment

**Solution:**
```hcl
# environments/dev.tfvars
environment   = "dev"
instance_type = "t2.micro"
instance_count = 1

# environments/prod.tfvars
environment   = "prod"
instance_type = "t2.large"
instance_count = 3

# Deploy
terraform apply -var-file="environments/dev.tfvars"
terraform apply -var-file="environments/prod.tfvars"
```

### Scenario 3: Disaster Recovery

**Requirements:**
- Infrastructure in multiple regions
- Automated failover

**Solution:**
```hcl
# Primary region
provider "aws" {
  alias  = "primary"
  region = "us-east-1"
}

# DR region
provider "aws" {
  alias  = "dr"
  region = "us-west-2"
}

# Resources in both regions
module "primary_infra" {
  source = "./modules/infrastructure"
  providers = {
    aws = aws.primary
  }
}

module "dr_infra" {
  source = "./modules/infrastructure"
  providers = {
    aws = aws.dr
  }
}
```

---

## Learning Path

### Week 1-2: Basics
```
✅ Install Terraform
✅ Understand providers and resources
✅ Create first EC2 instance
✅ Learn variables and outputs
✅ Practice with simple projects
```

### Week 3-4: Intermediate
```
✅ VPC and networking
✅ Security groups
✅ Multiple resources
✅ Data sources
✅ State management
```

### Week 5-6: Advanced
```
✅ Modules
✅ Count and for_each
✅ Dynamic blocks
✅ Workspaces
✅ Remote state
```

### Week 7-8: Real Projects
```
✅ Complete web application
✅ Multi-environment setup
✅ CI/CD integration
✅ Best practices
✅ Production-ready code
```

---

## Common Commands Reference

```bash
# Initialize
terraform init

# Format code
terraform fmt

# Validate syntax
terraform validate

# Plan changes
terraform plan

# Apply changes
terraform apply

# Apply without confirmation
terraform apply -auto-approve

# Destroy everything
terraform destroy

# Show current state
terraform show

# List resources
terraform state list

# Get specific output
terraform output instance_ip

# Import existing resource
terraform import aws_instance.web i-1234567890abcdef

# Refresh state
terraform refresh

# Graph dependencies
terraform graph | dot -Tpng > graph.png
```

---

## Troubleshooting

### Issue 1: Provider Not Found

```bash
Error: Could not load plugin

Solution:
terraform init
```

### Issue 2: State Lock

```bash
Error: Error acquiring the state lock

Solution:
# Force unlock (use carefully!)
terraform force-unlock LOCK_ID
```

### Issue 3: Resource Already Exists

```bash
Error: Resource already exists

Solution:
# Import existing resource
terraform import aws_instance.web i-xxxxx
```

### Issue 4: Authentication Error

```bash
Error: No valid credential sources

Solution:
aws configure
# Or set environment variables
export AWS_ACCESS_KEY_ID="xxx"
export AWS_SECRET_ACCESS_KEY="xxx"
```

---

## Resources for Learning

### Official Documentation
- Terraform Docs: https://www.terraform.io/docs
- AWS Provider: https://registry.terraform.io/providers/hashicorp/aws

### Practice Platforms
- Terraform Cloud: https://app.terraform.io
- AWS Free Tier: https://aws.amazon.com/free

### Communities
- Terraform Forum: https://discuss.hashicorp.com
- Reddit: r/Terraform
- Stack Overflow: [terraform] tag

### YouTube Channels
- FreeCodeCamp Terraform Course
- TechWorld with Nana
- Cloud Academy

---

## Next Steps

### After Completing This Guide:

1. **Practice Daily**
   - Create small projects
   - Destroy and recreate
   - Experiment with different resources

2. **Build Portfolio Projects**
   - 3-tier web application
   - Multi-region setup
   - Disaster recovery solution

3. **Get Certified**
   - HashiCorp Certified: Terraform Associate
   - Cost: $70
   - Validates your knowledge

4. **Contribute to Open Source**
   - Terraform modules
   - Provider development
   - Documentation

5. **Apply for Jobs**
   - DevOps Engineer
   - Cloud Engineer
   - Infrastructure Engineer

---

## Summary

### What You Learned:

```
✅ What Terraform is and why it's important
✅ How to install and configure Terraform
✅ Core concepts (providers, resources, variables)
✅ Hands-on projects (EC2, VPC, complete setups)
✅ Best practices and advanced topics
✅ Real-world scenarios
✅ Career path and next steps
```

### Key Takeaways:

```
1. Terraform = Infrastructure as Code
2. Write once, deploy anywhere
3. Version controlled infrastructure
4. Reusable and consistent
5. Industry standard tool
6. High-demand skill
```

---

**🎉 You're now ready to start your Terraform journey!**

**Start with:** Project 1 (Single EC2 Instance)  
**Practice:** 30 minutes daily  
**Goal:** Build production-ready infrastructure in 8 weeks

---

*Terraform Complete Learning Guide*  
*From Scratch to Advanced*  
*Last Updated: 2026-04-24*  
*Version: 1.0*