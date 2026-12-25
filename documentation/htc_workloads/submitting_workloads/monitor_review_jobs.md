---
ospool:
  path: htc_workloads/submitting_workloads/monitor_review_jobs.md
---

# Monitor and Review Jobs

## Purpose
Learn how to monitor jobs in the queue with `condor_q` and to review jobs that have recently left the queue with `condor_history`. 

## Monitor queued jobs with `condor_q` 

### List your jobs with `condor_q`
By default, `condor_q` list all your jobs in the queue by grouping them into batches. A batch consists of all jobs submitted using a single submit file. For example: 

```
[alice@ap40 ~]$ condor_q

-- Schedd: ap40.uw.osg-htc.org : <128.105.68.62:9618?... @ 12/15/26 10:23:36
OWNER     BATCH_NAME  SUBMITTED    DONE   RUN    IDLE  TOTAL JOB_IDS
alice ID: 21562536   3/4  12:31      _      _      5      5 21562536.0-4

Total for query: 5 jobs; 0 completed, 0 removed, 5 idle, 0 running, 0 held, 0 suspended 
Total for alice: 5 jobs; 0 completed, 0 removed, 5 idle, 0 running, 0 held, 0 suspended 
Total for all users: 62755 jobs; 27 completed, 15 removed, 32110 idle, 8333 running, 22270 held, 0 suspended
```


### Filter your jobs by username, `ClusterID`, or `JobID`

You can filter jobs my usernames, `ClusterID` (the ID assigned to each submission), or `JobID` (the ID assigned to each job in each submission). Multiple values can be listed, delimited by spaces.

Filter jobs by username:

```
condor_q alice
```

Filter jobs by `ClusterID`:

```
condor_q 21562536
```

Filter jobs by `JobID`:
```
condor_q 21562536.3
```

### List individual jobs

Use the `-nobatch` flag to list individual jobs instead of batches of jobs. For example:

```
[alice@ap40 ~]$ condor_q alice -nobatch

-- Schedd: ap40.uw.osg-htc.org : <192.170.227.146:9618?... @ 03/04/22 12:52:22
 ID          OWNER            SUBMITTED     RUN_TIME ST PRI SIZE CMD
21562638.0   alice            3/4  12:52   0+00:00:00 I  0    0.0 soilModel.py parameter1.csv
21562638.1   alice            3/4  12:52   0+00:00:00 I  0    0.0 soilModel.py parameter2.csv
21562638.2   alice            3/4  12:52   0+00:00:00 I  0    0.0 soilModel.py parameter3.csv
21562638.3   alice            3/4  12:52   0+00:00:00 I  0    0.0 soilModel.py parameter4.csv
21562638.4   alice            3/4  12:52   0+00:00:00 I  0    0.0 soilModel.py parameter5.csv
21562639.0   alice            3/4  12:52   0+00:00:00 I  0    0.0 wordcount.py Alice_in_Wonderland.tx
21562639.1   alice            3/4  12:52   0+00:00:00 I  0    0.0 wordcount.py Dracula.txt
21562639.2   alice            3/4  12:52   0+00:00:00 I  0    0.0 wordcount.py Huckleberry_Finn.txt
21562639.3   alice            3/4  12:52   0+00:00:00 I  0    0.0 wordcount.py Pride_and_Prejudice.tx
21562639.4   alice            3/4  12:52   0+00:00:00 I  0    0.0 wordcount.py Ulysses.txt
```

### Limit the number of jobs listed

Use the `-limit` flag to limit the number of jobs listed when using the `condor_q` command. This also works in tandem with the `-nobatch` flag.

```
condor_q -limit 10
```

### View all job attributes

Information about HTCondor jobs are saved as "job attributes". Job attributes can be viewed using the `-l` flag (shorthand for `-long`) and can be used to help troubleshoot job errors.

Examples of job attributes listed when using `condor_q  <U/C/J> -l` are as follows:  

| Attribute      | Description |
| ----------- | ----------- |
| `MemoryUsage`   | Maximum memory that a job used in MB |
| `DiskUsage`   | Maximum disk space that a job used in KB |
| `BatchName`      | Job batch label       |
| `MATCH_EXP_JOBGLIDEIN_ResourceName` | Location of site at which a job is running |
| `RemoteHost`   | Location of site and slot number where a job is running |
| `ExitCode`   | Exit code of a job upon its completion |
| `HoldReason`   | Human-readable message as to why a job was held. It can be used to determine if a job should be released or not. |
| `HoldReasonCode`   | Integer value that represents why a job was put on hold |
| `NumRestarts`   | Number of restarts carried out by a job |

