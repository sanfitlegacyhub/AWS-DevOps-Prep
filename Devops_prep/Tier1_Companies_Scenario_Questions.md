# AWS DevOps Scenario-Based Interview Questions
## Tier 1 Companies (FAANG, Microsoft, Uber, Netflix, etc.)

---

## 🏢 Company-Specific Scenarios

### **AMAZON / AWS**

#### **Scenario 1: High-Traffic E-commerce Platform**
```
Context: You're managing infrastructure for Amazon Prime Day sale
- Expected: 10x normal traffic (100K → 1M requests/second)
- Current: 500 EC2 instances across 3 AZs
- Database: RDS PostgreSQL (db.r5.4xlarge)
- Cache: ElastiCache Redis cluster

Question: "How would you prepare the infrastructure for Prime Day?"

Expected Answer:
1. Capacity Planning:
   - Pre-warm Auto Scaling Groups (increase min capacity)
   - Request AWS service limit increases (EC2, ELB)
   - Pre-scale RDS read replicas (5 → 15 replicas)
   - Increase ElastiCache cluster size

2. Performance Optimization:
   - Enable CloudFront for static content
   - Implement API Gateway caching
   - Database query optimization (add indexes)
   - Connection pooling (increase pool size)

3. Monitoring & Alerts:
   - Real-time dashboards (CloudWatch, Grafana)
   - Predictive alarms (anomaly detection)
   - War room setup with on-call team
   - Automated rollback mechanisms

4. Testing:
   - Load testing (simulate 1.5M RPS)
   - Chaos engineering (failure scenarios)
   - Blue-Green deployment ready
   - Database failover testing

5. Cost Management:
   - Use Spot Instances for batch processing
   - Reserved Instances for baseline capacity
   - Auto-scaling policies (scale down after peak)

Metrics to Mention:
- "Handled 1.2M RPS with 99.99% uptime"
- "Reduced latency from 500ms to 150ms"
- "Zero downtime during traffic spike"
```

#### **Scenario 2: Multi-Region Disaster Recovery**
```
Context: Primary region (us-east-1) experiencing outage
- Services: 50+ microservices on ECS
- Database: Aurora Global Database
- Traffic: 500K active users

Question: "Walk me through your failover process"

Expected Answer:
1. Detection (0-2 minutes):
   - Route 53 health checks detect failure
   - CloudWatch alarms trigger SNS
   - PagerDuty alerts on-call team
   - Automated health check dashboard

2. Decision (2-5 minutes):
   - Verify: Is it regional or service-specific?
   - Check AWS Service Health Dashboard
   - Assess impact (% of users affected)
   - Decision: Failover or wait?

3. Execution (5-15 minutes):
   - Route 53: Update DNS to us-west-2
   - Aurora: Promote read replica to primary
   - ECS: Scale up services in DR region
   - CloudFront: Update origin to DR region
   - Verify: Health checks passing

4. Communication:
   - Status page update (statuspage.io)
   - Customer notification (email/SMS)
   - Internal team updates (Slack)
   - Stakeholder briefing

5. Post-Failover:
   - Monitor DR region performance
   - Gradual traffic migration (10% → 100%)
   - Data consistency verification
   - Plan for failback

Real Numbers:
- RTO: 15 minutes
- RPO: 5 minutes (Aurora replication lag)
- Cost: DR region at 50% capacity = $50K/month
```

---

### **GOOGLE / GCP**

