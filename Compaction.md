* Author: Ziyang
* Reviewer: Henry

One of the canonical use cases of Gobblin is periodically extracting data from data stores, where we extract full snapshots of the data store with low frequency (due to their sizes), and extract deltas of the snapshots, which contains all records inserted or updated since the last extraction, with higher frequency. Each time we extract deltas, we merge them with the latest snapshot we have, which is called a _compaction_. 

One way to perform compaction is to Hive. Let us look at a simple example with one snapshot table 'snapshot (key int, value string)' and one delta table 'delta(key int, value string)'. Both tables have been extracted, and stored in avro format (e.g., snapshot.avro, delta.avro, schema.avsc).

We first create tables for snapshot and delta:

```
CREATE EXTERNAL TABLE snapshot
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.avro.AvroSerDe'
STORED AS 
INPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerOutputFormat'
LOCATION '<path-to-snapshot.avro>'
TBLPROPERTIES ('avro.schema.url'='<path-to-schema.avsc>');
```

The delta table can be created similarly.

As of Hive 0.14 the above statement can be simplified as

```
CREATE EXTERNAL TABLE snapshot
STORED AS AVRO
LOCATION '<path-to-snapshot.avro>'
TBLPROPERTIES ('avro.schema.url'='<path-to-schema.avsc>');
```