# AWS DevOps Engineer Interview Preparation Guide
## For 3.5+ Years Experience

---

## 🎯 QUICK START - Top 20 Questions You'll Face

### **SECTION 1: CI/CD Pipeline (Most Asked)**

#### **Q1: "Walk me through your CI/CD pipeline implementation"**

**Answer Template:**
```
"In my current role, I implemented a complete CI/CD pipeline:
- Source: GitHub with webhook triggers
- Build: Jenkins/CodeBuild - runs unit tests, security scans (SonarQube), builds Docker images
- Artifact Storage: ECR for Docker images, S3 for build artifacts
- Deploy: 
  * Dev: Automatic deployment after successful build
  * Staging: Manual approval required
  * Production: Blue-Green deployment using CodeDeploy/ECS
- Monitoring: CloudWatch alarms, SNS notifications for failures
- Rollback: Automated rollback on health check failures

Result: Reduced deployment time from 2 hours to 15 minutes, 
increased deployment frequency from weekly to daily"
```

#### **Q2: "How do you handle rollbacks in production?"**

```
"I use multiple strategies:
1. Blue-Green Deployment: Keep old version running, switch traffic back if issues
2. Version tagging: All Docker images tagged with git commit SHA
3. CloudFormation/Terraform: Keep previous state files for quick revert
4. Database migrations: Always backward compatible, use feature flags
5. Automated health checks: Auto-rollback if metrics degrade

Example: Last month, detected 5xx errors spike within 2 minutes, 
automated rollback completed in 30 seconds"
```

---

### **SECTION 2: AWS Architecture (Critical)**

#### **Q3: "Design a highly available 3-tier application on AWS"**

**Draw this diagram and explain:**
```
Internet → Route 53 (DNS)
         ↓
    CloudFront (CDN) → S3 (static content)
         ↓
    ALB (Multi-AZ)
         ↓
    Auto Scaling Group (EC2 in private subnets across 3 AZs)
         ↓
    RDS Multi-AZ (Primary + Standby) + Read Replicas
         ↓
    ElastiCache (Redis cluster mode)

Key points to mention:
- VPC with public/private subnets across 3 AZs
- NAT Gateway in each AZ for outbound traffic
- Security Groups: ALB → App → DB (least privilege)
- CloudWatch monitoring + SNS alerts
- Backup: RDS automated backups, S3 versioning
- Cost: ~$500-800/month for small-medium app
```

#### **Q4: "How do you handle secrets management?"**

```
"Multi-layered approach:
1. AWS Secrets Manager: Database credentials with auto-rotation
2. Parameter Store: Application configs (encrypted with KMS)
3. IAM Roles: EC2/ECS tasks use roles, never access keys
4. Environment-specific: Dev/staging/prod separate secrets
5. Audit: CloudTrail logs all secret access
6. CI/CD: Inject secrets at runtime, never in code/images

Example: Rotated RDS password automatically every 30 days, 
zero downtime using Secrets Manager Lambda rotation"
```

---

### **SECTION 3: Troubleshooting (Always Asked)**

#### **Q5: "Application is slow in production. How do you troubleshoot?"**

**Step-by-step approach:**
```
1. Check CloudWatch Metrics (last 1 hour):
   - EC2: CPU >80%? Memory? Network?
   - RDS: CPU, connections, read/write latency
   - ALB: Target response time, 5xx errors

2. Check Application Logs (CloudWatch Logs):
   - Filter for ERROR, WARN
   - Look for slow queries, timeouts

3. Check Infrastructure:
   - Auto Scaling: Are instances launching?
   - Security Groups: Any recent changes?
   - RDS: Connection pool exhausted?

4. Check Recent Changes:
   - Recent deployments? (check CodePipeline)
   - Infrastructure changes? (CloudFormation events)

5. Quick Fixes:
   - Scale out EC2 instances manually
   - Add RDS read replica if read-heavy
   - Enable CloudFront caching
   - Check for DDoS (AWS Shield, WAF logs)

Real example: Found N+1 query issue causing 200+ DB calls per request,
added caching layer, reduced response time from 3s to 300ms"
```

#### **Q6: "Production database is down. What do you do?"**

```
"Immediate actions (first 5 minutes):
1. Check RDS console: Status, events, failover in progress?
2. If Multi-AZ: Automatic failover should happen (1-2 min)
3. Check CloudWatch: CPU, storage, connections
4. Check Security Groups: Any changes blocking access?
5. Notify team via Slack/PagerDuty

Investigation:
- CloudTrail: Who made recent changes?
- RDS logs: Error logs, slow query logs
- Check disk space: Storage full?
- Check connections: Max connections reached?

Prevention implemented:
- Enhanced monitoring enabled
- CloudWatch alarms for storage <20%
- Connection pooling in application
- Regular RDS maintenance windows
- Automated backups + point-in-time recovery tested monthly"
```

