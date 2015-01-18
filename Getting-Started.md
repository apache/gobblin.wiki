* Author: Ziyang
* Reviewer: Chavdar

This page will guide you to set up Gobblin, and run a quick and simple first job.

# Download and Build

* Checkout the Gobblin-os project:

`git clone git@gitli.corp.linkedin.com:ds-platform/gobblin-os.git`

* Build Gobblin-os: Gobblin is built using Gradle. Enter the gobblin-os folder and run

`./gradlew clean build`

# Run Your First Job
## Preliminary

Each Gobblin job minimally involves three interfaces: Source, Extractor and DataWriter. As the names suggest, Source defines the source to pull data from, Extractor implements the logic to extract data records, and DataWriter defines the way the extracted data is output. A job may optionally have one or more Converters, which transform the extracted records (i.e., T in ETL), as well as one or more QualityCheckers that check the quality of the extracted records and determine whether they conform to certain policies.

Some of the classes relevant to this example include HelloWorldSource, HelloWorldExtractor, HelloWorldConverter, and AvroHdfsDataWriter. We will not use QualityCheckers in this example.

## Configuration Files

To be filled

## Steps

* Create a folder to store the job configuration file. Set environment variable GOBBLIN_JOB_CONFIG_DIR to point to that folder.

* Create a folder as Gobblin's working directory. Gobblin will write job output as well as some other information there. Set environment variable GOBBLIN_WORKING_DIR to point to that folder.

* Create a job configuration file, with an extension of either .pull or .job (e.g., helloworld.pull), and put it in GOBBLIN_JOB_CONFIG_DIR. By default, Gobblin considers each .pull and .job file in GOBBLIN_JOB_CONFIG_DIR a job configuration file. helloworld.pull should look like the following:

```
job.name=HelloWorldFromWikipedia
job.group=HelloWorld
job.description=A getting started example for Gobblin

source.class=com.linkedin.uif.example.hellowiki.HelloWorldSource
source.page.titles=NASA,LinkedIn,Parris_Cues,Barbara_Corcoran
source.revisions.cnt=5

converter.classes=com.linkedin.uif.example.hellowiki.HelloWorldConverter

extract.namespace=com.linkedin.uif.helloworldwikipedia

writer.destination.type=HDFS
writer.output.format=AVRO
writer.fs.uri=file://localhost/

data.publisher.type=com.linkedin.uif.publisher.BaseDataPublisher
```

The job configuration file specifies 4 titles: NASA, LinkedIn, Parris Cues and Barbara Corcoran. It also specifies the desired number of revisions (5). Thus this job should retrieve 20 records, each corresponding to one revision of one of the titles (provided that each page has at least 5 revisions).

Note that since this job configuration file doesn't specify a job schedule, the job will run immediately and will run only once.

A list of commonly used job configuration properties and their meanings can be found here: [Configuration Properties](Configuration-Properties).

* To run the job, go to the Gobblin-os folder and run 

`bin/gobblin-test.sh start`

The log file, which contains the progress and status of the job, will be written into logs/gobblin-current.log. Stdout will be written into nohup.out.

Among the job logs there should be the following information:

```
INFO JobScheduler - Loaded 1 job configuration
INFO  AbstractJobLauncher - Starting job job_HelloWorldFromWikipedia_1421455150410
INFO  TaskExecutor - Starting the task executor
INFO  LocalTaskStateTracker2 - Starting the local task state tracker
INFO  AbstractJobLauncher - Submitting task task_HelloWorldFromWikipedia_1421455150410_0 to run
INFO  TaskExecutor - Submitting task task_HelloWorldFromWikipedia_1421455150410_0
INFO  AbstractJobLauncher - Waiting for submitted tasks of job job_HelloWorldFromWikipedia_1421455150410 to complete...
INFO  AbstractJobLauncher - 1 out of 1 tasks of job job_HelloWorldFromWikipedia_1421455150410 are running
INFO  Task - Extracted 20 data records
INFO  Fork-0 - Committing data of branch 0 of task task_HelloWorldFromWikipedia_1421455150410_0
INFO  LocalTaskStateTracker2 - Task task_HelloWorldFromWikipedia_1421455150410_0 completed in 2218ms with state SUCCESSFUL
INFO  AbstractJobLauncher - All tasks of job job_HelloWorldFromWikipedia_1421455150410 have completed
INFO  TaskExecutor - Stopping the task executor 
INFO  LocalTaskStateTracker2 - Stopping the local task state tracker
INFO  AbstractJobLauncher - Publishing job data of job job_HelloWorldFromWikipedia_1421455150410 with commit policy COMMIT_ON_FULL_SUCCESS
INFO  AbstractJobLauncher - Persisting job/task states of job job_HelloWorldFromWikipedia_1421455150410
```

* After the job is done, stop Gobblin by running
bin/gobblin-test.sh stop

The job output is written in GOBBLIN_WORKING_DIR/job-output folder as an Avro file.

To see the content of the job output, use the Avro tool: download avro-tools-1.7.7.jar and run
java -jar avro-tools-1.7.7.jar tojson pretty ???.avro > output.json

output.json will contain all retrieved records in json format.

# Extending Protocol-Specific Source and Extractor Implementations

While users are free to directly implement the Extractor interface (e.g., HelloWorldExtractor), Gobblin also provides several extractor implementations based on commonly used protocols, e.g., RestApiExtractor, JdbcExtractor, SftpExtractor, etc. The users are encouraged to extend these classes to take advantage of existing implementations.
