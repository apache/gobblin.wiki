Author: ynli

Job Configuration Basics
--------------------
A Gobblin job configuration is loaded from a job configuration file into a Java [Properties](http://docs.oracle.com/javase/7/docs/api/java/util/Properties.html) object. Gobblin also uses [commons-configuration](http://commons.apache.org/proper/commons-configuration/) to allow variable substitutions in job configuration files. You can find some example Gobblin job configuration files[here](https://github.com/linkedin/gobblin/tree/master/gobblin-core/src/main/resources). 

Gobblin accepts two file extensions for job configuration files, namely, `.pull` and `.job`, respectively. A Job configuration file should have a minimum set of configuration properties set, typically including the following ones that do not have a default value:
* `job.name`: job name.
* `job.group`: the group the job belongs to.
* `source.class`: the `Source` class the job uses.
* `converter.classes`: a comma-separated list of `Converter` classes to use in the job. This property is optional as a job can have an empty list of converters.
* `qualitychecker.task.policies`: a comma-separated list of task-level `QualityChecker`s. This property is optional.
* `qualitychecker.task.policy.types`: a comma-separated list of 

Gobblin uses a hierarchical structure for job configuration files. 

Adding a Cron Schedule
--------------------
Gobblin ships with a job scheduler backed by a [Quartz](http://quartz-scheduler.org/) scheduler. 

Hierarchical Structure of Job Configuration Files
--------------------


Adding New Job Configuration Files to a Standalone Instance
--------------------