#### **Scenario 3: YouTube-Scale Video Processing**
```
Context: Video upload and transcoding pipeline
- Upload: 500 videos/minute
- Processing: Multiple resolutions (360p, 720p, 1080p, 4K)
- Storage: S3 (petabytes of data)
- Current: Taking 30 minutes per video

Question: "How would you optimize this pipeline?"

Expected Answer:
1. Architecture Design:
   Upload → S3 → Lambda (trigger) → SQS → ECS Fargate (processing) → S3 (output)
   
2. Parallel Processing:
   - Split video into chunks (10-second segments)
   - Process chunks in parallel (ECS tasks)
   - Use AWS Batch for large-scale processing
   - Spot Instances for cost optimization (70% savings)

3. Optimization:
   - GPU instances (g4dn.xlarge) for transcoding
   - FFmpeg optimization flags
   - Adaptive bitrate encoding
   - Thumbnail generation in parallel

4. Scalability:
   - SQS for queue management (handle spikes)
   - Auto Scaling based on queue depth
   - DLQ for failed jobs (retry logic)
   - Priority queues (premium users first)

5. Monitoring:
   - Processing time per video
   - Queue depth and age
   - Failed job rate
   - Cost per video processed

Results:
- Reduced processing time: 30 min → 5 min
- Cost per video: $0.50 → $0.15
- Throughput: 500 → 2000 videos/minute
- 99.9% success rate
```

---

### **FACEBOOK / META**

#### **Scenario 4: Social Media Feed Generation**
```
Context: News feed for 2 billion users
- Requirements: <200ms latency
- Updates: Real-time (posts, likes, comments)
- Scale: 100K requests/second
- Data: User graph, posts, interactions

Question: "Design a scalable feed generation system"

Expected Answer:
1. Architecture:
   User Request → ALB → API Gateway → Lambda/ECS
                                    ↓
                              ElastiCache (Redis)
                                    ↓
                              DynamoDB (user data)
                                    ↓
                              S3 (media content)

2. Caching Strategy:
   - L1: CloudFront (edge caching)
   - L2: ElastiCache Redis (feed cache)
   - L3: DynamoDB DAX (database cache)
   - TTL: 5 minutes for feed, 1 hour for profile

3. Feed Generation:
   - Pre-compute feeds (background jobs)
   - Fan-out on write (for influencers)
   - Fan-out on read (for regular users)
   - Hybrid approach based on follower count

4. Real-time Updates:
   - WebSocket connections (API Gateway)
   - SNS/SQS for event distribution
   - Lambda for real-time processing
   - DynamoDB Streams for change capture

5. Scalability:
   - Sharding by user_id
   - Read replicas for read-heavy operations
   - Write-through cache for consistency
   - Eventual consistency acceptable

Performance Metrics:
- P50 latency: 50ms
- P95 latency: 150ms
- P99 latency: 200ms
- Cache hit rate: 95%
```

---

### **NETFLIX**

#### **Scenario 5: Video Streaming CDN**
```
Context: Global video streaming platform
- Users: 200M subscribers worldwide
- Content: 10K+ titles, multiple bitrates
- Traffic: Peak at 8 PM local time
- Requirement: No buffering, instant playback

Question: "How would you design the content delivery system?"

Expected Answer:
1. Global Architecture:
   Origin (S3) → CloudFront (200+ edge locations)
                      ↓
              Regional Caches (us-east, eu-west, ap-south)
                      ↓
              User Devices

2. Content Strategy:
   - Pre-positioning: Popular content at edge
   - Predictive caching: ML-based predictions
   - Adaptive bitrate: Based on network speed
   - Offline downloads: Mobile optimization

3. Performance Optimization:
   - HTTP/2 for multiplexing
   - QUIC protocol for faster connections
   - Compression (Brotli, gzip)
   - Image optimization (WebP, AVIF)

4. Monitoring:
   - Real-time playback quality metrics
   - Buffering ratio per region
   - CDN cache hit rate
   - Origin shield effectiveness

5. Cost Optimization:
   - CloudFront pricing tiers
   - S3 Intelligent-Tiering
   - Reserved capacity for predictable traffic
   - Spot Instances for encoding

6. Chaos Engineering:
   - Simian Army (Netflix's chaos tools)
   - Region failure testing
   - CDN failover testing
   - Graceful degradation

Key Metrics:
- Start time: <1 second
- Buffering ratio: <0.1%
- Video quality: Adaptive (240p to 4K)
- CDN cost: $0.02 per GB delivered
```

