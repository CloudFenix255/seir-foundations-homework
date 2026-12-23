# SEIR Foundations - Week 7
## Module 1, Lesson 4 - VPC

### Objective

Design and deploy a custom AWS VPC across three
Availability Zones, demonstrate EC2 connectivity,
and develop practical IPv4 subnetting skills.


## 1. Required Reading and Videos

- [x] Bahga Section 2.6
- [x] Theo's RFC 1918, Private IPv4 and Subnetting
- [x] Maarek SAA Section 27
- [x] Maarek Section 27 Quiz
- [x ] PowerCert Subnet Mask Explained
- [x ] Professor Messer Network+ Section 1.6

## 2. Network Architecture


| Item | Value |
|---|---|
| AWS Region | us-east-1 |
| VPC Name | SEIR-Week7-VPC |
| VPC CIDR | 10.169.0.0/16 |
| Public Subnets | 3 |
| Private Subnets | 6 |
| Availability Zones | 3 |
| DNS Hostnames Enabled | Yes |
| DNS Resolution Enabled | Yes |


## 3. EC2 Deployment Evidence



| Instance | Date | Time Zone | AZ | Public Subnet | Public Host IP | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated? |
|---|---|---|---|---|---|---|---|---|---|---|
| EC2-A | 2026-12-07 | UTC-3 | us-east-1a | 10.169.1.0/24 | 18.233.155.190 | vpc-0b3e09e8237e2df38 | i-004bb610403595890 | ec2-18-233-155-190.compute-1.amazonaws.com | [Screenshot A](screenshots/public_subnet_a.jpg) | Yes |
| EC2-B | 2026-12-07 | UTC-3 | us-east-1b | 10.169.2.0/24 | 3.88.182.129 | vpc-0b3e09e8237e2df38 | i-0170d2e2a4bd46ad4 | ec2-3-88-182-129.compute-1.amazonaws.com | [Screenshot B](screenshots/public_subnet_b.jpg) | Yes |
| EC2-C | 2026-12-07 | UTC-3 | us-east-1c | 10.169.3.0/24 | 34.229.103.133 | vpc-0b3e09e8237e2df38 | i-0c8bd0696d9ac9074 | ec2-34-229-103-133.compute-1.amazonaws.com | [Screenshot C](screenshots/public_subnet_c.jpg) | Yes |



## 4. Required Screenshots


- [x] screenshots/Maarek_Section27_quiz.jpg
- [x] screenshots/public_subnet_a.jpg
- [x] screenshots/public_subnet_b.jpg
- [x] screenshots/public_subnet_c.jpg
- [x] screenshots/binary_game_high_score.jpg

## 5. Cisco Binary Game

- High Score: 1000


## 6. Subnetting Practice

- [x] 20 subnetting practice questions completed with guidance.
- Guided Practice Result: 20/20
- First Attempt Score: Not independently assessed.
- Question That Took Longest: Not recorded.
- Corrections: No outstanding corrections identified during guided review.
- [Subnetting Practice File](subnetting_practice_Sid_Owsley.txt)


## 7. Required Deliverables

- [x] Network architecture file
- [x] Subnetting practice file
- [x] lesson4_notes.md
- [x] All required screenshots
- [x] Completed README evidence tables


## 8. Design Reflection

The VPC was designed with three public and six private subnets across three Availability Zones. The design required careful CIDR allocation, non-overlapping subnet ranges, route table configuration, and security group configuration to provide connectivity while maintaining network isolation.

VPC CIDR: 10.169.0.0/16
AWS Region: us-east-1


## 9. AWS Resource Cleanup

- [x] All three EC2 instances terminated
- [x] EBS volumes checked
- [x] Elastic IP addresses checked
- [x] Custom VPC deleted


## 10. BAM Extra Credit

- [x] BAM 7.1 - Python VPC validation completed.
  - [Evidence](screenshots/BAM_7.1.jpg)
- [x] BAM 7.2 - Jira VPC backlog completed.
  - [Evidence A](screenshots/BAM_7.2a.jpg)
  - [Evidence B](screenshots/BAM_7.2b.jpg)
- [ ] BAM 7.3 - Change request peer review pending.
- [x] BAM 7.4 - VPC deployment and rollback completed.
  - [Evidence](screenshots/BAM_7.4.jpg)
- [x] BAM 7.5 - AWS resource teardown completed.
  - [Evidence](screenshots/BAM_7.5.jpg)
  - [Jira NET-20](https://cariocacloud.atlassian.net/browse/NET-20)
- [x] BAM 7.6 - VPC to Jira automation completed.
  - [Evidence](screenshots/BAM_7.6.jpg)
  - [Generated Epic SNS-1](https://cariocacloud.atlassian.net/browse/SNS-1)
- [x] BAM 7.7 - AWS CloudShell preflight validation completed.
  - [Evidence](screenshots/BAM_7.7.jpg)
