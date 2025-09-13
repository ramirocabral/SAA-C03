![[Pasted image 20221101130307.png]]
# Eastic File System

## TLDR 

High performance network file system which is pay per gb use and can attach to multiple services in multiple AZs.

## Features
- Multi AZ.
- High avalilable, scalable and expensive.
- Pay per use.
- Compatible with Linux AMIs. (NOT WINDOWS).
- Encryption at rest with [[KMS]].
- POSIX compliant. 
- Uses **NFS** protocol.

## Performance

- 1000s of clients 10GBs throughput.
- Can handle petabyte scale data.

- **Performance modes**:
  - General purpose (default).
  - Max I/O.
- **Throughput modes**:
  - Bursting (default): For throughput that scales with the amount of storage.
  - Provisioned: For applications that have a constant throughput.
  - Elastic: Scales throughput automatically based on workloads.

## Mount Targets

- [[VPC]]-bound.
- Used to mount the fs on [[EC2]] instances or other services.
- Uses [[SecurityGroup]].

## Storage classes

### Storage Tiers

Lifecycle policies available for cost savings. (Max 1 year of time in policy)

- **Standard**: Frequently accessed files.
- **Infrequent Access (EFS-IA)**: cost to retrieve files but lower storage costs.
- **Archive**: rarely accessed data.

### Availability and durability

- **Standard**: Multi-AZ, great for prod.
- **One Zone**: One AZ, great for dev, compatible with IA (EFS One-Zone IA).
