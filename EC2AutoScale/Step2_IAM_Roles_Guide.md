# Step 2: IAM Roles Setup for Auto-Scaling Application

## 🎯 What We're Creating

IAM (Identity and Access Management) roles that allow your EC2 instances to securely access AWS services without storing credentials.

## 📋 What is IAM?

**IAM** = Identity and Access Management - Controls who can access what in AWS

**Think of it like:** Security badges in an office building. Different badges give different levels of access.

---

## 🔐 Why Do We Need IAM Roles?

**Without IAM Role:**
```
❌ Store AWS credentials in your application code
❌ Hard to rotate credentials
❌ Security risk if code is exposed
❌ Manual credential management
```

**With IAM Role:**
```
✅ No credentials in code
✅ Automatic credential rotation
✅ Secure by default
✅ Easy permission management
```

---

## 🏗️ IAM Roles We'll Create

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  1. EC2 Instance Role                                       │
│     - Allows EC2 to access S3 (for your HTML files)        │
│     - Allows CloudWatch logging                            │
│     - Allows Systems Manager access                        │
│                                                             │
│  2. Auto Scaling Service Role (Optional)                    │
│     - Allows Auto Scaling to manage EC2 instances          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Step-by-Step IAM Setup

### Step 2.1: Create IAM Role for EC2 Instances

**What:** This role allows your EC2 instances to access AWS services

**AWS Console Steps:**

1. Go to **IAM Dashboard**
2. Click **"Roles"** in left sidebar
3. Click **"Create role"**

#### Step 2.1.1: Select Trusted Entity

```
Trusted Entity Type:
┌─────────────────────────────────────────────────────────┐
│ Select: AWS service                                     │
│ Use case: EC2                                           │
│ Click: Next                                             │
└─────────────────────────────────────────────────────────┘
```

**What this means:** Only EC2 instances can use this role

#### Step 2.1.2: Add Permissions

Select these AWS managed policies:

```
Permissions to Add:
┌─────────────────────────────────────────────────────────┐
│ ☑ AmazonS3ReadOnlyAccess                               │
│   - Allows reading files from S3                       │
│   - Needed to download your HTML files                 │
│                                                         │
│ ☑ CloudWatchAgentServerPolicy                          │
│   - Allows sending logs to CloudWatch                  │
│   - Needed for monitoring                              │
│                                                         │
│ ☑ AmazonSSMManagedInstanceCore                         │
│   - Allows Systems Manager access                      │
│   - Needed for remote management                       │
│                                                         │
│ Click: Next                                             │
└─────────────────────────────────────────────────────────┘
```

#### Step 2.1.3: Name and Create Role

```
Role Details:
┌─────────────────────────────────────────────────────────┐
│ Role name:          my-app-ec2-role                     │
│ Description:        Role for EC2 instances to access    │
│                     S3 and CloudWatch                   │
│ Tags:               Name = my-app-ec2-role              │
│                     Environment = Production            │
│                                                         │
│ Click: Create role                                      │
└─────────────────────────────────────────────────────────┘
```

---

### Step 2.2: Create Custom Policy for S3 Access (Optional - More Secure)

**Why:** Instead of full S3 read access, limit to only your application bucket

**AWS Console Steps:**

