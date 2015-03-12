Author: ynli

Job Configuration Basics
--------------------
A Job configuration file is a text file with extension `.pull` or `.job` that defines the job properties that can be loaded into a Java [Properties](http://docs.oracle.com/javase/7/docs/api/java/util/Properties.html) object. Gobblin uses [commons-configuration](http://commons.apache.org/proper/commons-configuration/) to allow variable substitutions in job configuration files. You can find some example Gobblin job configuration files[here](https://github.com/linkedin/gobblin/tree/master/gobblin-core/src/main/resources). 

A Job configuration file typically include the following properties. For a complete reference of all configuration properties supported by Gobblin, please refer to [Configuratio Propertie Glossary](https://github.com/linkedin/gobblin/wiki/Configuration%20Properties%20Glossary).

* `job.name`: job name.
* `job.group`: the group the job belongs to.
* `source.class`: the `Source` class the job uses.
* `converter.classes`: a comma-separated list of `Converter` classes to use in the job. This property is optional as a job can have an empty list of converters.
* `qualitychecker.task.policies`: a comma-separated list of task-level `QualityChecker`s. This property is optional.
* `qualitychecker.task.policy.types`: a comma-separated list of `QualityChecker` types corresponding to `qualitychecker.task.policies`.
*

Gobblin uses a hierarchical structure for job configuration files. 

Adding a Cron Schedule
--------------------
Gobblin ships with a job scheduler backed by a [Quartz](http://quartz-scheduler.org/) scheduler. 

Hierarchical Structure of Job Configuration Files
--------------------


Adding New Job Configuration Files to a Standalone Instance
--------------------