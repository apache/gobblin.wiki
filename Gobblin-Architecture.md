* Author: Yinan
* Reviewer: Chavdar

Gobblin Architecture Overview
--------------------
Gobblin is built around the idea of extensibility, i.e., it should be easy for users to add new adapters or extend existing adapters to work with new sources and start extracting data from the new sources in any deployment settings. The architecture of Gobblin reflects this idea, as shown in the diagram below:
 
<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-Architecture-Overview.png alt="Gobblin Image" width="600"></p> 

A Gobblin job is built on a set of constructs (illustrated by the light green boxes in the diagram above) that work together in a certain way and get the data extraction work done. All those constructs are pluggable through the job configuration and extensible by adding new or extending existing implementations. 

A Gobblin job consists of a set of tasks (illustrated by the green boxes in the diagram above), each of which corresponds to a unit of work to be done (formally called a `WorkUnit` in Gobblin's terms) and is responsible for extracting a portion of the data. The tasks of a Gobblin job are executed by the Gobblin runtime (illustrated by the orange boxes in the diagram above) on the deployment setting of choice (illustrated by the red boxes in the diagram above). 

The Gobblin runtime is responsible for running user-defined Gobblin jobs on the deployment setting of choice and and it handles the common tasks including job and task scheduling, error handling and task retries, resource negotiation and management, state management, data quality checking, data publishing, etc.

Gobblin currently supports two deployment settings: deployment on a single node and deployment on Hadoop MapReduce. We are working on adding support for deploying and running Gobblin as a native application on Yarn. Details on deployment of Gobblin can be found in [Gobblin Deployment](https://github.com/linkedin/gobblin/wiki/Gobblin%20Deployment).

The running and operation of Gobblin are supported by a few components and utilities (illustrated by the blue boxes in the diagram above) that handle important things such as metadata management, state management, metric collection and reporting, and monitoring. Details about those components are be described below. 

Gobblin Job Flow
----------------
A Gobblin job is responsible for extracting data in a defined scope/range from a data source and writing data to a sink such as HDFS. It manages the entire lifecycle of data ingestion in a certain flow as illustrated by the diagram below.

<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-Job-Flow.png alt="Gobblin Image" width="600"></p>

A Gobblin job starts with an optional phase of acquiring a job lock. The purpose of doing this is to prevent the next scheduled run of the same job from starting until the current run finishes. This phase is optional because some job schedulers such as [Azkaban](http://azkaban.github.io/) is already doing this. The next phase of the job is to create tasks based on the partitioning of `WorkUnit`s implemented by the `Source` class and execute the tasks. Normally, a task is created per `WorkUnit`. However, there is a special type of `WorkUnit`s called `MultiWorkUnit` that wraps multiple `WorkUnit`s for which multiple tasks may be created, one per wrapped `WorkUnit`. 

How tasks are executed and where they run depend on the deployment setting. In the standalone mode on a single node, tasks are running in a thread pool dedicated to that job, the size of which is configurable on a per-job basis. In the Hadoop MapReduce mode on a Hadoop cluster, tasks are running in the mappers (used purely as containers to run tasks). 

After all tasks of a Gobblin job finish (either successfully or unsuccessfully), the job performs necessary cleanup on any temporary working data, persists the the job/task state, and finally publishes the data if it is OK to do so. Whether extracted data should be published is determined by the task states and the `JobCommitPolicy` used (configurable). More specifically, extracted data should be published if and only if any one of the following two conditions holds:

1. `JobCommitPolicy.COMMIT_ON_PARTIAL_SUCCESS` is specified in the job configuration.
2. `JobCommitPolicy.COMMIT_ON_FULL_SUCCESS` and all tasks were successful.

If a Gobblin job is cancelled before it finishes, the job will not persist any job/task state nor commit and publish any data (as the dotted line shows in the diagram).

An optional final phase of a Gobblin job is to release the job lock if it is acquired at the beginning. This gives green light to the next scheduled run of the same job to proceed.

Gobblin Constructs and Task Flow
--------------------------------
As described above, a Gobblin job creates and runs tasks, each of which is responsible for extracting a portion of the data to be pulled by the job. A Gobblin task is created from a `WorkUnit` that represents a unit of work and serves as a container of job configuration at runtime. A task composes the Gobblin constructs (to be introduced in more details below) into a flow to extract, transform, checks quality on, and finally writes each extracted data record to the specified sink. The diagram below gives an overview on the Gobblin constructs that constitute the task flows in a Gobblin job. It also makes it clear that the `Source` class is responsible for partitioning the work into `WorkUnit`s and data gets published by the `Publisher` at the job level upon job completion.
  
<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-Constructs.png alt="Gobblin Image" width="600"></p>

The following diagram zooms in further and shows the details on how different constructs are connected and composed to form a task flow. The same task flow is employed regardless of the deployment setting and where tasks are running.

<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-Task-Flow.png alt="Gobblin Image" width="600"></p>

A Gobblin task starts with schema extraction from the source using the `Extractor` class specified in the job configuration. The extracted schema will go through a schema transformation phase if at least one `Converter` class is specified in the job configuration. The next phase of the task flow is to repeatedly extract data records one at a time. Each extracted data record will also go through a transformation phase if at least one `Converter` class is specified in the job configuration. Each extracted (or converted if applicable) data record is fed into an optional list of `QualityChecker`s that perform data quality checking on the record.

For each task, a worker node executes an operator chain. The operator chain structure is defined by the framework, but user can specify in job config, for each type of operator, what is the mini-chain of a sequence of operators of the same sort. In the diagram above, it show the execution flow. A worker node first fetches data schema from the source. It then extracts one row at a time, go through a sequence of converters, and a sequence of per row quality checkers, and finally gets written out to HDFS by the writer. The the per task quality check gets fired. Depending on the state of the previous operators, publisher will generate the final state.

All operators marked in green circles can be extended. User can implement their customized logic, and deploy the new operators into the execution chain.

**Partitioner** is responsible to split a job into pieces, so a job can run in parallel across multiple worker nodes.

**Extractor** implements both protocol specific interface and source specific interface. Protocol specific interface includes: getting connection and getting raw data for high watermark, row count, schema, etc. Source specific interface defines function for getting standardized high watermark, schema, row count, result set and converting source data type to Avro data type. 

**Converter** does data masking (e.g. for security requirements), filtering, projection, timezone conversion, generating data in standard format, and generating final schema. 

**Quality Checker** operates at two levels: row level and task level. For row level quality checker, it checks if a primary key column is not-null, individual schema matching, etc. For task level quality checker, it checks if input and output row count matches,  if input output row counts are within a predefined range (based on historical data), or if a new schema if fully compatibility with the previous schema. We allow user to pick and choose quality checker and define policies for them, e.g. if a quality checker is mandatory or optional, and based on the policy and quality checking results, we fail or commit the job. 

**Writer** streams output data files to a staging area on HDFS. 

**Publisher** finally publishes output to final destination on HDFS after checking all the previous state of operators and quality check results. Then it cleans up state and staging data. 

Job State Management
--------------------------------