# Step 1: VPC Setup for Auto-Scaling Application

## 🎯 What We're Building

A complete VPC infrastructure to host your HTML application with auto-scaling capabilities.

## 📋 What is VPC?

**VPC (Virtual Private Cloud)** is your own isolated network in AWS where you can launch resources like EC2 instances, databases, and load balancers.

**Think of it like:** Your own private office building in a large business complex (AWS).

---

## 🏗️ VPC Architecture for Our Application

```
┌─────────────────────────────────────────────────────────────┐
│                    VPC (10.0.0.0/16)                        │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         PUBLIC SUBNETS (for Load Balancer)           │  │
│  │                                                      │  │
│  │  AZ-1a: 10.0.1.0/24    AZ-1b: 10.0.2.0/24          │  │
│  │  [Internet Gateway] ← → [Internet Gateway]          │  │
│  │         ↓                       ↓                    │  │
│  │    [Load Balancer]         [Load Balancer]          │  │
│  └──────────────────────────────────────────────────────┘  │
│                          ↓                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │        PRIVATE SUBNETS (for EC2 Instances)           │  │
│  │                                                      │  │
│  │  AZ-1a: 10.0.11.0/24   AZ-1b: 10.0.12.0/24         │  │
│  │  [EC2 Instances]       [EC2 Instances]              │  │
│  │  [Auto Scaling]        [Auto Scaling]               │  │
│  │         ↓                       ↓                    │  │
│  │    [NAT Gateway]           [NAT Gateway]            │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Step-by-Step VPC Setup

### Step 1.1: Create VPC

**What:** Create the main network container

**AWS Console Steps:**
1. Go to **VPC Dashboard**
2. Click **"Create VPC"**
3. Fill in details:

```
VPC Settings:
┌─────────────────────────────────────────────────────────┐
│ Name tag:           my-app-vpc                          │
│ IPv4 CIDR block:    10.0.0.0/16                        │
│ IPv6 CIDR block:    No IPv6 CIDR block                 │
│ Tenancy:            Default                             │
│ Tags:               Name = my-app-vpc                   │
│                     Environment = Production            │
└─────────────────────────────────────────────────────────┘
```

**What this means:**
- `10.0.0.0/16` = You can use IP addresses from 10.0.0.0 to 10.0.255.255
- That's 65,536 IP addresses for your resources!

---

### Step 1.2: Create Internet Gateway

**What:** Allows your VPC to communicate with the internet

**Think of it like:** The main entrance door to your office building

**AWS Console Steps:**
1. Go to **VPC Dashboard** → **Internet Gateways**
2. Click **"Create internet gateway"**
3. Fill in:

```
Internet Gateway Settings:
┌─────────────────────────────────────────────────────────┐
│ Name tag:           my-app-igw                          │
│ Tags:               Name = my-app-igw                   │
└─────────────────────────────────────────────────────────┘
```

4. **Attach to VPC:**
   - Select the Internet Gateway
   - Click **"Actions"** → **"Attach to VPC"**
   - Select **my-app-vpc**
   - Click **"Attach internet gateway"**

---

### Step 1.3: Create Subnets

**What:** Divide your VPC into smaller networks

**Why 4 subnets?**
- 2 Public subnets (for Load Balancer) - one in each Availability Zone
- 2 Private subnets (for EC2 instances) - one in each Availability Zone

#### Public Subnet 1 (AZ-1a)

```
Subnet Settings:
┌─────────────────────────────────────────────────────────┐
│ Name tag:              my-app-public-subnet-1a          │
│ VPC:                   my-app-vpc                       │
│ Availability Zone:     us-east-1a                       │
│ IPv4 CIDR block:       10.0.1.0/24                     │
│ Available IPs:         251 addresses                    │
│ Tags:                  Name = my-app-public-subnet-1a   │
│                        Type = Public                    │
└─────────────────────────────────────────────────────────┘
```

#### Public Subnet 2 (AZ-1b)

```
Subnet Settings:
┌─────────────────────────────────────────────────────────┐
│ Name tag:              my-app-public-subnet-1b          │
│ VPC:                   my-app-vpc                       │
│ Availability Zone:     us-east-1b                       │
│ IPv4 CIDR block:       10.0.2.0/24                     │
│ Available IPs:         251 addresses                    │
│ Tags:                  Name = my-app-public-subnet-1b   │
│                        Type = Public                    │
└─────────────────────────────────────────────────────────┘
```

#### Private Subnet 1 (AZ-1a)

```
Subnet Settings:
┌─────────────────────────────────────────────────────────┐
│ Name tag:              my-app-private-subnet-1a         │
│ VPC:                   my-app-vpc                       │
│ Availability Zone:     us-east-1a                       │
│ IPv4 CIDR block:       10.0.11.0/24                    │
│ Available IPs:         251 addresses                    │
│ Tags:                  Name = my-app-private-subnet-1a  │
│                        Type = Private                   │
└─────────────────────────────────────────────────────────┘
```

#### Private Subnet 2 (AZ-1b)

```
Subnet Settings:
┌─────────────────────────────────────────────────────────┐
│ Name tag:              my-app-private-subnet-1b         │
│ VPC:                   my-app-vpc                       │
│ Availability Zone:     us-east-1b                       │
│ IPv4 CIDR block:       10.0.12.0/24                    │
│ Available IPs:         251 addresses                    │
│ Tags:                  Name = my-app-private-subnet-1b  │
│                        Type = Private                   │
└─────────────────────────────────────────────────────────┘
```

---

### Step 1.4: Create NAT Gateways

**What:** Allows instances in private subnets to access the internet (for updates, downloads)

**Think of it like:** A secure proxy server that lets your private servers download updates

**Why 2 NAT Gateways?** High availability - one per Availability Zone

#### NAT Gateway 1 (for AZ-1a)

**AWS Console Steps:**
1. Go to **VPC Dashboard** → **NAT Gateways**
2. Click **"Create NAT gateway"**
3. Fill in:

```
NAT Gateway Settings:
┌─────────────────────────────────────────────────────────┐
│ Name:                  my-app-nat-1a                    │
│ Subnet:                my-app-public-subnet-1a          │
│ Connectivity type:     Public                           │
│ Elastic IP:            [Click "Allocate Elastic IP"]    │
│ Tags:                  Name = my-app-nat-1a             │
└─────────────────────────────────────────────────────────┘
```

#### NAT Gateway 2 (for AZ-1b)

```
NAT Gateway Settings:
┌─────────────────────────────────────────────────────────┐
│ Name:                  my-app-nat-1b                    │
│ Subnet:                my-app-public-subnet-1b          │
│ Connectivity type:     Public                           │
│ Elastic IP:            [Click "Allocate Elastic IP"]    │
│ Tags:                  Name = my-app-nat-1b             │
└─────────────────────────────────────────────────────────┘
```

**Cost Note:** NAT Gateways cost ~$0.045/hour (~$32/month each)

---

### Step 1.5: Create Route Tables

**What:** Define how traffic flows in and out of subnets

#### Public Route Table

**AWS Console Steps:**
1. Go to **VPC Dashboard** → **Route Tables**
2. Click **"Create route table"**
3. Fill in:

```
Route Table Settings:
┌─────────────────────────────────────────────────────────┐
│ Name:                  my-app-public-rt                 │
│ VPC:                   my-app-vpc                       │
│ Tags:                  Name = my-app-public-rt          │
│                        Type = Public                    │
└─────────────────────────────────────────────────────────┘
```

4. **Add Routes:**
   - Click on the route table
   - Go to **"Routes"** tab
   - Click **"Edit routes"**
   - Add route:

```
Routes:
┌─────────────────────────────────────────────────────────┐
│ Destination        │ Target                             │
├─────────────────────────────────────────────────────────┤
│ 10.0.0.0/16       │ local (automatic)                  │
│ 0.0.0.0/0         │ igw-xxxxx (Internet Gateway)       │
└─────────────────────────────────────────────────────────┘
```

**What this means:**
- `10.0.0.0/16 → local`: Traffic within VPC stays local
- `0.0.0.0/0 → IGW`: All other traffic goes to internet

5. **Associate with Public Subnets:**
   - Go to **"Subnet associations"** tab
   - Click **"Edit subnet associations"**
   - Select:
     - my-app-public-subnet-1a
     - my-app-public-subnet-1b
   - Click **"Save associations"**

---

### Step 1.6: Create Security Groups

**What:** Virtual firewalls that control traffic to/from resources

#### Security Group 1: Load Balancer Security Group

```
Security Group Settings:
┌─────────────────────────────────────────────────────────┐
│ Name:                  my-app-alb-sg                    │
│ Description:           Security group for ALB           │
│ VPC:                   my-app-vpc                       │
│ Tags:                  Name = my-app-alb-sg             │
└─────────────────────────────────────────────────────────┘

