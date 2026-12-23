
# SEIR Foundations - Week 7 Lesson Notes

**Student:** Sid Owsley  
**Module:** 1  
**Lesson:** 4 - VPC and IPv4 Networking

## 1. RFC 1918 Private IPv4 Addressing

IPv4 addresses consist of 32 bits divided into four octets.

RFC 1918 defines three private IPv4 address ranges:

| CIDR | Address Range |
|---|---|
| 10.0.0.0/8 | 10.0.0.0 - 10.255.255.255 |
| 172.16.0.0/12 | 172.16.0.0 - 172.31.255.255 |
| 192.168.0.0/16 | 192.168.0.0 - 192.168.255.255 |

Private IP addresses are not routable over the public Internet. Private addressing alone does not provide encryption, authentication, or access control.

## 2. Binary and CIDR Notation

Each IPv4 octet contains eight bits.

Binary place values:

128, 64, 32, 16, 8, 4, 2, 1

Examples:

- 192 = 11000000
- 21 = 00010101
- 23 = 00010111

CIDR notation identifies how many bits represent the network portion of an IP address.

Total addresses = 2^(32 - prefix)

AWS assignable addresses = Total addresses - 5

## 3. AWS Subnet Sizing

| Prefix | Subnet Mask | Total IPs | AWS Assignable |
|---|---|---:|---:|
| /16 | 255.255.0.0 | 65536 | 65531 |
| /20 | 255.255.240.0 | 4096 | 4091 |
| /22 | 255.255.252.0 | 1024 | 1019 |
| /23 | 255.255.254.0 | 512 | 507 |
| /24 | 255.255.255.0 | 256 | 251 |
| /26 | 255.255.255.192 | 64 | 59 |
| /27 | 255.255.255.224 | 32 | 27 |
| /28 | 255.255.255.240 | 16 | 11 |

AWS normally reserves the first four and last IPv4 addresses in each subnet.

## 4. Public and Private Subnets

A public subnet has a direct route to an Internet Gateway.

A private subnet does not have a direct route to an Internet Gateway.

Both public and private subnets can use RFC 1918 private IP addresses.

An EC2 instance in a public subnet also needs a public IPv4 address and appropriate security rules for direct IPv4 Internet connectivity.

## 5. AWS Networking Components

| Component | Function |
|---|---|
| VPC | Logically isolated virtual network |
| Subnet | Segment of a VPC address range |
| Internet Gateway | Internet connectivity |
| NAT Gateway | Network address translation |
| Route Table | Determines traffic destinations |
| Security Group | Stateful resource-level traffic control |
| Network ACL | Stateless subnet-level traffic control |
| VPC Peering | Private connectivity between VPCs |
| Transit Gateway | Centralized network connectivity |

## 6. Route Tables and Longest Prefix Matching

AWS selects the most specific matching route.

Example:

| Destination | Target |
|---|---|
| 10.20.0.0/16 | Local |
| 10.30.0.0/16 | VPC Peering |
| 0.0.0.0/0 | Internet Gateway |

Traffic destined for 10.20.22.81 uses the local route because /16 is more specific than /0.

An EC2 instance in a public subnet can communicate with a private Aurora database in the same VPC without a NAT Gateway, provided security controls permit the connection.

A route is not permission.

## 7. Avoiding Overlapping Networks

CIDR blocks must be planned carefully to prevent overlapping address ranges.

Overlapping networks can prevent connectivity through:

- VPC Peering
- Site-to-Site VPN
- Transit Gateway

Subnet boundaries must align with the subnet mask.

For example, a /22 subnet has a third-octet block size of four.

## 8. Practical VPC Deployment

VPC CIDR: 10.169.0.0/16

AWS Region: us-east-1

The practical deployment included:

- One custom VPC
- Three Availability Zones
- Three public subnets
- Six private subnets
- Internet Gateway
- Public route table
- Security group with restricted HTTP access
- Three EC2 test instances

Successfully demonstrated web connectivity using EC2 instances across three Availability Zones.

