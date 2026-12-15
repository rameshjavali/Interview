# AWS Troubleshooting Guide

This guide covers common AWS connectivity, access, scaling, monitoring, DNS, and Kubernetes issues. Start with the narrowest checks first, confirm the expected source and destination, and change one thing at a time.

## 1. EC2 Instance Not Reachable

### Checks

1. Confirm the instance is running and its status checks are passing.
2. Verify the source IP and destination address are correct.
3. Check the instance's security group inbound and outbound rules.
4. Check the subnet's network ACL, including return traffic.
5. Check the subnet route table and the routes back to the client.
6. For direct internet access, confirm an Internet Gateway route and a public IPv4 or Elastic IP address.
7. Confirm SSH is running and listening on the expected port.
8. Check the operating system firewall and local routing.
9. If appropriate, try AWS Systems Manager Session Manager or EC2 Instance Connect to separate an OS issue from a network-path issue.

### Commands

```bash
ping <public-ip-or-hostname>
ssh -vvv -i <key-file> <user>@<public-ip>
telnet <host> 22
traceroute <host>
```

`ping` may fail because ICMP is blocked even when SSH works. `telnet` may not be installed; `nc -vz <host> 22` or PowerShell's `Test-NetConnection <host> -Port 22` can test TCP connectivity. Never expose SSH broadly just to test connectivity.

### Common Causes

- Instance is stopped, still starting, or failing status checks.
- Missing public IP, wrong route, or missing Internet Gateway route.
- Security group, NACL, host firewall, or upstream network blocks the port.
- SSH daemon is stopped, the username or key is wrong, or the instance is listening on another port.

### Interview Answer

Start by confirming instance state and status checks. Then trace the network path: destination IP, security group, NACL, route table, Internet Gateway or other gateway, and return route. If packets reach the host, check the SSH service and OS firewall. Use a permitted alternate access method, such as Session Manager, to isolate the layer where the failure occurs.

## 2. S3 Access Denied

### Checks

- Confirm which IAM identity or role the application is using.
- Check the identity policy and the bucket policy for required actions and resources.
- Confirm the bucket and object key are correct and that the object exists.
- Check S3 Block Public Access settings if public access was intentionally expected.
- If the object uses SSE-KMS, check the KMS key policy and caller's KMS permissions.
- Check organization controls, permission boundaries, VPC endpoint policies, and explicit denies.
- Review CloudTrail for relevant management events; S3 object-level data events are available only when configured.

### Commands

```bash
aws sts get-caller-identity
aws s3api head-object --bucket <bucket-name> --key <object-key>
aws s3api get-bucket-policy-status --bucket <bucket-name>
```

An access-denied response does not always prove an object is missing; permissions and object existence can affect what the caller is allowed to learn.

### Common Causes

- Missing IAM or bucket-policy permission.
- An explicit `Deny` in a bucket policy, organization policy, endpoint policy, or other applicable control.
- Incorrect bucket name, object key, or account.
- Missing KMS permissions for an encrypted object.
- Public access is blocked when the caller expected anonymous access.

## 3. RDS Connectivity Issue

### Checks

- Confirm the database is available and use its current endpoint and port.
- Check the database security group allows traffic from the application security group or approved client range.
- Confirm the database subnet group, VPC, and route tables support the intended path.
- Check NACLs and security groups on both sides.
- Verify DNS resolution and that the client uses the correct database name.
- Confirm the database is not overloaded and the database engine is listening.
- For cross-VPC or on-premises clients, verify peering, Transit Gateway, VPN, or Direct Connect routes as applicable.

### Commands

```bash
nslookup <rds-endpoint>
nc -vz <rds-endpoint> <port>
```

Use the configured engine port. For example, MySQL commonly uses `3306` and PostgreSQL commonly uses `5432`; do not assume every database uses the same port.

### Common Causes

- Client is outside the permitted network path or security group source.
- Wrong endpoint, port, username, or database configuration.
- Missing return route or restrictive NACL rule.
- Database is in a maintenance, recovery, or unavailable state.

## 4. Load Balancer Not Routing Traffic

### Checks

- Check the load balancer state, listener, and listener rules.
- Check target group target health and the health check path, port, protocol, and success codes.
- Confirm targets are registered and in the expected Availability Zones.
- Check load balancer and target security groups, plus NACLs and routes.
- Confirm the application is listening on the target port and returns a successful health-check response.
- Review application and load balancer access logs or metrics where enabled.

