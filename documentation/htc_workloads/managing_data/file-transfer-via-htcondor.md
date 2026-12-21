---
ospool:
  path: htc_workloads/managing_data/file-transfer-via-htcondor.md
---

# Transfer small data to and from `/home`

Small data (<1 GB per file) should be staged in your `/home` directory. This guide shows you how to transfer input data and output data between your `/home` directory and your jobs.

!!! warning "Use `/ospool` and the OSDF for large data"
   
	Need to transfer large data (>1 GB per file) to and from your jobs? [Read our large data guide instead!](osdf.md)

## Transfer input files from `/home`

To transfer input files from `/home`, in your submit file, list your files using the `transfer_input_files` option. Multiple files should be delimited by commas.

For example:

	transfer_input_files = my_data.csv, my_script.py, /home/user/reference_file.csv

The path to the files listed is **relative** to the location of the submit file.

!!! note "Absolute paths"
	If you have files located in a different `/home` subdirectory, we recommend specifying the absolute path to those files.

	For example:

	```
	transfer_input_files = /home/user/reference_file.csv
	```

	Any absolute paths are not replicated on the remote side. The job will only see your files in the top-level directory of the job.

	In the above example your job sees `reference_file.csv`, not `/home/user/reference_file.csv`.

## Transfer output files to `/home`

### Default behavior

If `transfer_output_files` is not specified, by default, HTCondor will transfer any new or modified files in the job's **top-level directory** back to your `/home` directory location from which you ran the `condor_submit` command. Files created in subdirectories of your job are *not* transferred back.

<figure>
<img src="../../../assets/transfer-output-files.png" width="250px">
<figcaption>The directory structure of an example job on the execution point. In this example, according to its default behavior, HTCondor will only transfer the newly created <code>output_file</code> and will not transfer the subdirectory <code>output/</code>.<figcaption>
</figure>

!!! question "What is the top-level directory of a job?"

	Your job runs in a scratch directory on the Execution Point. This is the top-level directory of the job. You can access the absolute path to this directory using the environment variable `_CONDOR_SCRATCH_DIR`.
	
	All input files are transferred to 	this directory, and it is from this path that a job starts to execute. After a job is completed, the top-level directory and all of its contents are deleted.

### Transfer specific output files to `/home`

To transfer specific output files from your job, use the `transfer_output_files` option, using a comma delimited list.

For example:

	transfer_output_files = output_file, output/output_file1

All files listed should be relative to the top-level directory of your job.

Alternatively, you can delete the unrequired output files or move them to a subdirectory as a step in the bash executable script of your job — only the output files that remain in the top-level directory will be transferred back to your `/home` directory.

### Remap or rename output files

To place your output files in a different directory or rename them, use the `transfer_output_remaps` option in the HTCondor submit file.

For example:

    transfer_output_remaps = "output1.txt = path/to/save/file/under/output.txt; output2.txt = path/to/save/file/under/RenamedOutput.txt"

### Group multiple output files for convenience

If your jobs generate multiple output files, combine all of your output files into a single compressed tar archive for convenience.

For example you can do this in your executable script:

	#!/bin/bash
	
	# Various commands needed to run your job
	
	# Create output tar archive
	
	mkdir results
	mv output.csv output.svg results/
	tar -czf results.tar.gz results/

The example above will create a file called `results.tar.gz` that contains all the output that was moved to the `results/` directory. Be sure to create `results.tar.gz` in the top-level directory of where your job
executes, and HTCondor will automatically transfer this tar archive back to your `/home` directory.

## Related pages

* [Overview: Data on the OSPool](overview.md)
* [Transfer large data and containers using the OSDF](osdf.md)




