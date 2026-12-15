# AWS Networking Guide

A beginner-friendly guide to core AWS networking concepts for DevOps and SRE engineers. The diagrams are simplified and show common patterns; real designs may include extra routing, security, and resilience controls.

## 1. What Is a VPC?

### Definition

An **Amazon Virtual Private Cloud (VPC)** is a logically isolated network that you create in an AWS Region. You choose its IP address ranges and configure subnets, routes, and network access. A VPC can contain resources in multiple Availability Zones, but each subnet belongs to one Availability Zone.

### Architecture Diagram

```text
AWS Region
+----------------------------- VPC ------------------------------+
|  Availability Zone A             Availability Zone B            |
|  +-------------------+           +-------------------+          |
|  | Subnet A          |           | Subnet B          |          |
|  | EC2 / other       |           | EC2 / other       |          |
|  +-------------------+           +-------------------+          |
+-----------------------------------------------------------------+
```

### Real-world Example

A team creates a VPC for an online store. It puts web servers in public subnets and application servers and databases in private subnets.

### Interview Notes

- A VPC is regional; subnets are Availability Zone-specific.
- A VPC provides network isolation, but it is not automatically secure. Routes and security controls still matter.
- Plan address ranges so they do not conflict with connected networks.

### Common Questions

- **Can a VPC span multiple Availability Zones?** Yes. Subnets in the VPC are created in individual AZs.
- **Does creating a VPC automatically make it public?** No. Internet connectivity requires appropriate routes, gateways, IP addressing, and security rules.

## 2. CIDR

### Definition

**CIDR** (Classless Inter-Domain Routing) describes an IP address range using an address and prefix length, such as `10.20.0.0/16`. The prefix length indicates how much of the address is fixed; a smaller prefix number represents a larger range.

Subnets use ranges contained within a VPC's address range. Avoid overlapping ranges when connecting networks.

### Architecture Diagram

```text
VPC:       10.20.0.0/16
              |
              +-- Subnet A: 10.20.1.0/24
              +-- Subnet B: 10.20.2.0/24
```

### Real-world Example

A company reserves `10.20.0.0/16` for one VPC and assigns separate `/24` ranges to application subnets in different AZs. It checks the company's office and data center ranges first to avoid overlap.

### Interview Notes

- Know how to read an example such as `10.20.1.0/24`; detailed binary math is not always needed for a basic design discussion.
- A subnet's CIDR must fit inside the VPC's address range.
- AWS reserves some IPv4 addresses in every subnet, so not every address in the range is usable by your resources.

### Common Questions

- **What does `/24` mean?** It is the prefix length that defines the size of the network range.
- **Why avoid overlapping CIDRs?** Overlap makes routing between connected networks difficult or ambiguous.

## 3. Public Subnet

### Definition

A **public subnet** is a subnet whose associated route table has a route to an Internet Gateway for internet traffic. For an IPv4 resource to communicate directly with the internet, it also generally needs a public IPv4 address and suitable security rules.

### Architecture Diagram

```text
Internet
   |
Internet Gateway
   |
Route table: 0.0.0.0/0 -> IGW
   |
Public subnet
   +-- Web load balancer / public-facing resource
```

### Real-world Example

A public Application Load Balancer receives customer requests. It forwards requests to application servers in private subnets.

### Interview Notes

- A route to an Internet Gateway is what makes the subnet public; the subnet name alone does not.
- A public route does not automatically make every resource reachable. Public IP addressing and security controls also apply.
- Keep databases and internal application servers private unless there is a specific, justified need otherwise.

### Common Questions

- **Does a public subnet mean all its instances are public?** No. Each resource still needs suitable addressing and allowed traffic.
- **What route usually makes an IPv4 subnet public?** A default route such as `0.0.0.0/0` pointing to an Internet Gateway.

## 4. Private Subnet

### Definition

A **private subnet** does not have a direct route to an Internet Gateway for internet access. Resources can still communicate with other networks through routes to services such as a NAT Gateway, VPN, Transit Gateway, or VPC endpoint.

### Architecture Diagram

```text
Private subnet
   +-- Application server
   +-- Database
        |
        +-- internal VPC routes
        +-- optional outbound route through NAT Gateway
        +-- optional private service access through VPC endpoint
```

### Real-world Example

An online store keeps its application servers and database in private subnets. The application servers receive requests from a load balancer and use a NAT Gateway only when they need outbound internet access for updates.

### Interview Notes

- Private does not mean isolated from every network; it means no direct internet route through an Internet Gateway.
- Prefer private connectivity options such as VPC endpoints when they fit the use case.
- Restrict inbound and outbound traffic even in private subnets.

### Common Questions

- **Can a private subnet access the internet?** It can have outbound access through a NAT Gateway, but that does not make it directly reachable from the internet.
- **Can a private subnet access AWS services without NAT?** Often yes, using an appropriate VPC endpoint.

