# Step 3: EC2 Instance Setup for Your HTML Application

## 🎯 What We're Creating

A properly configured EC2 instance that will serve your index.html file and be used as a template for auto-scaling.

## 📋 What is EC2?

**EC2 (Elastic Compute Cloud)** = Virtual servers in the cloud

**Think of it like:** Renting a computer in AWS's data center that you can access remotely

---

## 🏗️ Our Setup Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  Step 1: Launch a single EC2 instance                      │
│  Step 2: Install web server (Apache/Nginx)                 │
│  Step 3: Deploy your index.html                            │
│  Step 4: Test it works                                     │
│  Step 5: Create AMI (image) from this instance             │
│  Step 6: Use AMI in Launch Template for Auto Scaling       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Step-by-Step EC2 Setup

### Step 3.1: Launch EC2 Instance

**AWS Console Steps:**

1. Go to **EC2 Dashboard**
2. Click **"Launch Instance"**

#### Basic Configuration

```
Instance Configuration:
┌─────────────────────────────────────────────────────────┐
│ Name:                  my-app-web-server                │
│ Tags:                  Name = my-app-web-server         │
│                        Environment = Production         │
│                        Purpose = Template               │
└─────────────────────────────────────────────────────────┘
```

#### Choose AMI (Amazon Machine Image)

```
AMI Selection:
┌─────────────────────────────────────────────────────────┐
│ Select: Amazon Linux 2023 AMI                           │
│ Architecture: 64-bit (x86)                              │
│ Why: Free tier eligible, optimized for AWS             │
└─────────────────────────────────────────────────────────┘
```

#### Choose Instance Type

```
Instance Type:
┌─────────────────────────────────────────────────────────┐
│ Select: t2.micro (Free tier eligible)                  │
│ vCPUs: 1                                                │
│ Memory: 1 GB                                            │
│ Network: Low to Moderate                                │
│                                                         │
│ For Production: Consider t3.small or larger            │
└─────────────────────────────────────────────────────────┘
```

#### Key Pair

```
Key Pair Configuration:
┌─────────────────────────────────────────────────────────┐
│ Option 1: Create new key pair                           │
│   - Name: my-app-key                                    │
│   - Type: RSA                                           │
│   - Format: .pem (for Mac/Linux) or .ppk (for Windows) │
│   - Download and save securely!                         │
│                                                         │
│ Option 2: Use existing key pair                         │
│   - Select from dropdown                                │
│                                                         │
│ Option 3: Proceed without key pair                      │
│   - Use Systems Manager Session Manager instead        │
│   - More secure (no key management)                     │
└─────────────────────────────────────────────────────────┘
```

#### Network Settings

```
Network Configuration:
┌─────────────────────────────────────────────────────────┐
│ VPC:                   my-app-vpc                       │
│ Subnet:                my-app-private-subnet-1a         │
│ Auto-assign public IP: Disable                          │
│ Security Group:        my-app-ec2-sg (from Step 1)     │
└─────────────────────────────────────────────────────────┘

Why private subnet?
- More secure (not directly accessible from internet)
- Access through Load Balancer only
- Can still access internet via NAT Gateway
```

#### Configure Storage

```
Storage Configuration:
┌─────────────────────────────────────────────────────────┐
│ Volume Type:           gp3 (General Purpose SSD)        │
│ Size:                  8 GB (default, sufficient)       │
│ Delete on termination: Yes                              │
│ Encrypted:             Yes (recommended)                │
└─────────────────────────────────────────────────────────┘
```

#### Advanced Details

```
Advanced Configuration:
┌─────────────────────────────────────────────────────────┐
│ IAM Instance Profile:  my-app-ec2-role (from Step 2)   │
│ Monitoring:            Enable detailed monitoring       │
│ User data:             (See script below)               │
└─────────────────────────────────────────────────────────┘
```

---

### Step 3.2: User Data Script

**What is User Data?** A script that runs automatically when the instance starts

**Copy and paste this into User Data field:**

