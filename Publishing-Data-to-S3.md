Table of Contents
--------------------

* [Introduction](https://github.com/linkedin/gobblin/wiki/Publishing-Data-to-S3#introduction)
* [Hadoop and S3](https://github.com/linkedin/gobblin/wiki/Publishing-Data-to-S3#hadoop-and-s3)

# Introduction

While Gobblin is not tied to any specific cloud provider, [Amazon Web Services](https://aws.amazon.com/) is clearly a popular choice. This document will outline how Gobblin can publish data to [S3](https://aws.amazon.com/s3/). Specifically, it will provide a step by step guide to help setup Gobblin on Amazon [EC2](https://aws.amazon.com/ec2/), run Gobblin on EC2, and publish data from EC2 to S3.

Any important thing to note is that it is recommended to configure Gobblin to first write data to [EBS](https://aws.amazon.com/ebs/), and then publish the data to S3. This is the recommended approach because there are a few caveats when working with with S3. See the [Hadoop and S3](https://github.com/linkedin/gobblin/wiki/Publishing-Data-to-S3#hadoop-and-s3) section for more details.

This document will also provide a step by step guide for launching and configuring an EC2 instance, and a S3 bucket. However, it is my no means a source of truth guide to working with AWS, it will only provide high level steps. The best place to learn about how to use AWS is through the [Amazon documentation](https://aws.amazon.com/documentation/).

# Hadoop and S3

A majority of Gobblin's code base uses Hadoop's [FileSystem](https://hadoop.apache.org/docs/r2.4.1/api/org/apache/hadoop/fs/FileSystem.html) object to read and write data. Typically, this data is stored on HDFS. However, the `FileSystem` object is an abstract class, and typical implementations either write to the local file system, or write to HDFS. There has been significant work in the Hadoop project to create an implementation of the `FileSystem` object that reads and writes to S3. The best guide to read about the different S3 `FileSystem` implementations is [here](https://wiki.apache.org/hadoop/AmazonS3).

There are a few different S3 `FileSystem` implementations, the two of note are the `s3a` and the `s3` file systems. The `s3a` file system is relatively new and is only available in Hadoop 2.6.0 (see the original [JIRA](https://issues.apache.org/jira/browse/HADOOP-10400) for more information). The `s3` filesystem has been around for a while.

## The `s3a` File System

The `s3a` file system uploads files to a specified bucket. The data uploaded to S3 via this file system is interoperable with other S3 tools. However, there are a few caveats when working with this file system:

* Since S3 does not support renaming of files in a bucket, the `S3AFileSystem.rename(Path, Path)` operation will actually copy data from the source `Path` to the destination `Path`, and then delete the source `Path` (see the [source code](http://grepcode.com/file/repo1.maven.org/maven2/org.apache.hadoop/hadoop-aws/2.6.0/org/apache/hadoop/fs/s3a/S3AFileSystem.java) for more information).
* When creating a file using `S3AFileSystem.create(...)` data will be first written to a staging file on the local file system, and when the file is closed, the staging file will be uploaded to S3 (see the [source code](http://grepcode.com/file/repo1.maven.org/maven2/org.apache.hadoop/hadoop-aws/2.6.0/org/apache/hadoop/fs/s3a/S3AOutputStream.java) for more information).

Thus, when using the `s3a` file system with Gobblin it is recommended that one configures Gobblin to first write its staging data on the local filesystem, and then to publish the data to S3. For more information on how to exactly do this, see the [Gobblin S3 Configuration](https://github.com/linkedin/gobblin/wiki/Publishing-Data-to-S3#gobblin-s3-configuration) section.

## The `s3` File System

The `s3` file system stores file as blocks, similar to how HDFS stores files. This makes renaming of files more efficient, but data written using this file system is not interoperable with other S3 tools. This limitation may make using this file system less desirable, so the majority of this document focuses on the `s3a` file system.

# Gobblin S3 Configuration
