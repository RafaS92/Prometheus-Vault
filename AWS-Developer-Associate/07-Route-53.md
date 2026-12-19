
# DNS and Amazon Route 53

## 1. What Is DNS?

**DNS (Domain Name System)** translates human-readable domain names into IP addresses that computers use to communicate.

Example:
- Domain: `www.google.com`
- IP Address: `172.217.18.36` (example; actual IPs can vary)

DNS is a fundamental part of the internet because users can access websites using names instead of remembering IP addresses.

### DNS Hierarchy

DNS uses a hierarchical naming structure:

```text
Root (.)
  └── .com (Top-Level Domain)
       └── example.com (Domain)
            ├── www.example.com (Subdomain)
            └── api.example.com (Subdomain)
```

### How DNS Resolution Works

1. A user enters `example.com` in a browser.
2. The device checks its DNS cache.
3. If necessary, a recursive DNS resolver looks up the domain.
4. The resolver queries DNS servers to obtain the IP address.
5. The browser connects to the server using that IP address.

**Important:** DNS resolves names to addresses. It does not directly transfer the website's content.

---

## 2. Amazon Route 53

**Amazon Route 53** is AWS's highly available, scalable, fully managed DNS service.

### Main Features

- **Authoritative DNS:** Stores and manages DNS records for domains.
- **Domain Registration:** Allows purchasing and managing domain names.
- **Health Checks:** Monitors endpoints and application availability.
- **DNS Routing:** Directs users toward appropriate resources based on routing policies.
- **Availability:** Provides a 100% availability SLA for its authoritative DNS service.

**Why Route 53?** DNS traditionally uses port **53** (UDP and TCP).

### Authoritative DNS

An authoritative DNS server provides DNS records for domains it manages.

Example:

```text
User requests example.com
         |
         v
DNS Resolver
         |
         v
Amazon Route 53
         |
         v
Returns 54.22.33.44
         |
         v
Browser connects to EC2
```

Route 53 provides the DNS response, while the EC2 instance handles the application request.

### Hosted Zones

A **Hosted Zone** is a container for DNS records belonging to a domain.

Two types:

- **Public Hosted Zone:** Resolves domain names over the public internet.
- **Private Hosted Zone:** Resolves domain names within associated VPCs.

---

## 3. Route 53 DNS Record Types

DNS records define how domain names are resolved.

| Record | Purpose | Example |
|---|---|---|
| A | Maps a domain to an IPv4 address | `example.com → 192.0.2.1` |
| AAAA | Maps a domain to an IPv6 address | `example.com → 2001:db8::1` |
| CNAME | Maps a domain to another domain name | `www.example.com → example.com` |
| NS | Identifies authoritative name servers for a domain or delegated zone | `example.com → ns-123.awsdns.com` |

### CNAME Records

A **CNAME (Canonical Name)** creates an alias from one hostname to another.

Example:

```text
www.example.com
       |
       v
example.com
       |
       v
192.0.2.1
```

Important characteristics:

- A CNAME points to another hostname, not directly to an IP address.
- The destination must ultimately resolve to an address for normal website access.
- A CNAME cannot be created at the zone apex (`example.com`).
- It can be created for subdomains (`www.example.com`).

### NS Records

**NS (Name Server)** records identify which DNS servers are authoritative for a domain or delegated subdomain.

They allow DNS resolvers to locate the servers responsible for providing DNS answers.

---

## 4. DNS TTL (Time to Live)

**TTL** specifies how long DNS resolvers can cache a DNS record before requesting a fresh answer.

### High vs. Low TTL

| Feature | High TTL (24 hours) | Low TTL (60 seconds) |
|---|---|---|
| DNS queries | Fewer | More |
| Route 53 query costs | Potentially lower | Potentially higher |
| DNS changes | Slower to propagate through caches | Faster to be reflected |
| Best for | Stable DNS records | Frequently changing records |

### Example

```text
example.com → 192.0.2.1
TTL = 3600 seconds
```

The DNS resolver can cache the response for up to **1 hour**.

If the IP address changes during that hour, the resolver may continue returning the old address until its cached record expires.

**Important:** TTL controls DNS caching, not the duration of an HTTP connection.

In Route 53, TTL is configured for standard DNS records. Alias records use the target resource's applicable TTL behavior.

---

## 5. Route 53 Alias Records

An **Alias Record** is an AWS Route 53 feature that allows a domain to point to supported AWS resources or another record in the same hosted zone.

Example:

```text
example.com
     |
     v
Route 53 Alias Record
     |
     v
Application Load Balancer
     |
     v
EC2 Instances
```

### Advantages

- Can be used at the **zone apex** (`example.com`).
- Automatically follows changes to supported AWS resource addresses.
- Does not require manually updating IP addresses.
- Can point to supported AWS resources such as load balancers and CloudFront.
- Uses A or AAAA record types for IPv4 or IPv6 resolution.

