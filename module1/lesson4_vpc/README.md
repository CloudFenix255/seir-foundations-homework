# SEIR Foundations - Week 7
## Module 1, Lesson 4 - VPC

### Objective

Design and deploy a custom AWS VPC across three
Availability Zones, demonstrate EC2 connectivity,
and develop practical IPv4 subnetting skills.

## 1. Required Reading and Videos

- [ ] Bahga Section 2.6
- [ ] Theo's RFC 1918, Private IPv4 and Subnetting
- [x] Maarek SAA Section 27
- [x] Maarek Section 27 Quiz
- [ ] PowerCert Subnet Mask Explained
- [ ] Professor Messer Network+ Section 1.6
- [ ] Professor Messer Network+ Section 1.7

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
- [ ] screenshots/binary_game_high_score.jpg

## 5. Cisco Binary Game

- High Score: Pending

## 6. Subnetting Practice

- First Attempt Score: Pending / 20
- Question That Took Longest: Pending
- Corrections Completed: Pending

## 7. Required Deliverables

- [ ] Network architecture file
- [ ] Subnetting practice file
- [ ] lesson4_notes.md
- [ ] All required screenshots
- [ ] Completed README evidence tables

## 8. Design Reflection

To be completed after the VPC lab.

## 9. AWS Resource Cleanup

- [ ] All three EC2 instances terminated
- [ ] EBS volumes checked
- [ ] Elastic IP addresses checked
- [ ] Custom VPC deleted

## 10. BAM Extra Credit

Optional exercises - Pending.
