Author: Yinan

Reviewer: Ying

Table of Contents
--------------------
* [Job Configuration Basics](#job-configuration-basics)
* [Hierarchical Structure of Job Configuration Files](#hierarchical-structure-of-job-configuration-files)
* [Adding or Changing Job Configuration Files](#adding-or-changing-job-configuration-files)
* [Scheduled Jobs](#scheduled-jobs)
* [Run Once Jobs](#run-once-jobs)
* [Disabled Jobs](#disabled-jobs)

Job Configuration Basics
--------------------
A Job configuration file is a text file with extension `.pull` or `.job` that defines the job properties that can be loaded into a Java [Properties](http://docs.oracle.com/javase/7/docs/api/java/util/Properties.html) object. Gobblin uses [commons-configuration](http://commons.apache.org/proper/commons-configuration/) to allow variable substitutions in job configuration files. You can find some example Gobblin job configuration files [here](https://github.com/linkedin/gobblin/tree/master/gobblin-core/src/main/resources). 

_Ying: Just curiosity, why do we need to have two types of job configuration files (`.pull` or `.job`), since they are basically the same thing?_

A Job configuration file typically include the following properties, in additional to any mandatory configuration properties required by the custom [Gobblin Constructs](https://github.com/linkedin/gobblin/wiki/Gobblin-Architecture#gobblin-constructs) classes. For a complete reference of all configuration properties supported by Gobblin, please refer to [Configuratio Propertie Glossary](https://github.com/linkedin/gobblin/wiki/Configuration%20Properties%20Glossary).

* `job.name`: job name.
* `job.group`: the group the job belongs to.
* `source.class`: the `Source` class the job uses.
* `converter.classes`: a comma-separated list of `Converter` classes to use in the job. This property is optional.
* `qualitychecker.task.policies`: a comma-separated list of task-level `QualityChecker`s. This property is optional.
* `qualitychecker.task.policy.types`: a comma-separated list of task-level `QualityChecker` types (`MANDATORY` or `OPTIONAL`) corresponding to `qualitychecker.task.policies`. The number of types specified must be the same as the number of `QualityChecker`s specified in `qualitychecker.task.policies`. This property is optional, but must be set if `qualitychecker.task.policies` is set.
* `qualitychecker.row.policies`: a comma-separated list of row-level `QualityChecker`s. This property is optional.
* `qualitychecker.row.policy.types`: a comma-separated list of row-level `QualityChecker` types (`MANDATORY` or `OPTIONAL`) corresponding to `qualitychecker.row.policies`. The number of types specified must be the same as the number of `QualityChecker`s specified in `qualitychecker.row.policies`. This property is optional, but must be set if `qualitychecker.row.policies` is set.

_Ying: Can we combine the quality checker properties together? Since [Quality-Checker-Properties](https://github.com/linkedin/gobblin/wiki/Configuration%20Properties%20Glossary#Quality-Checker-Properties) has a section talking about the quality check properties, maybe it is better if we just cite the link here?_

Hierarchical Structure of Job Configuration Files
--------------------
It is often the case that a Gobblin instance runs many jobs and manages the job configuration files corresponding to those jobs. The jobs may belong to different job groups and are for different data sources. It is also highly likely that jobs for the same data source shares a lot of common properties. So it is very useful to support the following features:
* Job configuration files can be grouped by the job groups they belong to and put into different subdirectories under the root job configuration file directory.
* Common job properties shared among multiple jobs can be extracted out to a common properties file that will be applied into the job configurations of _(Ying: all)_ these jobs. 

Gobblin supports the above features using a hierarchical structure to organize job configuration files under the root job configuration file directory. The basic idea is that there can be arbitrarily deep nesting of subdirectories under the root job configuration file directory. Each directory regardless how deep it is can have a single `.properties` file storing common properties that will be included when loading the job configuration files under the same directory or in any subdirectories. Below is an example directory structure.

```
root_job_config_dir/
  common.properties
  foo/
    foo1.job
    foo2.job
    foo.properties
  bar/
    bar1.job
    bar2.job
    bar.properties
    baz/
      baz1.pull
      baz2.pull
      baz.properties
```

In this example, `common.properties` will be included when loading `foo1.job`, `foo2.job`, `bar1.job`, `bar2.job`, `baz1.pull`, and `baz2.pull`. `foo.properties` will be included when loading `foo1.job` and `foo2.job` and properties set here are considered more special and will overwrite the same properties defined in `common.properties`. Similarly, `bar.properties` will be included when loading `bar1.job` and `bar2.job`, as well as `baz1.pull` and `baz2.pull`. `baz.properties` will be included when loading `baz1.pull` and `baz2.pull` and will overwrite the same properties defined in `bar.properties` and `common.properties`.

Adding or Changing Job Configuration Files
--------------------
The Gobblin job scheduler in the standalone deployment monitors any changes to the job configuration file directory and reloads any new or updated job configuration files when detected. This allows adding new job configuration files or making changes to existing ones without bringing down the standalone instance. Currently, the following types of changes are monitored and supported:

* Adding a new job configuration file with a `.job` or `.pull` extension. The new job configuration file is loaded once it is detected. In the example hierarchical structure above, if a new job configuration file `baz3.pull` is added under `bar/baz`, it is loaded with properties included from `common.properties`, `bar.properties`, and `baz.properties` in that order.
* Changing an existing job configuration file with a `.job` or `.pull` extension. The job configuration file is reloaded once the change is detected. _(Ying: All the configuration files related to this job will be reloaded once the change is detected.)_ In the example above, if a change is made to `foo2.job`, it is reloaded with properties included from `common.properties` and `foo.properties` in that order.
* Changing an existing common properties file with a `.properties` extension. All job configuration files that include properties in the common properties file will be reloaded once the change is detected. In the example above, if `bar.properties` is updated, job configuration files `bar1.job`, `bar2.job`, `baz1.pull`, and `baz2.pull` will be reloaded. Properties from `bar.properties` will be included when loading `bar1.job` and `bar2.job`. Properties from `bar.properties` and `baz.properties` will be included when loading `baz1.pull` and `baz2.pull` in that order.

Scheduled Jobs
--------------------
Gobblin ships with a job scheduler backed by a [Quartz](http://quartz-scheduler.org/) scheduler and supports Quartz's [cron triggers](http://quartz-scheduler.org/generated/2.2.1/html/qs-all/#page/Quartz_Scheduler_Documentation_Set%2Fco-trg_crontriggers.html%23). A job that is to be scheduled should have a cron schedule defined using the property `job.schedule`. Here is an example cron schedule that triggers every two minutes:

```
job.schedule=0 0/2 * * * ?
```

Run Once Jobs
--------------------
Some Gobblin jobs may only need to be run once. A job without a cron schedule in the job configuration is considered a run-once job and will not be scheduled but run immediately after being loaded. A job with a cron schedule but also the properties `job.runonce=true` specified in the job configuration is also treated as a run-once job and will only be run the first time the cron schedule is triggered.

Disabled Jobs
--------------------
A Gobblin job can be disabled by setting the property `job.disabled` to `true`. A disabled job will not be loaded nor scheduled to run.