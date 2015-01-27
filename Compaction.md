* Author: Ziyang
* Reviewer: Henry

One of the canonical use cases of Gobblin is periodically extracting data from data stores, where we extract full snapshots of the data store with low frequency (due to their sizes), and extract deltas of the snapshots, which contains all records inserted or updated since the last extraction, with higher frequency. Each time we extract deltas, we merge them with the latest snapshot we have, which is called a _compaction_. 

One way to perform compaction is to Hive. Let us look at a few examples.

## A Simple Example

Suppose we have one snapshot table 'snapshot (key int, value string)' and one delta table 'delta(key int, value string)'. Both tables have been extracted, and stored in avro format (e.g., snapshot.avro, delta.avro, schema.avsc).

We first create tables for snapshot and delta:

```
CREATE EXTERNAL TABLE snapshot
STORED AS AVRO
LOCATION '<path-to-snapshot.avro>'
TBLPROPERTIES ('avro.schema.url'='<path-to-schema.avsc>');
```

The delta table can be created similarly. Note that If you are using a Hive version before 0.14, the create table statement has to be written as

```
CREATE EXTERNAL TABLE snapshot
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.avro.AvroSerDe'
STORED AS 
INPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerOutputFormat'
LOCATION '<path-to-snapshot.avro>'
TBLPROPERTIES ('avro.schema.url'='<path-to-schema.avsc>');
```

Next we retrieve the records in the snapshot that are not updated in the delta, using a left outer join:

```
CREATE TEMPORARY TABLE not_updated AS
SELECT snapshot.key, snapshot.value FROM
snapshot LEFT OUTER JOIN delta
ON snapshot.key=delta.key
WHERE delta.key IS NULL;
```

Note that `delta.key is null` should be in the WHERE clause rather than the join condition (i.e., `ON snapshot.key=delta.key AND delta.key IS NULL`), since the outer join has to be evaluated on condition `snapshot.key=delta.key` first, before certain keys in delta become NULL.

If you are using a Hive version before 0.14, you may change TEMPORARY TABLE to TABLE or VIEW.

An alternative way to retrieve not_updated is using a NOT IN subquery:

```
CREATE TEMPORARY TABLE not_updated AS
SELECT * from SNAPSHOT
WHERE snapshot.key NOT IN
(SELECT delta.key FROM delta);
```

However, this only works if the primary key of snapshot and delta contains a single attribute.

Finally we do a UNION ALL on not_updated and delta:
```
CREATE TABLE new_snapshot AS 
SELECT * FROM not_affected
UNION ALL
SELECT * FROM delta;
```