---

### **SECTION 4: Infrastructure as Code**

#### **Q7: "Terraform vs CloudFormation - which do you prefer and why?"**

```
"I've used both extensively:

CloudFormation:
✅ Native AWS, no state management needed
✅ Drift detection built-in
✅ StackSets for multi-account
❌ AWS-only, verbose YAML

Terraform:
✅ Multi-cloud (AWS, Azure, GCP)
✅ Cleaner syntax, modules reusable
✅ Large community, many providers
❌ State file management critical
❌ State locking needed (S3 + DynamoDB)

My choice: Terraform for new projects (flexibility), 
CloudFormation for AWS-only shops.

Current setup: Terraform with:
- Remote state in S3
- State locking with DynamoDB
- Separate workspaces for dev/staging/prod
- Modules for VPC, ECS, RDS (DRY principle)"
```

#### **Q8: "Show me a Terraform/CloudFormation example you're proud of"**

```hcl
"Created reusable Terraform module for ECS Fargate service:

module "api_service" {
  source = "./modules/ecs-service"
  
  name          = "user-api"
  cluster_id    = aws_ecs_cluster.main.id
  image         = "123456.dkr.ecr.us-east-1.amazonaws.com/api:v1.2.3"
  cpu           = 512
  memory        = 1024
  desired_count = 3
  
  environment = {
    ENV = "production"
    DB_HOST = aws_rds_cluster.main.endpoint
  }
  
  secrets = {
    DB_PASSWORD = aws_secretsmanager_secret.db_password.arn
  }
  
  health_check_path = "/health"
  auto_scaling = {
    min = 2
    max = 10
    cpu_threshold = 70
  }
}

Benefits:
- Used across 8 microservices
- Reduced code duplication by 80%
- Consistent configuration
- Easy to update all services"
```

---

### **SECTION 5: Docker & Kubernetes**

#### **Q9: "Explain your Docker image optimization strategy"**

```dockerfile
"Multi-stage builds for smaller images:

# Bad: 1.2GB image
FROM node:16
COPY . .
RUN npm install
CMD ["node", "app.js"]

# Good: 150MB image
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:16-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
USER node
CMD ["node", "app.js"]

Additional optimizations:
- .dockerignore file (exclude node_modules, .git)
- Layer caching: COPY package.json before COPY . .
- Security: Run as non-root user
- Scanning: Trivy/Snyk in CI pipeline
- Tagging: git commit SHA + semantic version

Result: Reduced image size by 85%, faster deployments"
```

#### **Q10: "ECS vs EKS - when to use which?"**

```
"ECS (Elastic Container Service):
✅ Simpler, less overhead
✅ Tight AWS integration
✅ Fargate = serverless containers
✅ Lower learning curve
Use when: AWS-only, smaller team, want simplicity

EKS (Elastic Kubernetes Service):
✅ Industry standard (Kubernetes)
✅ Multi-cloud portability
✅ Rich ecosystem (Helm, operators)
✅ Advanced features (StatefulSets, DaemonSets)
Use when: Need Kubernetes features, multi-cloud, large scale

My experience:
- Migrated 15 services from EC2 to ECS Fargate
- Saved 40% on compute costs
- Reduced deployment complexity
- Currently managing 50+ ECS services across 3 environments"
```

---

### **SECTION 6: Monitoring & Logging**

#### **Q11: "How do you implement centralized logging?"**

```
"Current setup:

Application → CloudWatch Logs → Lambda → Elasticsearch → Kibana

Architecture:
1. All apps send logs to CloudWatch Logs (structured JSON)
2. Log groups per service: /ecs/user-api, /ecs/payment-api
3. CloudWatch Logs subscription filter → Lambda
4. Lambda processes and sends to Elasticsearch
5. Kibana dashboards for visualization

Log format (JSON):
{
  "timestamp": "2024-02-24T10:30:00Z",
  "level": "ERROR",
  "service": "user-api",
  "trace_id": "abc123",
  "message": "Database connection failed",
  "user_id": "12345"
}

Benefits:
- Centralized search across all services
- Correlation using trace_id
- Retention: 7 days in CloudWatch, 30 days in ES
- Alerts: CloudWatch Alarms on ERROR count
- Cost: ~$200/month for 100GB logs"
```

#### **Q12: "What metrics do you monitor and alert on?"**

