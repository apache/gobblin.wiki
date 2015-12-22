# Table of Contents
--------------------
* [Introduction](https://github.com/linkedin/gobblin/wiki/Publishing-Data-to-S3#introduction)
* [Hadoop and S3](https://github.com/linkedin/gobblin/wiki/Publishing-Data-to-S3#hadoop-and-33)
# Introduction
While Gobblin is not tied to any specific cloud provider, [Amazon Web Services](https://aws.amazon.com/) is clearly a popular choice. This document will outline how Gobblin can publish data to [S3](https://aws.amazon.com/s3/). Specifically, it will provide a step by step guide to help setup Gobblin on Amazon [EC2](https://aws.amazon.com/ec2/), run Gobblin on EC2, and publish data from EC2 to S3.

Any important thing to note is that it is recommended to configure Gobblin to first write data to [EBS](https://aws.amazon.com/ebs/), and then publish the data to S3. This is the recommended approach because there are a few caveats when working with with S3. See the [Hadoop and S3](https://github.com/linkedin/gobblin/wiki/Publishing-Data-to-S3#hadoop-and-33) section for more details.

This document will also provide a step by step guide for launching and configuring an EC2 instance, and a S3 bucket. However, it is my no means a source of truth guide to working with AWS, it will only provide high level steps. The best place to learn about how to use AWS is through the [Amazon documentation](https://aws.amazon.com/documentation/).

# Hadoop and S3