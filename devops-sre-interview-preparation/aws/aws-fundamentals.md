# AWS Fundamentals: Beginner-Friendly Guide

A practical introduction to Amazon Web Services (AWS) for DevOps, SRE, and cloud engineering interviews.

## 1. What Is Cloud Computing?

Cloud computing means using computing resources over the internet instead of buying and maintaining all the hardware yourself. You can rent resources such as virtual servers, databases, storage, and networking from a cloud provider and manage them through a web console, command-line tools, or APIs.

For example, instead of buying a physical server for a new application, a team can launch an Amazon EC2 virtual server, deploy the application, and pay for the resources it uses.

### Simple view

```text
Your application
       |
       v
AWS services (compute, storage, database, network)
       |
       v
AWS-managed data centers
```

Cloud services are often grouped into three broad models:

- **Infrastructure as a Service (IaaS):** You manage more of the software stack. EC2 virtual machines are a common example.
- **Platform as a Service (PaaS):** AWS manages more of the underlying platform. Amazon RDS is an example of a managed relational database service.
- **Software as a Service (SaaS):** You use a complete application managed by a provider. Amazon QuickSight is an example of cloud-hosted business intelligence software.

These are useful categories, but individual services may not fit neatly into only one model.

### Interview notes

- Cloud computing provides on-demand access to shared, configurable computing resources.
- A key difference from traditional infrastructure is that capacity can be provisioned through software, without waiting to purchase physical hardware.
- Cloud does not mean “no servers”; it means the provider owns and operates the physical infrastructure.

**Summary:** Cloud computing lets teams rent and manage IT resources over the internet, scaling them as needed rather than owning every server.

## 2. Benefits of AWS

AWS provides a broad set of services for running applications and infrastructure. Common benefits include:

- **Faster provisioning:** Create infrastructure in minutes instead of waiting for hardware procurement.
- **Elastic capacity:** Increase or decrease resources as demand changes.
- **Pay for usage:** Many services charge based on consumption, though pricing varies by service.
- **Managed services:** AWS can operate parts of the infrastructure, such as database backups or serverless runtime environments.
- **Global reach:** Deploy applications in multiple geographic areas to serve users closer to where they are.
- **Automation:** Create and change infrastructure using APIs and Infrastructure as Code (IaC), such as AWS CloudFormation or Terraform.
- **Resilience options:** Use multiple Availability Zones and managed services to reduce the impact of some failures.
- **Security capabilities:** Use identity controls, encryption, logging, and network protections; these still need to be configured appropriately.

### Real-world example

An online retailer may run its application on AWS. During a major sale, it can add application capacity to handle more traffic, store product images in Amazon S3, and use a managed database. After traffic returns to normal, it can scale down resources and avoid paying for unused capacity.

### Interview notes

- Elasticity is the ability to match resources to changing demand.
- Scalability is the ability of a system to handle growth, often by adding resources.
- AWS provides tools and services, but good architecture, security, and cost control remain the customer's responsibility.

**Summary:** AWS can help teams move faster, scale globally, automate infrastructure, and use managed services, but customers must design and operate their workloads responsibly.

## 3. AWS Global Infrastructure

AWS infrastructure is organized into **Regions**, **Availability Zones**, and **Edge Locations**. These serve different purposes.

```text
AWS Global Infrastructure
|
+-- Region (a geographic area)
|   |
|   +-- Availability Zone A
|   |   +-- one or more data centers
|   |
|   +-- Availability Zone B
|       +-- one or more data centers
|
+-- Edge Locations
    +-- cache or deliver content closer to users
```

### Regions

A **Region** is a separate geographic area where AWS offers services. Each Region contains multiple Availability Zones.

Choose a Region by considering:

- Where your users are located and how much latency they can tolerate.
- Data residency, legal, or compliance requirements.
- Whether the AWS services and features you need are available there.
- Cost differences between Regions.
- Your disaster recovery and business continuity requirements.

