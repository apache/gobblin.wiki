Metrics Collection Basics
-----------------

Gobblin relies heavily on metrics to monitor the status of the system and job executions. The [Metrics](https://dropwizard.github.io/metrics/) library is used internally. 


User-defined Metrics
-----------------
Gobblin also allows users to define custom metrics in the custom `Source`, `Extractor`, `Converter`, `QualityChecker`, `ForkOperator`, `DataWriter`, and `DataPublisher` classes. using the `JobMetrics` class. For example, let's say a user wants to keep track of the total number of connection attempts made to the data source by a job. This can be done using a `Counter`, say, named `sourceConnections`. The following code snapshot shows how the user gets and uses the `Counter`.
 
```
import com.codahale.metrics.Counter;
import com.linkedin.gobblin.metrics.JobMetrics;

// Get the JobMetrics object associated with the job
JobMetrics jobMetrics = JobMetrics.get(jobName, jobId);
// Get a new Counter with the given name in the form of JOB.${jobId}.sourceConnections 
Counter sourceConnectionCounter = jobMetrics.getCounter(JobMetrics.name(JobMetrics.MetricGroup.JOB, jobId, "sourceConnections"));
// Code to establish a connection to the data source
// Increment the counter by one for the connection attempt made above 
sourceConnectionCounter.inc();
```
For more details on how to define and use custom metrics, please refer to the Developer Guide. 

Custom Metrics Collection
-----------------
Coming soon ...