### Common Causes

- Targets fail health checks because the path, port, protocol, or expected response is wrong.
- The target security group does not allow traffic from the load balancer security group.
- Listener rules send requests to the wrong target group.
- Application process is stopped or bound only to localhost.

### Interview Notes

For an unhealthy target, check the target group's health reason first, then verify the application listener and the security path from the load balancer to the target.

## 5. VPC Peering Not Working

### Checks

- Confirm the peering connection is active and accepted where acceptance is required.
- Verify the VPC CIDR ranges do not overlap.
- Add routes to the peer CIDR in both VPCs' relevant route tables.
- Check security groups, NACLs, and host firewalls on both sides.
- Confirm the destination uses a private IP and the return route exists.
- Check DNS resolution options if private DNS names must resolve across the peering connection.

### Important Interview Point

VPC Peering is **not transitive**. If VPC A peers with VPC B and VPC B peers with VPC C, A cannot use B as a router to reach C through those peering connections.

### Common Causes

- Peering is pending acceptance or was deleted.
- One side is missing a route or return route.
- CIDRs overlap.
- Security rules allow only one direction or the wrong source range.

## 6. Transit Gateway Connectivity Issue

### Checks

- Confirm the Transit Gateway attachment is available and accepted if required.
- Check the attachment is associated with the intended Transit Gateway route table.
- Check route propagation or static routes in the Transit Gateway route table.
- Confirm the VPC route table points the destination CIDR to the Transit Gateway.
- Verify the remote network has a return route.
- Check security groups, NACLs, and firewalls at both ends.
- Check VPN or Direct Connect status and advertised routes if the path uses them.

### Common Causes

- Attachment is not associated with the expected route table.
- Route propagation is disabled or the destination route is missing.
- The VPC route table or remote network lacks the return path.
- Security rules block the traffic even though routes are present.

## 7. Security Group Issue

### Symptoms

- Application is unreachable or connections time out.
- One application tier can connect while another cannot.

### Checks

- Verify inbound and outbound rules on the source and destination resources.
- Confirm the source CIDR or referenced security group is correct.
- Confirm the protocol and destination port match the application listener.
- Check whether the security group is attached to the correct network interface or resource.
- Remember that security groups are stateful, but an outbound rule may still block a new outbound connection.

### Common Port Examples

| Service | Common port |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |
| SSH | 22 |
| MySQL | 3306 |
| PostgreSQL | 5432 |

These are common defaults, not guarantees; verify the application's configured port.

### Interview Notes

Security groups are stateful, resource-level firewalls with allow rules. Prefer referencing the caller's security group for tier-to-tier access instead of allowing broad source ranges.

## 8. Network ACL Issue

### Symptoms

- One-way or intermittent connectivity.
- Requests leave a subnet but responses do not return.
- Traffic fails after a NACL rule change.

### Checks

- Review inbound and outbound NACL rules for the affected subnets.
- Check rule numbers: NACL rules are evaluated in ascending order, and the first matching rule applies.
- Confirm both the request and response directions are allowed.
- For TCP, account for the client's ephemeral return port range where required.
- Check NACLs on every subnet the traffic crosses.

### Important Interview Point

A NACL is **stateless**. Unlike a security group, it does not automatically allow response traffic for an allowed request.

## 9. Cross-Account Access Issue

### Scenario

An EC2 workload in Account A needs to access an S3 bucket in Account B.

### Checks

- Confirm the EC2 instance has the intended IAM role attached.
- Check the role's identity policy allows the required S3 actions on the correct bucket or objects.
- Check the S3 bucket policy allows the Account A role or account principal.
- If using `AssumeRole`, verify the target role's trust policy trusts the caller and the caller is allowed to assume it.
- Check for explicit denies, organization policies, permission boundaries, and KMS key permissions.
- Confirm the application is actually using the expected role credentials.

### Common Causes

- The role policy allows access but the bucket policy does not, or vice versa.
- Trust relationship names the wrong account or role.
- The application uses different credentials than expected.
- The object is encrypted with a KMS key that does not allow the caller.

## 10. Auto Scaling Not Triggering

### Checks

