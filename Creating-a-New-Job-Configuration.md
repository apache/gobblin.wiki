Author: ynli

Job Configuration Basics
--------------------
A Gobblin job configuration is loaded from a job configuration file into a Java [Properties](http://docs.oracle.com/javase/7/docs/api/java/util/Properties.html) object. Gobblin also uses [commons-configuration](http://commons.apache.org/proper/commons-configuration/) to allow variable substitutions in job configuration files. 

Gobblin accepts two file extensions for job configuration files, namely, `.pull` and `.job`, respectively. A Job configuration file should have a minimum set of configuration properties set, including the following ones:
* `job.name`: job name.


Gobblin uses a hierarchical structure for job configuration files. 

Adding a Cron Schedule
--------------------


Adding New Job Configuration Files to a Standalone Instance
--------------------


