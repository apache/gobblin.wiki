This page is a guide for [Camus](https://github.com/linkedin/camus) → Gobblin migration, intended for users and organizations currently using Camus. Camus is LinkedIn's previous-generation Kafka-HDFS pipeline.

It is recommended that one read [Kafka-HDFS Ingestion](https://github.com/linkedin/gobblin/wiki/Kafka-HDFS-Ingestion) before reading this page. This page focuses on the Kafka-related configuration properties in Gobblin vs Camus.

## Advantages of Migrating to Gobblin

**Operability**: Gobblin is a generic data ingestion pipeline that supports not only Kafka but several other data sources, and new data sources can be easily added. If you have multiple data sources, using a single tool to ingest data from these sources is a lot more pleasant operationally than deploying a separate tool for each source.

**Performance**: The performance of Gobblin in MapReduce mode is comparable to Camus', and faster in some cases (e.g., the average record size of a Kafka topic is not proportional to the average time of pulling a topic) due to a better mapper load balancing algorithm. In the new continuous ingestion mode (currently under development), the performance of Gobblin will further improve.

**Metrics and Monitoring**: Gobblin has a powerful end-to-end metrics collection and reporting module for monitoring purpose, making it much easier to spot problems in time and find the root causes. See the "Gobblin Metrics" section in the wiki and [this post](https://github.com/linkedin/gobblin/wiki/Gobblin-Metrics:-next-generation-instrumentation-for-applications) for more details.

**Features**: In addition to the above, there are several other useful features for Kafka-HDFS ingestion in Gobblin that are not available in Camus, e.g., handling late events in data compaction; dataset retention management; converter and quality checker; all-or-nothing job commit policy, etc. Also, Gobblin is under active development and new features are added frequently.

## Kafka Related Job Config Properties

This list contains Kafka-specific properties. For general configuration properties please refer to [Configuration Properties Glossary](https://github.com/linkedin/gobblin/wiki/Configuration%20Properties%20Glossary).

| Gobblin Property   |  Corresponding Camus Property |  Remark | Required |
|----------|-------------|------|:------:|
| topic.whitelist |  kafka.whitelist.topics | supports regex, default = .* (matches everything) | |
| topic.blacklist |  kafka.blacklist.topics  | supports regex, default = a^ (matches nothing) | |
| mr.job.max.mappers | mapred.map.tasks | number of mappers, default = 100 | |
| kafka.brokers  | kafka.host.url |  | yes |
| topics.move.to.latest.offset  | kafka.move.to.last.offset.list | Topics in this list will always start from the latest offset (i.e., no records will be pulled). To move all topics to the latest offset, use "all". This property should rarely, if ever, be used. Does not support regex. | |
| bootstrap.with.offset  | none | For new topics / partitions, this property controls whether they start at the earliest offset or the latest offset. Possible values: earliest, latest, skip. Default: latest | |
| reset.on.offset.out.of.range | none | This property controls what to do if a partition's previously persisted offset is out of the range of the currently available offsets. Possible values: earliest (always move to earliest available offset), latest (always move to latest available offset), nearest (move to earliest if the previously persisted offset is smaller than the earliest offset, otherwise move to latest), skip (skip this partition). Default: nearest | |