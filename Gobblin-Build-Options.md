Table of Contents
--------------------------

# Introduction

This page outlines all the options that can be specified when building Gobblin using Gradle. The typical way of building Gobblin is to run:
```
./gradlew build
```
However, there are a number of parameters that can be passed into the above command to customize the build process

# Options

These options just need to be added to the command above to take effect.

## Versions

### Hadoop Version

The Hadoop version can be specified by adding the option `-PhadoopVersion=[my-hadoop-version]`. If using a Hadoop version over `2.0.0` the option `-PuseHadoop2` must also be added.

### Hive Version

The Hive version can be specified by adding the option `-PhiveVersion=[my-hive-version]`.

### Pegasus Version

The Pegasus version can be specified by adding the option `-PpegasusVersion=[my-pegasus-version]`.

### Byteman Version

The Byteman version can be specified by adding the option `-PbytemanVersion=[my-byteman-version]`.

# Custom Gradle Tasks

A few custom build Gradle tasks

##



# Useful Gradle Commands

The commands make working with Gradle a little easier.

## Skipping Tests

Add `-x test` to the end of the build command.