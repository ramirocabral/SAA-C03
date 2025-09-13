![[Pasted image 20221030232125.png]]

## TLDR

Kubernetes in AWS. [[ECS]] Default options are not Kubernetes, but AWS own tech.

## Features

- Supports [[EC2]] and Fargate.
- Can use [[KMS]] to encrypt data in the etcd DB. 
- **IMPORTANT:** k8s is open-source, and ECS isn't. 
- **Autoscaling: Karpenter or Cluster Autoscaler**

## Options

### Managed Node Groups

- Creates [[EC2]] instances for you.
- [[ASG]] managed by EKS.
- Nodes are part of an [[ASG]] managed by EKS.
- Supports on demand and spot instances.

### Self Managed Nodes

- [[EC2]] created by the user and registered to the cluster.
- Can use prebuilt [[EKS]] optimized [[AMI]].
- Supports on-demand or spot instaces.

### Fargate

- No nodes, instances or maintance required.

## Data volumes

- Need to specify storage class.
- levarages a Container Storage Interface (CSI) driver to manage volumes.
- [[EBS]].
- [[FSx]] for Lustre.
- [[FSx]] for NetApp ONETAP.
- [[EFS]] (works with fargate).

**IAM Roles for Service Accounts (IRSA)**: provide fine-grained IAM permissions for invididual Pods in an EKS cluster.