Services and resources are not all automatically shared between Regions. For example, an Amazon EC2 instance launched in one Region is not automatically available in another.

### Availability Zones

An **Availability Zone (AZ)** is an isolated location within a Region, made up of one or more data centers. AZs are designed to be independent from one another while still being connected with high-bandwidth, low-latency networking.

For higher availability, an application can run across multiple AZs in the same Region. If one AZ has a problem, the application may continue operating in another, provided it has been designed to do so.

```text
Region
  Load balancer
      |
      +---- Application instances in AZ A
      |
      +---- Application instances in AZ B
                   |
             Shared or replicated data
```

Using multiple AZs does not automatically make an application highly available. The application, data layer, networking, and recovery procedures must also be designed for failure.

### Edge Locations

**Edge Locations** are sites used by services such as Amazon CloudFront to cache and deliver content closer to end users. They can reduce latency for content such as images, videos, and web assets.

An Edge Location is not the same as an Availability Zone. An AZ is commonly used to run workloads; an Edge Location is commonly used to deliver or cache content near users.

### Real-world example

A company with users in several countries might run its application in a Region close to its primary customers, deploy application servers across two AZs, and use CloudFront edge locations to serve static images quickly around the world.

### Interview notes

- A Region is a geographic area; an AZ is an isolated location inside a Region.
- Multiple AZs in one Region help with availability. Multiple Regions can support geographic disaster recovery, but require additional design and cost.
- Edge Locations bring content closer to users; they are often associated with content delivery and caching.
- Always check service availability and data residency requirements before choosing a Region.

**Summary:** Regions organize AWS services geographically, AZs provide isolated locations within Regions, and Edge Locations help deliver content closer to users.

## 4. AWS Shared Responsibility Model

AWS security follows a **shared responsibility model**:

- **AWS is responsible for security of the cloud:** AWS protects the physical data centers, hardware, networking, and foundational services that run AWS.
- **The customer is responsible for security in the cloud:** Customers protect their data, identities, access, configurations, and the parts of the workload they control.

```text
+---------------------------------------------+
| Customer: security IN the cloud             |
| Data, IAM, configuration, workload access   |
| OS and applications where customer-managed  |
+---------------------------------------------+
| AWS: security OF the cloud                  |
| Facilities, physical hardware, core network |
+---------------------------------------------+
```

The exact split depends on the service:

| Example | AWS generally manages | Customer generally manages |
|---|---|---|
| Amazon EC2 virtual machine | Physical data center, hardware, and virtualization layer | Guest operating system, patches, applications, data, and security groups |
| Amazon RDS managed database | Much of the database platform and underlying infrastructure | Database users, data, access settings, and workload configuration |
| AWS Lambda | Server facilities and much of the runtime infrastructure | Function code, permissions, input validation, and data handling |

AWS may operate a service, but customers remain responsible for configuring it securely and managing access to their data.

### Real-world example

If a team makes an Amazon S3 bucket publicly readable by mistake, the cloud data center may be secure, but the bucket configuration is the customer's responsibility. Conversely, physical access to the data center is managed by AWS.

### Interview notes

- Explain the distinction as **security of the cloud** (AWS) versus **security in the cloud** (customer).
- Responsibilities change depending on whether a service is self-managed or managed by AWS.
- Customers should apply least privilege, protect credentials, encrypt sensitive data appropriately, and monitor configurations.

**Summary:** AWS secures the underlying cloud infrastructure; customers secure their workloads, identities, data, and service configurations.

## 5. AWS Account Structure

An **AWS account** is a boundary for resources, permissions, and billing. Organizations often use separate accounts to isolate environments, teams, or workloads.

Important terms:

