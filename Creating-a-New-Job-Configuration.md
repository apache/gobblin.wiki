Author: ynli

Job Configuration Basics
--------------------
A Job configuration file is a text file with extension `.pull` or `.job` that defines the job properties that can be loaded into a Java [Properties](http://docs.oracle.com/javase/7/docs/api/java/util/Properties.html) object. Gobblin uses [commons-configuration](http://commons.apache.org/proper/commons-configuration/) to allow variable substitutions in job configuration files. You can find some example Gobblin job configuration files [here](https://github.com/linkedin/gobblin/tree/master/gobblin-core/src/main/resources). 

A Job configuration file typically include the following properties. For a complete reference of all configuration properties supported by Gobblin, please refer to [Configuratio Propertie Glossary](https://github.com/linkedin/gobblin/wiki/Configuration%20Properties%20Glossary).

* `job.name`: job name.
* `job.group`: the group the job belongs to.
* `source.class`: the `Source` class the job uses.
* `converter.classes`: a comma-separated list of `Converter` classes to use in the job. This property is optional.
* `qualitychecker.task.policies`: a comma-separated list of task-level `QualityChecker`s. This property is optional.
* `qualitychecker.task.policy.types`: a comma-separated list of task-level `QualityChecker` types (`MANDATORY` or `OPTIONAL`) corresponding to `qualitychecker.task.policies`. The number of types specified must be the same as the number of `QualityChecker`s specified in `qualitychecker.task.policies`. This property is optional, but must be set if `qualitychecker.task.policies` is set.
* `qualitychecker.row.policies`: a comma-separated list of row-level `QualityChecker`s. This property is optional.
* `qualitychecker.row.policy.types`: a comma-separated list of row-level `QualityChecker` types (`MANDATORY` or `OPTIONAL`) corresponding to `qualitychecker.row.policies`. The number of types specified must be the same as the number of `QualityChecker`s specified in `qualitychecker.row.policies`. This property is optional, but must be set if `qualitychecker.row.policies` is set.

Adding a Cron Schedule
--------------------
Gobblin ships with a job scheduler backed by a [Quartz](http://quartz-scheduler.org/) scheduler and supports Quartz's [cron triggers](http://quartz-scheduler.org/generated/2.2.1/html/qs-all/#page/Quartz_Scheduler_Documentation_Set%2Fco_ins_starting_sample_app.html%23). A job that's to be scheduled should have a cron schedule defined using the property `job.schedule`. Here is an example cron schedule that triggers every two minutes:

```
job.schedule=0 0/2 * * * ?
```

Hierarchical Structure of Job Configuration Files
--------------------
Gobblin uses a hierarchical structure to organize job configuration files. 

Adding or Changing Job Configuration Files to a Standalone Instance
--------------------
The Gobblin job scheduler in the standalone deployment monitors any changes to the job configuration file directory and reloads any new or updated job configuration files when detected. This allows adding new job configuration files or making changes to existing ones without bringing down the standalone instance. 