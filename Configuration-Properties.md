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