```bash
#!/bin/bash
# Update system
yum update -y

# Install Apache web server
yum install -y httpd

# Start Apache
systemctl start httpd
systemctl enable httpd

# Create a simple HTML page
cat > /var/www/html/index.html << 'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Auto-Scaling Application</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        .container {
            text-align: center;
            padding: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            backdrop-filter: blur(10px);
        }
        h1 {
            font-size: 3em;
            margin-bottom: 20px;
        }
        .info {
            font-size: 1.2em;
            margin: 10px 0;
        }
        .server-id {
            background: rgba(255, 255, 255, 0.2);
            padding: 10px 20px;
            border-radius: 10px;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 Welcome to My Application!</h1>
        <p class="info">This application is running on AWS with Auto Scaling</p>
        <div class="server-id">
            <strong>Server ID:</strong> 
            <span id="instance-id">Loading...</span>
        </div>
        <p class="info">✅ High Availability</p>
        <p class="info">✅ Auto Scaling</p>
        <p class="info">✅ Load Balanced</p>
    </div>
    
    <script>
        // Get instance metadata
        fetch('http://169.254.169.254/latest/meta-data/instance-id')
            .then(response => response.text())
            .then(data => {
                document.getElementById('instance-id').textContent = data;
            })
            .catch(error => {
                document.getElementById('instance-id').textContent = 'Unknown';
            });
    </script>
</body>
</html>
EOF

# Set proper permissions
chown -R apache:apache /var/www/html
chmod -R 755 /var/www/html

# Install CloudWatch agent (for monitoring)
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
          {
            "name": "mem_used_percent",
            "rename": "MemoryUtilization",
            "unit": "Percent"
          }
        ],
        "metrics_collection_interval": 60
      },
      "disk": {
        "measurement": [
          {
            "name": "used_percent",
            "rename": "DiskUtilization",
            "unit": "Percent"
          }
        ],
        "metrics_collection_interval": 60,
        "resources": [
          "/"
        ]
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
    -a fetch-config \
    -m ec2 \
    -s \
    -c file:/opt/aws/amazon-cloudwatch-agent/etc/config.json

# Create a health check endpoint
cat > /var/www/html/health << 'EOF'
OK
EOF

echo "Setup complete!" > /var/log/user-data-complete.log
```

**What this script does:**
1. ✅ Updates the system
2. ✅ Installs Apache web server
3. ✅ Creates your HTML page
4. ✅ Installs CloudWatch agent for monitoring
5. ✅ Creates health check endpoint
6. ✅ Starts everything automatically

---

### Step 3.3: Launch and Verify

1. **Review all settings**
2. Click **"Launch instance"**
3. Wait 2-3 minutes for instance to start

#### Verify Instance is Running

```
Check Instance Status:
┌─────────────────────────────────────────────────────────┐
│ Go to: EC2 Dashboard → Instances                       │
│                                                         │
│ Your instance should show:                             │
│ ✅ Instance State: Running                             │
│ ✅ Status Check: 2/2 checks passed                     │
│ ✅ Instance ID: i-0123456789abcdef                     │
└─────────────────────────────────────────────────────────┘
```

---

### Step 3.4: Test Your Application

Since your instance is in a private subnet, you need to test it from within the VPC.

#### Option 1: Use Systems Manager Session Manager

1. Go to **EC2 Dashboard** → **Instances**
2. Select your instance
3. Click **"Connect"**
4. Choose **"Session Manager"** tab
5. Click **"Connect"**

You'll get a terminal. Test with:

```bash
# Test if Apache is running
sudo systemctl status httpd

# Test if your HTML page exists
curl http://localhost/

# Test health check endpoint
curl http://localhost/health

# Check CloudWatch agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
    -a query -m ec2 -c default -s
```

**Expected Output:**
```
✅ Apache is active and running
✅ HTML page displays correctly
✅ Health check returns "OK"
✅ CloudWatch agent is running
```

#### Option 2: Create a Temporary Bastion Host (Optional)

If you need SSH access:

1. Launch a small EC2 instance in **public subnet**
2. SSH into bastion host
3. From bastion, SSH into your private instance
4. Test the application

---

## 🎨 Customizing Your HTML Page

### Replace with Your Own HTML

If you have your own index.html file:

**Method 1: Upload to S3 and Download**

```bash
# In User Data script, add:
aws s3 cp s3://my-bucket/index.html /var/www/html/index.html
```

**Method 2: Use Systems Manager to Upload**

1. Connect via Session Manager
2. Use nano or vi to edit:
```bash
sudo nano /var/www/html/index.html
```
3. Paste your HTML
4. Save and exit

**Method 3: Use SCP (if using bastion)**

```bash
# From your computer
scp -i my-key.pem index.html ec2-user@bastion-ip:/tmp/
# From bastion
scp /tmp/index.html ec2-user@private-instance-ip:/tmp/
# On private instance
sudo mv /tmp/index.html /var/www/html/
```

---

## 📊 Understanding the Components

### Apache Web Server

```
What is Apache?
┌─────────────────────────────────────────────────────────┐
│ - Open-source web server                               │
│ - Serves HTML, CSS, JavaScript files                   │
│ - Handles HTTP requests                                │
│ - Default port: 80 (HTTP), 443 (HTTPS)                 │
│                                                         │
│ Key Files:                                             │
│ - Config: /etc/httpd/conf/httpd.conf                   │
│ - Web files: /var/www/html/                            │
│ - Logs: /var/log/httpd/                                │
└─────────────────────────────────────────────────────────┘
```

### CloudWatch Agent

```
What does it do?
┌─────────────────────────────────────────────────────────┐
│ Collects and sends to CloudWatch:                      │
│ ✅ Memory usage                                         │
│ ✅ Disk usage                                           │
│ ✅ Application logs                                     │
│ ✅ Custom metrics                                       │
│                                                         │
│ Benefits:                                              │
│ - Monitor application health                           │
│ - Set up alarms                                        │
│ - Troubleshoot issues                                  │
│ - Auto Scaling decisions                               │
└─────────────────────────────────────────────────────────┘
```

### Health Check Endpoint

