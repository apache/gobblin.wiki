Checkout: https://iwww.corp.linkedin.com/wiki/cf/display/ENGS/Gobblin%3A+Getting+Started

# Introduction
Gobblin is a general framework that handles ingestion data from external sources (e.g. Salesforce, Oracle, Kafka, etc.).  Gobblin handles the common routine tasks required for all ingestion ETLs; this includes scheduling, fault tolerance, retry logic, quality checking, and consistent publishing semantics. For more info on the architecture and design, see [Gobblin Architecture](Gobblin-Architecture).

# Terminology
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

# What Can I Use Gobblin For
Gobblin can be used to connect to an external data source and pull data on a periodic basis. The data can be transformed into a variety of output formats (e.g. Avro) and can be written to any storage system (e.g. HDFS). If you have a requirement to pull data from an external store then Gobblin can provide a pluggable, relient, and consistent way of pulling and publishing your data.

# Where to Start
Gobblin can be used to pull data from any external sources. Currently, Gobblin supports a few sources out of the box, and more and more are being added every day. It is common for a user to find that the infrastructure to pull data from their required source is already present. In this case the user can easily add new properties file in they want to pull in a new entity (e.g. table or topic). If Gobblin doesn't support your data source then you only need to add a few Java classes for to everything working.

## Adding a New Data Source
### Extending Base Classes
Gobblin isolates its logic into a few plugin points. The most important of these plugins are the Source class and the Extractor class. The Source class distributes work among a series of Extractors, and each Extractor is responsible for connecting to the external data source and pulling the data into the framework. When pulling in from a new data source the user needs to implement these two interfaces. Once these two classes are implemented the framework can be used to pull data and write it out to a storage system.
#### Source
#### Extractor

## Leveraging an Existing Source

Extending the Framework
-----------------------

Testing Your Jobs
-----------------