```
"Four Golden Signals approach:

1. Latency:
   - ALB target response time >500ms
   - RDS query latency >100ms
   - API p95, p99 response times

2. Traffic:
   - Requests per second
   - Active connections
   - Network throughput

3. Errors:
   - 5xx error rate >1%
   - 4xx error rate (sudden spike)
   - Application exceptions

4. Saturation:
   - CPU >80% for 5 minutes
   - Memory >85%
   - Disk space <20%
   - RDS connections >80% of max

Alert Levels:
- P1 (Critical): Page on-call immediately
  Example: API down, 5xx >5%, database unreachable
- P2 (High): Slack alert, investigate within 1 hour
  Example: High latency, disk space <30%
- P3 (Medium): Email, investigate next business day
  Example: Deployment failed in dev

Tools: CloudWatch + PagerDuty + Slack integration"
```

---

### **SECTION 7: Security**

#### **Q13: "How do you implement security in DevOps (DevSecOps)?"**

```
"Security at every stage:

1. Code Stage:
   - Git secrets scanning (pre-commit hooks)
   - SonarQube for code quality + security
   - Dependency scanning (npm audit, Snyk)

2. Build Stage:
   - Docker image scanning (Trivy, Clair)
   - SAST (Static Application Security Testing)
   - License compliance checks

3. Deploy Stage:
   - IAM roles with least privilege
   - Security Groups: Only required ports
   - Secrets from Secrets Manager (never hardcoded)
   - HTTPS only (ACM certificates)

4. Runtime:
   - AWS GuardDuty: Threat detection
   - AWS Config: Compliance rules
   - VPC Flow Logs: Network monitoring
   - WAF: SQL injection, XSS protection

5. Regular Audits:
   - Monthly IAM access review
   - Quarterly penetration testing
   - AWS Trusted Advisor checks
   - Patch management (Systems Manager)

Example: Blocked deployment with HIGH severity CVE,
fixed within 2 hours, automated scanning prevented production issue"
```

---

### **SECTION 8: Cost Optimization**

#### **Q14: "How have you reduced AWS costs?"**

```
"Implemented multiple strategies:

1. Right-sizing (saved 30%):
   - Used AWS Compute Optimizer
   - Downsized over-provisioned EC2 instances
   - Example: t3.large → t3.medium (50% cost reduction)

2. Reserved Instances (saved 40%):
   - Purchased 1-year RIs for stable workloads
   - Savings Plans for compute flexibility

3. Spot Instances (saved 70%):
   - Used for non-critical batch jobs
   - ECS tasks with Fargate Spot

4. Storage Optimization (saved 25%):
   - S3 Intelligent-Tiering for old data
   - Deleted unused EBS volumes and snapshots
   - Lifecycle policies: Move to Glacier after 90 days

5. Auto Scaling:
   - Scale down non-prod environments at night
   - Lambda for start/stop EC2 instances
   - Saved $500/month on dev/staging

6. Monitoring:
   - AWS Cost Explorer: Daily cost tracking
   - Budget alerts at 80% threshold
   - Tagged all resources for cost allocation

Total savings: $3,000/month (35% reduction)
Monthly AWS spend: $5,500 → $2,500"
```

---

### **SECTION 9: Disaster Recovery**

#### **Q15: "Explain your disaster recovery strategy"**

```
"Multi-layered DR approach:

RTO (Recovery Time Objective): 1 hour
RPO (Recovery Point Objective): 15 minutes

Strategy: Warm Standby

Primary Region (us-east-1):
- Full production environment
- RDS Multi-AZ with automated backups
- S3 with cross-region replication

DR Region (us-west-2):
- Scaled-down environment (50% capacity)
- RDS read replica (can be promoted)
- S3 replica bucket
- Route 53 health checks + failover routing

Backup Strategy:
1. RDS: Automated daily backups (7-day retention)
   Point-in-time recovery enabled
2. S3: Versioning + lifecycle policies
3. EBS: Daily snapshots via Lambda
4. Application data: Hourly backups to S3

Testing:
- Quarterly DR drills (last test: 45-minute recovery)
- Automated failover testing monthly
- Documented runbooks in Confluence

Cost: DR region costs ~$800/month (20% of primary)

Real incident: Primary region issue last year,
failed over to DR in 35 minutes, zero data loss"
```

---

### **SECTION 10: Real-World Scenarios**

#### **Q16: "Tell me about a production incident you handled"**

