* Author: Ziyang
* Reviewer: Lin

This page will guide you to set up Gobblin, and run a quick and simple first job.

# Download and Build

* Checkout Gobblin for Github:

`git clone https://github.com/linkedin/gobblin.git`

* Build Gobblin: Gobblin is built using Gradle. cd to your gobblin-os folder and run

`./gradlew clean build`

Gobblin provides a Gradle wrapper, which means you do not need to install Gradle before building Gobblin.

*&lt;lqiao&gt; It seems running gradlew will automatically install gradle. So gradle installation is not a prerequisite &lt;/lqiao&gt;*

# Run Your First Job

Here we illustrate how to run a simple job. This job will pull the five latest revisions of each of the four Wikipedia pages: NASA, Linkedin, Parris_Cues and Barbara_Corcoran. A total of 20 records, each corresponding to one revision, should be pulled if the job is successfully run. The records will be stored as Avro files.

## Preliminary  *&lt;lqiao&gt; Introduction? &lt;/lqiao&gt;*

Each Gobblin job minimally involves three interfaces: Source, Extractor and DataWriter. As the names suggest, Source defines the source to pull data from, Extractor implements the logic to extract data records, and DataWriter defines the way the extracted records are output. A job may optionally have one or more Converters, which transform the extracted records (i.e., T in ETL), as well as one or more QualityCheckers that check the quality of the extracted records and determine whether they conform to certain policies.

