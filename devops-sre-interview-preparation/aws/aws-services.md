# AWS Services Notes

Beginner-friendly notes on common AWS services for DevOps, SRE, and cloud engineering. Service options and limits can change, so check current AWS documentation when designing a production system.

## 1. Amazon EC2

### What It Is

**Amazon Elastic Compute Cloud (EC2)** provides virtual servers, called instances, in the AWS cloud. You choose the operating system, instance size, storage, network settings, and other options.

### Key Features

- Many instance families for general-purpose, compute, memory, storage, or accelerated workloads.
- Amazon Machine Images (AMIs) provide starting images for instances.
- Instances can use EBS volumes for persistent block storage.
- Security groups control allowed network traffic.
- User data can run startup commands when an instance launches.

### Common Use Cases

- Hosting websites, APIs, and background workers.
- Running software that needs operating-system-level control.
- Development, testing, and batch processing.

### Interview Questions

- **What is an EC2 instance?** A virtual server whose compute capacity and configuration you choose.
- **What is an AMI?** A template used to launch instances with an operating system and optional preconfigured software.

### Best Practices

- Use an IAM role for applications instead of storing access keys on an instance.
- Restrict security group rules and use Systems Manager Session Manager where appropriate instead of exposing SSH.
- Patch and monitor the operating system; use launch templates and Auto Scaling for repeatable fleets.
- Protect instance metadata access and prefer Instance Metadata Service Version 2 (IMDSv2).

## 2. Amazon S3

### What It Is

**Amazon Simple Storage Service (S3)** is object storage. Data is stored as objects inside buckets. It is designed for durable storage and is accessed through AWS APIs, SDKs, or tools.

### Key Features

- Storage classes for different access patterns and cost needs.
- Versioning to retain multiple versions of an object.
- Lifecycle rules to transition or expire objects.
- Encryption options, access policies, and block-public-access controls.
- Replication and event notifications for supported workflows.

### Common Use Cases

- Storing backups, logs, documents, and media.
- Hosting static website files or application assets.
- Building data lakes and exchanging files between systems.

### Interview Questions

- **Is S3 block storage or object storage?** Object storage; objects are stored in buckets and accessed by key.
- **How can you recover an overwritten object?** If versioning was enabled, restore an earlier object version, subject to permissions and retention.

### Best Practices

- Keep buckets private by default and enable S3 Block Public Access unless public access is explicitly required.
- Grant least-privilege access and use bucket policies carefully.
- Enable encryption, versioning, and lifecycle policies when appropriate.
- Use access logging or CloudTrail data events when audit requirements call for object-level visibility.

## 3. Amazon EBS

### What It Is

**Amazon Elastic Block Store (EBS)** provides block storage volumes for EC2 instances. A volume behaves like a disk that an operating system can format and use.

### Key Features

- SSD-backed and HDD-backed volume types for different performance patterns.
- Volumes are associated with an Availability Zone.
- Snapshots provide point-in-time backups and can be copied or used to create volumes.
- EBS encryption supports protection of data at rest and data moving between an instance and an attached volume.

### Common Use Cases

- EC2 boot volumes and persistent application data.
- File systems, databases, and workloads that need block-level access.
- Backups using EBS snapshots.

### Interview Questions

- **How is EBS different from S3?** EBS is block storage typically attached to EC2; S3 is object storage accessed through APIs.
- **Can an EBS volume be attached across Availability Zones?** A volume is AZ-specific; snapshots can be used to create a volume in another AZ.

### Best Practices

- Choose a volume type and size based on measured workload needs.
- Enable encryption and take snapshots according to recovery requirements.
- Monitor capacity and performance metrics; expand or tune volumes before they become a bottleneck.
- Define snapshot retention and test restore procedures.

## 4. Elastic Load Balancing (ELB)

### What It Is

**Elastic Load Balancing (ELB)** distributes incoming connections or requests across registered targets such as EC2 instances, containers, and IP addresses.

### Key Features

- **Application Load Balancer (ALB):** Layer 7 HTTP/HTTPS routing, including host- and path-based rules.
- **Network Load Balancer (NLB):** Layer 4 TCP, UDP, or TLS load balancing, with support for static IP addresses.
- **Gateway Load Balancer (GWLB):** Helps deploy and scale network virtual appliances.
- Health checks, TLS termination options, and integration with Auto Scaling.

### Common Use Cases