```
"Incident: Database connection pool exhaustion

Situation:
- 3 AM alert: API returning 500 errors
- CloudWatch showed RDS max connections reached (100/100)
- Traffic was normal, no spike

Investigation (15 minutes):
1. Checked application logs: "Cannot acquire connection"
2. RDS monitoring: Connections stuck at 100
3. Reviewed recent deployments: New feature deployed 2 hours ago
4. Code review: Found connection leak (connections not closed)

Immediate Fix (30 minutes):
1. Rolled back to previous version
2. Restarted application to clear connections
3. Service restored

Root Cause:
- New code had try-catch without finally block
- Database connections not properly closed
- Connection pool exhausted over time

Permanent Fix:
1. Fixed code: Added finally block to close connections
2. Increased connection pool size: 50 → 100
3. Added monitoring: Alert if connections >80
4. Code review checklist: Check resource cleanup
5. Load testing: Simulate 2x traffic before production

Prevention:
- Implemented connection pool monitoring
- Added automated load tests in CI/CD
- Enhanced code review guidelines

Lessons learned: Always test resource cleanup under load"
```

#### **Q17: "How do you handle a security breach?"**

```
"Incident Response Plan:

Phase 1: Containment (0-15 minutes)
1. Isolate affected resources (Security Group: deny all)
2. Revoke compromised credentials (IAM)
3. Enable CloudTrail logging if not already
4. Take snapshots for forensics

Phase 2: Investigation (15-60 minutes)
1. CloudTrail: What actions were taken?
2. VPC Flow Logs: Network traffic analysis
3. GuardDuty findings: Threat intelligence
4. Check for data exfiltration (S3 access logs)

Phase 3: Eradication (1-4 hours)
1. Terminate compromised instances
2. Rotate all credentials and keys
3. Patch vulnerabilities
4. Update Security Groups/NACLs

Phase 4: Recovery (4-8 hours)
1. Deploy clean infrastructure
2. Restore from known-good backups
3. Enhanced monitoring
4. Gradual traffic restoration

Phase 5: Post-Incident (1-2 days)
1. Root cause analysis
2. Document timeline
3. Update security policies
4. Team training
5. Implement preventive measures

Example: Detected unauthorized API calls via GuardDuty,
contained within 10 minutes, no data loss,
implemented MFA enforcement across all accounts"
```

---

## 🔥 BONUS: Quick-Fire Technical Questions

#### **Q18: "Difference between ALB and NLB?"**

```
ALB (Application Load Balancer):
- Layer 7 (HTTP/HTTPS)
- Content-based routing (path, host, headers)
- WebSocket support
- Slower (milliseconds latency)
Use: Web applications, microservices

NLB (Network Load Balancer):
- Layer 4 (TCP/UDP)
- Ultra-low latency (microseconds)
- Static IP support
- Millions of requests/second
Use: Gaming, IoT, non-HTTP protocols
```

#### **Q19: "How does Auto Scaling work?"**

```
Components:
1. Launch Template: AMI, instance type, security groups
2. Auto Scaling Group: Min/Max/Desired capacity
3. Scaling Policies:
   - Target Tracking: Maintain CPU at 70%
   - Step Scaling: Add 2 instances if CPU >80%
   - Scheduled: Scale up at 9 AM, down at 6 PM

Health Checks:
- EC2 status checks (every 5 minutes)
- ELB health checks (custom interval)
- Unhealthy instances terminated and replaced

Cooldown: 300 seconds (prevent rapid scaling)
```

#### **Q20: "Explain Blue-Green deployment"**

```
Process:
1. Blue (current): Production traffic
2. Green (new): Deploy new version
3. Test Green environment
4. Switch Route 53/ALB to Green
5. Monitor for issues
6. Keep Blue for quick rollback

Benefits:
- Zero downtime
- Instant rollback
- Full testing before switch

Implementation:
- CodeDeploy: Built-in Blue-Green
- ECS: Two task sets, traffic shifting
- Lambda: Aliases and versions

Cost: 2x infrastructure during deployment (temporary)
```

---

## 📝 STAR Method Examples (Behavioral Questions)

### **"Tell me about a time you improved system reliability"**

```
Situation: Application had 95% uptime, frequent outages
Task: Improve to 99.9% uptime (SLA requirement)
Action:
- Implemented Multi-AZ RDS (eliminated single point of failure)
- Added Auto Scaling (handle traffic spikes)
- Set up CloudWatch alarms (proactive monitoring)
- Created runbooks for common issues
- Implemented automated health checks and rollbacks
Result: Achieved 99.95% uptime over 6 months, 
reduced MTTR from 2 hours to 15 minutes
```

### **"Describe a time you automated a manual process"**