### Alias vs. CNAME

| Feature | Alias | CNAME |
|---|---|---|
| AWS-specific feature | Yes | No |
| Supports zone apex | Yes | No |
| Points to supported AWS resources | Yes | Yes, through their DNS names |
| Can point to an EC2 public DNS name | No | Yes, for a subdomain |
| TTL configuration | Managed based on target | Configurable |
| Automatically follows target IP changes | Yes | Through normal DNS resolution |

**Key difference:** Alias records support root domains and integrate directly with supported AWS resources, whereas CNAME records are standard DNS hostname aliases.

### Supported Alias Targets

- Elastic Load Balancers (ALB, NLB, Classic)
- Amazon CloudFront distributions
- Amazon API Gateway
- AWS Elastic Beanstalk environments
- Amazon S3 static website endpoints
- VPC Interface Endpoints
- AWS Global Accelerator
- Another Route 53 record in the same hosted zone

**Limitation:** You cannot directly create an Alias record targeting an EC2 instance's public DNS name. Use an A record with an Elastic IP or place the instance behind a supported load balancer.

---

## 6. Route 53 Routing Policies

**Routing policies** determine how Route 53 responds to DNS queries when multiple destinations are available.

| Policy | Description | Use Case |
|---|---|---|
| Simple | Returns configured DNS values without advanced routing decisions | Single application endpoint |
| Weighted | Distributes DNS responses according to assigned weights | Canary deployments, traffic splitting |
| Failover | Uses a secondary destination if the primary becomes unhealthy | Disaster recovery |
| Latency-Based | Selects the AWS Region with the lowest measured latency | Global applications |
| Geolocation | Routes based on the user's geographic location | Country-specific applications |
| Multi-Value Answer | Returns multiple healthy IP addresses | Basic DNS-level distribution |
| Geoproximity | Routes based on geographic proximity, optionally adjusted with bias | Regional traffic control |

### Example: Weighted Routing

```text
example.com
     |
     v
Route 53
     |
     ├── 80% weight → Server A
     |
     └── 20% weight → Server B
```

Useful for gradually releasing a new application version.

**Important:** Weighted routing applies to DNS response selection, not necessarily the exact percentage of HTTP requests, because DNS caching affects traffic distribution.

### Example: Failover Routing

```text
                 Route 53
                     |
               Health Check
                     |
          +----------+----------+
          |                     |
       Healthy                Unhealthy
          |                     |
          v                     v
     Primary Server       Backup Server
```

The backup destination is selected when the primary destination is considered unhealthy.

DNS caching means clients may temporarily continue using previously resolved addresses.

---

## 7. Route 53 Health Checks

**Health Checks** monitor resource availability and can support automatic DNS failover.

### Types of Health Checks

**1. Endpoint Health Checks**

Monitor publicly reachable endpoints using:

- HTTP
- HTTPS
- TCP

Example: Check whether a web server responds successfully.

**2. Calculated Health Checks**

Combine results from multiple health checks into one overall health status.

Example:

```text
Application Health
       |
       ├── API Health
       ├── Database Proxy Health
       └── Web Server Health
```

A calculated health check can evaluate whether a configured number of child checks are healthy.

**3. CloudWatch Alarm Health Checks**

Use the state of an Amazon CloudWatch alarm to determine health.

Useful for resources that cannot be checked directly over the public internet.

Examples:

- DynamoDB throttling
- RDS performance metrics
- Custom application metrics
- Private infrastructure health indicators

### Route 53 and CloudWatch

Route 53 publishes health-check metrics to **Amazon CloudWatch**, allowing you to monitor health and configure alarms.

### Automated DNS Failover

1. Route 53 monitors the primary resource.
2. The health check detects a failure.
3. Route 53 determines that the primary resource is unhealthy.
4. DNS responses direct users to the healthy secondary resource.
5. When the primary recovers, DNS responses can return to it.

**Important:** Standard Route 53 HTTP/HTTPS/TCP health checkers require publicly reachable endpoints. CloudWatch-based health checks can help monitor private resources indirectly.

---

## 8. Key Concepts to Remember

- **DNS:** Translates domain names into IP addresses.
- **Route 53:** AWS-managed DNS, domain registration, routing, and health checking.
- **Hosted Zone:** Container for a domain's DNS records.
- **A / AAAA:** Map hostnames to IPv4 / IPv6 addresses.
- **CNAME:** Maps one hostname to another hostname.
- **NS:** Identifies authoritative DNS servers.
- **TTL:** Determines how long DNS responses can be cached.
- **Alias:** Route 53-specific feature for supported AWS targets and same-zone records.
- **Routing Policies:** Control which DNS answers are returned.
- **Health Checks:** Monitor availability and support DNS failover.
