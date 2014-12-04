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
##### com.linkedin.uif.source.workunit.Extractor
    public interface Source<S, D> {

      /**
       * <p>Returns a list of {@link WorkUnit}.  Each {@link WorkUnit} will be used instantiate
       * a {@link WorkUnitState} and passed to {@link #getExtractor(WorkUnitState)} method.  The
       * {@link WorkUnit} instance should have all the properties needed by {@link Extractor}
       * </p>
       *
       * @param state see {@link SourceState}
       * @return
       */
      public abstract List<WorkUnit> getWorkunits(SourceState state);

      /**
       * <p>
       * Returns the {@link Extractor} instance responsible for doing the actual pulling of
       * the data.  The {@link Extractor} can use {@link WorkUnitState} for storing values that
       * will be persisted to the next scheduled run.
       * </p>
       *
       * @param state
       * @return
       * @throws IOException
       */
      public abstract Extractor<S, D> getExtractor(WorkUnitState state) throws IOException;

      /**
       * <p>Called once when the pull job has completed.  Properties added to this instance of
       * {@link SourceState} will be persisted and available to the next scheduled run through the
       * call to {@link #getWorkunits(SourceState)}.  If there is no cleanup or reporting required
       * for a particular implementation of this interface, then it is acceptable to provided a
       * default implementation of this method.
       * </p>
       *
       * @param state see {@link SourceState}
       */
      public abstract void shutdown(SourceState state);
    }

The Source class is responsible for splitting the work to be done among a series of WorkUnits. The function getWorkunits should construct a series of WorkUnits and assign a subset of the work to be done to each WorkUnit. The next function is getExtractor which will take in one of the WorkUnits defined in getWorkUnits and construct an Extractor object.

#### Extractor
##### com.linkedin.uif.source.workunit.Extractor
    public interface Extractor<S, D> extends Closeable {

      /**
       * get schema(Metadata) corresponding to the data records
       * @return schema
       */
      public S getSchema();

      /**
       * Read a data record from source
       *
       * @throws DataRecordException,IOException if it can't read data record
       * @return record of type D
       */
      public D readRecord(D reuse) throws DataRecordException, IOException;

      /**
       * get source record count from source
       * @return record count
       */
      public long getExpectedRecordCount();

      /**
       * get calculated high watermark of the current pull
       * @return high watermark
       */
      public long getHighWatermark()
    }

The Extractor class is created from a WorkUnit and is responsible for connecting to the external data source, getting the schema for the data that will be pulled, and getting the data. The method readRecord will be called by Gobblin until it returns null, in which case the framework assumes that it has read all the data for that Extractor instance. Thus, the extractor acts as in iterator of a subset of the data to be pulled. The extractor class also requires you to implement two more functions: getExpectedRecordCount and getHighWatermark. The record count method should return the number of expected records that this extractor is going to pull, the get high watermark method should return the high watermark for this extractor (e.g. it should return some value that represents up to what point in the Source this extractor will pull data).
## Leveraging an Existing Source

Extending the Framework
-----------------------

Testing Your Jobs
-----------------