```
Situation: Team spent 4 hours/week manually deploying to staging
Task: Automate deployment process
Action:
- Created Jenkins pipeline with GitHub webhooks
- Automated testing (unit, integration, security scans)
- Implemented automatic deployment to staging on merge
- Added Slack notifications for build status
- Created rollback mechanism
Result: Reduced deployment time from 4 hours to 10 minutes,
increased deployment frequency from weekly to daily,
saved 16 hours/month of manual work
```

### **"Tell me about a conflict with a team member"**

```
Situation: Developer wanted to skip testing in CI/CD for faster deployments
Task: Balance speed with quality/security
Action:
- Scheduled meeting to understand concerns (deployment taking 30 min)
- Analyzed pipeline: Tests taking 20 minutes
- Optimized: Parallel test execution, reduced to 8 minutes
- Showed data: 3 production bugs caught by automated tests last month
- Agreed on compromise: Fast track for hotfixes only
Result: Maintained quality gates, reduced pipeline time by 60%,
improved team collaboration
```

---

## 🎓 AWS Services Deep Dive

### **Compute Services**

#### **EC2 (Elastic Compute Cloud)**
```
Key Concepts:
- Instance Types: t3 (burstable), m5 (general), c5 (compute), r5 (memory)
- Pricing: On-Demand, Reserved (1-3 year), Spot (up to 90% off)
- AMI: Custom images with pre-installed software
- User Data: Bootstrap scripts on launch
- Instance Metadata: http://169.254.169.254/latest/meta-data/

Best Practices:
- Use Auto Scaling Groups (never standalone instances)
- Enable detailed monitoring
- Use IAM roles (not access keys)
- Regular patching via Systems Manager
- Tag all resources for cost allocation
```

#### **Lambda (Serverless)**
```
Key Concepts:
- Event-driven: S3, API Gateway, CloudWatch Events, SQS
- Pricing: Per request + duration (GB-seconds)
- Limits: 15 min timeout, 10GB memory max
- Cold starts: First invocation slower
- Layers: Share code/libraries across functions

Use Cases:
- API backends (with API Gateway)
- Data processing (S3 uploads)
- Scheduled tasks (CloudWatch Events)
- Stream processing (Kinesis, DynamoDB Streams)

Best Practices:
- Keep functions small and focused
- Use environment variables for config
- Enable X-Ray tracing
- Set appropriate timeout and memory
- Use VPC only when needed (adds cold start time)
```

#### **ECS (Elastic Container Service)**
```
Key Concepts:
- Task Definition: Container specs (image, CPU, memory)
- Service: Maintains desired count of tasks
- Cluster: Logical grouping of tasks
- Launch Types: EC2 (manage instances) vs Fargate (serverless)

Architecture:
Task Definition → Service → Cluster
         ↓
    ALB (load balancing)
         ↓
    Auto Scaling (based on CPU/memory)

Best Practices:
- Use Fargate for simplicity
- Health checks: ALB + ECS health checks
- Secrets: Inject from Secrets Manager
- Logging: CloudWatch Logs with awslogs driver
- Blue-Green deployments with CodeDeploy
```

### **Database Services**

#### **RDS (Relational Database Service)**
```
Engines: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora

High Availability:
- Multi-AZ: Synchronous replication to standby (1-2 min failover)
- Read Replicas: Asynchronous replication (read scaling)
- Aurora: 6 copies across 3 AZs, 15 read replicas

Backup:
- Automated: Daily snapshots, 1-35 day retention
- Manual: User-initiated, kept until deleted
- Point-in-time recovery: Restore to any second

Performance:
- Instance types: db.t3 (burstable), db.r5 (memory-optimized)
- Storage: gp3 (general), io1 (high IOPS)
- Parameter groups: Tune database settings
- Enhanced monitoring: OS-level metrics

Best Practices:
- Always use Multi-AZ for production
- Enable automated backups
- Use read replicas for read-heavy workloads
- Monitor: CPU, connections, storage, IOPS
- Regular maintenance windows
```

#### **DynamoDB (NoSQL)**
```
Key Concepts:
- Tables: Collection of items
- Items: Collection of attributes (like rows)
- Primary Key: Partition key + optional sort key
- Indexes: GSI (Global Secondary Index), LSI (Local Secondary Index)

Capacity Modes:
- On-Demand: Pay per request (unpredictable traffic)
- Provisioned: Set RCU/WCU (predictable, cheaper)

Features:
- DynamoDB Streams: Capture changes (like triggers)
- TTL: Auto-delete expired items
- Point-in-time recovery: Restore to any second (35 days)
- Global Tables: Multi-region replication

Best Practices:
- Design for access patterns (not normalization)
- Use composite keys for flexibility
- Enable point-in-time recovery
- Use DynamoDB Streams for event-driven architecture
- Monitor: Throttled requests, consumed capacity
```

