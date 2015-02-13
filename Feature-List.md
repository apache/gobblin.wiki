* Author: Ying
* Reviewer: Lin, Henry

Currently, Gobblin supports the following feature list:
* Types of data sources
  1. RDBMS(JDBC)
**hcai: also add subtypes such as MySQL, SQLServer**
  2. Files(HDFS/SFTP/LocalFS) 
  3. REST(Salesforce)
**hcai:REST protocol based data source such as SalesForce**

* Semantics of the data bundles
**hcai: probably should be called Different Pulling types**
  1. increments
  2. appends 
  3. full dumps
**hcai: probably describe a bit on what is appends, what is full dumps**

* Deployment Types
  1. standalone
**hcai: standalone deploy on an hadoop accessible gateway box**
  2. Hadoop 1.2.1+
**hcai: cluster deploy on hadoop 1.2.1+**
  3. Hadoop 2.3.0+