## 5. Route Tables

### Definition

A **route table** contains rules that tell network traffic where to go. Each route has a destination CIDR or prefix list and a target, such as a local VPC route, Internet Gateway, NAT Gateway, or Transit Gateway. A subnet is associated with a route table; if no explicit association is made, it uses the VPC's main route table.

When multiple routes match, AWS uses the most specific matching route.

### Architecture Diagram

```text
Subnet
  |
  +--> Route table
        10.20.0.0/16 -> local
        0.0.0.0/0    -> NAT Gateway
        10.50.0.0/16 -> Transit Gateway
```

### Real-world Example

A private application subnet has a local route to other VPC resources, a default route to a NAT Gateway for outbound IPv4 internet access, and a route to a Transit Gateway for a corporate network.

### Interview Notes

- Routes control the next hop; security groups and network ACLs control whether traffic is allowed.
- A route is not a firewall rule.
- Check both directions when troubleshooting connectivity; return traffic also needs a valid route.

### Common Questions

- **What does the local route do?** It allows routing between addresses within the VPC's CIDR ranges.
- **Why can traffic still fail when a route exists?** Security groups, network ACLs, host firewalls, DNS, or the destination service may still block or fail the connection.

## 6. Internet Gateway

### Definition

An **Internet Gateway (IGW)** is a horizontally scaled, redundant VPC component that enables communication between a VPC and the internet when routes and addressing are configured. It is attached to a VPC.

### Architecture Diagram

```text
Internet
   |
  IGW
   |
Route table: 0.0.0.0/0 -> IGW
   |
Public subnet
   |
Resource with public IPv4 address
```

### Real-world Example

A public-facing web load balancer has a route through an IGW and is configured to receive internet traffic. Its security group allows only the intended listener ports.

### Interview Notes

- An IGW is attached to a VPC, not directly to an individual EC2 instance.
- A route to an IGW alone is not enough for inbound IPv4 internet connectivity; the resource needs public addressing and allowed traffic.
- The IGW does not replace security groups or network ACLs.

### Common Questions

- **What makes a subnet public?** Its route table has a route to an IGW for internet-bound traffic.
- **Can an instance in a private subnet use an IGW directly?** Not for direct internet access unless the subnet routing and resource addressing are changed accordingly.

## 7. NAT Gateway

### Definition

A **NAT Gateway** lets resources in a private subnet initiate outbound IPv4 connections to the internet or other external destinations without allowing those destinations to initiate connections back to the private resources. A public NAT Gateway is placed in a public subnet and uses an Elastic IP address.

### Architecture Diagram

```text
Private subnet                  Public subnet
Application -> route to NAT ---> NAT Gateway -> route to IGW -> Internet
```

### Real-world Example

Private application servers download operating system updates through a NAT Gateway. Internet hosts cannot start a new connection directly to those private servers through the NAT Gateway.

### Interview Notes

- A NAT Gateway provides outbound connectivity; it is not a general-purpose inbound gateway or a firewall.
- For higher availability, teams commonly deploy a NAT Gateway in each AZ and route each private subnet to the NAT Gateway in its AZ.
- NAT Gateways have hourly and data processing charges. VPC endpoints may be a more suitable path for supported AWS services.

### Common Questions

- **Does a NAT Gateway allow inbound internet connections to private instances?** No, it supports connections initiated from the private side and their responses.
- **Where should a public NAT Gateway be placed?** In a public subnet with a route to an Internet Gateway.

## 8. Security Groups

### Definition

A **security group** is a stateful virtual firewall associated with network interfaces and supported AWS resources. It has allow rules for inbound and outbound traffic; it does not have explicit deny rules. Response traffic for an allowed connection is automatically tracked.

### Architecture Diagram

```text
Client
  |
  | allowed inbound HTTPS
  v
[Load balancer + Security Group]
  |
  | allowed from load balancer SG
  v
[Application + Security Group]
```

### Real-world Example

A web server security group allows HTTPS from approved client ranges. The application server security group allows its application port only from the load balancer's security group, rather than from every IP address.

### Interview Notes

- Security groups are stateful and operate at the resource/network-interface level.
- Rules allow traffic; there is no explicit deny rule in a security group.
- Referencing another security group can make rules easier to maintain than hard-coding changing IP addresses.

### Common Questions

- **Are security groups stateful or stateless?** Stateful: response traffic for an allowed connection is automatically permitted.
- **Can a security group deny one source while allowing another?** It uses allow rules only; use network ACLs or other controls when explicit network-layer denies are needed.

## 9. Network ACLs

### Definition

A **network access control list (network ACL or NACL)** is a stateless traffic filter associated with a subnet. It has numbered inbound and outbound allow and deny rules. Because it is stateless, return traffic must be allowed separately.

