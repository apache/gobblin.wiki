* Author: Sahil
* Reviewer: Ziyang

## System Configuration Properties
#### fs.uri
###### Description
Default file system URI for all file storage; over-writable by more specific configuration properties.
###### Default Value
file:///
###### Required
No
#### jobconf.dir
###### Description
Directory where all job configuration files are running Gobblin  in the standalone mode.
###### Default Value
None
###### Required
No
#### jobconf.extensions
###### Description
Comma-separated list of supported job configuration file extensions. When running in standalone mode, Gobblin will only pick up job files ending in these suffixes.
###### Default Value
pull,job
###### Required
No
#### jobconf.monitor.interval
###### Description
Job configuration file directory monitoring interval in milliseconds. When running in standalone mode, Gobblin will check jobconf.dir every "x" milliseconds to look for new config files.
###### Default Value
300000
###### Required
No
#### job.lock.dir
###### Description
Directory where job locks are stored.
###### Default Value
None
###### Required
Yes
#### state.store.dir
###### Description
Root directory where job and task state files are stored.
###### Default Value
None
###### Required
Yes
#### state.store.fs.uri
###### Description
File system URI for file-system-based job/task state store.
###### Default Value
file:///
###### Required
No
#### metrics.enabled
###### Description
Whether metrics collecting and reporting are enabled or not.
###### Default Value
true
###### Required
No
#### metrics.report.interval
###### Description
Metrics reporting interval in milliseconds.
###### Default Value
60000
###### Required
No
#### framework.jars 
##### Description
Comma-separated list of jars the Gobblin framework depends on.
##### Default Value
None
##### Required
No
#### launcher.type 
##### Description
Job launcher type; one of LOCAL, MAPREDUCE, YARN.
##### Default Value
 LOCAL 
##### Required
No
#### taskexecutor.threadpool.size 
##### Description
Size of the thread pool used by task executor for task execution.
##### Default Value
 10 
##### Required
No
#### tasktracker.threadpool.coresize 
##### Description
Core size of the thread pool used by task tracker for task state tracking and reporting.
##### Default Value
 10 
##### Required
No
#### tasktracker.threadpool.maxsize 
##### Description
Maximum size of the thread pool used by task tracker for task state tracking and reporting.
##### Default Value
 10 
##### Required
No
#### taskretry.threadpool.coresize 
##### Description
Core size of the thread pool used by the task executor for task retries.
##### Default Value
 2 
##### Required
No
#### taskretry.threadpool.maxsize 
##### Description
Maximum size of the thread pool used by the task executor for task retries.
##### Default Value
 2 
##### Required
No
#### task.maxretries 
##### Description
Maximum number of task retries.
##### Default Value
 5 
##### Required
No
#### task.retry.intervalinsec 
##### Description
Interval in seconds between task retries.
##### Default Value
 300 
##### Required
No
#### task.status.reportintervalinms 
##### Description
Task status reporting interval in milliseconds.
##### Default Value
 30000 
##### Required
No
#### writer.destination.type 
##### Description
Writer destination type; one of {HDFS, KAFKA}.
##### Default Value
 HDFS 
##### Required
No
#### writer.output.format 
##### Description
Writer output format; one of {AVRO, PARQUET, CSV}.
##### Default Value
 AVRO 
##### Required
No
#### writer.fs.uri 
##### Description
File system URI for writer output.
##### Default Value
 file:/// 
##### Required
No
#### writer.staging.dir 
##### Description
Staging directory of writer output.
##### Default Value
None
##### Required
Yes
#### writer.output.dir 
##### Description
Output directory of writer output.
##### Default Value
None
##### Required
Yes
#### email.alert.enabled 
##### Description
Whether alert emails are enabled or not.
##### Default Value
 false 
##### Required
No
#### email.notification.enabled 
##### Description
Whether job completion notification emails are enabled or not.
##### Default Value
 false 
