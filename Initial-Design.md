## Motivation
ElastiCache supports redis cluster with multi-az. With this setting, redis' slave nodes are created at multiple availability zones.
Multi-AZ increases availability, but on the other hand, the configuration makes latency bad - redis client would access to different az's redis slaves.
In most cases applications are also deployed at multi-az, so reading from the same az's node is good for redis' availability and latency.

## Design
### lettuce
https://github.com/lettuce-io/lettuce-core/wiki/ReadFrom-Settings
Lettuce supports `readFrom` settings and currently they support `NEAREST` setting: accessing to the lowest latency node.