Inbound Rules:
┌─────────────────────────────────────────────────────────┐
│ Type    │ Protocol │ Port │ Source      │ Description   │
├─────────────────────────────────────────────────────────┤
│ HTTP    │ TCP      │ 80   │ 0.0.0.0/0   │ Allow HTTP    │
│ HTTPS   │ TCP      │ 443  │ 0.0.0.0/0   │ Allow HTTPS   │
└─────────────────────────────────────────────────────────┘

Outbound Rules:
┌─────────────────────────────────────────────────────────┐
│ Type        │ Protocol │ Port  │ Destination            │
├─────────────────────────────────────────────────────────┤
│ All traffic │ All      │ All   │ 0.0.0.0/0              │
└─────────────────────────────────────────────────────────┘
```

#### Security Group 2: EC2 Instance Security Group

```
Security Group Settings:
┌─────────────────────────────────────────────────────────┐
│ Name:                  my-app-ec2-sg                    │
│ Description:           Security group for EC2 instances │
│ VPC:                   my-app-vpc                       │
│ Tags:                  Name = my-app-ec2-sg             │
└─────────────────────────────────────────────────────────┘

Inbound Rules:
┌─────────────────────────────────────────────────────────┐
│ Type    │ Protocol │ Port │ Source          │ Desc      │
├─────────────────────────────────────────────────────────┤
│ HTTP    │ TCP      │ 80   │ my-app-alb-sg   │ From ALB  │
│ SSH     │ TCP      │ 22   │ Your-IP/32      │ For admin │
└─────────────────────────────────────────────────────────┘

