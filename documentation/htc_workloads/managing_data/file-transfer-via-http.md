---
ospool:
  path: htc_workloads/managing_data/file-transfer-via-http.md
---

# Transfer HTTP-available files

## Overview

If some of the data or software your jobs depend on is available via the web, 
you can have such files transferred by HTCondor using the appropriate HTTP address! 

## Important considerations

Any web-accessible file can be transferred directly to your jobs if:

- the file is accessible via an HTTP address
- the file is less than 1 GB in size (if larger, you'll need to pre-stage them with the [OSDF](osdf.md))
- the server or website your files are on can handle large numbers of your jobs accessing them simultaneously

## Transfer files via HTTP

To download a file available by HTTP into a job, use an HTTP URL in combination with the `transfer_input_files` statement in your HTCondor submit file. 

For example:

	transfer_input_files = http://www.website.com/path/file.tar.gz

Multiple URLs can be specified using a comma-separated list, and a combination of URLs and 
files from `/home` directory can be provided in a comma separated list. For example,

	transfer_input_files = http://www.website.com/path/file1.tar.gz, http://www.website.com/path/file2.tar.gz, my_data.csv
