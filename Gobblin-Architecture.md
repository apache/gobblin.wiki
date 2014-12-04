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

Gobblin Job Flow
----------------
Gobblin Constructs and Task Flow
--------------------------------



