* Author: Yinan
* Reviewer: Sahil

One important feature of Gobblin is it can be deployed and run in different settings on different platforms. Currently Gobblin supports the standalone mode and Hadoop MapReduce mode. This page describes the architecture and deployment settings of these two modes. 

Standalone Architecture
--------------------
The following diagram illustrates the Gobblin standalone architecture. In the standalone mode, a Gobblin instance runs in a single JVM and tasks run in a thread pool the size of which is configurable. The standalone mode is good for light-weight data sources such as small databases. The standalone mode is also the default mode for trying and testing Gobblin. 

<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-on-Single-Node.png alt="Gobblin Image" width="700"></p>

In the standalone deployment, the `JobScheduler` runs as a daemon process that schedules and runs jobs using the so-called `LocalJobLauncher`s. Each `LocalJobLauncher` starts and manages a few components for executing tasks of a Gobblin job. Specifically, a `TaskExecutor` is responsible for executing tasks in a thread pool, whose size is configurable on a per-job basis. A `LocalTaskStateTracker` is responsible for keep tracking of the state running tasks, and particularly updating the task metrics. The `LocalJobLauncher` uses the `Source` class specified in the job configuration to get the list of `WorkUnit`s, creates tasks based on the `WorkUnit`s, and submits the tasks to run. Upon completion of every tasks, the `LocalJobLauncher` collects the task states and persists them to the state store, and publishes the extracted data.    

Standalone Deployment
--------------------


Hadoop MapReduce Architecture
--------------------
The digram below shows the architecture of Gobblin on Hadoop MapReduce. The basic idea of Gobblin on MapReduce is to leverage the mappers as containers to run Gobblin tasks. 

<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-on-Hadoop-MR.png alt="Gobblin Image" width="700"></p>

A `MRJobLauncher` is used to launch and run a Gobblin job on Hadoop MapReduce.

Hadoop MapReduce Deployment
--------------------