- Distributing web requests across multiple application instances.
- Routing requests to different services based on host name or URL path.
- Providing a stable entry point for changing application fleets.

### Interview Questions

- **When might you choose ALB over NLB?** ALB is useful for HTTP-aware routing; NLB is useful for Layer 4 traffic and specific network performance or static-IP needs.
- **What does a health check do?** It checks target health so the load balancer can avoid sending new traffic to unhealthy targets.

### Best Practices

- Choose the load balancer type based on protocol and routing needs.
- Configure health checks to reflect whether a target can actually serve requests.
- Use TLS appropriately, restrict listener access, and monitor target health and latency.
- Deploy across multiple Availability Zones for resilience.

## 5. Amazon EC2 Auto Scaling

### What It Is

**Amazon EC2 Auto Scaling** maintains a group of EC2 instances according to a desired capacity and scaling policies. It can replace unhealthy instances and adjust capacity as demand changes.

### Key Features

- Auto Scaling groups define minimum, desired, and maximum capacity.
- Launch templates define how new instances are configured.
- Dynamic, scheduled, and other scaling policies can adjust capacity.
- Health checks and lifecycle hooks support instance replacement and custom workflows.

### Common Use Cases

- Scaling web or application servers as traffic changes.
- Replacing unhealthy instances automatically.
- Running a fixed number of instances across multiple AZs.

### Interview Questions

- **What is the difference between desired and maximum capacity?** Desired is the target instance count; maximum is the upper limit the group can scale to.
- **How does Auto Scaling work with a load balancer?** Instances can register with the load balancer, which routes traffic to healthy targets.

### Best Practices

- Set realistic minimum, desired, and maximum capacity values.
- Use launch templates and deploy across multiple AZs.
- Scale using meaningful metrics and allow time for instances to start and become healthy.
- Test scale-in behavior and graceful shutdown so in-flight work is not lost.

## 6. AWS IAM

### What It Is

**AWS Identity and Access Management (IAM)** controls authentication and authorization: who can sign in or assume a role, and which AWS actions they are allowed to perform.

### Key Features

- Users, groups, and roles represent identities or collections of identities.
- Policies describe allowed or denied actions on resources.
- Roles provide temporary credentials to people, AWS services, or external systems.
- MFA and federation support stronger or centrally managed sign-in.

### Common Use Cases

- Giving a deployment pipeline limited permission to release an application.
- Allowing an EC2 instance to read a specific S3 bucket using an instance role.
- Managing employee access to AWS accounts.

### Interview Questions

- **What is the difference between a user and a role?** A user is an IAM identity with credentials; a role is assumed to obtain temporary permissions.
- **What does least privilege mean?** Grant only the permissions needed for a task, and no broader access than necessary.

### Best Practices

- Use roles and temporary credentials for workloads instead of long-lived access keys.
- Require MFA for human access and protect the root user.
- Avoid wildcard permissions where narrower actions and resources are practical.
- Review access regularly and remove unused identities and permissions.

## 7. Amazon RDS

### What It Is

**Amazon Relational Database Service (RDS)** is a managed service for relational databases. AWS manages many infrastructure and routine database tasks, while customers configure and operate their database and application access.

### Key Features

- Supports several relational database engines, including Amazon Aurora.
- Automated backups, maintenance options, and monitoring.
- Multi-AZ deployments for availability and failover options.
- Read replicas for supported engines and use cases.
- Encryption and network access controls.

### Common Use Cases

- Application databases for transactional workloads.
- Managed relational databases where teams want AWS to handle much of the infrastructure work.
- Read scaling with read replicas when supported and appropriate.

### Interview Questions

- **What is the purpose of a Multi-AZ deployment?** It supports availability and failover; it is not primarily a way to scale read traffic.
- **How is a read replica different from Multi-AZ?** A read replica is generally used to offload reads; Multi-AZ is designed for availability. Details vary by engine and configuration.

### Best Practices

- Place databases in private subnets and allow access only from required application security groups.
- Enable backups, encryption, and monitoring; test restore and failover procedures.
- Choose instance and storage capacity based on measured workload needs.
- Store database credentials in a managed secret store and rotate them where supported.

## 8. Amazon Route 53

### What It Is

**Amazon Route 53** is a scalable DNS service. It can host DNS records, route DNS queries using different policies, and perform health checks for supported routing scenarios.

### Key Features

- Public and private hosted zones.
- DNS record types such as A, AAAA, CNAME, and alias records.
- Routing policies including simple, weighted, latency-based, and failover.
- Health checks that can be used with supported DNS failover configurations.