Some of the classes relevant to this example include [WikipediaSource](https://github.com/linkedin/gobblin/blob/20900f773a86075d06c9f64175de8ef58813d63a/example/src/main/java/com/linkedin/uif/example/wikipedia/WikipediaSource.java), [WikipediaExtractor](https://github.com/linkedin/gobblin/blob/20900f773a86075d06c9f64175de8ef58813d63a/example/src/main/java/com/linkedin/uif/example/wikipedia/WikipediaExtractor.java), [WikipediaConverter](https://github.com/linkedin/gobblin/blob/20900f773a86075d06c9f64175de8ef58813d63a/example/src/main/java/com/linkedin/uif/example/wikipedia/WikipediaConverter.java), and [AvroHdfsDataWriter](https://github.com/linkedin/gobblin/blob/20900f773a86075d06c9f64175de8ef58813d63a/writer/src/main/java/com/linkedin/uif/writer/AvroHdfsDataWriter.java). We will not use QualityCheckers in this example.

## Steps

* Create a folder to store the job configuration file. Put `wikipedia.pull` in this folder, and set environment variable `GOBBLIN_JOB_CONFIG_DIR` to point to this folder.

* Create a folder as Gobblin's working directory. Gobblin will write job output as well as some other information there. Set environment variable `GOBBLIN_WORK_DIR` to point to that folder.  *&lt;lqiao&gt; should be GOBBLIN_WORK_DIR&lt;/lqiao&gt;*

*&lt;lqiao&gt; unpack gobblin distribution: tar -xzvf gobblin-dist.tar.gz; cd gobblin-dist &lt;/lqiao&gt;*

* To run the job, go to the Gobblin folder and run 

`bin/gobblin-test.sh start`

The job log, which contains the progress and status of the job, will be written into `logs/gobblin-current.log` (to change where the log is written, modify the Log4j configuration file `conf/log4j-test.xml`). Stdout will be written into `nohup.out`.

Among the job logs there should be the following information:

```
INFO JobScheduler - Loaded 1 job configuration
INFO  AbstractJobLauncher - Starting job job_PullFromWikipedia_1422040355678
INFO  TaskExecutor - Starting the task executor
INFO  LocalTaskStateTracker2 - Starting the local task state tracker
INFO  AbstractJobLauncher - Submitting task task_PullFromWikipedia_1422040355678_0 to run
INFO  TaskExecutor - Submitting task task_PullFromWikipedia_1422040355678_0
INFO  AbstractJobLauncher - Waiting for submitted tasks of job job_PullFromWikipedia_1422040355678 to complete... to complete...
INFO  AbstractJobLauncher - 1 out of 1 tasks of job job_PullFromWikipedia_1422040355678 are running
INFO  WikipediaExtractor - 5 record(s) retrieved for title NASA
INFO  WikipediaExtractor - 5 record(s) retrieved for title LinkedIn
INFO  WikipediaExtractor - 5 record(s) retrieved for title Parris_Cues
INFO  WikipediaExtractor - 5 record(s) retrieved for title Barbara_Corcoran
INFO  Task - Extracted 20 data records
INFO  Fork-0 - Committing data of branch 0 of task task_PullFromWikipedia_1422040355678_0
INFO  LocalTaskStateTracker2 - Task task_PullFromWikipedia_1422040355678_0 completed in 2334ms with state SUCCESSFUL
INFO  AbstractJobLauncher - All tasks of job job_PullFromWikipedia_1422040355678 have completed
INFO  TaskExecutor - Stopping the task executor 
INFO  LocalTaskStateTracker2 - Stopping the local task state tracker
INFO  AbstractJobLauncher - Publishing job data of job job_PullFromWikipedia_1422040355678 with commit policy COMMIT_ON_FULL_SUCCESS
INFO  AbstractJobLauncher - Persisting job/task states of job job_PullFromWikipedia_1422040355678
```

* After the job is done, stop Gobblin by running

`bin/gobblin-test.sh stop`

The job output is written in `GOBBLIN_WORK_DIR/job-output` folder as an Avro file.

*&lt;lqiao&gt; should be GOBBLIN_WORK_DIR&lt;/lqiao&gt;*

To see the content of the job output, use the Avro tools to convert Avro to JSON. Download the latest version of Avro tools (e.g. avro-tools-1.7.7.jar) from the [Avro download page](http://avro.apache.org/releases.html), and run

`java -jar avro-tools-1.7.7.jar tojson --pretty [job_output].avro > output.json`

`output.json` will contain all retrieved records in JSON format.

## Configuration Files

Gobblin uses a configuration file, which is passed as an argument when Gobblin is launched. A sample configuration file is `conf/gobblin-test.properties`, which specifies the following properties (A list of commonly used configuration properties and their meanings can be found here: [Configuration Properties](Configuration-Properties)):

**gobblin-test.properties**
```
# Thread pool settings for the task executor
taskexecutor.threadpool.size=2
taskretry.threadpool.coresize=1
taskretry.threadpool.maxsize=2

# File system URIs
fs.uri=file:///
writer.fs.uri=${fs.uri}
state.store.fs.uri=${fs.uri}

# Writer related configuration properties
writer.destination.type=HDFS
writer.output.format=AVRO
writer.staging.dir=${env:GOBBLIN_WORK_DIR}/task-staging
writer.output.dir=${env:GOBBLIN_WORK_DIR}/task-output

# Data publisher related configuration properties
data.publisher.type=com.linkedin.uif.publisher.BaseDataPublisher
data.publisher.final.dir=${env:GOBBLIN_WORK_DIR}/job-output
data.publisher.replace.final.dir=false

# Directory where job configuration files are stored
jobconf.dir=${env:GOBBLIN_JOB_CONFIG_DIR}

# Directory where job/task state files are stored
state.store.dir=${env:GOBBLIN_WORK_DIR}/state-store

# Directory where error files from the quality checkers are stored
qualitychecker.row.err.file=${env:GOBBLIN_WORK_DIR}/err

# Directory where job locks are stored
job.lock.dir=${env:GOBBLIN_WORK_DIR}/locks

# Directory where metrics log files are stored
metrics.log.dir=${env:GOBBLIN_WORK_DIR}/metrics

# Interval of task state reporting in milliseconds
task.status.reportintervalinms=1000
```

Additionally, each job should have a job configuration file. Job configuration files should be placed in the directory specified by `jobconf.dir`. By default, Gobblin considers each .pull and .job file in this directory a job configuration file (this is customizable using `jobconf.extensions`), and will launch a job for each such file.

For the purpose of this example, we will create a job configuration file named `wikipedia.pull` with the following properties:

**wikipedia.pull**  *&lt;lqiao&gt; It seems the width of text box is too small. We should put wikipedia.pull under gobblin-os/example. Change uif to gobblin after Yinan make package name change in the repo. &lt;/lqiao&gt;*
```
job.name=PullFromWikipedia
job.group=Wikipedia
job.description=A getting started example for Gobblin

source.class=com.linkedin.uif.example.wikipedia.WikipediaSource
source.page.titles=NASA,LinkedIn,Parris_Cues,Barbara_Corcoran
source.revisions.cnt=5

converter.classes=com.linkedin.uif.example.wikipedia.WikipediaConverter

wikipedia.api.rooturl=http://en.wikipedia.org/w/api.php?format=json&action=query&prop=revisions&rvprop=content|timestamp|user|userid|size
wikipedia.avro.schema={"namespace": "example.wikipedia.avro","type": "record","name": "WikipediaArticle","fields": [{"name": "pageid", "type": ["double", "null"]},{"name": "title", "type": ["string", "null"]},{"name": "user", "type": ["string", "null"]},{"name": "anon", "type": ["string", "null"]},{"name": "userid",  "type": ["double", "null"]},{"name": "timestamp", "type": ["string", "null"]},{"name": "size",  "type": ["double", "null"]},{"name": "contentformat",  "type": ["string", "null"]},{"name": "contentmodel",  "type": ["string", "null"]},{"name": "content", "type": ["string", "null"]}]}

extract.namespace=com.linkedin.uif.example.wikipedia

writer.destination.type=HDFS
writer.output.format=AVRO
writer.fs.uri=file://localhost/

data.publisher.type=com.linkedin.uif.publisher.BaseDataPublisher
```

The job configuration file specifies 4 titles: NASA, LinkedIn, Parris Cues and Barbara Corcoran. It also specifies the desired number of revisions (5). Thus this job should retrieve 20 records, each corresponding to one revision of one of the titles (provided that each page has at least 5 revisions).

Note that since this job configuration file doesn't specify a job schedule, the job will run immediately and will run only once. To schedule a job to run at a certain time and/or repeatedly, set the `job.schedule` property with a cron-based syntax. For example, `job.schedule=0 0/2 * * * ?` will run the job every two minutes. See [this link](http://www.quartz-scheduler.org/documentation/quartz-1.x/tutorials/crontrigger) (Quartz CronTrigger) for more details.



# Extending Protocol-Specific Source and Extractor Implementations

On a side note: while users are free to directly implement the Extractor interface (e.g., WikipediaExtractor), Gobblin also provides several extractor implementations based on commonly used protocols, e.g., RestApiExtractor, JdbcExtractor, SftpExtractor, etc. Users are encouraged to extend these classes to take advantage of existing implementations.