---

### **UBER**

#### **Scenario 6: Real-Time Location Tracking**
```
Context: Track 10M active drivers and riders
- Updates: Every 5 seconds
- Latency: <100ms for location updates
- Matching: Real-time driver-rider matching
- Scale: 2M location updates/second

Question: "Design the location tracking and matching system"

Expected Answer:
1. Architecture:
   Mobile App → API Gateway → Lambda/ECS
                                  ↓
                          Kinesis Data Streams
                                  ↓
                    Lambda (processing) → DynamoDB
                                  ↓
                          ElastiCache (geospatial)

2. Location Storage:
   - DynamoDB: User location history
   - ElastiCache Redis: Current locations (geospatial)
   - S3: Historical data (analytics)
   - Time-series database (Timestream)

3. Geospatial Queries:
   - Redis GEORADIUS command
   - Find drivers within 5km radius
   - Sort by distance and rating
   - Real-time availability check

4. Matching Algorithm:
   - Event-driven (Kinesis → Lambda)
   - Factors: Distance, rating, ETA, surge pricing
   - Optimization: Hungarian algorithm
   - Timeout: 30 seconds, expand radius

5. Scalability:
   - Sharding by geographic region
   - Separate streams per city
   - Auto-scaling based on active users
   - Read replicas for queries

6. Reliability:
   - Multi-AZ deployment
   - Circuit breakers for external services
   - Fallback to last known location
   - Retry logic with exponential backoff

Performance:
- Location update latency: 50ms (P95)
- Matching time: 5 seconds (average)
- System availability: 99.99%
- Data retention: 30 days hot, 1 year cold
```

---

### **MICROSOFT / AZURE**

#### **Scenario 7: Office 365 Scale Deployment**
```
Context: Deploy updates to 300M users
- Services: Email, Calendar, OneDrive, Teams
- Requirement: Zero downtime
- Compliance: Data residency, GDPR
- Update frequency: Weekly

Question: "How would you implement a safe deployment strategy?"

Expected Answer:
1. Deployment Strategy (Ring-based):
   Ring 0: Internal employees (1% - 3M users)
   Ring 1: Early adopters (5% - 15M users)
   Ring 2: Standard users (20% - 60M users)
   Ring 3: Remaining users (74% - 222M users)

2. Deployment Process:
   - Canary deployment per ring
   - Automated health checks
   - Rollback triggers (error rate >1%)
   - Gradual traffic shifting (10% → 100%)

3. Testing:
   - Automated integration tests
   - Smoke tests after each ring
   - Performance regression tests
   - User acceptance testing (Ring 0)

4. Monitoring:
   - Real-time metrics dashboard
   - Error rate per service
   - Latency percentiles (P50, P95, P99)
   - User-reported issues

5. Rollback Plan:
   - Automated rollback on critical errors
   - Feature flags for quick disable
   - Database migration rollback scripts
   - Communication plan

6. Compliance:
   - Data residency checks
   - Encryption verification
   - Audit logging
   - GDPR compliance validation

Timeline:
- Ring 0: Day 1 (24 hours monitoring)
- Ring 1: Day 2 (48 hours monitoring)
- Ring 2: Day 4 (72 hours monitoring)
- Ring 3: Day 7 (complete rollout)
```

---

### **APPLE**

