* Author: Yinan
* Reviewer: Chavdar

Gobblin Overview
----------------

LinkedIn is moving more and more towards a data-driven decision making business model. Fast increasing number of business products are driven by business insights, including funnel analysis, lead generation, campaign evaluation, audiance targeting/retargeting, etc. Significant amount of data sources are needed to facilitate those analysis. Both internal and external data has to get pulled to support our product growth. Those includes external tracking events for ads or email campaigns, third party data of survey, standardized company or member information, wikis, comments, blogs, etc. 

However, business product development iterates at a very fast pace. It directly results in the following challenges of development customized data ingestion pipeline for each individual use cases.

1. Increasing number of new sources to be integrated
2. Each source has unique requirements and constraints
3. Customizing ingress pipelines becomes a TTM bottleneck
4. Knowledge of developing customized pipeline is isolated
5. Maintaining heterogeneous pipes is an operational headache

To address these challenges, we observed the pattern of those customized ingress pipelines, and found out:

1. Customized ingress pipes share common flow pattern
2. Data source specific requirements can be confined

Hence we built a leverage-able ingress framework, called Gobblin, which is

1. **Self-serving**: data pipeline developer can setup a job config to start regular data movement from a particular source with configurable pipeline definition
2. **Extendable**: data pipeline developer can integrate their own adaptors with the framework, and make it leverage-able for other users
3. **Auto-scaling**: the framework manages system scale-out for concurrent data ingestion jobs, and intra-job parallelism
4. **Data quality assurance**: the framework ensures the same level of data quality for external data sources as internal data sources
5. **Data model evolution**: as schema evolution is quite a common operation in external sources, the framework handles that smoothly

Gobblin In Action
-----------------

Gobblin has been used to pull data from various external and internal sources as follows running in production. 

* Salesforce (rest API)
* Responsys (sftp)
* RightNow (mysql)
* TimeForce (sql server)
* Newsle from LinkedIn dropbox (sftp)
* JIRA (mysql)
* Slideshare (mysql)

Gobblin Architecture Overview
--------------------
M/R mode and standalone mode. WIP. 

Gobblin Job Flow
----------------
<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-Job-Flow.png alt="Gobblin Image" width="600"></p>

Gobblin Constructs and Task Flow
--------------------------------
<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-Constructs.png alt="Gobblin Image" width="600"></p>
<p align="center"><img src=https://github.com/linkedin/gobblin/wiki/images/Gobblin-Task-Flow.png alt="Gobblin Image" width="600"></p>
For each task, a worker node executes an operator chain. The operator chain structure is defined by the framework, but user can specify in job config, for each type of operator, what is the mini-chain of a sequence of operators of the same sort. In the diagram above, it show the execution flow. A worker node first fetches data schema from the source. It then extracts one row at a time, go through a sequence of converters, and a sequence of per row quality checkers, and finally gets written out to HDFS by the writer. The the per task quality check gets fired. Depending on the state of the previous operators, publisher will generate the final state.

All operators marked in green circles can be extended. User can implement their customized logic, and deploy the new operators into the execution chain.

**Partitioner** is responsible to split a job into pieces, so a job can run in parallel across multiple worker nodes.

**Extractor** implements both protocol specific interface and source specific interface. Protocol specific interface includes: getting connection and getting raw data for high watermark, row count, schema, etc. Source specific interface defines function for getting standardized high watermark, schema, row count, result set and converting source data type to Avro data type. 

**Converter** does data masking (e.g. for security requirements), filtering, projection, timezone conversion, generating data in standard format, and generating final schema. 

**Quality Checker** operates at two levels: row level and task level. For row level quality checker, it checks if a primary key column is not-null, individual schema matching, etc. For task level quality checker, it checks if input and output row count matches,  if input output row counts are within a predefined range (based on historical data), or if a new schema if fully compatibility with the previous schema. We allow user to pick and choose quality checker and define policies for them, e.g. if a quality checker is mandatory or optional, and based on the policy and quality checking results, we fail or commit the job. 

**Writer** streams output data files to a staging area on HDFS. 

**Publisher** finally publishes output to final destination on HDFS after checking all the previous state of operators and quality check results. Then it cleans up state and staging data. 