For more information about these and other attributes, please see the [HTCondor Manual](https://htcondor.readthedocs.io/en/latest/classad-attributes/job-classad-attributes.html).


### List specific job attributes

To display only the output of specified attributes, use the `-af` ("auto-format") flag. For example, to view the owner and location of the site of job ID `15244592.127`:  

```
[alice@ap40 ~]$ condor_q 15244592.127 -af Owner MATCH_EXP_JOBGLIDEIN_ResourceName 

alice BNL-ATLAS
```

In the above example, the `Owner` is the user `alice` and the job is running on resources owned by the Brookhaven National Laboratory as indicated by `BNL_ATLAS`.


### List and count specific job attributes for multiple jobs

You can sort and filter the output for one or more job attributes across a batch of jobs.

For example, to view the site location where 100 jobs belonging to batch `12245532` ran, you can use: 
 
```
[alice@ap40 ~]$ condor_q 12245532 -limit 100 -af MATCH_EXP_JOBGLIDEIN_ResourceName | sort | uniq -c

      9 Crane
      4 LSU-DB-CE1
      4 ND-CAML_gpu
     71 Rice-RAPID-Backfill
      2 SDSC-PRP-CE1
      6 TCNJ-ELSA
      1 Tufts-Cluster
      3 WSU-GRID
```

In this example, 71 jobs ran at Rice University (Rice-RAPID-Backfill) while only one job ran at Tufts University (Tufts-Cluster). If you would like to know which abbreviations correspond to which compute resource provider in the OSPool, you can [view a map of resource providers](https://osg-htc.org/campus-cyberinfrastructure/) or [contact our team](../../support_and_training/support/getting-help-from-RCFs.md). 


### View and troubleshoot held jobs

To isolate and print out held jobs, use `condor_q -hold`. The this command will print jobs currently in the "Hold" state and will not print jobs that are in the "Run" or "Idle" states. 

``` 
[alice@ap40 ~]$ condor_q -hold

539135.25 alice  12/12 04:10   47/0   The job exceeded allowed execute duration of 20:00:00
539135.31 alice  12/13 08:57   47/0   The job exceeded allowed execute duration of 20:00:00

Total for query: 2 jobs; 0 completed, 0 removed, 0 idle, 0 running, 2 held, 0 suspended
Total for all users: 63818 jobs; 27 completed, 9 removed, 32187 idle, 9274 running, 22321 held, 0 suspended
```

In the example above, the job exceeded the maximum runtime, so the user should adjust the code or request a job with `+JobDurationCategory = "Long"`.

### Check why your job is idle for long periods of time

When your job is in the idle state and hasn't matched to a machine for a long period of time, you can use the `-better-analyze` flag to do an initial check on what might be blocking machine matches.

!!! note "Use this with one job at a time"
    
    We recommend using this with one `JobID` at a time (`ClusterID.ProcessID`), since it runs a simulation for every job.

Example:

```
[alice@ap40 ~]$ condor_q -better-analyze 12635168.0

<... long output ...>

-- Schedd: ap40.uw.osg-htc.org : <128.105.68.62:9618?...
...

Job 12635168.000 defines the following attributes:

    RequestDisk = 10240 (kb)
    RequestMemory = 8388608 (mb)

The Requirements expression for job 12635168.000 reduces to these conditions:

        Slots
Step   Matched  Condition
----- --------- ---------
[0]        7425  OSGVO_OS_STRING == "RHEL 9"
[1]        9251  TARGET.Arch == "X86_64"
[2]        7424  [0] && [1]
[5]        9241  TARGET.Disk >= RequestDisk
[7]           0  TARGET.Memory >= RequestMemory

12635168.000:  Run analysis summary ignoring user priority.  Of 9252 slots on 3328 machines,
   9252 slots are rejected by your job's requirements
      0 slots reject your job because of their own requirements
      0 slots match and are willing to run your job

WARNING:  Be advised:
   No machines matched the jobs's constraints
```

In this example, we see that the large memory request is preventing the job from matching to a machine. We can fix this by lowering the memory request and resubmitting the job.

## Review job history with `condor_history`

### Review past jobs with `condor_history`

Similar to `condor_q`, which shows jobs *currently* in the queue, `condor_history` is used to show information about jobs that have *recently left the queue*, either by finishing execution or removal via `condor_rm`. 

By default, `condor_history` will show every user's job that HTCondor still has a record of in its history. Because HTCondor jobs are constantly being sent to the queue on OSG-managed Access Points, HTCondor cleans its history of jobs every few days to free up space for new jobs that have recently left the queue.

Since `condor_history` lists *every user's job*, the output is often thousands of lines long. To interrupt printing, use `CTRL + C`. Combine `condor_history` with one or more of the options below to limit the output of this command to only the desired information. 

### Constrain your `condor_history` query

Similar to `condor_q`, you can constrain with usernames, `ClusterID`, `JobID`, and using the `-limit` flag.

Constrain to your jobs:
```
condor_history alice
```

Constrain to a single submission:
```
condor_history 123456
```

Constrain to a single job:
```
condor_history 123456.3
```

Limit query to the last 20 jobs:
```
condor_history alice -limit 20
```

### View and constrain job attributes

Similar to `condor_q`, use the `-l`/`-long` flag or the `-af` flag to view job attributes.

## Read more
A full list of the options for `condor_q` and `condor_history` may be listed by using combining them with the `–-help` flag or by viewing the [HTCondor manual](https://htcondor.readthedocs.io/en/latest/users-manual/index.html).