##### Required
No
#### email.host 
##### Description
Host name of the email server.
##### Default Value
None
##### Required
Yes
#### email.smtp.port 
##### Description
SMTP port number.
##### Default Value
None
##### Required
Yes
#### email.user 
##### Description
User name of the sender email account.
##### Default Value
None
##### Required
No
#### email.password 
##### Description
User password of the sender email account.
##### Default Value
None
##### Required
No
#### email.from 
##### Description
Sender email address.
##### Default Value
None
##### Required
Yes
#### email.tos 
##### Description
Comma-separated list of recipient email addresses.
##### Default Value
None
##### Required
Yes

## Job Configuration Properties
### Common Extractor Configuration Properties
Name | Description | Default | Required
---- | ----------- | ------- | --------
source.entity | Name of the source entity (i.e. the source table name) that needs to be pulled from the source |   | Y
source.timezone | Timezone of the data being pulled in by the extractor | PST | Y
source.max.number.of.partitions | Maximum number of partitions to split this current run across | 20 | N
source.skip.first.record | True if you want to skip the first record of each data partition | false | N
extract.namespace | Namespace for the extract data |   | Y
source.conn.use.proxy.url | The URL of the proxy to connect to when connecting to the source |   | N
source.conn.use.proxy.port | The port of the proxy to connect to when connecting to the source |   | N
source.conn.username | The username to authenticate with the source |   | N
source.conn.password | The password to authenticate with the source |   | N
source.conn.host | The host URL |   | N
source.conn.rest.url | Url for rest api rest api authentication |   |
source.conn.version | Version number of communication protocol |   |
source.conn.timeout | The timeout set for connecting the source |   | N
source.conn.private.key | File location of the private key used for key based authentication |   | N
source.conn.known.hosts | File location of the known hosts used for key based authentication |   | N
extract.table.name | Table name in Hadoop which is different table name in source. | Source table name |

### FileBasedExtractor Specific Configuration Properties
Name | Description | Default | Required
---- | ----------- | ------- | --------
source.filebased.data.directory | The data directory from which to pull data |   | Y    
source.filebased.files.to.pull | A list of files to pull - this should be set in the Source class and the extractor will pull the specified files |   | Y      

### QueryBasedExtractor Specific Configuration Properties
The following table lists the query based extractor configuration properties:                               

Name | Description | Default | Required
---- | ----------- | ------- | --------
extract.table.type | snapshot_only - implies the data is being extracted as a full dump, append_only - implies the data is being extracted as append data (e.g. fact tables), snapshot_append - implies you apply append only data to a full dump (e.g. dimension tables) |   | Y
extract.is.full | True if this pull should treat the data as a full dump of table from the source, false otherwise | false | N
source.querybased.watermark.type | The format of the watermark that is used when extracting data from the source. Possible types are timestamp, date, hour, simple | timestamp | Y
extract.delta.fields | List of columns those will be used as the delta field for the data |   | Y
extract.primary.key.fields | List of columns those will be used as the primary key for the data |   |
source.querybased.start.value | Value for the watermark to start pulling data from, also the default watermark if the previous watermark cannot be found in the old task states |  | Y
source.querybased.partition.interval | Number of hours to pull in each partition | 1 | N
source.querybased.hour.column | Delta column with hour for hourly extracts (Ex: hour_sk) |   |
source.querybased .skip.high.watermark.calc | If it is true, skips high watermark calculation in the source and it will use partition higher range as high watermark instead of getting it from source | false |
source.querybased.query | The based query that the extractor should execute |   | N
source.querybased.hourly.extract | True if hourly extract is required | false |
source.querybased.extract.type | "snapshot" for the incremental dimension pulls. "append_daily", "append_hourly" and "append_batch" for the append data append_batch for the data with sequence numbers as watermarks |   |
source.querybased.end.value | The high watermark which this entire job should pull up to. If this is not specified, pull entire data from the table |   | N
source.querybased .append.max.watermark.limit | max limit of the high watermark for the append data.  CURRENT_DATE - X CURRENT_HOUR - X where X>=1 | CURRENT_DATE for daily extract CURRENT_HOUR for hourly extract |
source.querybased.is.watermark.override | True if this pull should override previous watermark with start.value and end.value. False otherwise. | false |
source.querybased .low.watermark.backup.secs | Number of seconds that needs to be backup from the previous high watermark. This is to cover late data.  Ex: Set to 3600 to cover 1 hour late data.  | 0 |
source.querybased.schema | Database name |   |  source.querybased.fetch.size | Total number of records that needs to be processed(read from source) in each batch |   |
source.querybased .is.specific.api.active | True if this pull needs to use source specific apis instead of standard protocols.  Ex: Use salesforce bulk api instead of rest api | false |