Outbound Rules:
┌─────────────────────────────────────────────────────────┐
│ Type        │ Protocol │ Port  │ Destination            │
├─────────────────────────────────────────────────────────┤
│ All traffic │ All      │ All   │ 0.0.0.0/0              │
└─────────────────────────────────────────────────────────┘
```

---

## ✅ Verification Checklist

```
VPC Components Checklist:
┌─────────────────────────────────────────────────────────┐
│ ☐ VPC created (10.0.0.0/16)                            │
│ ☐ Internet Gateway created and attached                │
│ ☐ 2 Public subnets created (different AZs)             │
│ ☐ 2 Private subnets created (different AZs)            │
│ ☐ 2 NAT Gateways created (one per AZ)                  │
│ ☐ Public route table configured                        │
│ ☐ 2 Private route tables configured                    │
│ ☐ Load Balancer security group created                 │
│ ☐ EC2 instance security group created                  │
└─────────────────────────────────────────────────────────┘
```

---

## 💡 Key Takeaways

1. **VPC** = Your private network in AWS
2. **Public Subnets** = For resources that need internet access (Load Balancer)
3. **Private Subnets** = For resources that should be hidden (EC2 instances)
4. **NAT Gateway** = Allows private instances to access internet securely
5. **Security Groups** = Firewall rules for your resources
6. **Multi-AZ** = High availability across multiple data centers

---

**Next Step:** Step 2 - IAM Roles Setup