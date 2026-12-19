
# AWS VPC and Networking

## 1. Virtual Private Cloud (VPC)

A **VPC (Virtual Private Cloud)** is a logically isolated virtual network in AWS where you deploy resources such as EC2 instances and databases.

- **Regional resource:** A VPC belongs to one AWS Region.
- Provides control over IP addresses, subnets, routing, and network security.
- Can contain multiple subnets across different Availability Zones (AZs).

### Subnets

A **subnet** is a partition of a VPC's IP address range.

- **Availability Zone resource:** Each subnet belongs to exactly one AZ.
- Subnets organize resources and control network routing.
- A VPC can have multiple public and private subnets.

| Public Subnet | Private Subnet |
|---|---|
| Has a route to an Internet Gateway | Does not have a direct route to an Internet Gateway |
| Can host internet-facing resources | Hosts resources that should not be directly accessible from the internet |
| Example: Public web server | Example: Private application server or database |

**Important:** An EC2 instance in a public subnet also needs a public IP address and appropriate security rules to be directly reachable from the internet.

### Route Tables

A **route table** contains rules that determine where network traffic is directed.

- Associated with one or more subnets.
- Determines how traffic travels within the VPC or to external networks.
- A public subnet typically routes internet traffic (`0.0.0.0/0`) to an Internet Gateway.
- A private subnet may route outbound internet traffic to a NAT Gateway.

## 2. Internet Gateway (IGW)

An **Internet Gateway** connects a VPC to the internet.

- Attached at the **VPC level**.
- Enables internet communication for resources with appropriate public IP addresses and routes.
- A public subnet requires a route to an IGW.

**Example:**

A public EC2 web server receives HTTPS requests from users through an Internet Gateway, provided its security rules allow the traffic.

## 3. NAT Gateway and NAT Instance

**NAT (Network Address Translation)** enables resources in private subnets to initiate outbound internet connections without allowing unsolicited inbound internet connections.

### NAT Gateway

- AWS-managed service.
- Commonly deployed in a public subnet.
- Uses an Elastic IP address for internet-bound IPv4 traffic through an Internet Gateway.
- Private subnets route outbound traffic to the NAT Gateway.
- AWS handles its infrastructure and scaling.

### NAT Instance

- An EC2 instance configured to perform NAT.
- Self-managed, requiring maintenance, scaling, and availability management.
- Offers more configuration flexibility but increases operational complexity.

### Example

A private EC2 instance needs to download software updates.

```text
Private EC2 Instance
        |
        v
Private Subnet Route Table
        |
        v
NAT Gateway (Public Subnet)
        |
        v
Internet Gateway
        |
        v
Internet
```

The instance can initiate the download and receive the response while remaining inaccessible to unsolicited inbound internet connections.

**Key distinction:**

- **Internet Gateway:** Enables direct internet connectivity for properly configured public resources.
- **NAT Gateway:** Enables outbound internet access for private resources without exposing them to direct inbound connections.

## 4. Network ACLs (NACLs) and Security Groups

Both provide network-level security, but operate at different layers.

### Network Access Control List (NACL)

A **NACL** acts as a firewall at the subnet boundary.

- Controls inbound and outbound traffic.
- Supports both **ALLOW** and **DENY** rules.
- **Stateless:** Return traffic must be explicitly permitted by applicable rules.
- Evaluates rules in numerical order, starting with the lowest number.
- Rules can match IP address ranges, protocols, and port ranges.
- Automatically applies to resources in its associated subnets, for traffic crossing the subnet boundary.

### Security Groups

A **Security Group** is a virtual firewall associated with network interfaces (ENIs), commonly used by EC2 instances.

- Controls inbound and outbound traffic.
- Supports **ALLOW rules only**.
- **Stateful:** Return traffic for an allowed connection is automatically permitted.
- Rules can reference IP address ranges and other security groups.
- Evaluates all applicable rules collectively rather than by rule priority.

### NACL vs. Security Group

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | ENI / Instance | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and deny |
| Return traffic | Automatically allowed | Must be explicitly allowed |
| Rule evaluation | All rules together | Lowest rule number first |
| Rule references | IP ranges and security groups | IP ranges |
| Application | Associated with an ENI | Associated with a subnet |

### Example: HTTPS Traffic

A client connects to an EC2 web server using HTTPS (TCP port 443).

**Security Group:**
- Inbound: Allow TCP 443.
- Return traffic is automatically allowed because security groups are stateful.

**NACL:**
- Inbound: Allow TCP 443.
- Outbound: Allow the appropriate ephemeral destination ports for returning traffic.
- Both directions must be permitted because NACLs are stateless.

**Remember:** Security Groups protect individual network interfaces, while NACLs provide an additional layer of subnet-level protection.

## 5. VPC Endpoints

A **VPC Endpoint** allows resources in a VPC to access supported AWS services privately without requiring an Internet Gateway or NAT Gateway.