### Job/Task Specific Configuration Properties
Name | Description | Default | Required
---- | ----------- | ------- | --------
job.name | Job name. |   | Y
job.group | Job group. |   | N 
job.description | Job description. |   | N
job.schedule | Cron-based job schedule. |   | N
source.class | Fully qualified name of the Source class. |   | Y
source.wrapper.class | Fully qualified name of the SourceWrapper class. | default | N
converter.classes | Comma-separated list of fully qualified names of the Converter classes. The order is important as the converters will be applied in this order. |   | N
fork.operator.class | Fully qualified name of the ForkOperator class. | com.linkedin.uif.fork.IdentityForkOperator | N
fork.branches | Number of fork branches. | 1 | N
fork.branch.name.${branch index} | Name of a fork branch with the given index, e.g., 0 and 1. | fork_${branch index}, e.g., fork_0 and fork_1. |  job.commit.policy | Job commit policy, either full or partial. | full | N
workunit.retry.enabled | Whether retries of failed work units across job runs are enabled or not. | true | N
workunit.retry.policy | Work unit retry policy, can be one of {always, never, onfull, onpartial}. | always | N
job.max.failures | Maximum number of failures before an alert email is triggered. | 1 | N
job.runonce | Whether the job | false | N
job.disabled | Whether the job is disabled or not | false | N
job.jars | Comma-separated list of jar files the job depends on. |   | N
job.local.files | Comma-separated list of local files the job depends on. |   | N
job.hdfs.files | Comma-separated list of files on HDFS the job depends on. |   | N
writer.builder.class | Fully qualified name of the writer builder class. | |
com.linkedin.uif .writer.AvroDataWriterBuilder | N | writer.file.path | The relative path under ${writer.staging.dir} and ${writer.output.dir} the writer output is stored. | ${extract.namespace}/${extract.table.name}/${extract.extract.id}_{full|append} | N
writer.file.name | The name of the file the writer writes to. | part | Y
writer.buffer.size | Writer buffer size in bytes. | 4096 | N
writer.deflate.level | Writer deflate level. | 9 | N
writer.codec.type | Writer codec type. | DEFLATE | N
mr.job.root.dir | Working directory for a Gobblin Hadoop MR job. |   | Y
mr.job.max.mappers | Maximum number of mappers to use in a Gobblin Hadoop MR job. |   | N
qualitychecker.task.policies | Comma-separted list of fully qualified names of the TaskLevelPolicy classes that will run at the end of each Task |   | N
qualitychecker.task.policy.types | OPTIONAL implies the corresponding class in qualitychecker.task.policies is optional and if it fails the Task will still succeed, FAIL implies that if the corresponding class fails then the Task will fail too. | OPTIONAL | N
qualitychecker.row.policies | Comma-separted list of fully qualified names of the RowLevelPolicy classes that will run on each record |   | N
qualitychecker.row.policy.types | OPTIONAL implies the corresponding class in qualitychecker.row.policies is optional and if it fails the Task will still succeed, FAIL implies that if the corresponding class fails then the Task will fail too, ERR_FILE implies that if the record does not pass the test then the record will be written to an error file | OPTIONAL | N
qualitychecker.row.err.file | Location of the file to write to if one the record fails a qualitychecker.row.policies; | this file will only be written to if the policy type is ERR_FILE |   | N
data.publisher.type | The fully qualified name of the DataPublisher class to run, is responsible for publishing task data once all Tasks have been completed |   | Y
converter.csv.json.delimiter | The regex delimiter between CSV based files, only necessary when using the CsvToJsonConverter - e.g. ",", "/t" or some other regex |   | N
converter.avro.timestamp.format | Source format of the timestamp columns for Avro-related converters. |   | N
converter.avro.date.format | Source format of the date columns for Avro-related converters.  |   | N
converter.avro.time.format | Source format of the time columns for Avro-related converters.  |   | N