#### **Scenario 8: App Store Backend**
```
Context: App Store serving 1B+ devices
- Downloads: 500K apps/minute during peak
- Search: 10M queries/minute
- Reviews: 1M reviews/day
- Requirement: Global, low-latency

Question: "Design the App Store backend infrastructure"

Expected Answer:
1. Global Architecture:
   - Multi-region active-active setup
   - CloudFront for app binaries
   - Route 53 latency-based routing
   - Regional API endpoints

2. App Storage & Delivery:
   - S3 for app binaries (versioned)
   - CloudFront with custom domain
   - Signed URLs for secure downloads
   - Compression and delta updates

3. Search Service:
   - Elasticsearch cluster (multi-AZ)
   - Real-time indexing (DynamoDB Streams)
   - Autocomplete with Redis
   - Personalized results (ML-based)

4. Reviews & Ratings:
   - DynamoDB for storage
   - ElastiCache for aggregated ratings
   - Kinesis for real-time processing
   - Sentiment analysis (Lambda + Comprehend)

5. Security:
   - App signing and verification
   - Malware scanning (automated)
   - Rate limiting (API Gateway)
   - DDoS protection (AWS Shield)

6. Analytics:
   - Download metrics (Kinesis → S3 → Athena)
   - User behavior tracking
   - A/B testing framework
   - Revenue analytics

Scale Numbers:
- Storage: 50 PB of app binaries
- Bandwidth: 10 Gbps per region
- Database: 100TB DynamoDB
- Cache: 5TB Redis cluster
```

---

### **TWITTER / X**

#### **Scenario 9: Tweet Processing Pipeline**
```
Context: Handle 500M tweets/day
- Real-time: Tweets appear in <1 second
- Features: Hashtags, mentions, media
- Scale: 6000 tweets/second (peak)
- Requirements: No data loss

Question: "Design the tweet ingestion and processing pipeline"

Expected Answer:
1. Ingestion Pipeline:
   Mobile/Web → API Gateway → Lambda → Kinesis Data Streams
                                              ↓
                                    Multiple Consumers (Lambda/ECS)
                                              ↓
                                    DynamoDB + S3 + ElastiCache

2. Processing Stages:
   a) Validation:
      - Character limit check
      - Spam detection (ML model)
      - Content moderation
      - Rate limiting per user

   b) Enrichment:
      - Extract hashtags, mentions, URLs
      - Media processing (images, videos)
      - Link preview generation
      - Sentiment analysis

   c) Distribution:
      - Fan-out to followers (SQS)
      - Timeline generation
      - Notification service
      - Search indexing (Elasticsearch)

3. Storage Strategy:
   - Hot data (7 days): DynamoDB
   - Warm data (30 days): S3 Standard
   - Cold data (>30 days): S3 Glacier
   - Cache: ElastiCache (trending topics)

4. Real-time Features:
   - WebSocket connections (API Gateway)
   - Server-Sent Events (SSE)
   - Push notifications (SNS)
   - Live updates (DynamoDB Streams)

5. Scalability:
   - Sharding by user_id
   - Kinesis shards: 100 (6000 records/sec)
   - Lambda concurrency: 10,000
   - DynamoDB auto-scaling

6. Reliability:
   - Multi-AZ deployment
   - Dead Letter Queue for failures
   - Retry logic with exponential backoff
   - Circuit breakers

Performance Metrics:
- Ingestion latency: <100ms
- Processing latency: <500ms
- End-to-end latency: <1 second
- Data loss: 0%
```

---

### **AIRBNB**