### Architecture Diagram

```text
Internet / VPC traffic
          |
     [Subnet NACL]
     inbound rules
          |
      Resources
          |
     outbound rules
```

### Real-world Example

A team uses a NACL to block a known unwanted IP range at the subnet boundary. It also checks that the outbound rules allow return traffic for expected connections.

### Interview Notes

- NACLs are stateless and apply at the subnet boundary.
- Rules are evaluated in ascending rule-number order; the first matching rule is applied.
- Security groups are usually the primary resource-level control; NACLs can provide an additional subnet-level control.

### Common Questions

- **How are NACLs different from security groups?** NACLs are stateless and subnet-level; security groups are stateful and resource/network-interface-level.
- **Why can return traffic fail with a NACL?** The NACL must separately allow the return direction, including the relevant ephemeral ports where applicable.

## 10. VPC Peering

### Definition

**VPC Peering** creates a private network connection between two VPCs so resources can communicate using private IP addresses, subject to routes and security rules. Peering can connect VPCs in the same or different AWS accounts and Regions, where supported.

Peering is not transitive: traffic does not automatically pass through one peered VPC to reach another.

### Architecture Diagram

```text
VPC A route table                 VPC B route table
VPC B CIDR -> Peering connection  VPC A CIDR -> Peering connection
          \                         /
           +---- VPC Peering -------+
```

### Real-world Example

A development VPC needs private access to a shared services VPC. The teams create a peering connection and add routes in both VPCs, then allow the required traffic in their security controls.

### Interview Notes

- Peering requires route-table updates on both sides and compatible, non-overlapping address ranges.
- Peering is one-to-one and non-transitive; it does not act as a router between other VPCs.
- A large number of peerings can become difficult to manage.

### Common Questions

- **Is VPC Peering transitive?** No. If A peers with B and B peers with C, A cannot use B to reach C through peering.
- **Can peered VPCs communicate over public IPs?** The peering connection is for private IP connectivity; configure and use private addresses and routes.

## 11. Transit Gateway

### Definition

**AWS Transit Gateway** is a managed network hub that connects VPCs and on-premises networks through attachments. It supports centralized routing and can reduce the need to create many individual VPC peerings.

### Architecture Diagram

```text
VPC A ----\
VPC B -----+---- Transit Gateway ---- VPN / Direct Connect
VPC C ----/             |
                    route tables
```

### Real-world Example

A company connects dozens of application VPCs to a Transit Gateway. Shared network and security teams manage routes between application VPCs and a corporate network centrally.

### Interview Notes

- Transit Gateway provides hub-and-spoke connectivity and supports transitive routing when attachments and route tables allow it.
- Attachments do not automatically mean every connected network can communicate; Transit Gateway route tables and VPC route tables still need correct routes.
- Plan segmentation, route propagation, and ownership to avoid unintended connectivity.

### Common Questions

- **When might you choose Transit Gateway over peering?** When many VPCs or on-premises networks need centrally managed connectivity.
- **Does Transit Gateway automatically connect all attached VPCs?** No. Routes and attachment associations/propagations determine which networks can communicate.

## 12. AWS PrivateLink

### Definition

**AWS PrivateLink** provides private connectivity from a consumer VPC to a supported AWS service or a service offered by another account. A common pattern uses an interface VPC endpoint in the consumer VPC and an endpoint service in the provider VPC, often backed by a Network Load Balancer.

### Architecture Diagram

```text
Consumer account/VPC                 Provider account/VPC
Application
    |
Interface VPC endpoint -- private --> Endpoint service
                                      (often behind an NLB)
```

### Real-world Example

A software company offers an internal API to customers in other AWS accounts. Customers connect through interface endpoints without creating broad VPC-to-VPC network connectivity.

### Interview Notes

- PrivateLink is service-oriented private connectivity; the consumer does not need general network access to the provider VPC.
- Interface endpoints create network interfaces in the consumer's subnets.
- The provider controls which principals can connect to its endpoint service; DNS and endpoint security groups also matter.

### Common Questions

- **How is PrivateLink different from VPC Peering?** PrivateLink exposes a specific service privately; peering connects VPC networks for private IP communication.
- **Does a consumer need a route to the provider VPC CIDR?** Typically no broad provider-VPC route is needed for the interface endpoint connection.

## 13. VPN

### Definition

An AWS **Site-to-Site VPN** creates encrypted IPsec tunnels over the internet between an on-premises network and AWS, commonly through a Virtual Private Gateway or Transit Gateway. AWS Client VPN is a separate service for remote users connecting to AWS and on-premises networks.

### Architecture Diagram

```text
On-premises network
       |
Customer gateway device
       |
   Internet
       |
IPsec VPN tunnels
       |
Virtual Private Gateway or Transit Gateway
       |
      VPC
```

