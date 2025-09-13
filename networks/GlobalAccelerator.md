![[Pasted image 20221101170746.png]]

## Features

- Leverage the AWS internal network and Edge Locations to route to app.
- Distribute traffic to optimal endpoints over AWS Network.
- Two static anycast IPs as fixed entrypoints.
- Global service.
- Good fit for non HTTP use cases.
- Consistent performance.
- Health Checks with automatic failover.
- DDOs protection with [[Shield]].

## Targets

Public or Private:

- [[ELB]] ALB.
- [[ELB]] NLB.
- Elastic IP.
- [[EC2]] instances.
