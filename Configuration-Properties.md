# System Configuration Properties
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