- **AWS account:** A container for AWS resources, with its own account ID and billing context.
- **Root user:** The original, highly privileged identity for an account. It is not the same thing as the account itself.
- **AWS Organizations:** A service for centrally managing multiple AWS accounts.
- **Management account:** The account used to manage an organization. It should not be used for routine workloads.
- **Member account:** An account that belongs to an organization.
- **Organizational Unit (OU):** A group used to organize accounts and apply governance controls.
- **Service Control Policy (SCP):** An organization-level policy that sets the maximum permissions available to accounts or OUs. An SCP does not grant permissions by itself.

```text
AWS Organization
|
+-- Management account
|
+-- Production OU
|   +-- Production account
|
+-- Non-production OU
    +-- Development account
    +-- Test account
```

Separate accounts can reduce the impact of mistakes and make it easier to apply different access, billing, and compliance controls. They do add operational overhead, so account boundaries should be planned and managed consistently.

### Real-world example

A small company might use one account for development and another for production. A larger company may create accounts for each business unit or application, while central teams manage logging and security through AWS Organizations.

### Interview notes

- AWS accounts are useful isolation and billing boundaries.
- Do not use the root user for everyday work. Protect it with multi-factor authentication (MFA) and keep its credentials secure.
- AWS Organizations helps centrally govern multiple accounts; SCPs limit what identities in member accounts can do.
- A common design separates production from non-production environments.

**Summary:** AWS accounts isolate resources and responsibilities; Organizations, OUs, and SCPs help manage multiple accounts at scale.

## 6. IAM Basics

**AWS Identity and Access Management (IAM)** controls who can access AWS and what they can do. IAM identities and policies should follow **least privilege**: grant only the access needed for a task, and remove access when it is no longer needed.

### Users

An **IAM user** is an identity created in an AWS account, often for a person or a specific legacy use case. Users can have credentials such as a console password or access keys.

For human access in multi-account environments, AWS recommends considering **IAM Identity Center** rather than creating long-lived IAM users for each person. Avoid sharing credentials or embedding access keys in source code.

### Groups

An **IAM group** is a collection of IAM users. You can attach permissions to the group so that users in it receive those permissions.

Groups help organize users, but they cannot contain roles or other groups.

### Roles

An **IAM role** is an identity with permissions that can be assumed temporarily by a trusted user, AWS service, or external identity.

Common uses include:

- Allowing an EC2 application to access a specific S3 bucket without storing access keys on the instance.
- Letting a user assume a role to access another AWS account.
- Giving a CI/CD system short-lived credentials to deploy an application.

### Policies

An IAM **policy** is a document that defines permissions. Policies can be attached to users, groups, or roles. A policy statement commonly specifies:

- **Effect:** `Allow` or `Deny`.
- **Action:** The AWS API operations covered.
- **Resource:** The AWS resources covered.
- Optional **Condition:** Rules that must be met for the statement to apply.

Simplified policy example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-reports"
    }
  ]
}
```

This example allows listing the specified bucket; it does not grant permission to read every object in the bucket.

### How IAM access fits together

```text
Principal (user, role, or AWS service)
                  |
                  v
             IAM policies
                  |
                  v
        Allowed AWS actions and resources