1. Go to **IAM Dashboard** → **Policies**
2. Click **"Create policy"**
3. Click **"JSON"** tab
4. Paste this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListBucket",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-app-bucket"
      ]
    },
    {
      "Sid": "AllowGetObject",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::my-app-bucket/*"
      ]
    }
  ]
}
```

**Replace:** `my-app-bucket` with your actual S3 bucket name

5. Click **"Next: Tags"**
6. Click **"Next: Review"**
7. Fill in:

```
Policy Details:
┌─────────────────────────────────────────────────────────┐
│ Name:               my-app-s3-policy                    │
│ Description:        Allow read access to app bucket     │
│ Click: Create policy                                    │
└─────────────────────────────────────────────────────────┘
```

8. **Attach to Role:**
   - Go back to **Roles**
   - Click on **my-app-ec2-role**
   - Click **"Add permissions"** → **"Attach policies"**
   - Search for **my-app-s3-policy**
   - Select it and click **"Add permissions"**

---

## 🔍 Understanding IAM Policies

### What Each Policy Does

#### 1. AmazonS3ReadOnlyAccess

```
What it allows:
┌─────────────────────────────────────────────────────────┐
│ ✅ List all S3 buckets                                  │
│ ✅ Read objects from any S3 bucket                      │
│ ✅ Get object metadata                                  │
│ ❌ Cannot write/delete objects                          │
│ ❌ Cannot create/delete buckets                         │
└─────────────────────────────────────────────────────────┘

Use Case:
- Download your index.html from S3
- Download images, CSS, JavaScript files
- Read configuration files
```

#### 2. CloudWatchAgentServerPolicy

```
What it allows:
┌─────────────────────────────────────────────────────────┐
│ ✅ Send logs to CloudWatch Logs                         │
│ ✅ Send metrics to CloudWatch                           │
│ ✅ Read CloudWatch configuration                        │
│ ❌ Cannot delete logs                                   │
└─────────────────────────────────────────────────────────┘

Use Case:
- Monitor application logs
- Track CPU, memory, disk usage
- Set up alarms for errors
```

#### 3. AmazonSSMManagedInstanceCore

```
What it allows:
┌─────────────────────────────────────────────────────────┐
│ ✅ Connect via Systems Manager Session Manager          │
│ ✅ Run commands remotely                                │
│ ✅ Patch management                                     │
│ ❌ No SSH key needed                                    │
└─────────────────────────────────────────────────────────┘

Use Case:
- Access EC2 without SSH keys
- Run maintenance commands
- Automated patching
```

---

## 🧪 Testing IAM Role

### Test 1: Verify Role Exists

**AWS Console:**
1. Go to **IAM** → **Roles**
2. Search for **my-app-ec2-role**
3. Click on it
4. Verify these tabs:
   - **Permissions** - Should show 3 policies attached
   - **Trust relationships** - Should show EC2 service

### Test 2: Check Trust Relationship

Click on **Trust relationships** tab, you should see:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**What this means:** Only EC2 service can assume (use) this role

---

## 📊 IAM Role Summary

```
Role: my-app-ec2-role
┌─────────────────────────────────────────────────────────┐
│                                                         │
│ Trusted Entity:                                         │
│   └─ EC2 Service                                        │
│                                                         │
│ Permissions:                                            │
│   ├─ Read from S3 (your HTML files)                    │
│   ├─ Send logs to CloudWatch                           │
│   └─ Systems Manager access                            │
│                                                         │
│ Will be attached to:                                    │
│   └─ EC2 instances in Auto Scaling Group               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 🔒 Security Best Practices

### 1. Principle of Least Privilege

```
❌ BAD: Give full admin access
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}

✅ GOOD: Give only needed permissions
{
  "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": ["arn:aws:s3:::my-app-bucket/*"]
}
```

### 2. Use Managed Policies When Possible

```
✅ AWS Managed Policies:
   - Maintained by AWS
   - Updated automatically
   - Best practices built-in

✅ Custom Policies:
   - When you need specific permissions
   - More granular control
   - Document why you created it
```

### 3. Regular Audits

```
Monthly Checklist:
┌─────────────────────────────────────────────────────────┐
│ ☐ Review attached policies                             │
│ ☐ Remove unused permissions                            │
│ ☐ Check for overly permissive policies                 │
│ ☐ Verify trust relationships                           │
│ ☐ Review CloudTrail logs for unusual activity          │
└─────────────────────────────────────────────────────────┘
```

---

## 🎯 Real-World Example

### Scenario: Your HTML Application

```
Your Application Needs:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│ 1. Download index.html from S3                         │
│    └─ Permission: s3:GetObject                         │
│                                                         │
│ 2. Download images/CSS/JS from S3                      │
│    └─ Permission: s3:GetObject                         │
│                                                         │
│ 3. Send application logs to CloudWatch                 │
│    └─ Permission: logs:PutLogEvents                    │
│                                                         │
│ 4. Send metrics (CPU, memory) to CloudWatch            │
│    └─ Permission: cloudwatch:PutMetricData             │
│                                                         │
│ 5. Allow remote access for troubleshooting             │
│    └─ Permission: ssm:StartSession                     │
│                                                         │
└─────────────────────────────────────────────────────────┘

IAM Role Provides All These Permissions! ✅
```

---

## ✅ Verification Checklist

```
IAM Setup Checklist:
┌─────────────────────────────────────────────────────────┐
│ ☐ IAM role created (my-app-ec2-role)                   │
│ ☐ Trust relationship configured (EC2 service)          │
│ ☐ S3 read permissions attached                         │
│ ☐ CloudWatch permissions attached                      │
│ ☐ Systems Manager permissions attached                 │
│ ☐ Role tested and verified                             │
└─────────────────────────────────────────────────────────┘
```

---

## 💰 Cost

```
IAM Costs:
┌─────────────────────────────────────────────────────────┐
│ IAM Roles:              FREE                            │
│ IAM Policies:           FREE                            │
│ IAM Users:              FREE                            │
│                                                         │
│ Total IAM Cost:         $0/month                        │
└─────────────────────────────────────────────────────────┘

Note: You only pay for the AWS services the role accesses
(S3 storage, CloudWatch logs, etc.)
```

---

## 🚨 Common Mistakes to Avoid

### Mistake 1: Using Access Keys Instead of Roles

```
❌ DON'T DO THIS:
# Hardcoded credentials in code
AWS_ACCESS_KEY_ID = "AKIAIOSFODNN7EXAMPLE"
AWS_SECRET_ACCESS_KEY = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"

✅ DO THIS:
# Use IAM role - no credentials needed!
# EC2 automatically gets temporary credentials
```

### Mistake 2: Overly Permissive Policies

```
❌ DON'T DO THIS:
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
# Gives access to ALL S3 buckets!

✅ DO THIS:
{
  "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": ["arn:aws:s3:::my-app-bucket/*"]
}
# Only read access to your specific bucket
```

### Mistake 3: Not Using Instance Profile

```
❌ WRONG: Attach role directly to EC2
✅ CORRECT: Create Instance Profile with role

AWS automatically creates Instance Profile when you:
- Create role via console
- Select EC2 as trusted entity
```

---

## 💡 Key Takeaways

1. **IAM Roles** = Secure way to give permissions without credentials
2. **Instance Profile** = Wrapper that attaches role to EC2
3. **Managed Policies** = Pre-built permissions by AWS
4. **Custom Policies** = Your own specific permissions
5. **Least Privilege** = Give only needed permissions
6. **No Cost** = IAM is completely free

---

## 📚 What's Next?

Now that IAM is configured, your EC2 instances will be able to:
- ✅ Download your HTML files from S3
- ✅ Send logs to CloudWatch
- ✅ Be managed via Systems Manager

**Next Step:** Step 3 - EC2 Instance Setup

---

## 🔗 Quick Reference

```
Role Name:     my-app-ec2-role
Trusted By:    EC2 Service
Permissions:   
  - S3 Read Access
  - CloudWatch Logs
  - Systems Manager

Usage:
  - Attach to Launch Template
  - Auto Scaling will use it for all instances
```

---

**Previous:** [Step 1 - VPC Setup](Step1_VPC_Setup_Guide.md)  
**Next:** Step 3 - EC2 Instance Setup