#### **Scenario 10: Booking System**
```
Context: Global accommodation booking platform
- Listings: 7M properties
- Bookings: 100K/day
- Search: 1M queries/minute
- Payment: Multi-currency, compliance

Question: "Design a highly available booking system"

Expected Answer:
1. Architecture:
   User → CloudFront → ALB → ECS (API)
                              ↓
                    ElastiCache (search cache)
                              ↓
                    Aurora (bookings, inventory)
                              ↓
                    S3 (images, documents)

2. Search Service:
   - Elasticsearch for property search
   - Filters: Location, price, amenities, dates
   - Geospatial queries (lat/long)
   - Personalized ranking (ML-based)
   - Cache popular searches (Redis)

3. Booking Flow:
   a) Availability Check:
      - Real-time inventory (DynamoDB)
      - Pessimistic locking (prevent double booking)
      - Hold reservation (15 minutes)

   b) Payment Processing:
      - Stripe/PayPal integration
      - PCI compliance (tokenization)
      - Multi-currency support
      - Fraud detection (AWS Fraud Detector)

   c) Confirmation:
      - Transaction in Aurora (ACID)
      - Send confirmation email (SES)
      - Update inventory
      - Trigger host notification

4. Inventory Management:
   - Real-time availability updates
   - Calendar synchronization
   - Pricing optimization (dynamic)
   - Overbooking prevention

5. High Availability:
   - Multi-region active-passive
   - Aurora Global Database
   - Read replicas for search
   - Circuit breakers for payment gateway

6. Compliance:
   - GDPR (data privacy)
   - PCI DSS (payment security)
   - Local regulations (taxes)
   - Audit logging (CloudTrail)

Critical Metrics:
- Booking success rate: 99.5%
- Payment processing time: <3 seconds
- Search latency: <200ms
- System uptime: 99.99%
```

---

## 🔥 Advanced Troubleshooting Scenarios

### **Scenario 11: Memory Leak in Production**
```
Context: Application memory usage increasing over time
- Symptom: OOM errors after 6 hours
- Impact: Service restarts every 6 hours
- Stack: Node.js on ECS Fargate

Question: "How would you identify and fix the memory leak?"

Step-by-Step Solution:
1. Immediate Mitigation (0-30 minutes):
   - Increase memory limit (2GB → 4GB)
   - Reduce task restart threshold
   - Enable auto-scaling (more tasks)
   - Monitor: Buying time for investigation

2. Data Collection (30-60 minutes):
   - Enable detailed CloudWatch metrics
   - Heap dumps at intervals
   - Application logs analysis
   - APM tool (X-Ray, New Relic)

3. Analysis (1-4 hours):
   - Heap dump analysis (Chrome DevTools)
   - Identify retained objects
   - Check for:
     * Event listeners not removed
     * Global variables accumulation
     * Unclosed database connections
     * Large cache without eviction
     * Circular references

4. Root Cause (Example):
   Found: WebSocket connections not properly closed
   Code:
   ```javascript
   // Bad
   const ws = new WebSocket(url);
   // Connection never closed

   // Good
   const ws = new WebSocket(url);
   ws.on('close', () => {
     ws.removeAllListeners();
   });
   ```

5. Fix & Deploy:
   - Fix code (proper cleanup)
   - Add connection pooling
   - Implement connection timeout
   - Add memory monitoring alerts

6. Verification:
   - Load testing (24 hours)
   - Memory usage stable
   - No OOM errors
   - Performance improved

7. Prevention:
   - Code review checklist
   - Memory profiling in CI/CD
   - Regular heap dump analysis
   - Automated alerts (memory >80%)

Results:
- Memory usage: Stable at 1.5GB
- Uptime: 30+ days without restart
- Performance: 20% improvement
```

---