Captured deployment evidence and terminated all three lab EC2 instances.

Deleted the custom lab VPC after testing.

## 9. Subnetting Practice

Completed 20 subnetting questions with guidance.

Topics included:

- Binary conversions
- CIDR calculations
- AWS reserved IP addresses
- Subnet boundaries
- Network overlap
- Variable Length Subnet Masking
- Longest prefix matching
- Hybrid network connectivity

Guided practice result: 20/20.

Independent first-attempt score: Not assessed.

Cisco Binary Game high score: 1000.

## 10. Cloud Security and DevOps Applications

The concepts covered in this lesson are applicable to:

- Secure AWS network architecture
- Terraform infrastructure deployments
- Kubernetes network planning
- Application and database isolation
- Hybrid cloud connectivity
- Network troubleshooting
- IP address capacity planning

Network segmentation, least-privilege security rules, and accurate CIDR planning are important components of secure cloud infrastructure.

## 11. Key Takeaways

- Private IP addressing does not automatically secure a resource.
- AWS normally reserves five IPv4 addresses per subnet.
- The most specific matching route takes precedence.
- Internal VPC communication does not require a NAT Gateway.
- Network connectivity and access authorization are separate concepts.
- CIDR planning should occur before infrastructure deployment.


## 12. BAM 7.2 - Jira VPC Backlog

| Key | Type | Summary | Story Points |
|---|---|---|---:|
| NET-1 | Epic | AWS Multi-AZ VPC Deployment | — |
| NET-2 | Story | As the public tier, I need three public subnets for internet connectivity. | 3 |
| NET-3 | Story | As the application tier, I need three private subnets for availability and isolation. | 3 |
| NET-4 | Story | As the database tier, I need three private subnets to protect database resources. | 3 |
| NET-5 | Task | [Shared] Create VPC - 10.169.0.0/16 | 2 |
| NET-6 | Task | [Public] Public Subnet A - 10.169.1.0/24 | 1 |
| NET-7 | Task | [Public] Public Subnet B - 10.169.2.0/24 | 1 |
| NET-8 | Task | [Public] Public Subnet C - 10.169.3.0/24 | 1 |
| NET-9 | Task | [Private1] App Subnet A - 10.169.11.0/24 | 1 |
| NET-10 | Task | [Private1] App Subnet B - 10.169.12.0/24 | 1 |
| NET-11 | Task | [Private1] App Subnet C - 10.169.13.0/24 | 1 |
| NET-12 | Task | [Private2] DB Subnet A - 10.169.21.0/24 | 1 |
| NET-13 | Task | [Private2] DB Subnet B - 10.169.22.0/24 | 1 |
| NET-14 | Task | [Private2] DB Subnet C - 10.169.23.0/24 | 1 |
| NET-15 | Task | [Shared] Create Internet Gateway | 2 |
| NET-16 | Task | [Public] Create Public Route Table | 2 |
| NET-17 | Task | [Shared] Create Private Route Table | 2 |
| NET-18 | Task | [Public] Create HTTP Security Group | 2 |

- Jira Space: SEIR-Net_SidOwsley
- Space Key: NET
- Total Epics: 1
- Total Stories: 3
- Total Tasks: 14
- Total Story Points: 28

### Evidence

- [BAM 7.2a - Jira Backlog](screenshots/BAM_7.2a.jpg)
- [BAM 7.2b - Subnet Task Details](screenshots/BAM_7.2b.jpg)


## 13. BAM 7.1 - Python VPC Validation

### Manual Subnet Calculations

| Subnet | CIDR | Subnet Mask | Total IPs | AWS Usable |
|---|---|---|---:|---:|
| Public A | 10.169.1.0/24 | 255.255.255.0 | 256 | 251 |
| Database A | 10.169.21.0/24 | 255.255.255.0 | 256 | 251 |

Host bits: 32 - 24 = 8
Total addresses: 2^8 = 256
AWS usable addresses: 256 - 5 = 251

