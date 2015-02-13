* Author: Ying
* Reviewer: Lin, Henry

Currently, Gobblin supports the following feature list:
* Types of data sources
  1. RDBMS(JDBC, MySQL, SQLServer)
  2. Files(HDFS/SFTP/LocalFS) 
  3. REST protocol based data source such as Salesforce

* Different Pulling Types
  1. increments: Only pull data that is different than the previous pull
  2. appends: Pull data in an appending pattern (e.g, first execution pulls data in one hour and next execution pulls data in the next hour)
  3. full dumps: Pull the snapshot of all data

* Deployment Types
  1. standalone deploy on a hadoop accessible gateway box
  2. cluster deploy on hadoop 1.2.1+
  3. cluster deploy on hadoop 2.3.0+