### **Scenario 12: Database Performance Degradation**
```
Context: RDS PostgreSQL queries getting slower
- Symptom: API latency increased 200ms → 2000ms
- Database: db.r5.2xlarge (8 vCPU, 64GB RAM)
- Connections: 80/100 used
- CPU: 40% average

Question: "How would you troubleshoot and optimize?"

Investigation Process:
1. Quick Checks (5 minutes):
   - CloudWatch metrics: CPU, memory, IOPS
   - Active connections count
   - Slow query log enabled?
   - Recent deployments?

2. Identify Slow Queries (15 minutes):
   ```sql
   -- Enable slow query log
   ALTER SYSTEM SET log_min_duration_statement = 1000;
   
   -- Find slow queries
   SELECT query, calls, total_time, mean_time
   FROM pg_stat_statements
   ORDER BY mean_time DESC
   LIMIT 10;
   ```

3. Analysis (30 minutes):
   Found issues:
   a) Missing index on frequently queried column
   b) N+1 query problem (ORM issue)
   c) Full table scan on large table
   d) Inefficient JOIN operations

4. Immediate Fixes:
   ```sql
   -- Add missing index
   CREATE INDEX CONCURRENTLY idx_users_email 
   ON users(email);
   
   -- Analyze table statistics
   ANALYZE users;
   
   -- Update query planner statistics
   VACUUM ANALYZE;
   ```

5. Application-Level Fixes:
   ```javascript
   // Bad: N+1 queries
   const users = await User.findAll();
   for (let user of users) {
     user.posts = await Post.findAll({ userId: user.id });
   }
   
   // Good: Single query with JOIN
   const users = await User.findAll({
     include: [{ model: Post }]
   });
   ```

6. Long-term Optimizations:
   - Add read replicas (offload read traffic)
   - Implement caching (Redis)
   - Connection pooling (PgBouncer)
   - Query optimization
   - Partitioning large tables

7. Monitoring:
   - Query performance dashboard
   - Slow query alerts
   - Index usage monitoring
   - Connection pool metrics

Results:
- Latency: 2000ms → 150ms (93% improvement)
- Database CPU: 40% → 25%
- Queries/second: 1000 → 5000
- Cache hit rate: 85%
```

---

### **Scenario 13: Sudden Traffic Spike (DDoS)**
```
Context: Traffic increased from 10K to 500K requests/second
- Symptom: Application unresponsive
- Cost: AWS bill spiking
- Legitimate traffic: Mixed with attack

Question: "How would you handle this situation?"

Response Plan:
1. Immediate Actions (0-5 minutes):
   - Check CloudWatch metrics (ALB, EC2)
   - Identify attack pattern (IP ranges, user agents)
   - Enable AWS Shield Standard (free)
   - Rate limiting at ALB level

2. Traffic Analysis (5-15 minutes):
   - ALB access logs → S3 → Athena
   - Identify:
     * Source IPs (geographic distribution)
     * Request patterns (same endpoint?)
     * User agents (bots vs browsers)
     * Request rate per IP

3. Mitigation (15-30 minutes):
   a) AWS WAF Rules:
      ```json
      {
        "Name": "RateLimitRule",
        "Priority": 1,
        "Statement": {
          "RateBasedStatement": {
            "Limit": 2000,
            "AggregateKeyType": "IP"
          }
        },
        "Action": { "Block": {} }
      }
      ```
   
   b) Block malicious IPs:
      - Create IP set in WAF
      - Add top attacking IPs
      - Block at edge (CloudFront)
   
   c) CAPTCHA for suspicious traffic:
      - AWS WAF CAPTCHA action
      - Challenge suspicious requests
      - Allow legitimate users

4. Scaling (if needed):
   - Increase Auto Scaling max capacity
   - Add more read replicas
   - Enable CloudFront caching
   - Optimize application (reduce DB calls)

5. Communication:
   - Notify team (Slack, PagerDuty)
   - Update status page
   - Contact AWS Support (if Shield Advanced)
   - Document incident timeline

6. Post-Incident:
   - Analyze attack vectors
   - Permanent WAF rules
   - DDoS response playbook
   - Consider AWS Shield Advanced ($3K/month)

7. Prevention:
   - Always use CloudFront
   - WAF rules for common attacks
   - Rate limiting by default
   - Geo-blocking if applicable
   - Regular security audits

Cost Impact:
- Attack duration: 2 hours
- Extra cost: $5,000 (data transfer)
- Prevented cost: $50,000 (with mitigation)
- Shield Advanced: Would have covered costs
```

---

## 🎯 System Design Questions