### **Networking Services**

#### **VPC (Virtual Private Cloud)**
```
Components:
- Subnets: Public (IGW route) vs Private (NAT route)
- Route Tables: Define traffic routing
- Internet Gateway: Public internet access
- NAT Gateway: Outbound internet for private subnets
- VPC Peering: Connect VPCs
- Transit Gateway: Hub for multiple VPCs

Security:
- Security Groups: Stateful, instance-level
- NACLs: Stateless, subnet-level
- Flow Logs: Network traffic logging

Best Practices:
- Use multiple AZs (minimum 2)
- Public subnets: ALB, NAT Gateway
- Private subnets: EC2, RDS, ElastiCache
- CIDR planning: /16 for VPC, /24 for subnets
- Enable VPC Flow Logs for troubleshooting
```

#### **Route 53 (DNS)**
```
Routing Policies:
- Simple: Single resource
- Weighted: Traffic distribution (A/B testing)
- Latency: Lowest latency region
- Failover: Primary/secondary (DR)
- Geolocation: Based on user location
- Geoproximity: Based on resource location
- Multi-value: Multiple IPs with health checks

Health Checks:
- Endpoint monitoring
- CloudWatch alarm monitoring
- Calculated health checks (AND/OR logic)

Best Practices:
- Use alias records for AWS resources (free)
- Enable health checks for failover
- Use private hosted zones for internal DNS
- Monitor: Query count, health check status
```

### **Security Services**

#### **IAM (Identity and Access Management)**
```
Components:
- Users: Individual identities
- Groups: Collection of users
- Roles: Temporary credentials for services
- Policies: JSON documents defining permissions

Policy Types:
- Managed: AWS-managed or customer-managed
- Inline: Directly attached to user/group/role

Best Practices:
- Enable MFA for all users
- Use roles for EC2/Lambda (not access keys)
- Principle of least privilege
- Use groups for permission management
- Regular access reviews
- Enable CloudTrail for audit
- Password policy: Complexity, rotation
```

#### **KMS (Key Management Service)**
```
Key Types:
- Customer Managed: You control rotation, policies
- AWS Managed: Automatic rotation every year
- AWS Owned: Used by AWS services

Features:
- Envelope encryption: Data key encrypted by master key
- Automatic rotation: Every year for customer managed keys
- Audit: CloudTrail logs all key usage
- Cross-region: Replicate keys to other regions

Use Cases:
- EBS encryption
- S3 encryption
- RDS encryption
- Secrets Manager
- Parameter Store

Best Practices:
- Enable automatic key rotation
- Use separate keys per environment
- Grant least privilege access
- Monitor key usage in CloudTrail
- Use key policies + IAM policies
```

---

## 🛠️ DevOps Tools & Technologies

### **Version Control**

#### **Git Best Practices**
```
Branching Strategy (GitFlow):
- main: Production-ready code
- develop: Integration branch
- feature/*: New features
- hotfix/*: Production fixes
- release/*: Release preparation

Commit Messages:
feat: Add user authentication
fix: Resolve database connection issue
docs: Update API documentation
refactor: Optimize query performance
test: Add unit tests for user service

Best Practices:
- Small, focused commits
- Meaningful commit messages
- Pull requests for code review
- Protected branches (main, develop)
- Signed commits for security
```

### **CI/CD Tools**

#### **Jenkins**
```
Pipeline as Code (Jenkinsfile):

pipeline {
    agent any
    
    environment {
        AWS_REGION = 'us-east-1'
        ECR_REPO = '123456.dkr.ecr.us-east-1.amazonaws.com/app'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Test') {
            steps {
                sh 'npm test'
                sh 'npm run lint'
            }
        }
        
        stage('Security Scan') {
            steps {
                sh 'trivy image --severity HIGH,CRITICAL .'
            }
        }
        
        stage('Build') {
            steps {
                sh 'docker build -t $ECR_REPO:$BUILD_NUMBER .'
            }
        }
        
        stage('Push') {
            steps {
                sh 'aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REPO'
                sh 'docker push $ECR_REPO:$BUILD_NUMBER'
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                sh 'aws ecs update-service --cluster prod --service api --force-new-deployment'
            }
        }
    }
    
    post {
        success {
            slackSend color: 'good', message: "Build ${BUILD_NUMBER} succeeded"
        }
        failure {
            slackSend color: 'danger', message: "Build ${BUILD_NUMBER} failed"
        }
    }
}

Best Practices:
- Use declarative pipeline syntax
- Store Jenkinsfile in repository
- Use shared libraries for reusable code
- Implement proper error handling
- Send notifications (Slack, email)
- Use credentials plugin for secrets
```

