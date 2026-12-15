# AWS Interview Questions

This file contains AWS questions asked in real DevOps, SRE, Platform Engineering, and Cloud interviews.

---

# Networking

## Q1. Explain AWS VPC Architecture

Topics Expected:

* VPC
* Public Subnet
* Private Subnet
* Route Tables
* Internet Gateway
* NAT Gateway
* Security Groups
* NACL

Answer:

An AWS VPC is a logically isolated network where AWS resources are deployed. Public subnets have routes to an Internet Gateway, while private subnets use NAT Gateway for outbound internet access. Security Groups work at the instance level and NACLs work at the subnet level.

---

## Q2. Security Group vs NACL

Answer:

Security Group:

* Stateful
* Instance Level
* Allow Rules Only

NACL:

* Stateless
* Subnet Level
* Allow and Deny Rules

---

## Q3. Public Subnet vs Private Subnet

Answer:

Public Subnet:

* Route to Internet Gateway
* Direct Internet Access

Private Subnet:

* No Direct Internet Access
* Uses NAT Gateway for outbound traffic

---

## Q4. What is NAT Gateway?

Answer:

NAT Gateway allows resources in private subnets to access the internet without exposing them to inbound internet traffic.

Flow:

Private EC2 ↓ NAT Gateway ↓ Internet Gateway ↓ Internet

---

## Q5. What is VPC Peering?

Answer:

VPC Peering connects two VPCs privately.

Important:

* Non-transitive
* No overlapping CIDR blocks

---

## Q6. What is Transit Gateway?

Answer:

Transit Gateway acts as a central hub for connecting multiple VPCs and on-premises networks.

Benefits:

* Simplifies networking
* Hub-and-Spoke design
* Easier route management

---

## Q7. What is AWS PrivateLink?

Answer:

PrivateLink provides private access to services without traversing the public internet.

Interview Shortcut:

VPC Peering = VPC to VPC

PrivateLink = VPC to Service

Transit Gateway = Many VPCs

---

## Q8. Cross Account Access

Scenario:

EC2 in Account A needs access to S3 in Account B.

Answer:

* IAM Role
* AssumeRole
* Bucket Policies

Network Options:

* VPC Peering
* Transit Gateway
* VPN

---

# EC2

## Q9. EC2 Troubleshooting

Checks:

* Instance Status
* Security Groups
* NACL
* Route Tables
* CPU Utilization
* Disk Space
* Application Logs

---

## Q10. Scale Up vs Scale Out

Scale Up:

4 CPU → 8 CPU

Scale Out:

2 Servers → 4 Servers

Scale In:

4 Servers → 2 Servers

---

# S3

## Q11. S3 Access Denied Troubleshooting

Checks:

* IAM Policy
* Bucket Policy
* Object Existence
* KMS Permissions
* Public Access Block
* CloudTrail

---

## Q12. How do you secure S3 buckets?

Answer:

* IAM Policies
* Bucket Policies
* Encryption
* Block Public Access
* Versioning

---

# IAM

## Q13. IAM User vs IAM Role

IAM User:

* Permanent Credentials

IAM Role:

* Temporary Credentials
* Assumed by AWS Services or Users

---

## Q14. What is STS?

Answer:

Security Token Service provides temporary credentials for accessing AWS resources.

---

# Load Balancers

## Q15. ALB vs NLB

ALB:

* Layer 7
* HTTP/HTTPS
* Path Based Routing

NLB:

* Layer 4
* TCP/UDP
* High Performance

---

# RDS

## Q16. Multi-AZ vs Read Replica

Multi-AZ:

* High Availability

Read Replica:

* Read Scaling

---

# Auto Scaling

## Q17. What is Auto Scaling?

Answer:

Auto Scaling automatically adds or removes instances based on traffic or resource utilization.

Example:

CPU > 80% → Scale Out

CPU < 30% → Scale In

---

# CloudFormation

## Q18. CloudFormation vs Terraform

CloudFormation:

* AWS Native
* JSON/YAML

Terraform:

* Multi-Cloud
* HCL

---

# EKS

## Q19. EKS Upgrade Order

Correct Order:

1. Control Plane
2. Node Groups
3. EKS Add-ons
4. Application Validation

Important Add-ons:

* CoreDNS
* kube-proxy
* VPC CNI

---

# Frequently Asked Follow-up Questions

1. What is Transit Gateway?
2. Difference between VPC Peering and Transit Gateway?
3. Why use PrivateLink?
4. How does Cross-Account Access work?
5. How would you troubleshoot S3 Access Denied?
6. Explain Auto Scaling.
7. Difference between Security Group and NACL?
8. Difference between Multi-AZ and Read Replica?
9. How would you migrate AWS resources?
10. Explain EKS upgrade process.