### Common Use Cases

- Resolving application names to load balancers or other endpoints.
- Routing users to endpoints based on latency or weighted traffic.
- Resolving internal service names inside a VPC with a private hosted zone.

### Interview Questions

- **What is a hosted zone?** A container for DNS records for a domain or private DNS namespace.
- **Does DNS failover instantly move existing connections?** No. DNS changes affect new lookups over time; cached records and existing connections may persist.

### Best Practices

- Use appropriate TTLs and understand the impact of caching.
- Protect DNS changes with least-privilege IAM access and change review.
- Test health checks and failover behavior before relying on them in production.
- Use private hosted zones for internal names that should not resolve publicly.

## 9. Amazon CloudWatch

### What It Is

**Amazon CloudWatch** collects and presents monitoring data for AWS resources and applications. It helps teams observe metrics and logs, create alarms, and build dashboards.

### Key Features

- Metrics from AWS services and custom metrics from applications.
- CloudWatch Logs for collecting and searching log data.
- Alarms that respond to metric thresholds or states.
- Dashboards for visualizing operational information.
- Agents and integrations for collecting additional host or application data.

### Common Use Cases

- Alerting when EC2 CPU usage or application error rates are too high.
- Collecting application logs in a central place.
- Building dashboards for service health and operational review.

### Interview Questions

- **What is the difference between a metric and a log?** A metric is a time-based numeric measurement; a log is a record of an event or message.
- **What does a CloudWatch alarm do?** It evaluates a metric or expression and changes state when configured conditions are met.

### Best Practices

- Alert on user-impacting symptoms and actionable conditions, not every available metric.
- Set log retention intentionally and avoid logging credentials or sensitive data.
- Use clear dashboard names, alarm descriptions, and ownership information.
- Test alarm actions and monitor whether alerts are useful and timely.

## 10. AWS CloudTrail

### What It Is

**AWS CloudTrail** records activity in an AWS account, including many actions made through the AWS console, CLI, SDKs, and services. It helps answer who did what, when, and from where.

### Key Features

- Management events record control-plane actions, such as creating or changing resources.
- Data events can record activity on supported resources, such as S3 object operations, when configured.
- Trails can deliver logs to S3 and integrate with other monitoring and audit workflows.
- Organization trails support centralized logging for AWS Organizations.

### Common Use Cases

- Investigating who changed a security group or deleted a resource.
- Meeting audit and governance requirements.
- Detecting unexpected or suspicious account activity.

### Interview Questions

- **How is CloudTrail different from CloudWatch?** CloudTrail records account and API activity; CloudWatch monitors metrics, logs, and alarms.
- **Are all resource-level actions automatically captured as data events?** No. Data events need to be configured for supported resources and can incur additional charges.

### Best Practices

- Configure multi-Region and organization-level trails where appropriate.
- Protect log storage from unauthorized deletion or modification.
- Enable only the data-event logging needed for audit and security requirements, considering cost.
- Alert on important administrative and security-sensitive actions.

## 11. AWS Secrets Manager

### What It Is

**AWS Secrets Manager** stores and manages sensitive values such as database credentials, API keys, and tokens. Applications retrieve secrets through authorized API calls rather than embedding them in source code.

### Key Features

- Encryption using AWS Key Management Service (AWS KMS).
- Versioning and rotation workflows for supported secrets.
- Fine-grained access using IAM and resource policies.
- Integration options for applications and supported AWS services.

### Common Use Cases

- Storing database usernames and passwords.
- Managing third-party API credentials.
- Rotating application credentials without committing them to a repository.

### Interview Questions

- **Why use Secrets Manager instead of a config file?** It centralizes access control and secret lifecycle management and avoids hard-coding credentials.
- **Does Secrets Manager rotate every secret automatically?** Rotation must be configured, and the secret type or application must support the chosen rotation workflow.

### Best Practices

- Grant access only to the workload or people that need each secret.
- Enable rotation when appropriate and test the full rotation process.
- Retrieve secrets at runtime using an IAM role; never log or commit their values.
- Monitor access and consider caching secrets safely to reduce unnecessary API calls.

## 12. AWS Systems Manager

### What It Is

**AWS Systems Manager (SSM)** helps operate and manage AWS resources and hybrid servers from a central service. Managed nodes need the required agent, permissions, and network connectivity.

### Key Features