```

AWS evaluates applicable permissions together. Explicit denies take precedence over allows. Access can also be limited by controls such as permission boundaries, SCPs, resource policies, and session policies.

### Real-world example

An application running on EC2 needs to read files from one S3 bucket. Create an IAM role for the EC2 workload and grant it only the required S3 read permissions. Attach the role to the instance rather than placing permanent access keys in a configuration file.

### Interview notes

- A user is an identity; a group organizes users; a role provides assumable, usually temporary permissions; a policy defines permissions.
- Prefer temporary credentials and roles for workloads over long-lived access keys.
- Apply least privilege and review permissions regularly.
- Never share the root user's credentials, and protect the root user with MFA.

**Summary:** IAM manages AWS access. Use roles and narrowly scoped policies to give people and workloads only the permissions they need.

## 7. AWS Pricing Models

AWS pricing depends on the service and how it is used. Common pricing approaches include:

- **On-Demand:** Pay for usage without a long-term commitment. This is flexible and useful for variable workloads.
- **Savings Plans:** Commit to a certain level of eligible compute usage over a term in exchange for lower rates on qualifying usage.
- **Reserved Instances:** For eligible services, commit to a term and receive a pricing discount. The details and flexibility depend on the service and purchase option.
- **Spot Instances:** Use spare EC2 capacity at a lower price, with the possibility that AWS can interrupt the instance. Use for workloads that can tolerate interruptions.
- **Storage and request pricing:** Storage services may charge for stored data, requests, retrieval, or data transfer.

The final bill can include more than compute time. For example, consider storage, data transfer, load balancers, logging, backups, and service-specific requests.

### Real-world example

A development server used only during business hours may be stopped outside those hours to reduce compute charges. A steady production workload may be a candidate for a commitment after its usage is understood. A fault-tolerant batch job may be suitable for Spot capacity if it can resume after interruption.

### Practical cost controls

- Set budgets and billing alerts.
- Tag resources by team, application, or environment.
- Review AWS billing and cost reports regularly.
- Remove unused resources and right-size workloads.
- Estimate costs before launching significant changes.
- Check the current service pricing and commitment terms before purchasing.

AWS Free Tier terms and eligibility can vary; do not assume every new or small resource is free.

### Interview notes

- On-Demand prioritizes flexibility; commitments can reduce costs for predictable eligible usage.
- Spot is discounted spare capacity and can be interrupted, so the workload must tolerate interruptions.
- Cost optimization includes visibility, right-sizing, lifecycle management, and choosing suitable pricing options—not just selecting the lowest unit price.

**Summary:** AWS offers flexible and commitment-based pricing options. Understand total service costs, monitor usage, and select models that fit the workload.

## 8. AWS Well-Architected Framework Pillars

The AWS Well-Architected Framework is a set of questions and guidance for evaluating cloud workloads. Its six pillars are:

| Pillar | Plain-language meaning | Example practice |
|---|---|---|
| **Operational Excellence** | Operate and improve systems effectively. | Automate deployments, monitor services, and learn from incidents. |
| **Security** | Protect systems, identities, and data. | Use least privilege, MFA, encryption, and security monitoring. |
| **Reliability** | Keep workloads working and recover from failures. | Distribute workloads across AZs, back up data, and test recovery. |
| **Performance Efficiency** | Use resources that fit the workload and adapt as it changes. | Measure performance and choose suitable compute and storage options. |
| **Cost Optimization** | Get business value while managing spending. | Tag resources, review costs, and remove unused capacity. |
| **Sustainability** | Reduce the environmental impact of workloads. | Improve utilization and avoid provisioning more resources than needed. |

The pillars can influence one another. For example, adding redundancy can improve reliability but increase cost. Good architecture makes these trade-offs visible and aligns them with business needs.

### Real-world example

For an online ordering service, a team could improve reliability by deploying across multiple AZs, security by limiting application permissions, operational excellence through automated releases, performance by measuring response times, cost optimization by scaling capacity, and sustainability by right-sizing compute resources.

### Interview notes

- Be able to name all six pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability.
- Explain the decision behind an architecture, including its trade-offs, rather than listing services alone.
- The Well-Architected Framework is a review and improvement guide, not a guarantee that a system can never fail.

**Summary:** The six pillars provide a way to review workloads across operations, security, reliability, performance, cost, and sustainability.

## Final Interview Review

```text
Cloud computing: rent and manage IT resources on demand
AWS Region: geographic area
Availability Zone: isolated location within a Region
Edge Location: helps deliver content closer to users
Shared responsibility: AWS secures the cloud; customers secure their workloads
IAM: identities and policies control access
Pricing: match the model to usage and interruption tolerance
Well-Architected: six pillars guide workload reviews
```

When answering interview questions, describe the concept, give a practical example, and mention one relevant trade-off or security consideration.