```
Why /health endpoint?
┌─────────────────────────────────────────────────────────┐
│ Load Balancer checks: http://instance/health           │
│                                                         │
│ If returns "OK" (200 status):                          │
│ ✅ Instance is healthy                                  │
│ ✅ Receives traffic                                     │
│                                                         │
│ If fails or times out:                                 │
│ ❌ Instance is unhealthy                                │
│ ❌ No traffic sent                                      │
│ ❌ Auto Scaling replaces it                             │
└─────────────────────────────────────────────────────────┘
```

---

## 🔍 Troubleshooting Common Issues

### Issue 1: Apache Not Starting

```
Symptoms:
- Can't access web page
- systemctl status httpd shows "failed"

Solution:
# Check error logs
sudo tail -f /var/log/httpd/error_log

# Check if port 80 is in use
sudo netstat -tulpn | grep :80

# Restart Apache
sudo systemctl restart httpd

# Check syntax
sudo httpd -t
```

### Issue 2: Can't Access Instance

```
Symptoms:
- Session Manager won't connect
- SSH times out

Solution:
# Verify IAM role attached
aws ec2 describe-instances --instance-ids i-xxxxx

# Check security group
# Ensure my-app-ec2-sg allows traffic from ALB

# Verify SSM agent running
sudo systemctl status amazon-ssm-agent
```

### Issue 3: User Data Didn't Run

```
Symptoms:
- Apache not installed
- HTML page missing

Solution:
# Check user data logs
sudo cat /var/log/cloud-init-output.log

# Check if script completed
sudo cat /var/log/user-data-complete.log

# Manually run commands from user data script
```

---

## 📸 Create AMI (Amazon Machine Image)

**What is AMI?** A snapshot of your configured instance that can be used to launch identical instances

**Why create AMI?** Auto Scaling will use this to launch new instances

### Steps to Create AMI:

1. Go to **EC2 Dashboard** → **Instances**
2. Select your instance
3. Click **"Actions"** → **"Image and templates"** → **"Create image"**

```
AMI Configuration:
┌─────────────────────────────────────────────────────────┐
│ Image name:            my-app-ami-v1                    │
│ Image description:     Web server with Apache and app   │
│ No reboot:             ☐ (leave unchecked)              │
│ Tags:                  Name = my-app-ami-v1             │
│                        Version = 1.0                    │
│                        Date = 2026-03-18                │
│                                                         │
│ Click: Create image                                     │
└─────────────────────────────────────────────────────────┘
```

4. Wait 5-10 minutes for AMI creation
5. Go to **AMIs** in left sidebar
6. Verify your AMI status is **"Available"**

**Important:** Note down the AMI ID (ami-xxxxxxxxxxxxx) - you'll need it for the Launch Template!

---

## ✅ Verification Checklist

```
EC2 Setup Checklist:
┌─────────────────────────────────────────────────────────┐
│ ☐ EC2 instance launched in private subnet              │
│ ☐ IAM role attached (my-app-ec2-role)                  │
│ ☐ Security group attached (my-app-ec2-sg)              │
│ ☐ User data script executed successfully               │
│ ☐ Apache web server running                            │
│ ☐ HTML page accessible (curl http://localhost/)        │
│ ☐ Health check endpoint working (/health)              │
│ ☐ CloudWatch agent running                             │
│ ☐ AMI created from instance                            │
│ ☐ AMI ID noted for next step                           │
└─────────────────────────────────────────────────────────┘
```

---

## 💰 Cost Breakdown

```
EC2 Costs (per instance):
┌─────────────────────────────────────────────────────────┐
│ Instance Type │ Cost/Hour │ Cost/Month (24/7)          │
├─────────────────────────────────────────────────────────┤
│ t2.micro      │ $0.0116   │ ~$8.50 (Free tier: FREE)   │
│ t3.micro      │ $0.0104   │ ~$7.60                     │
│ t3.small      │ $0.0208   │ ~$15.20                    │
│ t3.medium     │ $0.0416   │ ~$30.40                    │
└─────────────────────────────────────────────────────────┘

Additional Costs:
- EBS Storage (8 GB): ~$0.80/month
- Data Transfer: Varies
- CloudWatch Logs: ~$0.50/GB ingested

Note: With Auto Scaling, you'll have multiple instances
```

---

## 💡 Key Takeaways

1. **User Data** = Automates instance setup
2. **Private Subnet** = More secure, access via Load Balancer
3. **IAM Role** = Secure access to AWS services
4. **Health Check** = Load Balancer knows if instance is working
5. **AMI** = Template for launching identical instances
6. **CloudWatch Agent** = Monitoring and logging

---

## 🎯 What's Next?

Your EC2 instance is now:
- ✅ Configured and running
- ✅ Serving your HTML application
- ✅ Monitored by CloudWatch
- ✅ Captured as an AMI

**Next Step:** Step 4 - Create Launch Template (using your AMI)

---

**Previous:** [Step 2 - IAM Roles Setup](Step2_IAM_Roles_Guide.md)  
**Next:** Step 4 - Launch Template Creation