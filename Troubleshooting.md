* Author: Sahil
* Reviewer: Yinan

## Checking Job State
When there's an issue with a Gobblin job to troubleshoot, it is often helpful to check the state of the job persisted in the state store. Gobblin provides a tool `gobblin-dist/bin/statestore-checker.sh' for checking job states. The tool print job state(s) as a Json document that are easily readable. The usage of the tool is as follows:

```
usage: statestore-checker.sh
 -a,--all                                  Whether to convert all past job
                                           states of the given job
 -i,--id <gobblin job id>                  Gobblin job id
 -kc,--keepConfig                          Whether to keep all
                                           configuration properties
 -n,--name <gobblin job name>              Gobblin job name
 -u,--storeurl <gobblin state store URL>   Gobblin state store root path
                                           URL
``` 

For example, assume that the state store is located at `file://gobblin/state-store/`, to check the job state of the most recent run of a job named "Foo", run the following command:

```
statestore-checker.sh -u file://gobblin/state-store/ -n Foo
``` 

To check the job state of a particular run (say, with job ID job_Foo_123456) of job "Foo", run the following command:

```
statestore-checker.sh -u file://gobblin/state-store/ -n Foo -i job_Foo_123456
```

To check the job states of all past runs of job "Foo", run the following command:

```
statestore-checker.sh -u file://gobblin/state-store/ -n Foo -a
```

To include job configuration in the output Json document, add option `-kc` or `--keepConfig` in the command.