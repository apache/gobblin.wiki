## System Configuration Properties
Name | Description | Default | Required
---- | ----------- | ------- | --------
fs.uri | Default file system URI for all file storage; over-writable by more specific configuration properties. | file:/// | N
jobconf.dir | Directory where all job configuration files are stored in the standalone deployment. |   | N
jobconf.extensions | Comma-separated list of supported job configuration file extensions. | pull,job | N
jobconf.monitor.interval | Job configuration file directory monitoring interval in milliseconds. | 300000 | N
job.lock.dir | Directory where file-system-based job locks are stored. |   | Y
state.store.dir | Root directory where job/task state files are stored. |   | Y
state.store.fs.uri | File system URI for file-system-based job/task state store. | file:/// | N
metrics.enabled | Whether metrics collecting and reporting are enabled or not. | true | N
metrics.report.interval | Metrics reporting interval in milliseconds. | 60000 | N
framework.jars | Comma-separated list of jars the Gobblin framework depends on. |   | N
launcher.type | Job launcher type; one of LOCAL, MAPREDUCE, YARN. | LOCAL | N
taskexecutor.threadpool.size | Size of the thread pool used by task executor for task execution. | 10 | N
tasktracker.threadpool.coresize | Core size of the thread pool used by task tracker for task state tracking and reporting. | 10 | N
tasktracker.threadpool.maxsize | Maximum size of the thread pool used by task tracker for task state tracking and reporting. | 10 | N
taskretry.threadpool.coresize | Core size of the thread pool used by the task executor for task retries. | 2 | N
taskretry.threadpool.maxsize | Maximum size of the thread pool used by the task executor for task retries. | 2 | N
task.maxretries | Maximum number of task retries. | 5 | N
task.retry.intervalinsec | Interval in seconds between task retries. | 300 | N
task.status.reportintervalinms | Task status reporting interval in milliseconds. | 30000 | N
writer.destination.type | Writer destination type; one of {HDFS, KAFKA}. | HDFS | N
writer.output.format | Writer output format; one of {AVRO, PARQUET, CSV}. | AVRO | N
writer.fs.uri | File system URI for writer output. | file:/// | N
writer.staging.dir | Staging directory of writer output. |   | Y
writer.output.dir | Output directory of writer output. |   | Y
email.alert.enabled | Whether alert emails are enabled or not. | false | N
email.notification.enabled | Whether job completion notification emails are enabled or not. | false | N
email.host | Host name of the email server. |   | Y
email.smtp.port | SMTP port number. |   | Y
email.user | User name of the sender email account. |   | N
email.password | User password of the sender email account. |   | N
email.from | Sender email address. |   | Y
email.tos | Comma-separated list of recipient email addresses. |   | Y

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
Name | Description | Default | Required
---- | ----------- | ------- | --------
extract.table.type | snapshot_only - implies the data is being extracted as a full dump, append_only - implies the data is being extracted as append data (e.g. fact tables), snapshot_append - implies you apply append only data to a full dump (e.g. dimension tables) |   | Y
extract.is.full | True if this pull should treat the data as a full dump of table from the source, false otherwise | false | N
source.querybased.watermark.type | The format of the watermark that is used when extracting data from the source. Possible types are timestamp, date, hour, simple | timestamp | Y
extract.delta.fields | List of columns those will be used as the delta field for the data |   | Y
extract.primary.key.fields | List of columns those will be used as the primary key for the data |   |
source.querybased.start.value | Value for the watermark to start pulling data from, also the default watermark if the previous watermark cannot be found in the old task states | 19700101000000 | Y
source.querybased.partition.interval | Number of hours to pull in each partition | 1 | N
source.querybased.hour.column | Delta column with hour for hourly extracts (Ex: hour_sk) |   |
source.querybased.skip.high.watermark.calc | If it is true, skips high watermark calculation in the source and it will use partition higher range as high watermark instead of getting it from source | false |
source.querybased.query | The based query that the extractor should execute |   | N
source.querybased.hourly.extract | True if hourly extract is required | false |
source.querybased.extract.type | "snapshot" for the incremental dimension pulls. "append_daily", "append_hourly" and "append_batch" for the append data append_batch for the data with sequence numbers as watermarks |   |
source.querybased.end.value | The high watermark which this entire job should pull up to. If this is not specified, pull entire data from the table |   | N
source.querybased.append.max.watermark.limit | max limit of the high watermark for the append data.  CURRENT_DATE - X CURRENT_HOUR - X where X>=1 | CURRENT_DATE for daily extract CURRENT_HOUR for hourly extract |
source.querybased.is.watermark.override | True if this pull should override previous watermark with start.value and end.value. False otherwise. | false |
source.querybased.low.watermark.backup.secs | Number of seconds that needs to be backup from the previous high watermark. This is to cover late data.  Ex: Set to 3600 to cover 1 hour late data.  | 0 |
source.querybased.schema | Database name |   |  source.querybased.fetch.size | Total number of records that needs to be processed(read from source) in each batch |   |
source.querybased.is.specific.api.active | True if this pull needs to use source specific apis instead of standard protocols.  Ex: Use salesforce bulk api instead of rest api | false |