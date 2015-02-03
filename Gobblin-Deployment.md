* Author: Yinan
* Reviewer: Sahil

One important feature of Gobblin is it can be deployed and run in different settings on different platforms. Currently Gobblin supports the standalone mode and Hadoop MapReduce mode. In the standalone mode, a Gobblin instance runs in a single JVM and tasks run in a thread pool the size of which is configurable. The standalone mode is good for light-weight data sources such as small databases. In the Hadoop MR mode, a Gobblin job run as a Hadoop MR job using mappers as containers to run Gobblin tasks.


Standalone Architecture
--------------------
The following diagram illustrates the Gobblin standalone architecture. In the standalone deployment, the `JobScheduler` runs as a daemon process that schedules and runs jobs.

<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-on-Single-Node.png alt="Gobblin Image" width="700"></p>

Standalone Deployment
--------------------


Hadoop MapReduce Architecture
--------------------
The digram below shows the architecture of Gobblin on Hadoop MapReduce. The basic idea of Gobblin on MapReduce is to leverage the mappers as containers to run Gobblin tasks. 

<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-on-Hadoop-MR.png alt="Gobblin Image" width="700"></p>


Hadoop MapReduce Deployment
--------------------