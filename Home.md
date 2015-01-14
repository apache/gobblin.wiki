* Author: Henry Cai
* Reviewer: Lin Qiao

<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-black.png alt="Gobblin Image" height="200"></p>

Gobblin is an unified data ingestion framework to bring significant amount of data from internal data sources (data generated on premise) and external data sources (data sourced from external web sites) into one central repository (HDFS) for analysis.

As companies are moving more and more towards a data-driven decision making business model, increasing number of business products are driven by business insights from data generated both internally on premise or sourced externally from public web sites or web services.  Gobblin is developed to address ingesting those big data with ease:

* **Centralized data lake**: standardized data formats, directory layouts;
* **Standardized catalog of lightweight transformations**: security filters, schema evolution, type conversion, etc;
* **Data quality measurements and enforcement**: schema validation, data audits, etc;
* **Scalable ingest**: auto-scaling, fault-tolerance, etc;

Support Matrix
--------------

Gobblin supports the following combination of data sources and protocols:
* The types of data sources: RDBMS(JDBC), files(HDFS/SFTP/LocalFS), REST(Salesforce), etc.;
* The semantics of the data bundles: increments, appends, full dumps, etc.;
* Deployment: standalone, Hadoop 1.2.1+, Hadoop 2.3.0+;

Quickstart Guides and Examples
------------------------------

* [Quickstart Guide - a step-by-step tutorial on the basics](wiki/Quickstart)

Community
---------
* Discussion Group: [Google Gobblin-Users Group](https://groups.google.com/forum/#!forum/gobblin-users)
* Issue Tracking: [github issue tracking](https://github.com/linkedin/gobblin/issues)

Useful Links
------------

* [Engineering Blog Post](http://engineering.linkedin.com/data-ingestion/gobblin-big-data-ease)
* [QCon presentation](http://www.slideshare.net/LinQiao1/gobblin-big-data-with-ease)