- **Session Manager** provides managed access to supported instances without requiring inbound SSH or RDP.
- **Run Command** runs commands on managed nodes.
- **Patch Manager** helps coordinate operating system patching.
- **Parameter Store** stores configuration values and supports secure parameters.
- Automation documents can run repeatable operational tasks.

### Common Use Cases

- Connecting to EC2 instances without opening SSH to the internet.
- Running commands or patching fleets of instances.
- Storing application configuration and operational parameters.

### Interview Questions

- **How can Session Manager improve access security?** It can provide controlled session access without exposing inbound SSH or RDP ports.
- **Is Parameter Store the same as Secrets Manager?** No. Parameter Store is useful for configuration and some secure values; Secrets Manager focuses on secret lifecycle features such as rotation. Choose based on requirements and cost.

### Best Practices

- Use instance profiles or appropriate IAM roles with least privilege.
- Keep SSM Agent and operating systems updated.
- Use Session Manager logging and approvals where required by policy.
- Separate ordinary configuration from sensitive credentials and choose the right storage service.

## 13. AWS Lambda

### What It Is

**AWS Lambda** runs code in response to events without requiring you to manage the underlying servers. You provide a function and configure its runtime, permissions, and event sources.

### Key Features

- Event-driven invocation from supported AWS services and integrations.
- Automatic scaling within configured and service quotas.
- Execution limits, memory settings, concurrency controls, and environment variables.
- Logging to CloudWatch Logs and support for retries or failure destinations depending on the integration.

### Common Use Cases

- Processing uploaded files when they arrive in S3.
- Building APIs or event-driven automation.
- Running scheduled maintenance or lightweight background tasks.

### Interview Questions

- **What does serverless mean for Lambda?** AWS manages the underlying server infrastructure; developers still manage code, permissions, configuration, and reliability.
- **Why should a Lambda function be idempotent?** Events may be delivered more than once in some workflows; idempotency helps avoid duplicate side effects.

### Best Practices

- Keep functions focused, efficient, and safe to retry.
- Give each function a least-privilege execution role.
- Set timeouts and concurrency with downstream capacity in mind.
- Monitor errors, duration, throttles, and logs; do not log secrets or sensitive data.

## 14. Amazon EKS

### What It Is

**Amazon Elastic Kubernetes Service (EKS)** is a managed Kubernetes service. AWS manages the Kubernetes control plane; customers still configure and operate their clusters, workloads, and usually their worker capacity.

### Key Features

- Managed Kubernetes control plane.
- Worker capacity using EC2 managed node groups or self-managed nodes; Fargate is available for supported pod workloads.
- Integration with AWS networking, IAM, load balancing, storage, and monitoring services.
- Kubernetes APIs and ecosystem tools for deploying and operating containerized workloads.

### Common Use Cases

- Running containerized microservices on Kubernetes.
- Providing a managed Kubernetes platform for development teams.
- Deploying workloads that need Kubernetes APIs and scheduling.

### Interview Questions

- **What does AWS manage in EKS?** AWS operates the Kubernetes control plane; customers remain responsible for cluster configuration, access, workloads, and data-plane choices.
- **How can a pod access AWS services securely?** Use a supported workload identity approach, such as EKS Pod Identity or IAM Roles for Service Accounts (IRSA), with narrowly scoped permissions.

### Best Practices

- Plan cluster and VPC networking, including IP capacity, before adding many workloads.
- Use least-privilege workload identities and restrict Kubernetes API access.
- Keep Kubernetes versions, nodes, and add-ons on a tested upgrade plan.
- Configure resource requests and limits, health checks, logging, and monitoring.
- Spread critical workloads across AZs and test recovery and upgrade procedures.

## Quick Service Map

| Need | Common AWS service |
|---|---|
| Virtual servers | EC2 |
| Object storage | S3 |
| Block storage for EC2 | EBS |
| Distribute incoming traffic | Elastic Load Balancing |
| Adjust EC2 fleet capacity | EC2 Auto Scaling |
| Manage identities and permissions | IAM |
| Managed relational database | RDS |
| DNS and DNS-based routing | Route 53 |
| Metrics, logs, alarms, and dashboards | CloudWatch |
| Record AWS account/API activity | CloudTrail |
| Store and rotate secrets | Secrets Manager |
| Operate instances and hybrid nodes | Systems Manager |
| Run event-driven code | Lambda |
| Managed Kubernetes | EKS |