### **Scenario 14: Design URL Shortener (bit.ly)**
```
Requirements:
- Shorten long URLs to 7-character codes
- Redirect to original URL
- Track click analytics
- Scale: 1B URLs, 10K requests/second

Solution:
1. Architecture:
   User → CloudFront → API Gateway → Lambda
                                        ↓
                                  DynamoDB (URLs)
                                        ↓
                                  Kinesis (analytics)

2. URL Shortening:
   - Generate unique 7-char code (base62)
   - Store mapping: short_code → long_url
   - DynamoDB: Partition key = short_code
   - TTL for expiration (optional)

3. Redirection:
   - Lookup short_code in DynamoDB
   - Return 301 redirect (permanent)
   - Cache in CloudFront (1 hour TTL)
   - Track click (async to Kinesis)

4. Analytics:
   - Kinesis → Lambda → DynamoDB (aggregated)
   - Metrics: Clicks, geography, referrer, device
   - Real-time dashboard (QuickSight)

5. Scalability:
   - DynamoDB on-demand mode
   - CloudFront caching (99% hit rate)
   - Lambda auto-scaling
   - Global tables for multi-region

6. Code Generation:
   ```python
   import hashlib
   import base64
   
   def generate_short_code(long_url):
       # Hash the URL
       hash_object = hashlib.md5(long_url.encode())
       hash_hex = hash_object.hexdigest()
       
       # Convert to base62
       hash_int = int(hash_hex, 16)
       base62 = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
       
       short_code = ""
       while hash_int > 0 and len(short_code) < 7:
           short_code = base62[hash_int % 62] + short_code
           hash_int //= 62
       
       return short_code.ljust(7, '0')
   ```

Capacity Planning:
- Storage: 1B URLs × 500 bytes = 500GB
- Requests: 10K/sec × 86400 = 864M/day
- DynamoDB: 10K RCU, 1K WCU
- Cost: ~$500/month
```

---

### **Scenario 15: Design Rate Limiter**
```
Requirements:
- Limit: 100 requests per minute per user
- Distributed system (multiple servers)
- Low latency (<10ms overhead)
- Accurate counting

Solution:
1. Algorithm: Token Bucket
   - Each user has a bucket with 100 tokens
   - Tokens refill at 100/minute rate
   - Request consumes 1 token
   - Reject if no tokens available

2. Implementation (Redis):
   ```python
   import redis
   import time
   
   redis_client = redis.Redis()
   
   def is_allowed(user_id, limit=100, window=60):
       key = f"rate_limit:{user_id}"
       current_time = int(time.time())
       
       # Use Redis sorted set
       # Remove old entries (outside window)
       redis_client.zremrangebyscore(
           key, 
           0, 
           current_time - window
       )
       
       # Count requests in current window
       request_count = redis_client.zcard(key)
       
       if request_count < limit:
           # Add current request
           redis_client.zadd(key, {current_time: current_time})
           redis_client.expire(key, window)
           return True
       else:
           return False
   ```

3. Architecture:
   API Gateway → Lambda → ElastiCache Redis
                              ↓
                    (Rate limit check)
                              ↓
                    Backend Service

4. Advanced Features:
   - Different limits per tier (free, premium)
   - Burst allowance (short spikes)
   - Distributed rate limiting (Redis Cluster)
   - Graceful degradation (allow if Redis down)

5. Monitoring:
   - Rate limit hit rate
   - Redis latency
   - False positives/negatives
   - User complaints

Performance:
- Latency: 5ms (Redis lookup)
- Throughput: 100K checks/second
- Accuracy: 99.9%
- Cost: $50/month (ElastiCache)
```

---

## 📊 Performance Optimization Scenarios

