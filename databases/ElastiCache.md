![[Pasted image 20221101164642.png]]
# Elasticache

Managed Redis and Memcached service by AWS.

## Features
- In memory data store.
- Boost performance of DBs.
- Helps making applications stateless.
- Involves app changes.
- HIPAA compliant. 

## Use Cases
- Read heavy HPC tasks.
- Compute heavy HPC tasks.
- Session stores.
- High performance DB caching.
- ...

## Redis (and Valkey).

- **Multi AZ** with Auto-Failover.
- **Read replicas** to scale reads and have **high availability**.
- Data Durability using AOF persistence.
- Backup and restore features.
- Supports Sets and Sorted Sets.
- Supports geospatial data.

## Memcached

- Sharding.
- Multi-threaded.
- No high availability (replication).
- Backup and restore.(serverless)
- Non persistent.

## Security

- IAM Auth for Redis and Valkey.
- Can use SSL encryption for in-flight traffic..

## Cache Security

- Support for IAM Authentication only for Redis and Valkey.
- **Redis AUTH**: password authentication. Extra level of security. SSL encryption.
- Memcached supports SASL authentication.

## Patterns for using ElastiCache

- **Lazy Loading**: all the read data is cached, but can become stale.
- **Write Through**: adds or updates data in the cache when written to a DB.
- **Session Store**: expire data with TTL.

## Redis Use Case

- Gaming Leaderboards.
- **Redis Sorted Sets** guarantee both uniqueness and order.