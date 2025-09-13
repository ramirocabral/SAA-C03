![[cloudtrail.png]]

## Overview

- Provides governance, compliance and audit for AWS accounts.
- Enabled by default.
- Tracks and logs API requests within the aws account.
- Can put logs on [[CloudWatch]] Logs or [[S3]].
- By default, puts logs on S3 bucket with SSE. 
- **A trail can be applied to all regions or a single region.**
- Resource deleted -> Investigate CloudTrail first!

## CloudTrail Features

- **Management Events**:
  - Operations that are performed on resources in your AWS account.
  - **By default, trails are configured to log management events**.
  - **Read events** (don't modify resources) and **Write Events** (may modify resources).
- **Data Events**:
  - **By default, not logged**.(becuase of high volume)
  - Amazon S3 object-level activity.
  - [[Lambda]] function execution activity.
- **CloudTrail Insights Events**:
  - **Detect unusual activity** in your account.
  - Analyzes normal management events to create a baseline.
  - Continuosly analyzes write events to detect unusual patterns.
  - Events are sent to S3.
  - An [[EventBridge]] event is generated.

## Events Retention

- Events are stored for 90 days in CloudTrail.
- To keep them for longer, can send them to [[S3]] and use [[Athena]] to analyze them.

## CloudTrail Lake

- Run SQL-based queries on your events.
- Converts existing events in row-based JSON format to ORC.
- Needs a event data store, which can include:
	- Cloudtrail Events.
	- [[Config]] configuration items.
	- AWS Audit Manager evidence.
	- Events from outside from AWS.

**Cloudtrail Log File Validation**: Uses hashing for log file integrity validation.