Benefits:
- Traffic can remain on the AWS network rather than traversing the public internet.
- Reduces exposure to the public internet.
- Can avoid NAT Gateway charges for supported service traffic.
- May improve network performance, although lower latency is not guaranteed.

### Types of VPC Endpoints

| Feature | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| Common services | S3 and DynamoDB | Many AWS services, including CloudWatch |
| Implementation | Route table entries | Private ENIs with private IP addresses |
| Technology | Gateway endpoint | AWS PrivateLink |
| Security | Endpoint policies | Security groups and supported endpoint policies |
| Pricing | No additional hourly or data processing charge | Typically hourly and data processing charges |

**Note:** S3 and DynamoDB also support interface endpoints.

### Gateway Endpoint

Provides private connectivity to supported services through VPC routing.

Example:

```text
Private EC2
    |
    v
VPC Route Table
    |
    v
Gateway Endpoint
    |
    v
Amazon S3
```

### Interface Endpoint

Creates an **ENI (Elastic Network Interface)** with a private IP address in selected subnets.

Example:

```text
Private EC2
    |
    v
Interface VPC Endpoint (ENI)
    |
    v
Amazon CloudWatch
```

An interface endpoint can be protected using Security Groups.

## 6. VPC Endpoint Policies

A **VPC Endpoint Policy** is a JSON-based resource policy that controls which requests may pass through a supported VPC endpoint.

- Specifies permitted or denied principals, actions, and resources.
- Adds an additional layer of access control.
- Does not replace IAM policies or service-specific resource policies.
- A request must satisfy all applicable authorization policies.

For example, an endpoint policy could allow access only to a specific S3 bucket.

### Endpoint Policy vs. S3 Bucket Policy

| VPC Endpoint Policy | S3 Bucket Policy |
|---|---|
| Controls access through an endpoint | Controls access to an S3 bucket |
| Attached to a supported VPC endpoint | Attached to an S3 bucket |
| Can restrict accessible resources and actions | Can restrict requests to specified VPCs or endpoints |

**Example:** An endpoint policy allows access to an S3 bucket, but the bucket policy explicitly denies the request. The request is denied.

## 7. Restricting S3 Access with VPC Endpoint Conditions

S3 bucket policies can restrict access to requests coming through specific VPC endpoints or VPCs.

### `aws:sourceVpce`

Restricts access based on a specific VPC endpoint ID.

Example condition:

```json
{
  "StringNotEquals": {
    "aws:sourceVpce": "vpce-1a2b3c4d"
  }
}
```

Used in a `Deny` statement, this condition denies requests that do not originate through the specified endpoint.

**Use case:** Allow access to a bucket only through one approved VPC endpoint.

### `aws:sourceVpc`

Restricts access based on the originating VPC for requests made through VPC endpoints.

```json
{
  "StringNotEquals": {
    "aws:sourceVpc": "vpc-111bbb22"
  }
}
```

Used in a `Deny` statement, this denies requests not associated with the specified VPC.

**Use case:** Restrict S3 access to one VPC, even when that VPC has multiple endpoints.

### `aws:SourceIp`

- Commonly used to restrict access by public source IP address ranges.
- Cannot be used to restrict access based on private source IP addresses through VPC endpoints.
- For S3 requests through VPC endpoints, use `aws:VpcSourceIp` when filtering by original private source IP.

**Important:** `aws:sourceVpce` and `aws:sourceVpc` apply to requests through VPC endpoints. They do not identify ordinary internet requests to S3.

## 8. Summary

| Component | Primary Purpose | Scope |
|---|---|---|
| VPC | Isolated AWS network | Region |
| Subnet | Partitions a VPC network | Availability Zone |
| Route Table | Directs network traffic | Subnet associations |
| Internet Gateway | Connects VPC to the internet | VPC |
| NAT Gateway | Provides outbound connectivity for private resources | Availability Zone |
| NACL | Filters subnet traffic | Subnet |
| Security Group | Filters resource traffic | ENI |
| Gateway Endpoint | Private access to S3/DynamoDB | VPC |
| Interface Endpoint | Private access to supported services | VPC, with ENIs in subnets |
| Endpoint Policy | Controls requests through supported endpoints | VPC Endpoint |
| S3 Bucket Policy | Controls S3 bucket access | S3 Bucket |

### Key Concepts to Remember

1. **VPCs are regional; subnets belong to Availability Zones.**
2. **Public subnets** have routes to an Internet Gateway.
3. **Private subnets** can use NAT Gateways for outbound internet access.
4. **Security Groups are stateful; NACLs are stateless.**
5. **Security Groups operate at the ENI level; NACLs operate at the subnet level.**
6. **VPC Endpoints** provide private connectivity to supported AWS services.
7. **Endpoint policies complement IAM and resource policies**, rather than replacing them.
8. **`aws:sourceVpce` restricts by endpoint; `aws:sourceVpc` restricts by VPC.**
