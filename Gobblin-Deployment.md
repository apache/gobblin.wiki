* Author: Yinan
* Reviewer: Sahil

One important feature of Gobblin is it can be deployed and run in different settings on different platforms. Currently Gobblin supports the standalone mode and Hadoop MapReduce mode. In the standalone mode, a Gobblin instance runs in a single JVM and tasks run in a thread pool the size of which is configurable. The standalone mode is good for light-weight data sources such as small databases. In the Hadoop MR mode, a Gobblin job run as a Hadoop MR job using mappers as containers to run Gobblin tasks.

### Standalone Architecture

### Standalone Deployment

### Hadoop MapReduce Architecture

### Hadoop MapReduce Deployment