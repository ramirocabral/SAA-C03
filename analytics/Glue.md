## TLDR

Managed **extract, transform, and load (ETL)** service.

## Overview

- Prepare and transform data for analytics.
- Serverless.

### Data Catalog

The Glue Data Crawler will crawl for data stored in [[S3]], [[RDS]], [[DynamoDB]] or third-party sources and send the metadata to the Glue Data Catalog.
Stores metadata for data in other services.

![[../attachments/Pasted image 20250910233520.png]]
### Job Bookmarks

Prevent re-processing old data.

### DataBrew

Clean and normalize data using pre-built transformations.

### Streaming ETL

Built on Apache Spark, compatible with Kinesis Data Streaming, Kafka, and MSK.(managed Kafka)

### Glue Studio

 Interface that makes it easy to create, run, and monitor data integration jobs. 

## Example: convert data into Parquet

![[glue_parquet.png]]