- Confirm the Auto Scaling group has the expected minimum, desired, and maximum capacity.
- Check the scaling policy is attached and enabled.
- Verify the CloudWatch alarm is monitoring the right metric, dimensions, and period.
- Review the Auto Scaling group's activity history for launch failures or blocked scaling.
- Check instance quotas, subnet IP capacity, launch template settings, and service-linked role permissions.
- Confirm the metric can reach the threshold for long enough to satisfy evaluation settings.

### Example

A target tracking policy can maintain average CPU near a chosen target. A simple alarm-based policy might scale out above 80% CPU and scale in below 30%, but thresholds and evaluation periods should be based on workload behavior.

### Common Causes

- The group is already at its maximum or minimum capacity.
- Alarm dimensions do not match the instances or load balancer being monitored.
- Instance launch fails due to quota, subnet capacity, or configuration errors.
- Metric data is missing or the scaling policy is not associated with the group.

## 11. CloudWatch Alarm Not Triggering

### Checks

- Check the alarm state: `OK`, `ALARM`, or `INSUFFICIENT_DATA`.
- Verify the namespace, metric name, dimensions, statistic, period, and threshold.
- Confirm the metric is being published and has recent data.
- Review evaluation periods and the configured treatment of missing data.
- Confirm alarm actions are enabled and the SNS topic or other target is correct.
- For SNS, verify the subscription is confirmed and the destination can receive messages.

### Common Causes

- The alarm uses the wrong dimension or metric.
- The threshold or evaluation period does not match the expected behavior.
- Missing data is treated as non-alarming.
- Alarm actions are disabled or the notification destination is misconfigured.

## 12. Route 53 DNS Resolution Issue

### Checks

- Confirm the hosted zone is public or private as intended.
- Verify the record name, type, value, and routing policy.
- For a private hosted zone, confirm it is associated with the correct VPC.
- Check health check status if the record uses health-based routing.
- Review TTL and resolver caching; changes may not be visible immediately.
- Confirm the client uses the expected DNS resolver and is not using stale local cache.

### Commands

```bash
nslookup <name>
dig <name>
dig +trace <name>
```

`dig +trace` is useful for public DNS delegation checks; it does not replace checking VPC resolver behavior for private hosted zones.

### Common Causes

- Record is in the wrong hosted zone or has the wrong name or type.
- Private hosted zone is not associated with the client's VPC.
- DNS changes are still cached according to the TTL.
- Health-based routing considers the target unhealthy.

## 13. EKS API Server Issue

### Checks

- Check cluster status and API endpoint access mode.
- Confirm the client can reach the endpoint; private endpoints require network access to the cluster VPC.
- Check the kubeconfig context, cluster endpoint, and authentication credentials.
- Verify the caller is authorized through the cluster's access configuration and Kubernetes RBAC.
- For private clusters, check VPN, Direct Connect, peering, or Transit Gateway routes and security rules.
- Distinguish an AWS control-plane/API endpoint issue from a node or workload issue.

### Commands

```bash
aws eks describe-cluster --name <cluster-name> --region <region>
aws eks update-kubeconfig --name <cluster-name> --region <region>
kubectl cluster-info
kubectl get nodes
kubectl get events -A
```

### Common Causes

- Wrong kubeconfig context, expired credentials, or insufficient IAM/Kubernetes permissions.
- Client cannot reach a private cluster endpoint.
- Cluster endpoint access rules do not allow the client network.
- The API endpoint is reachable but nodes or workloads have a separate health issue.

## 14. EKS Upgrade Validation

After a control plane or node upgrade, validate the cluster in stages.

### Checks and Commands

```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments -A
kubectl get events -A
```

- Check node readiness, Kubernetes versions, and node group health.
- Check all critical pods and deployments are ready.
- Review events for scheduling, image-pull, storage, or networking errors.
- Test application health, ingress or load balancer routing, DNS, and storage operations.
- Confirm Pod Disruption Budgets and capacity allowed workloads to drain and reschedule.

### Add-ons

Review compatibility and health for:

- CoreDNS
- kube-proxy
- Amazon VPC CNI
- Storage and ingress-related add-ons used by the cluster

### Common Causes

- An add-on version is incompatible with the Kubernetes version.
- Node groups were not upgraded or have insufficient capacity.
- Workloads are blocked by disruption budgets or resource constraints.
- Networking, DNS, or storage behavior changed after the upgrade.