# 🚀 Complete AWS EC2 Deployment Guide
## Deploy Your Application on AWS EC2 with Auto-Scaling

---

## 📋 Table of Contents
1. [Prerequisites](#prerequisites)
2. [Architecture Overview](#architecture-overview)
3. [Step-by-Step Deployment](#step-by-step-deployment)
4. [Testing & Verification](#testing--verification)
5. [Monitoring & Maintenance](#monitoring--maintenance)
6. [Cost Optimization](#cost-optimization)
7. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### What You Need Before Starting:

```
✅ AWS Account (Free tier eligible)
✅ Basic understanding of AWS Console
✅ Your application code/HTML files ready
✅ Credit card for AWS account verification
✅ 2-3 hours for complete setup
```

### AWS Services We'll Use:

```
┌─────────────────────────────────────────────────────────────┐
│ Service              │ Purpose                              │
├─────────────────────────────────────────────────────────────┤
│ VPC                  │ Private network for your resources   │
│ EC2                  │ Virtual servers to run your app      │
│ Auto Scaling         │ Automatically scale instances        │
│ Load Balancer (ALB)  │ Distribute traffic across instances  │
│ IAM                  │ Security and permissions             │
│ CloudWatch           │ Monitoring and logging               │
│ S3 (Optional)        │ Store application files              │
└─────────────────────────────────────────────────────────────┘
```

---

## Architecture Overview

### What We're Building:

```
                         Internet
                            │
                            ▼
                    ┌───────────────┐
                    │ Load Balancer │ (Public Subnets)
                    │   (ALB)       │
                    └───────┬───────┘
                            │
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
        ┌────────┐      ┌────────┐      ┌────────┐
        │  EC2   │      │  EC2   │      │  EC2   │
        │Instance│      │Instance│      │Instance│
        └────────┘      └────────┘      └────────┘
     (Private Subnets - Auto Scaling Group)
            │               │               │
            └───────────────┼───────────────┘
                            ▼
                      ┌──────────┐
                      │CloudWatch│
                      │Monitoring│
                      └──────────┘
```

### Key Features:
- ✅ **High Availability**: Multiple availability zones
- ✅ **Auto Scaling**: Automatically adds/removes instances
- ✅ **Load Balancing**: Distributes traffic evenly
- ✅ **Security**: Private subnets, security groups
- ✅ **Monitoring**: CloudWatch metrics and logs

---

## Step-by-Step Deployment

### 🎯 PHASE 1: Network Setup (VPC)

#### Step 1.1: Create VPC

1. **Go to AWS Console** → Search for "VPC" → Click "VPC Dashboard"
2. Click **"Create VPC"**
3. Configure:

```yaml
VPC Settings:
  Name: my-app-vpc
  IPv4 CIDR: 10.0.0.0/16
  IPv6 CIDR: No IPv6
  Tenancy: Default
  
Tags:
  Name: my-app-vpc
  Environment: Production
```

4. Click **"Create VPC"**

#### Step 1.2: Create Internet Gateway

1. In VPC Dashboard → **"Internet Gateways"**
2. Click **"Create internet gateway"**
3. Name: `my-app-igw`
4. Click **"Create"**
5. Select the IGW → **Actions** → **"Attach to VPC"**
6. Select `my-app-vpc` → **"Attach"**

#### Step 1.3: Create Subnets (4 Total)

**Public Subnet 1:**
```yaml
Name: my-app-public-subnet-1a
VPC: my-app-vpc
Availability Zone: us-east-1a (or your region's first AZ)
IPv4 CIDR: 10.0.1.0/24
```

**Public Subnet 2:**
```yaml
Name: my-app-public-subnet-1b
VPC: my-app-vpc
Availability Zone: us-east-1b (or your region's second AZ)
IPv4 CIDR: 10.0.2.0/24
```

**Private Subnet 1:**
```yaml
Name: my-app-private-subnet-1a
VPC: my-app-vpc
Availability Zone: us-east-1a
IPv4 CIDR: 10.0.11.0/24
```

**Private Subnet 2:**
```yaml
Name: my-app-private-subnet-1b
VPC: my-app-vpc
Availability Zone: us-east-1b
IPv4 CIDR: 10.0.12.0/24
```

#### Step 1.4: Create NAT Gateways (2 Total)

**NAT Gateway 1:**
1. VPC Dashboard → **"NAT Gateways"** → **"Create NAT gateway"**
2. Configure:
```yaml
Name: my-app-nat-1a
Subnet: my-app-public-subnet-1a
Elastic IP: Click "Allocate Elastic IP"
```
3. Click **"Create NAT gateway"**

**NAT Gateway 2:**
```yaml
Name: my-app-nat-1b
Subnet: my-app-public-subnet-1b
Elastic IP: Click "Allocate Elastic IP"
```

⏰ **Wait 2-3 minutes** for NAT Gateways to become available

#### Step 1.5: Create Route Tables

**Public Route Table:**
1. VPC Dashboard → **"Route Tables"** → **"Create route table"**
2. Name: `my-app-public-rt`
3. VPC: `my-app-vpc`
4. Click **"Create"**
5. Select the route table → **"Routes"** tab → **"Edit routes"**
6. Add route:
   - Destination: `0.0.0.0/0`
   - Target: Select your Internet Gateway (`my-app-igw`)
7. **"Subnet associations"** tab → **"Edit subnet associations"**
8. Select both public subnets → **"Save"**

**Private Route Table 1:**
1. Create route table: `my-app-private-rt-1a`
2. Add route:
   - Destination: `0.0.0.0/0`
   - Target: NAT Gateway (`my-app-nat-1a`)
3. Associate with: `my-app-private-subnet-1a`

**Private Route Table 2:**
1. Create route table: `my-app-private-rt-1b`
2. Add route:
   - Destination: `0.0.0.0/0`
   - Target: NAT Gateway (`my-app-nat-1b`)
3. Associate with: `my-app-private-subnet-1b`

#### Step 1.6: Create Security Groups

**Load Balancer Security Group:**
1. VPC Dashboard → **"Security Groups"** → **"Create security group"**
2. Configure:
```yaml
Name: my-app-alb-sg
Description: Security group for Application Load Balancer
VPC: my-app-vpc

Inbound Rules:
  - Type: HTTP, Port: 80, Source: 0.0.0.0/0
  - Type: HTTPS, Port: 443, Source: 0.0.0.0/0

Outbound Rules:
  - Type: All traffic, Destination: 0.0.0.0/0
```

**EC2 Instance Security Group:**
```yaml
Name: my-app-ec2-sg
Description: Security group for EC2 instances
VPC: my-app-vpc

Inbound Rules:
  - Type: HTTP, Port: 80, Source: my-app-alb-sg (select the ALB security group)
  - Type: SSH, Port: 22, Source: Your IP/32 (for admin access)

Outbound Rules:
  - Type: All traffic, Destination: 0.0.0.0/0
```

✅ **VPC Setup Complete!**

---

### 🔐 PHASE 2: IAM Roles Setup

#### Step 2.1: Create EC2 IAM Role

1. **Go to IAM Console** → **"Roles"** → **"Create role"**
2. Select **"AWS service"** → **"EC2"** → **"Next"**
3. Add these policies:
   - ☑️ `AmazonS3ReadOnlyAccess`
   - ☑️ `CloudWatchAgentServerPolicy`
   - ☑️ `AmazonSSMManagedInstanceCore`
4. Click **"Next"**
5. Role name: `my-app-ec2-role`
6. Description: `Role for EC2 instances to access S3 and CloudWatch`
7. Click **"Create role"**

✅ **IAM Setup Complete!**

---

### 💻 PHASE 3: EC2 Instance Setup

#### Step 3.1: Launch Template EC2 Instance

1. **Go to EC2 Console** → **"Launch Instance"**
2. Configure:

```yaml
Name: my-app-web-server
AMI: Amazon Linux 2023 AMI (Free tier eligible)
Instance Type: t2.micro (Free tier eligible)
Key Pair: Create new or use existing (save the .pem file!)

Network Settings:
  VPC: my-app-vpc
  Subnet: my-app-private-subnet-1a
  Auto-assign public IP: Disable
  Security Group: my-app-ec2-sg

Storage: 8 GB gp3 (default)

Advanced Details:
  IAM Instance Profile: my-app-ec2-role
  User Data: (paste script below)
```

#### Step 3.2: User Data Script

**Copy and paste this into the User Data field:**

```bash
#!/bin/bash
# Update system
yum update -y

# Install Apache web server
yum install -y httpd

# Start Apache
systemctl start httpd
systemctl enable httpd

# Create your HTML application
cat > /var/www/html/index.html << 'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My AWS Application</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
        }
        .container {
            text-align: center;
            padding: 60px 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            backdrop-filter: blur(10px);
            box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
            max-width: 600px;
        }
        h1 {
            font-size: 3em;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        .info {
            font-size: 1.2em;
            margin: 15px 0;
            line-height: 1.6;
        }
        .server-info {
            background: rgba(255, 255, 255, 0.2);
            padding: 20px;
            border-radius: 10px;
            margin: 30px 0;
        }
        .feature {
            display: inline-block;
            margin: 10px 15px;
            padding: 10px 20px;
            background: rgba(255, 255, 255, 0.15);
            border-radius: 25px;
            font-size: 0.9em;
        }
        .emoji {
            font-size: 1.5em;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 Welcome to My Application!</h1>
        <p class="info">Running on AWS EC2 with Auto Scaling & Load Balancing</p>
        
        <div class="server-info">
            <p><strong>Server Information:</strong></p>
            <p>Instance ID: <span id="instance-id">Loading...</span></p>
            <p>Availability Zone: <span id="az">Loading...</span></p>
        </div>
        
        <div>
            <span class="feature">✅ High Availability</span>
            <span class="feature">✅ Auto Scaling</span>
            <span class="feature">✅ Load Balanced</span>
        </div>
        
        <p class="info" style="margin-top: 30px; font-size: 1em;">
            <span class="emoji">🔒</span> Secure | 
            <span class="emoji">⚡</span> Fast | 
            <span class="emoji">📊</span> Monitored
        </p>
    </div>
    
    <script>
        // Fetch instance metadata
        fetch('http://169.254.169.254/latest/meta-data/instance-id')
            .then(response => response.text())
            .then(data => {
                document.getElementById('instance-id').textContent = data;
            })
            .catch(() => {
                document.getElementById('instance-id').textContent = 'Unknown';
            });
        
        fetch('http://169.254.169.254/latest/meta-data/placement/availability-zone')
            .then(response => response.text())
            .then(data => {
                document.getElementById('az').textContent = data;
            })
            .catch(() => {
                document.getElementById('az').textContent = 'Unknown';
            });
    </script>
</body>
</html>
EOF

# Set proper permissions
chown -R apache:apache /var/www/html
chmod -R 755 /var/www/html

# Create health check endpoint
echo "OK" > /var/www/html/health

# Install CloudWatch agent
wget https://s3.amazonaws.com/amazoncloudwatch-agent/amazon_linux/amd64/latest/amazon-cloudwatch-agent.rpm
rpm -U ./amazon-cloudwatch-agent.rpm

# Create CloudWatch config
cat > /opt/aws/amazon-cloudwatch-agent/etc/config.json << 'EOF'
{
  "metrics": {
    "namespace": "MyApp",
    "metrics_collected": {
      "mem": {
        "measurement": [
          {"name": "mem_used_percent", "rename": "MemoryUtilization", "unit": "Percent"}
        ],
        "metrics_collection_interval": 60
      },
      "disk": {
        "measurement": [
          {"name": "used_percent", "rename": "DiskUtilization", "unit": "Percent"}
        ],
        "metrics_collection_interval": 60,
        "resources": ["/"]
      }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/httpd/access_log",
            "log_group_name": "/aws/ec2/my-app/access",
            "log_stream_name": "{instance_id}"
          },
          {
            "file_path": "/var/log/httpd/error_log",
            "log_group_name": "/aws/ec2/my-app/error",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
EOF

# Start CloudWatch agent
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
    -a fetch-config -m ec2 -s \
    -c file:/opt/aws/amazon-cloudwatch-agent/etc/config.json

echo "Setup complete!" > /var/log/user-data-complete.log
```

3. Click **"Launch instance"**
4. ⏰ **Wait 3-5 minutes** for instance to initialize

#### Step 3.3: Test the Instance

1. Go to **EC2 Console** → **"Instances"**
2. Select your instance → **"Connect"** → **"Session Manager"** → **"Connect"**
3. In the terminal, run:

```bash
# Test Apache
sudo systemctl status httpd

# Test web page
curl http://localhost/

# Test health check
curl http://localhost/health
```

Expected output: You should see your HTML content and "OK" for health check.

#### Step 3.4: Create AMI (Amazon Machine Image)

1. Select your instance → **"Actions"** → **"Image and templates"** → **"Create image"**
2. Configure:
```yaml
Image name: my-app-ami-v1
Image description: Web server with application
No reboot: Leave unchecked
```
3. Click **"Create image"**
4. ⏰ **Wait 5-10 minutes** for AMI creation
5. Go to **"AMIs"** in left sidebar
6. **📝 Note down the AMI ID** (ami-xxxxxxxxxxxxx)

✅ **EC2 Setup Complete!**

---

### ⚖️ PHASE 4: Load Balancer Setup

#### Step 4.1: Create Target Group

1. **EC2 Console** → **"Target Groups"** → **"Create target group"**
2. Configure:

```yaml
Target type: Instances
Target group name: my-app-tg
Protocol: HTTP
Port: 80
VPC: my-app-vpc

Health checks:
  Protocol: HTTP
  Path: /health
  Healthy threshold: 2
  Unhealthy threshold: 3
  Timeout: 5 seconds
  Interval: 30 seconds
```

3. Click **"Next"**
4. **Don't register targets yet** (Auto Scaling will do this)
5. Click **"Create target group"**

#### Step 4.2: Create Application Load Balancer

1. **EC2 Console** → **"Load Balancers"** → **"Create Load Balancer"**
2. Select **"Application Load Balancer"** → **"Create"**
3. Configure:

```yaml
Name: my-app-alb
Scheme: Internet-facing
IP address type: IPv4

Network mapping:
  VPC: my-app-vpc
  Availability Zones:
    ☑️ us-east-1a → my-app-public-subnet-1a
    ☑️ us-east-1b → my-app-public-subnet-1b

Security groups:
  Select: my-app-alb-sg

Listeners:
  Protocol: HTTP
  Port: 80
  Default action: Forward to my-app-tg
```

4. Click **"Create load balancer"**
5. ⏰ **Wait 2-3 minutes** for ALB to become active
6. **📝 Copy the DNS name** (my-app-alb-xxxxxxxxx.region.elb.amazonaws.com)

✅ **Load Balancer Setup Complete!**

---

### 📈 PHASE 5: Auto Scaling Setup

#### Step 5.1: Create Launch Template

1. **EC2 Console** → **"Launch Templates"** → **"Create launch template"**
2. Configure:

```yaml
Launch template name: my-app-launch-template
Template version description: v1 - Initial version

Application and OS Images:
  My AMIs → Select: my-app-ami-v1 (the AMI you created)

Instance type: t2.micro

Key pair: Select your key pair (or proceed without)

Network settings:
  Don't include in launch template (Auto Scaling will handle this)

Security groups: my-app-ec2-sg

Advanced details:
  IAM instance profile: my-app-ec2-role
  Detailed CloudWatch monitoring: Enable
```

3. Click **"Create launch template"**

#### Step 5.2: Create Auto Scaling Group

1. **EC2 Console** → **"Auto Scaling Groups"** → **"Create Auto Scaling group"**
2. **Step 1: Choose launch template**
```yaml
Name: my-app-asg
Launch template: my-app-launch-template
Version: Latest
```
Click **"Next"**

3. **Step 2: Choose instance launch options**
```yaml
VPC: my-app-vpc
Availability Zones and subnets:
  ☑️ my-app-private-subnet-1a
  ☑️ my-app-private-subnet-1b
```
Click **"Next"**

4. **Step 3: Configure advanced options**
```yaml
Load balancing:
  ☑️ Attach to an existing load balancer
  Choose from your load balancer target groups
  Select: my-app-tg

Health checks:
  ☑️ Turn on Elastic Load Balancing health checks
  Health check grace period: 300 seconds

Monitoring:
  ☑️ Enable group metrics collection within CloudWatch
```
Click **"Next"**

5. **Step 4: Configure group size and scaling policies**
```yaml
Group size:
  Desired capacity: 2
  Minimum capacity: 2
  Maximum capacity: 4

Scaling policies:
  Select: Target tracking scaling policy
  
  Policy 1:
    Metric type: Average CPU utilization
    Target value: 70
    
  Policy 2 (Optional):
    Metric type: ALB Request Count Per Target
    Target value: 1000
```
Click **"Next"**

6. **Step 5: Add notifications** (Optional)
   - Skip for now or configure SNS topic
   - Click **"Next"**

7. **Step 6: Add tags**
```yaml
Key: Name
Value: my-app-instance
Tag new instances: Yes
```
Click **"Next"**

8. **Step 7: Review**
   - Review all settings
   - Click **"Create Auto Scaling group"**

⏰ **Wait 3-5 minutes** for instances to launch

✅ **Auto Scaling Setup Complete!**

---

## Testing & Verification

### Test 1: Check Auto Scaling Group

```
EC2 Console → Auto Scaling Groups → my-app-asg

Verify:
✅ Desired: 2, Current: 2
✅ All instances are "InService"
✅ Health status: Healthy
```

### Test 2: Check Load Balancer

```
EC2 Console → Load Balancers → my-app-alb

Verify:
✅ State: Active
✅ Target groups: my-app-tg (2 healthy targets)
```

### Test 3: Access Your Application

1. Copy the Load Balancer DNS name
2. Open in browser: `http://your-alb-dns-name.region.elb.amazonaws.com`
3. You should see your application!
4. Refresh multiple times - you'll see different instance IDs (load balancing works!)

### Test 4: Test Auto Scaling

**Scale Up Test:**
```bash
# Connect to one instance via Session Manager
# Run CPU stress test
sudo yum install -y stress
stress --cpu 2 --timeout 300s

# Watch Auto Scaling add instances
# EC2 Console → Auto Scaling Groups → Activity tab
```

After 2-3 minutes, you should see new instances launching!

---

## Monitoring & Maintenance

### CloudWatch Dashboards

1. **CloudWatch Console** → **"Dashboards"** → **"Create dashboard"**
2. Name: `my-app-dashboard`
3. Add widgets:
   - EC2 CPU Utilization
   - ALB Request Count
   - Target Response Time
   - Auto Scaling Group Metrics

### Set Up Alarms

**High CPU Alarm:**
```yaml
Alarm name: my-app-high-cpu
Metric: EC2 > Per-Instance Metrics > CPUUtilization
Threshold: > 80% for 2 consecutive periods
Action: Send SNS notification
```

**Unhealthy Target Alarm:**
```yaml
Alarm name: my-app-unhealthy-targets
Metric: ALB > UnHealthyHostCount
Threshold: >= 1 for 1 period
Action: Send SNS notification
```

### View Logs

```
CloudWatch Console → Log groups

Check these log groups:
- /aws/ec2/my-app/access (Apache access logs)
- /aws/ec2/my-app/error (Apache error logs)
```

---

## Cost Optimization

### Monthly Cost Estimate

```
┌─────────────────────────────────────────────────────────┐
│ Service              │ Configuration    │ Monthly Cost  │
├─────────────────────────────────────────────────────────┤
│ EC2 (2x t2.micro)    │ 24/7            │ $17.00        │
│ ALB                  │ 1 ALB           │ $16.20        │
│ NAT Gateway (2x)     │ 24/7            │ $64.00        │
│ EBS Storage (16 GB)  │ gp3             │ $1.60         │
│ Data Transfer        │ ~10 GB          │ $0.90         │
│ CloudWatch           │ Basic           │ $3.00         │
├─────────────────────────────────────────────────────────┤
│ TOTAL                │                 │ ~$102.70/month│
└─────────────────────────────────────────────────────────┘

Free Tier Benefits (First 12 months):
- 750 hours/month of t2.micro (covers 1 instance)
- Reduces cost by ~$8.50/month
```

### Cost Saving Tips

1. **Use Spot Instances** (70% cheaper)
   - In Launch Template, add Spot instance request
   - Good for non-critical workloads

2. **Schedule Auto Scaling**
   - Scale down during off-hours
   - Use scheduled actions

3. **Use Single NAT Gateway** (saves $32/month)
   - Less redundancy but cheaper
   - Route both private subnets through one NAT

4. **Right-size Instances**
   - Monitor CPU/Memory usage
   - Downgrade if underutilized

---

## Troubleshooting

### Issue 1: Can't Access Application

**Symptoms:** Browser shows "This site can't be reached"

**Solutions:**
```
1. Check Load Balancer state
   → Must be "Active"

2. Check Target Group health
   → Targets must be "Healthy"
   → If unhealthy, check security groups

3. Verify Security Groups
   → ALB SG: Allow inbound 80 from 0.0.0.0/0
   → EC2 SG: Allow inbound 80 from ALB SG

4. Check Route Tables
   → Public subnets route to Internet Gateway
   → Private subnets route to NAT Gateway
```

### Issue 2: Instances Not Launching

**Symptoms:** Auto Scaling shows "Launching" but instances fail

**Solutions:**
```
1. Check Auto Scaling Activity History
   → Shows error messages

2. Verify AMI exists
   → EC2 → AMIs → Check AMI is available

3. Check IAM Role
   → Role must exist and have correct permissions

4. Verify Subnets
   → Must have available IP addresses
   → Check CIDR blocks
```

### Issue 3: High Costs

**Symptoms:** AWS bill higher than expected

**Solutions:**
```
1. Check NAT Gateway usage
   → Most expensive component
   → Consider single NAT or NAT instances

2. Review Auto Scaling
   → Check max capacity
   → Verify scaling policies aren't too aggressive

3. Check Data Transfer
   → Review CloudWatch metrics
   → Optimize application to reduce transfers

4. Delete unused resources
   → Old AMIs, snapshots, EBS volumes
```

### Issue 4: Application Errors

**Symptoms:** 500 errors or application not working

**Solutions:**
```
1. Check CloudWatch Logs
   → /aws/ec2/my-app/error

2. Connect to instance via Session Manager
   sudo tail -f /var/log/httpd/error_log

3. Verify User Data executed
   sudo cat /var/log/cloud-init-output.log

4. Test locally on instance
   curl http://localhost/
```

---

## Cleanup (To Avoid Charges)

### When You Want to Delete Everything:

**⚠️ Follow this order to avoid errors:**

```
1. Delete Auto Scaling Group
   → EC2 → Auto Scaling Groups → Delete
   → This terminates all instances

2. Delete Load Balancer
   → EC2 → Load Balancers → Delete

3. Delete Target Group
   → EC2 → Target Groups → Delete

4. Delete Launch Template
   → EC2 → Launch Templates → Delete

5. Delete NAT Gateways
   → VPC → NAT Gateways → Delete
   → Wait for deletion to complete

6. Release Elastic IPs
   → VPC → Elastic IPs → Release

7. Delete VPC
   → VPC → Your VPCs → Delete
   → This deletes subnets, route tables, IGW

8. Delete AMI and Snapshots
   → EC2 → AMIs → Deregister
   → EC2 → Snapshots → Delete

9. Delete IAM Role
   → IAM → Roles → Delete

10. Delete CloudWatch Log Groups
    → CloudWatch → Log groups → Delete
```

---

## Next Steps & Enhancements

### 1. Add HTTPS (SSL/TLS)

```
- Request certificate in AWS Certificate Manager
- Add HTTPS listener to ALB
- Redirect HTTP to HTTPS
```

### 2. Add Custom Domain

```
- Register domain in Route 53
- Create A record pointing to ALB
- Update ALB with domain name
```

### 3. Add Database (RDS)

```
- Create RDS instance in private subnets
- Update application to connect to RDS
- Store connection string in Secrets Manager
```

### 4. Add CI/CD Pipeline

```
- Set up CodePipeline
- Connect to GitHub repository
- Automate deployments
```

### 5. Add WAF (Web Application Firewall)

```
- Create WAF Web ACL
- Attach to ALB
- Add rules for common attacks
```

---

## Summary

### What You've Accomplished:

```
✅ Created isolated VPC network
✅ Set up public and private subnets across 2 AZs
✅ Configured NAT Gateways for internet access
✅ Created IAM roles for secure access
✅ Launched and configured EC2 instances
✅ Set up Application Load Balancer
✅ Configured Auto Scaling (2-4 instances)
✅ Enabled CloudWatch monitoring
✅ Deployed your application to AWS!
```

### Your Application Now Has:

```
🚀 High Availability - Multiple AZs
⚡ Auto Scaling - Handles traffic spikes
🔒 Security - Private subnets, security groups
📊 Monitoring - CloudWatch metrics and logs
⚖️ Load Balancing - Even traffic distribution
💰 Cost Optimized - Right-sized resources
```

---

## Additional Resources

### AWS Documentation:
- [VPC User Guide](https://docs.aws.amazon.com/vpc/)
- [EC2 User Guide](https://docs.aws.amazon.com/ec2/)
- [Auto Scaling Guide](https://docs.aws.amazon.com/autoscaling/)
- [ELB User Guide](https://docs.aws.amazon.com/elasticloadbalancing/)

### Your Repository Guides:
- [Step 1: VPC Setup](EC2AutoScale/Step1_VPC_Setup_Guide.md)
- [Step 2: IAM Roles](EC2AutoScale/Step2_IAM_Roles_Guide.md)
- [Step 3: EC2 Setup](EC2AutoScale/Step3_EC2_Instance_Setup_Guide.md)

---

## Support

If you encounter issues:
1. Check the Troubleshooting section above
2. Review CloudWatch logs
3. Check AWS Service Health Dashboard
4. Consult AWS Support (if you have a support plan)

---

**🎉 Congratulations! Your application is now running on AWS EC2 with enterprise-grade infrastructure!**

---

*Last Updated: 2026-04-24*
*Version: 1.0*