#### **GitHub Actions**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '16'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Run tests
        run: npm test
        
      - name: Run linter
        run: npm run lint

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
          
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
        
      - name: Build and push Docker image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: my-app
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster production \
            --service api \
            --force-new-deployment
```

### **Configuration Management**

#### **Ansible**
```yaml
# playbook.yml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  
  vars:
    app_port: 3000
    node_version: "16.x"
  
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
    
    - name: Install Node.js
      apt:
        name: nodejs
        state: present
    
    - name: Install PM2
      npm:
        name: pm2
        global: yes
    
    - name: Copy application files
      copy:
        src: /local/app/
        dest: /opt/app/
        owner: nodejs
        group: nodejs
    
    - name: Install dependencies
      npm:
        path: /opt/app
    
    - name: Start application
      command: pm2 start /opt/app/app.js --name api
      become_user: nodejs
    
    - name: Configure nginx
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/sites-available/app
      notify: restart nginx
  
  handlers:
    - name: restart nginx
      service:
        name: nginx
        state: restarted

# inventory.ini
[webservers]
web1.example.com
web2.example.com

[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa

Best Practices:
- Use roles for organization
- Idempotent playbooks (can run multiple times)
- Use variables for flexibility
- Handlers for service restarts
- Vault for sensitive data
- Tags for selective execution
```

---

## 📊 Monitoring & Observability

### **CloudWatch**

#### **Custom Metrics**
```python
import boto3
from datetime import datetime

cloudwatch = boto3.client('cloudwatch')

def put_metric(metric_name, value, unit='Count'):
    cloudwatch.put_metric_data(
        Namespace='MyApp',
        MetricData=[
            {
                'MetricName': metric_name,
                'Value': value,
                'Unit': unit,
                'Timestamp': datetime.utcnow(),
                'Dimensions': [
                    {
                        'Name': 'Environment',
                        'Value': 'production'
                    },
                    {
                        'Name': 'Service',
                        'Value': 'api'
                    }
                ]
            }
        ]
    )

# Usage
put_metric('OrdersProcessed', 150)
put_metric('ResponseTime', 234, 'Milliseconds')
put_metric('ErrorRate', 0.5, 'Percent')
```

#### **CloudWatch Alarms**
```python
# Create alarm for high CPU
cloudwatch.put_metric_alarm(
    AlarmName='HighCPU',
    ComparisonOperator='GreaterThanThreshold',
    EvaluationPeriods=2,
    MetricName='CPUUtilization',
    Namespace='AWS/EC2',
    Period=300,
    Statistic='Average',
    Threshold=80.0,
    ActionsEnabled=True,
    AlarmActions=[
        'arn:aws:sns:us-east-1:123456:alerts'
    ],
    AlarmDescription='Alert when CPU exceeds 80%',
    Dimensions=[
        {
            'Name': 'AutoScalingGroupName',
            'Value': 'my-asg'
        }
    ]
)
```

### **Prometheus + Grafana**

#### **Prometheus Configuration**
```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['localhost:9100']
  
  - job_name: 'application'
    static_configs:
      - targets: ['app1:8080', 'app2:8080']
    metrics_path: '/metrics'
  
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

rule_files:
  - 'alerts.yml'
```

#### **Alert Rules**
```yaml
# alerts.yml
groups:
  - name: application
    interval: 30s
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} for {{ $labels.instance }}"
      
      - alert: HighLatency
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 1
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High latency detected"
          description: "95th percentile latency is {{ $value }}s"
```

---

## 🔐 Security Best Practices

### **AWS Security Checklist**

```
✅ IAM:
   - MFA enabled for all users
   - No root account usage
   - Least privilege policies
   - Regular access reviews
   - Password policy enforced

✅ Network:
   - VPC with private subnets
   - Security Groups: Minimal ports
   - NACLs as additional layer
   - VPC Flow Logs enabled
   - No public RDS/ElastiCache

✅ Data:
   - Encryption at rest (KMS)
   - Encryption in transit (TLS)
   - S3 bucket policies
   - RDS encryption enabled
   - Secrets in Secrets Manager

✅ Monitoring:
   - CloudTrail enabled (all regions)
   - GuardDuty enabled
   - Config rules for compliance
   - CloudWatch alarms
   - Regular security audits

✅ Application:
   - WAF for web applications
   - DDoS protection (Shield)
   - Regular patching
   - Dependency scanning
   - Container image scanning
