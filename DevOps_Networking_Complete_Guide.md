# DevOps Networking Complete Guide

## Table of Contents
1. [Networking Fundamentals](#networking-fundamentals)
2. [OSI Model & TCP/IP](#osi-model--tcpip)
3. [IP Addressing & Subnetting](#ip-addressing--subnetting)
4. [DNS (Domain Name System)](#dns-domain-name-system)
5. [Load Balancers](#load-balancers)
6. [Firewalls & Security Groups](#firewalls--security-groups)
7. [VPN & VPC](#vpn--vpc)
8. [Container Networking](#container-networking)
9. [Service Mesh](#service-mesh)
10. [Network Monitoring & Troubleshooting](#network-monitoring--troubleshooting)
11. [Cloud Networking (AWS/Azure/GCP)](#cloud-networking)
12. [DevOps Networking Best Practices](#devops-networking-best-practices)

---

## Networking Fundamentals

### What is Networking in DevOps?
Networking in DevOps involves designing, implementing, and managing network infrastructure that supports:
- **Continuous Integration/Continuous Deployment (CI/CD)**
- **Microservices Architecture**
- **Container Orchestration**
- **Cloud Infrastructure**
- **Security and Compliance**

### Key Networking Concepts

#### 1. **IP Address**
Unique identifier for devices on a network
```
IPv4: 192.168.1.100 (32-bit)
IPv6: 2001:0db8:85a3:0000:0000:8a2e:0370:7334 (128-bit)
```

#### 2. **Port Numbers**
Logical endpoints for network communication
```
Common Ports:
- HTTP: 80
- HTTPS: 443
- SSH: 22
- FTP: 21
- MySQL: 3306
- PostgreSQL: 5432
- MongoDB: 27017
- Redis: 6379
- Kubernetes API: 6443
```

#### 3. **Protocols**
Rules for data transmission
- **TCP** (Transmission Control Protocol): Reliable, connection-oriented
- **UDP** (User Datagram Protocol): Fast, connectionless
- **HTTP/HTTPS**: Web communication
- **SSH**: Secure remote access
- **FTP/SFTP**: File transfer

#### 4. **MAC Address**
Physical address of network interface (48-bit)
```
Example: 00:1A:2B:3C:4D:5E
```

---

## OSI Model & TCP/IP

### OSI Model (7 Layers)

```
┌─────────────────────────────────────────┐
│ 7. Application Layer                    │ ← HTTP, FTP, SSH, DNS
├─────────────────────────────────────────┤
│ 6. Presentation Layer                   │ ← SSL/TLS, Encryption
├─────────────────────────────────────────┤
│ 5. Session Layer                        │ ← Session Management
├─────────────────────────────────────────┤
│ 4. Transport Layer                      │ ← TCP, UDP
├─────────────────────────────────────────┤
│ 3. Network Layer                        │ ← IP, ICMP, Routing
├─────────────────────────────────────────┤
│ 2. Data Link Layer                      │ ← MAC, Switches
├─────────────────────────────────────────┤
│ 1. Physical Layer                       │ ← Cables, Hubs
└─────────────────────────────────────────┘
```

### TCP/IP Model (4 Layers)

```
┌─────────────────────────────────────────┐
│ Application Layer                       │ ← HTTP, FTP, SSH, DNS
├─────────────────────────────────────────┤
│ Transport Layer                         │ ← TCP, UDP
├─────────────────────────────────────────┤
│ Internet Layer                          │ ← IP, ICMP
├─────────────────────────────────────────┤
│ Network Access Layer                    │ ← Ethernet, WiFi
└─────────────────────────────────────────┘
```

### TCP Three-Way Handshake
```
Client                          Server
  │                               │
  │──────── SYN ─────────────────>│
  │                               │
  │<─────── SYN-ACK ──────────────│
  │                               │
  │──────── ACK ─────────────────>│
  │                               │
  │     Connection Established    │
```

---

## IP Addressing & Subnetting

### IPv4 Address Classes

| Class | Range | Default Mask | Usage |
|-------|-------|--------------|-------|
| A | 1.0.0.0 - 126.255.255.255 | 255.0.0.0 (/8) | Large networks |
| B | 128.0.0.0 - 191.255.255.255 | 255.255.0.0 (/16) | Medium networks |
| C | 192.0.0.0 - 223.255.255.255 | 255.255.255.0 (/24) | Small networks |
| D | 224.0.0.0 - 239.255.255.255 | - | Multicast |
| E | 240.0.0.0 - 255.255.255.255 | - | Reserved |

### Private IP Ranges (RFC 1918)
```
10.0.0.0/8        (10.0.0.0 - 10.255.255.255)      - 16,777,216 addresses
172.16.0.0/12     (172.16.0.0 - 172.31.255.255)    - 1,048,576 addresses
192.168.0.0/16    (192.168.0.0 - 192.168.255.255)  - 65,536 addresses
```

### CIDR Notation (Classless Inter-Domain Routing)
```
192.168.1.0/24
│           │
│           └─ Subnet mask (24 bits for network)
└─ Network address

/24 = 255.255.255.0  → 256 addresses (254 usable)
/25 = 255.255.255.128 → 128 addresses (126 usable)
/26 = 255.255.255.192 → 64 addresses (62 usable)
/27 = 255.255.255.224 → 32 addresses (30 usable)
/28 = 255.255.255.240 → 16 addresses (14 usable)
```

### Subnetting Example
```
Network: 192.168.1.0/24
Need 4 subnets:

Subnet 1: 192.168.1.0/26   (192.168.1.0 - 192.168.1.63)
Subnet 2: 192.168.1.64/26  (192.168.1.64 - 192.168.1.127)
Subnet 3: 192.168.1.128/26 (192.168.1.128 - 192.168.1.191)
Subnet 4: 192.168.1.192/26 (192.168.1.192 - 192.168.1.255)

Each subnet: 64 addresses (62 usable)
```

### Special IP Addresses
```
0.0.0.0         - Default route
127.0.0.1       - Loopback (localhost)
255.255.255.255 - Broadcast
169.254.x.x     - APIPA (Automatic Private IP Addressing)
```

---

## DNS (Domain Name System)

### DNS Hierarchy
```
                    Root (.)
                       │
        ┌──────────────┼──────────────┐
       .com           .org           .net
        │              │              │
    example.com    wikipedia.org   github.net
        │
    www.example.com
```

### DNS Record Types

| Record | Purpose | Example |
|--------|---------|---------|
| **A** | IPv4 address | example.com → 192.168.1.1 |
| **AAAA** | IPv6 address | example.com → 2001:db8::1 |
| **CNAME** | Canonical name (alias) | www → example.com |
| **MX** | Mail exchange | mail.example.com |
| **TXT** | Text records | SPF, DKIM records |
| **NS** | Name server | ns1.example.com |
| **SOA** | Start of authority | Zone information |
| **PTR** | Reverse DNS | IP → domain name |
| **SRV** | Service record | _service._proto.name |

### DNS Resolution Process
```
1. User types: www.example.com
2. Browser checks cache
3. Query local DNS resolver
4. Query root DNS server
5. Query TLD (.com) server
6. Query authoritative DNS server
7. Return IP address
8. Browser connects to IP
```

### DNS Commands
```bash
# Query DNS records
nslookup example.com
dig example.com
host example.com

# Specific record type
dig example.com A
dig example.com MX
dig example.com TXT

# Reverse DNS lookup
dig -x 8.8.8.8

# Trace DNS path
dig +trace example.com

# Check DNS propagation
nslookup example.com 8.8.8.8
```

### DNS in DevOps
```yaml
# Kubernetes DNS example
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
    - port: 80
# Accessible as: my-service.default.svc.cluster.local
```

---

## Load Balancers

### Types of Load Balancers

#### 1. **Layer 4 Load Balancer (Transport Layer)**
- Routes based on IP and port
- Fast, simple
- No content inspection
```
Client → Load Balancer → Server (based on IP:Port)
```

#### 2. **Layer 7 Load Balancer (Application Layer)**
- Routes based on content (URL, headers, cookies)
- Advanced routing rules
- SSL termination
```
Client → Load Balancer → Server (based on HTTP headers/path)
```

### Load Balancing Algorithms

#### 1. **Round Robin**
```
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1 (cycle repeats)
```

#### 2. **Least Connections**
```
Routes to server with fewest active connections
```

#### 3. **IP Hash**
```
Hash(Client IP) → Consistent server assignment
```

#### 4. **Weighted Round Robin**
```
Server 1 (weight: 3) → Gets 3x more requests
Server 2 (weight: 1) → Gets 1x requests
```

### Load Balancer Configuration Examples

#### Nginx Load Balancer
```nginx
upstream backend {
    least_conn;  # Load balancing method
    
    server backend1.example.com:8080 weight=3;
    server backend2.example.com:8080 weight=1;
    server backend3.example.com:8080 backup;
}

server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

#### HAProxy Configuration
```
frontend http_front
    bind *:80
    default_backend http_back

backend http_back
    balance roundrobin
    server server1 192.168.1.10:8080 check
    server server2 192.168.1.11:8080 check
    server server3 192.168.1.12:8080 check backup
```

### Health Checks
```yaml
# Kubernetes health check example
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

## Firewalls & Security Groups

### Firewall Types

#### 1. **Stateless Firewall**
- Examines each packet independently
- No connection tracking
- Faster but less secure

#### 2. **Stateful Firewall**
- Tracks connection state
- Allows return traffic automatically
- More secure

### Firewall Rules Structure
```
Rule: [Action] [Protocol] [Source] [Destination] [Port]

Examples:
ALLOW TCP 192.168.1.0/24 ANY 443
DENY  TCP ANY 10.0.0.5 22
ALLOW UDP 0.0.0.0/0 ANY 53
```

### iptables (Linux Firewall)
```bash
# View rules
sudo iptables -L -n -v

# Allow SSH
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow HTTP/HTTPS
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Allow established connections
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Drop all other incoming
sudo iptables -P INPUT DROP

# Save rules
sudo iptables-save > /etc/iptables/rules.v4
```

### AWS Security Groups
```yaml
# Inbound Rules
Type        Protocol  Port Range  Source
SSH         TCP       22          0.0.0.0/0
HTTP        TCP       80          0.0.0.0/0
HTTPS       TCP       443         0.0.0.0/0
Custom TCP  TCP       8080        sg-12345678

# Outbound Rules
Type        Protocol  Port Range  Destination
All traffic All       All         0.0.0.0/0
```

### Network ACLs (NACLs)
```
Stateless firewall at subnet level

Rule #  Type        Protocol  Port    Source          Allow/Deny
100     HTTP        TCP       80      0.0.0.0/0       ALLOW
110     HTTPS       TCP       443     0.0.0.0/0       ALLOW
120     SSH         TCP       22      10.0.0.0/16     ALLOW
*       All         All       All     0.0.0.0/0       DENY
```

---

## VPN & VPC

### VPN (Virtual Private Network)

#### Types of VPN

1. **Site-to-Site VPN**
```
Office Network ←→ VPN Tunnel ←→ Cloud Network
```

2. **Remote Access VPN**
```
Remote User ←→ VPN Client ←→ Corporate Network
```

#### VPN Protocols
- **IPSec**: Secure IP communication
- **OpenVPN**: Open-source VPN
- **WireGuard**: Modern, fast VPN
- **L2TP/IPSec**: Layer 2 Tunneling Protocol
- **PPTP**: Point-to-Point Tunneling (legacy)

#### OpenVPN Configuration Example
```bash
# Server configuration
port 1194
proto udp
dev tun
ca ca.crt
cert server.crt
key server.key
dh dh2048.pem
server 10.8.0.0 255.255.255.0
push "route 192.168.1.0 255.255.255.0"
keepalive 10 120
cipher AES-256-CBC
user nobody
group nogroup
persist-key
persist-tun
status openvpn-status.log
verb 3
```

### VPC (Virtual Private Cloud)

#### VPC Architecture
```
┌─────────────────────────────────────────────────────────┐
│                    VPC (10.0.0.0/16)                    │
│                                                         │
│  ┌──────────────────────┐  ┌──────────────────────┐   │
│  │  Public Subnet       │  │  Private Subnet      │   │
│  │  10.0.1.0/24         │  │  10.0.2.0/24         │   │
│  │                      │  │                      │   │
│  │  ┌────────────┐      │  │  ┌────────────┐     │   │
│  │  │ Web Server │      │  │  │  Database  │     │   │
│  │  └────────────┘      │  │  └────────────┘     │   │
│  │         │            │  │         │           │   │
│  └─────────┼────────────┘  └─────────┼───────────┘   │
│            │                         │               │
│     ┌──────▼──────┐           ┌──────▼──────┐       │
│     │ Internet GW │           │  NAT Gateway │       │
│     └─────────────┘           └─────────────┘       │
└─────────────────────────────────────────────────────────┘
```

#### VPC Components

1. **Subnets**
```
Public Subnet:  Has route to Internet Gateway
Private Subnet: No direct internet access
```

2. **Route Tables**
```
Destination      Target
10.0.0.0/16      local
0.0.0.0/0        igw-12345678  (Internet Gateway)
```

3. **Internet Gateway (IGW)**
```
Allows VPC resources to access internet
```

4. **NAT Gateway**
```
Allows private subnet resources to access internet
(outbound only)
```

5. **VPC Peering**
```
VPC A (10.0.0.0/16) ←→ VPC B (172.16.0.0/16)
```

#### Terraform VPC Example
```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true
  
  tags = {
    Name = "public-subnet"
  }
}

resource "aws_subnet" "private" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = "us-east-1a"
  
  tags = {
    Name = "private-subnet"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = {
    Name = "main-igw"
  }
}
```

---

## Container Networking

### Docker Networking

#### Network Drivers

1. **Bridge (Default)**
```bash
# Default network for containers
docker network create my-bridge-network
docker run -d --network my-bridge-network nginx
```

2. **Host**
```bash
# Container uses host network stack
docker run -d --network host nginx
```

3. **None**
```bash
# No networking
docker run -d --network none nginx
```

4. **Overlay**
```bash
# Multi-host networking (Docker Swarm)
docker network create -d overlay my-overlay-network
```

#### Docker Network Commands
```bash
# List networks
docker network ls

# Inspect network
docker network inspect bridge

# Create custom network
docker network create --driver bridge --subnet 172.18.0.0/16 my-network

# Connect container to network
docker network connect my-network container-name

# Disconnect container
docker network disconnect my-network container-name

# Remove network
docker network rm my-network
```

#### Docker Compose Networking
```yaml
version: '3.8'
services:
  web:
    image: nginx
    networks:
      - frontend
    ports:
      - "80:80"
  
  app:
    image: myapp
    networks:
      - frontend
      - backend
  
  db:
    image: postgres
    networks:
      - backend
    environment:
      POSTGRES_PASSWORD: secret

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # No external access
```

### Kubernetes Networking

#### Pod Networking
```
Every Pod gets its own IP address
Pods can communicate without NAT
```

#### Service Types

1. **ClusterIP (Default)**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
```

2. **NodePort**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080  # Accessible on all nodes
```

3. **LoadBalancer**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
```

4. **ExternalName**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-service
spec:
  type: ExternalName
  externalName: api.example.com
```

#### Network Policies
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

#### Ingress Controller
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - host: example.com
      http:
        paths:
          - path: /app1
            pathType: Prefix
            backend:
              service:
                name: app1-service
                port:
                  number: 80
          - path: /app2
            pathType: Prefix
            backend:
              service:
                name: app2-service
                port:
                  number: 80
```

---

## Service Mesh

### What is Service Mesh?
Infrastructure layer for managing service-to-service communication in microservices.

### Popular Service Mesh Solutions
- **Istio**
- **Linkerd**
- **Consul Connect**
- **AWS App Mesh**

### Istio Architecture
```
┌─────────────────────────────────────────────┐
│           Control Plane (istiod)            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  Pilot   │  │  Citadel │  │  Galley  │  │
│  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
   ┌────▼────┐  ┌────▼────┐  ┌────▼────┐
   │ Service │  │ Service │  │ Service │
   │    A    │  │    B    │  │    C    │
   │ + Envoy │  │ + Envoy │  │ + Envoy │
   └─────────┘  └─────────┘  └─────────┘
```

### Service Mesh Features
- **Traffic Management**: Routing, load balancing
- **Security**: mTLS, authentication
- **Observability**: Metrics, tracing, logging
- **Resilience**: Retries, timeouts, circuit breakers

### Istio Virtual Service Example
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews-route
spec:
  hosts:
    - reviews
  http:
    - match:
        - headers:
            user:
              exact: "premium"
      route:
        - destination:
            host: reviews
            subset: v2
    - route:
        - destination:
            host: reviews
            subset: v1
```

---

## Network Monitoring & Troubleshooting

### Essential Network Commands

#### Linux/Unix Commands
```bash
# Check network interfaces
ip addr show
ifconfig

# Check routing table
ip route show
route -n

# Test connectivity
ping google.com
ping -c 4 8.8.8.8

# Trace route
traceroute google.com
tracepath google.com

# DNS lookup
nslookup google.com
dig google.com
host google.com

# Check open ports
netstat -tuln
ss -tuln
lsof -i :80

# Network statistics
netstat -s
ss -s

# Check connections
netstat -an | grep ESTABLISHED
ss -tan

# Packet capture
tcpdump -i eth0
tcpdump -i eth0 port 80

# Bandwidth monitoring
iftop
nethogs
vnstat

# Check firewall rules
iptables -L -n -v
ufw status

# Test port connectivity
telnet example.com 80
nc -zv example.com 80

# HTTP requests
curl -I https://example.com
wget --spider https://example.com

# Network performance
iperf3 -s  # Server
iperf3 -c server-ip  # Client

# ARP table
arp -a
ip neigh show

# MTU discovery
ping -M do -s 1472 google.com
```

#### Windows Commands
```powershell
# Check network configuration
ipconfig /all

# Release/renew IP
ipconfig /release
ipconfig /renew

# Flush DNS cache
ipconfig /flushdns

# Test connectivity
ping google.com
Test-NetConnection google.com

# Trace route
tracert google.com

# Check open ports
netstat -ano
Get-NetTCPConnection

# DNS lookup
nslookup google.com
Resolve-DnsName google.com

# Test port
Test-NetConnection -ComputerName example.com -Port 443

# Network statistics
netstat -s

# Route table
route print
Get-NetRoute
```

### Network Troubleshooting Workflow

```
1. Verify Physical Connectivity
   └─> Check cables, lights, power

2. Check IP Configuration
   └─> ip addr / ipconfig

3. Test Local Connectivity
   └─> ping gateway

4. Test DNS Resolution
   └─> nslookup / dig

5. Test External Connectivity
   └─> ping 8.8.8.8

6. Check Routing
   └─> traceroute / tracert

7. Verify Firewall Rules
   └─> iptables / security groups

8. Check Application Logs
   └─> Application-specific logs
```

### Monitoring Tools

#### 1. **Prometheus + Grafana**
```yaml
# Prometheus config
scrape_configs:
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['localhost:9100']
```

#### 2. **ELK Stack (Elasticsearch, Logstash, Kibana)**
```yaml
# Logstash config
input {
  beats {
    port => 5044
  }
}

filter {
  grok {
    match => { "message" => "%{COMBINEDAPACHELOG}" }
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
  }
}
```

#### 3. **Nagios**
```
# Check HTTP service
define service {
    use                     generic-service
    host_name               webserver
    service_description     HTTP
    check_command           check_http
}
```

---

## Cloud Networking

### AWS Networking Services

#### 1. **VPC (Virtual Private Cloud)**
```
- Isolated network environment
- Subnets, route tables, gateways
- Security groups, NACLs
```

#### 2. **Route 53 (DNS)**
```
- Domain registration
- DNS routing
- Health checks
- Traffic policies
```

#### 3. **CloudFront (CDN)**
```
- Content delivery network
- Edge locations worldwide
- DDoS protection
```

#### 4. **Elastic Load Balancing**
```
- Application Load Balancer (Layer 7)
- Network Load Balancer (Layer 4)
- Gateway Load Balancer
```

#### 5. **Direct Connect**
```
- Dedicated network connection
- On-premises to AWS
```

#### 6. **Transit Gateway**
```
- Connect multiple VPCs
- Hub-and-spoke architecture
```

### Azure Networking Services

#### 1. **Virtual Network (VNet)**
```
- Azure's VPC equivalent
- Subnets, NSGs, route tables
```

#### 2. **Azure Load Balancer**
```
- Layer 4 load balancing
- Internal and public
```

#### 3. **Application Gateway**
```
- Layer 7 load balancer
- WAF capabilities
```

#### 4. **Azure DNS**
```
- DNS hosting service
```

#### 5. **ExpressRoute**
```
- Private connection to Azure
```

### GCP Networking Services

#### 1. **VPC Network**
```
- Global VPC
- Subnets are regional
```

#### 2. **Cloud Load Balancing**
```
- Global load balancing
- HTTP(S), TCP/SSL, UDP
```

#### 3. **Cloud CDN**
```
- Content delivery
```

#### 4. **Cloud DNS**
```
- Managed DNS service
```

---

## DevOps Networking Best Practices

### 1. **Infrastructure as Code**
```hcl
# Terraform example
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  
  tags = {
    Name        = "main-vpc"
    Environment = "production"
    ManagedBy   = "terraform"
  }
}
```

### 2. **Network Segmentation**
```
┌─────────────────────────────────────┐
│  DMZ (Public Subnet)                │
│  - Load Balancers                   │
│  - Bastion Hosts                    │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  Application Tier (Private Subnet)  │
│  - Application Servers              │
│  - Container Orchestration          │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  Data Tier (Private Subnet)         │
│  - Databases                        │
│  - Cache Servers                    │
└─────────────────────────────────────┘
```

### 3. **Security Best Practices**
```
✅ Use private subnets for sensitive resources
✅ Implement least privilege access
✅ Enable encryption in transit (TLS/SSL)
✅ Use VPN for remote access
✅ Implement network monitoring
✅ Regular security audits
✅ Use security groups/NACLs effectively
✅ Enable logging (VPC Flow Logs)
```

### 4. **High Availability**
```
- Multi-AZ deployment
- Load balancing
- Auto-scaling
- Health checks
- Failover mechanisms
```

### 5. **Monitoring and Alerting**
```yaml
# Prometheus alert example
groups:
  - name: network_alerts
    rules:
      - alert: HighNetworkLatency
        expr: network_latency_ms > 100
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High network latency detected"
```

### 6. **Documentation**
```
- Network diagrams
- IP address management (IPAM)
- DNS records documentation
- Firewall rules documentation
- Change management process
```

### 7. **Automation**
```bash
# Ansible network automation example
- name: Configure network interface
  nmcli:
    conn_name: eth0
    type: ethernet
    ip4: 192.168.1.100/24
    gw4: 192.168.1.1
    state: present
```

### 8. **Cost Optimization**
```
- Right-size network resources
- Use NAT Gateway efficiently
- Optimize data transfer
- Monitor bandwidth usage
- Use VPC endpoints for AWS services
```

---

## Common Network Issues & Solutions

### Issue 1: Cannot Connect to Service
```bash
# Troubleshooting steps
1. Check if service is running
   systemctl status nginx

2. Check if port is listening
   netstat -tuln | grep 80

3. Check firewall rules
   iptables -L -n

4. Check security groups (cloud)

5. Test connectivity
   telnet localhost 80
   curl localhost:80
```

### Issue 2: Slow Network Performance
```bash
# Diagnosis
1. Check bandwidth
   iftop

2. Check packet loss
   ping -c 100 target

3. Check MTU
   ping -M do -s 1472 target

4. Check DNS resolution time
   time nslookup example.com

5. Network trace
   traceroute target
```

### Issue 3: DNS Resolution Failure
```bash
# Solutions
1. Check DNS configuration
   cat /etc/resolv.conf

2. Test DNS servers
   nslookup example.com 8.8.8.8

3. Flush DNS cache
   sudo systemd-resolve --flush-caches

4. Check /etc/hosts
   cat /etc/hosts
```

---

## Summary

### Key Takeaways for DevOps Engineers

1. **Understand OSI/TCP-IP models** - Foundation of networking
2. **Master IP addressing and subnetting** - Essential for network design
3. **Know DNS inside out** - Critical for service discovery
4. **Implement proper security** - Firewalls, security groups, NACLs
5. **Use load balancers effectively** - High availability and scalability
6. **Embrace Infrastructure as Code** - Terraform, CloudFormation
7. **Monitor network performance** - Prometheus, Grafana, CloudWatch
8. **Understand container networking** - Docker, Kubernetes
9. **Learn cloud networking** - AWS VPC, Azure VNet, GCP VPC
10. **Practice troubleshooting** - Essential skill for production issues

### Recommended Learning Path
```
1. Networking Fundamentals (2-3 weeks)
2. Linux Networking (1-2 weeks)
3. Cloud Networking (2-3 weeks)
4. Container Networking (1-2 weeks)
5. Service Mesh (1 week)
6. Monitoring & Troubleshooting (Ongoing)
```

---

**Created for DevOps Learning | Last Updated: 2026**