The Python script agreed with the manual calculations.

### Validation Results

- VPC: 10.169.0.0/16
- Public subnets: 3
- Private subnets: 6
- Total AWS usable addresses: 2,259
- Result: PLAN OK

### Intentional Overlap Test

I changed Public Subnet B to 10.169.1.0/24 to intentionally create an overlap.

Error output:

`public-a 10.169.1.0/24 OVERLAPS public-b 10.169.1.0/24`

The script correctly returned PLAN FAILED.

I restored Public Subnet B to 10.169.2.0/24 and confirmed PLAN OK.

### Evidence

- [BAM 7.1 - Python VPC Validation](screenshots/BAM_7.1.jpg)


## 14. BAM 7.6 - VPC to Jira Automation

### Execution Results

- Jira project: SNS
- Region: us-east-1
- VPC CIDR: 10.169.0.0/16
- Dry run: Successful
- Jira API verification: Successful
- Epic created: SNS-1
- Tasks created: SNS-2 through SNS-15
- Total work items: 15
- Import state file: vpc-jira-import.json

### Manual vs Automated Comparison

I compared the automatically generated SNS-7
with my manually created NET-6.

Both tickets contained matching CIDR, subnet mask,
total IP addresses, AWS-usable addresses, and
public IPv4 settings.

The manual ticket also specified the Availability
Zone and included a story point estimate.

I would improve the build_items function to
include Availability Zone mappings and story
point estimates when generating Jira tasks.

### Evidence

- [BAM 7.6 - Jira Automation](screenshots/BAM_7.6.jpg)
- [Generated Epic SNS-1](https://cariocacloud.atlassian.net/browse/SNS-1)


## 15. BAM 7.7 - AWS CloudShell Preflight Validation

- Environment: AWS CloudShell
- Region: us-east-1
- AWS CLI: 2.44.4
- AWS authentication: Successful
- Bash version: 5.2.15
- Script download: Successful
- Syntax validation: SYNTAX OK
- Problems encountered: None

Completed runbook Steps 0-3 without executing
the deployment script or creating AWS resources.

### Evidence

- [BAM 7.7 - Preflight Validation](screenshots/BAM_7.7.jpg)

## 16. BAM 7.4 - VPC Deployment and Rollback

- Region: us-east-1
- VPC ID: vpc-0f4c0d3c93547f72f
- VPC CIDR: 10.169.0.0/16
- Availability Zones: 3
- Public subnets: 3
- Private subnets: 6
- Custom route tables: 2
- Internet Gateway: 1
- HTTP security group: TCP 80, My IP only
- Jira tasks NET-5 through NET-18: Done

### Implementation Observations

DNS hostnames needed to be enabled on the
existing custom VPC. I double-checked subnet
CIDRs, Availability Zones, route table
associations and public IPv4 settings.

Only the public route table had a default
route to the Internet Gateway. The private
route table contained only the local route.

### Rollback

1. Verified no EC2 instances belonged to the lab VPC.
2. Deleted the custom VPC using the AWS Console.
3. AWS removed all 13 associated resources.
4. Verified that only the default VPC remained.

No deletion errors were encountered.

### Evidence

- [BAM 7.4 - VPC Deployment](screenshots/BAM_7.4.jpg)


## 17. BAM 7.5 - AWS Resource Teardown

- Jira task: NET-20
- Label: teardown
- Story points: 2
- Original deadline: December 1, 2026, 12 PM Eastern
- Completed: December 23, 2026
- Region verified: us-east-1

### Verification Results

- No remaining SEIR lab VPCs.
- No running EC2 instances.
- No NAT Gateways.
- No Elastic IP addresses.
- No remaining SEIR EBS volumes.

The unrelated Keycloak instance, its attached
EBS volume and default VPC were preserved.

### Evidence

- [BAM 7.5 - Teardown](screenshots/BAM_7.5.jpg)
- [Jira NET-20](https://cariocacloud.atlassian.net/browse/NET-20)
- 
