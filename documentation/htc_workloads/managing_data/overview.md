---
ospool:
  path: htc_workloads/managing_data/overview.md
---

# Overview: Data on the OSPool 

## Purpose

This guide gives a general overview on how data is handled in the OSPool. Use this page to learn where to place files on the Access Points and how to use these files within jobs.

## Overview

The OSPool is a distributed computing system, so **there is no shared file system between the Access Point (AP) and the Execution Points (EPs)**. Instead, you must specify input files, code, software, and other data in your submit file, and HTCondor will transfer/copy the files to your jobs. Similarly, outputs are transferred back to the working directory on the AP (by default) or other specified locations.

## Data spaces on the AP

All users have access to two data spaces on the Access Point. Each data space handles different types and sizes of data.

| Location | Purpose | Default Quota |
| --- | --- | --: |
| `/home/user.name` | Submit files, scripts, and other small files <br>(<1GB per file) | 50GB |
| `/ospool/ap4X/data/user.name` | Containers, model weights, and other large files <br>(>1GB per file) | 100 GB  |

!!! danger "Jobs should always be submitted from the `/home` directory"

    Regardless of where your data is placed, you should only submit jobs (`condor_submit`) from the `/home` directory.

To request an increase in your quota, please fill out the following form: 

[Quota Request Form](http://osg-htc.org/ospool-quota-increase.html){.md-button .md-button--primary}

### Place small files in `/home`

Use your `/home` directory to stage input and output files when:

  * input files per job are less than 1GB per file.
  * output files per job are less than 1GB per file

If you have many small input files that are greater than 1GB total, you should consolidate the files into a single zip or tar file and place them in your `/ospool` directory.

[Transfer Job Files in /home](../file-transfer-via-htcondor/){ .md-button .md-button--primary }

### Place larger files and containers in `/ospool`

Use your `/ospool` directory to stage job files when:

  * input files per job are greater than 1GB per file
  * an input file (of any size) is used by many jobs
  * output files per job are greater than 1GB per file
  * a Singularity/Apptainer container image (`.sif`) is used

Files in the `/ospool` directory are typically transferred to jobs using the OSDF file transfer protocol.

[Transfer Job Files in /ospool](../osdf#where-to-put-your-files){ .md-button .md-button--primary}

!!! warning "Caching with the OSDF"

    When your files in `/ospool` are transferred to your jobs using the OSDF file transfer protocol, your files are **cached**, so it is important to use a descriptive file name (i.e. version, dates) or a directory structure with unique names to ensure you know what version of the file you are using within your job.


## Upload and download files

Most common Unix tools or file transfer programs such as `rsync`, `scp`, Putty, WinSCP,
`gFTP`, etc. can be used to upload data from your computer to access
point, or to download files from the access point.

[Data Transfer Guide](../scp){.md-button .md-button--primary}

## Data policies

Data spaces is meant for active calculations only. You should move data off the system once your calculations are complete.

!!! warning "Back up your data"

    We do not keep any backups of our data storage locations. It is your responsibility to back up your data in external locations.

Please see the [OSPool Policies](../../../overview/references/policy/) for our full data usage policies.

