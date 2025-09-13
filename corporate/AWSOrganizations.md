![[Pasted image 20221031085836.png]]

## TLDR
Manage multiple accounts and big user count at a central place. Also has features regarding pricing and setting standards.

## Features

- Global service.
- Manage multiple accounts.
- Main accounts -> management account.
- Other accounts -> member accounts. (can only be part of one organization)
- **Consolidated Billing** across all accounts.
- Pricing benefits from aggregated usage (volume discount for [[EC2]], [[S3]], etc.).
- **Shared reserved instances and Savings Plans** across accounts.
- API to automate AWS account creation.

![[organizations_example.png]]

## Advantages

- Multi Accounts vs One Account Multi VPC
- **Tagging standards** for billing purposes.
- Enable [[CloudTrail]] across all accounts, send logs to central [[S3]] account.
- Send CloudWatch logs to central logging account.
- Establish Cross Account Roles for Admin purposes.

### SCP (Service Control Policies)

- [[IAM]] policies applied to OU or Accounts to restrict **Users and Roles**. (don't apply to management account)
- Don't apply to service-linked-roles.
- An account must have an explicit allow from the root through each OU in the direct parth. (does not allow anything by default)

![[organizations_policies.png]]

## Tag Policies

- Standardize tags across accounts.
- Define tag keys and allowed values.
- Helps with Cost Allocation Tags and Attribute-based Access Control.
- Generate a report that lists all tagged/non-compliant resources.
- Can use [[EventBridge]] to monitor non-compliant tags.

## RAM (Resource Access Manager)

- Easily AMD securely share AWS resources within an account or within an organization. 
- You can share: 
  - Transit Gateways. 
  - License Manager configurations. 
  - [[Route53]] Resolver Rules. 
  - Subnets.