```

### **Security Incident Response**

```
1. Detection:
   - GuardDuty findings
   - CloudWatch alarms
   - Unusual CloudTrail activity
   - User reports

2. Containment:
   - Isolate affected resources
   - Revoke compromised credentials
   - Block malicious IPs (WAF/NACL)
   - Take snapshots for forensics

3. Investigation:
   - CloudTrail: What happened?
   - VPC Flow Logs: Network activity
   - Application logs: User actions
   - Timeline of events

4. Eradication:
   - Remove malware/backdoors
   - Patch vulnerabilities
   - Update security groups
   - Rotate all credentials

5. Recovery:
   - Restore from clean backups
   - Verify system integrity
   - Gradual traffic restoration
   - Enhanced monitoring

6. Post-Incident:
   - Root cause analysis
   - Update security policies
   - Team training
   - Implement preventive measures
```

---

## ⚡ Last-Minute Prep (30 minutes before interview)

### **Quick Review Checklist**

```
✅ Resume Review:
   - Know every AWS service mentioned
   - Prepare examples for each project
   - Remember specific metrics/achievements

✅ Company Research:
   - What does the company do?
   - What AWS services might they use?
   - Recent news/funding rounds
   - Tech stack (from job description)

✅ Prepare 3 STAR Stories:
   1. Technical challenge solved
   2. Automation/improvement project
   3. Team collaboration/conflict resolution

✅ Draw Your Architecture:
   - Current/recent project architecture
   - Be ready to explain each component
   - Know the "why" behind decisions

✅ Numbers to Remember:
   - Cost savings achieved
   - Uptime improvements
   - Deployment frequency
   - Team size
   - Infrastructure scale

✅ Questions for Interviewer:
   - Current AWS architecture
   - Team structure and size
   - On-call rotation
   - Biggest challenges
   - Growth opportunities
```

### **Common Mistakes to Avoid**

```
❌ Don't:
   - Say "I don't know" without elaborating
   - Criticize previous employers
   - Claim to know everything
   - Give vague answers
   - Forget to ask questions

✅ Do:
   - Admit knowledge gaps honestly
   - Show willingness to learn
   - Ask clarifying questions
   - Use specific examples
   - Show enthusiasm
   - Think out loud (problem-solving)
```

---

## 🎯 Interview Day Tips

### **Virtual Interview Setup**

```
Technical Setup:
✅ Test camera and microphone
✅ Good lighting (face the light)
✅ Clean, professional background
✅ Stable internet connection
✅ Close unnecessary applications
✅ Have phone as backup

Materials Ready:
✅ Resume (printed copy)
✅ Pen and paper for notes
✅ Water bottle
✅ Questions for interviewer
✅ Architecture diagrams (if applicable)

Environment:
✅ Quiet room
✅ Inform family/roommates
✅ Professional attire
✅ Arrive 5 minutes early
```

### **During the Interview**

```
Communication:
- Speak clearly and confidently
- Don't rush your answers
- Ask for clarification if needed
- Use technical terms correctly
- Explain your thought process

Body Language:
- Maintain eye contact (look at camera)
- Smile and show enthusiasm
- Sit up straight
- Use hand gestures naturally
- Nod to show understanding

Problem-Solving:
- Repeat the question to confirm understanding
- Think out loud
- Start with high-level approach
- Ask about constraints/requirements
- Discuss trade-offs
- Be open to feedback
```

---

## 📚 Additional Resources

### **AWS Documentation**
- AWS Well-Architected Framework
- AWS Whitepapers
- AWS Architecture Center
- AWS Service Documentation

### **Practice Platforms**
- AWS Free Tier (hands-on practice)
- A Cloud Guru / Linux Academy
- Udemy AWS courses
- AWS Skill Builder

### **Communities**
- AWS Reddit (r/aws)
- Stack Overflow
- AWS Forums
- DevOps Subreddit

### **Certifications to Consider**
- AWS Certified Solutions Architect - Associate
- AWS Certified DevOps Engineer - Professional
- AWS Certified SysOps Administrator

---

## 🎊 Final Words

```
Remember:
- You have 3.5+ years of experience - you know your stuff!
- Interviews are conversations, not interrogations
- It's okay to not know everything
- Show your problem-solving approach
- Be yourself and show enthusiasm
- Learn from each interview experience

You've got this! 🚀

Good luck with your AWS DevOps Engineer interview!
```

---

**Document Version:** 1.0  
**Last Updated:** February 2024  
**Target Role:** AWS DevOps Engineer (3.5+ Years Experience)