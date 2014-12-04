Checkout: https://iwww.corp.linkedin.com/wiki/cf/display/ENGS/Gobblin%3A+Getting+Started

Introduction
------------
Gobblin is a general framework that handles ingestion data from external sources (e.g. Salesforce, Oracle, Kafka, etc.).  Gobblin handles the common routine tasks required for all ingestion ETLs; this includes scheduling, fault tolerance, retry logic, quality checking, and consistent publishing semantics. For more info on the architecture and design, see [Gobblin Architecture](Gobblin-Architecture).

Terminology
-----------
Term | Definition
---- | ----------
Source	| Represents an external data store we need to pull data from (e.g. Oracle, MySQL, Kafka, Salesforce, etc.)
Extractor | Responsible for pulling a subset of the data from a Source
Watermark | How a job keeps track of its state - keeps track of the offset up to which the job pulled data (e.g. offset, scn, timestamp)
WorkUnit | A collection of key-value pairs required for a Task to execute
WorkUnitState | A collection of key-value pairs that contains all pairs present in WorkUnit, as well as Task runtime key-values pairs (e.g. how many records got written)
Task | This ties all the classes together and is executed in its own thread: it reads data from the extractor, passes it through a series of converters, and then passes it to the writer and data publisher
Entity | A specific topic present in the Source (e.g. Oracle Table or Kafka Topic)
Snapshot | Represents a full dump of an entity
Pull file | Represents all the key-value pairs necessary to run a Gobblin job

What Can I Use Gobblin For
--------------------------

Where to Start
--------------

Adding a New Data Source
------------------------

Leveraging an Existing Source
-----------------------------

Extending the Framework
-----------------------

Testing Your Jobs
-----------------