### **Scenario 16: Optimize API Response Time**
```
Context: API latency at 2 seconds, target <200ms
- Endpoint: GET /api/users/{id}/dashboard
- Database: PostgreSQL
- Current: Multiple sequential queries

Solution:
1. Profiling (Identify bottlenecks):
   ```
   Total: 2000ms
   - Database queries: 1500ms (75%)
     * User data: 200ms
     * Posts: 800ms (N+1 problem)
     * Comments: 500ms
   - External API: 400ms (20%)
   - Processing: 100ms (5%)
   ```

2. Database Optimization:
   a) Fix N+1 queries:
      ```sql
      -- Bad: N+1 queries
      SELECT * FROM users WHERE id = ?;
      SELECT * FROM posts WHERE user_id = ?; -- N times
      
      -- Good: Single query with JOIN
      SELECT u.*, p.*
      FROM users u
      LEFT JOIN posts p ON u.id = p.user_id
      WHERE u.id = ?;
      ```
   
   b) Add indexes:
      ```sql
      CREATE INDEX idx_posts_user_id ON posts(user_id);
      CREATE INDEX idx_comments_post_id ON comments(post_id);
      ```
   
   c) Use connection pooling:
      ```javascript
      const pool = new Pool({
        max: 20,
        idleTimeoutMillis: 30000,
        connectionTimeoutMillis: 2000,
      });
      ```

3. Caching Strategy:
   ```javascript
   async function getUserDashboard(userId) {
     // Check cache first
     const cached = await redis.get(`dashboard:${userId}`);
     if (cached) return JSON.parse(cached);
     
     // Fetch from database
     const data = await fetchFromDB(userId);
     
     // Cache for 5 minutes
     await redis.setex(
       `dashboard:${userId}`, 
       300, 
       JSON.stringify(data)
     );
     
     return data;
   }
   ```

4. Parallel Processing:
   ```javascript
   // Bad: Sequential
   const user = await getUser(userId);
   const posts = await getPosts(userId);
   const comments = await getComments(userId);
   
   // Good: Parallel
   const [user, posts, comments] = await Promise.all([
     getUser(userId),
     getPosts(userId),
     getComments(userId)
   ]);
   ```

5. External API Optimization:
   - Implement timeout (2 seconds)
   - Fallback to cached data
   - Async processing (queue)
   - Circuit breaker pattern

6. Response Optimization:
   - Compress response (gzip)
   - Pagination (limit results)
   - Field selection (only needed fields)
   - CDN for static data

Results:
- Total latency: 2000ms → 180ms (91% improvement)
- Database time: 1500ms → 100ms
- Cache hit rate: 85%
- Throughput: 100 → 1000 requests/second
```

---

## 🎓 Best Practices for Tier 1 Interviews

### **What They're Looking For:**

1. **Scale Thinking**
   - Always consider: "What if this 10x?"
   - Discuss sharding, partitioning, caching
   - Multi-region, multi-AZ by default

2. **Trade-offs**
   - No perfect solution
   - Discuss: Consistency vs Availability
   - Cost vs Performance
   - Complexity vs Maintainability

3. **Real Numbers**
   - Latency: P50, P95, P99
   - Throughput: Requests/second
   - Cost: Monthly AWS bill
   - Scale: Users, data size

4. **Failure Handling**
   - What if database goes down?
   - What if region fails?
   - How to detect and recover?
   - Graceful degradation

5. **Monitoring & Observability**
   - What metrics to track?
   - How to alert?
   - How to debug issues?
   - Post-mortem process

### **Interview Tips:**

```
✅ DO:
- Ask clarifying questions
- Start with high-level design
- Discuss trade-offs
- Mention specific AWS services
- Give real examples from experience
- Think out loud
- Draw diagrams
- Discuss monitoring and alerts

❌ DON'T:
- Jump to implementation details
- Ignore scale requirements
- Forget about failures
- Over-engineer simple problems
- Claim to know everything
- Ignore cost considerations
```

---

## 🚀 Final Preparation

### **Day Before Interview:**
1. Review this document
2. Practice drawing architectures
3. Prepare 3 detailed project stories
4. Review AWS services documentation
5. Get good sleep!

### **During Interview:**
1. Listen carefully to requirements
2. Ask questions before designing
3. Start simple, then scale
4. Discuss trade-offs
5. Be honest about unknowns
6. Show enthusiasm!

---

**Good luck with your Tier 1 company interview! 🎯**

Remember: They're not just testing knowledge, but how you think, communicate, and solve problems at scale.