### Real-world Example

A company connects its office network to an AWS VPC using Site-to-Site VPN so employees can privately access internal applications.

### Interview Notes

- Site-to-Site VPN traffic uses encrypted IPsec tunnels over the internet.
- AWS commonly provides two tunnels for a Site-to-Site VPN connection; configure and monitor both for resilience.
- VPN can be quicker to establish than a dedicated physical connection, but internet path performance can vary.

### Common Questions

- **Is Site-to-Site VPN traffic encrypted?** The IPsec tunnels encrypt traffic between the VPN endpoints.
- **What is the difference between Site-to-Site VPN and Client VPN?** Site-to-Site connects networks; Client VPN provides remote access for individual users.

## 14. Direct Connect

### Definition

**AWS Direct Connect** provides a dedicated network connection between a customer network and AWS through a Direct Connect location. It can provide more consistent network performance than internet-based connectivity, but setup takes coordination and it is not automatically encrypted.

### Architecture Diagram

```text
Customer data center
        |
Customer / network provider connection
        |
AWS Direct Connect location
        |
Direct Connect connection
        |
Virtual interface -> AWS network / VPC connectivity
```

### Real-world Example

A company moves large amounts of data between its data center and AWS regularly. It uses Direct Connect for predictable connectivity and adds a VPN over the connection when encryption is required.

### Interview Notes

- Direct Connect is private, dedicated connectivity, but it should not be assumed to provide encryption by itself.
- VPN over Direct Connect can add encryption; use redundancy and failover planning for critical workloads.
- Direct Connect and Site-to-Site VPN have different setup, performance, and resiliency trade-offs.

### Common Questions

- **Is Direct Connect encrypted by default?** No. Use encryption such as a VPN over Direct Connect when required.
- **Why use Direct Connect instead of VPN?** It can offer more consistent private connectivity for suitable use cases, but takes more planning and provisioning.

## 15. Cross-Account Networking

### Definition

**Cross-account networking** connects or shares network resources between separate AWS accounts. It is an architecture pattern, not a single AWS service. Common options include VPC Peering, Transit Gateway, PrivateLink, and sharing subnets with AWS Resource Access Manager (RAM).

Cross-account IAM access and network connectivity are separate concerns: granting a role permission to manage an account does not automatically create a network path.

### Architecture Diagram

```text
Account A                                  Account B
+------------------+       +--------------------------------+
| Application VPC  |-------| Shared services VPC            |
|                  | Peering / Transit Gateway / PrivateLink|
+------------------+       +--------------------------------+
          \                   /
           +-- routes, policies, and security controls --+
```

### Real-world Example

A platform team owns a shared services account with central logging and DNS services. Application teams use separate accounts and connect to only the shared services they need, using a Transit Gateway or PrivateLink depending on the access pattern.

### Interview Notes

- Choose the pattern based on whether teams need network-to-network connectivity, access to a specific service, or shared subnets.
- AWS RAM can share supported resources, such as subnets, with other accounts; sharing does not bypass network or IAM controls.
- Plan ownership, routes, DNS, security groups, NACLs, and account permissions together.
- Use explicit account IDs and approved principals when setting up cross-account access.

### Common Questions

- **Does cross-account IAM permission provide network access?** No. IAM authorizes AWS API actions; routes and network controls provide data-plane connectivity.
- **Which option exposes one service without connecting whole networks?** AWS PrivateLink is often a good fit.
- **Which option is useful as a hub for many accounts and VPCs?** Transit Gateway is commonly used for centralized routing.

## Quick Comparison

| Need | Common option |
|---|---|
| Direct internet access for a public-facing resource | Public subnet route through an Internet Gateway, public addressing, and restrictive security rules |
| Outbound IPv4 internet access from private resources | NAT Gateway, or a suitable VPC endpoint for supported AWS services |
| Private connection between two VPCs | VPC Peering for a simple pair, or Transit Gateway for hub-and-spoke |
| Private access to one service in another VPC/account | AWS PrivateLink |
| Encrypted connection over the internet to an office/data center | Site-to-Site VPN |
| Dedicated network connectivity to AWS | Direct Connect, with separate encryption and resilience planning |

## Troubleshooting Checklist

When a connection does not work, check the path in order:

1. Confirm the source and destination IP addresses and CIDR ranges do not conflict.
2. Check DNS resolution if the connection uses a name.
3. Check subnet route tables in both directions.
4. Check security group inbound and outbound rules.
5. Check NACL inbound and outbound rules, including return traffic.
6. Check gateway, peering, endpoint, VPN, or Transit Gateway attachments and their routes.
7. Check host firewalls, application listeners, and whether the destination service is healthy.
8. Use VPC Flow Logs or other approved network logging to help identify where traffic is accepted or rejected.