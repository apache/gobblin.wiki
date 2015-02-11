##### What is Gobblin?
Gobblin is a universal ingestion framework. It's goal is to pull data from any source into an arbitrary data store. One major use case for Gobblin is pulling data into Hadoop. Gobblin can pull data from file systems, SQL stores, or data those is exposed by a REST API. See the Gobblin [Home](https://github.com/linkedin/gobblin/wiki) page for more information.
##### What programming languages does Gobblin support?
Gobblin currently only supports Java.
##### How do I run and schedule a Gobblin job?
Check out the [Deployment](Gobblin Deployment) page for information on how to run and schedule Gobblin jobs. Check out the [Configuration](Configuration Properties Glossary) page for information on how to set proper configuration properties for a job.
##### When running on Hadoop, each map task quickly reaches 100% completion, but then stalls for a long time. Why does this happen?
Gobblin currently uses Hadoop map tasks as a container for running Gobblin tasks. Each map task runs 1 or more Gobblin workunits, and the progress of each workunit is not hooked into the progress of each map task. Even though the Hadoop job reports 100% completion, Gobblin is still doing work. See the [Gobblin Deployment](Gobblin Deployment) page for more information.
##### Why does Gobblin on Hadoop stall for a long time between adding files to the DistrbutedCache, and launching the actual job?
Gobblin takes all WorkUnits created by the Source class and serializes each one into a file on Hadoop. These files are read by each map task, and are deserialized into Gobblin Tasks. These Tasks are then run by the map-task. See the [Gobblin Deployment](Gobblin Deployment) page for more information.