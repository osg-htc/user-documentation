---
ospool:
  path: htc_workloads/managing_data/osdf.md
---

# Transfer large data and containers via the OSDF

For large files (>1 GB per file) and containers, place these in your `/ospool` directory or other location accessible via the [Open Science Data Federation](https://osg-htc.org/services/osdf.html) (OSDF). The OSDF is a network of data **origins** and **caches** for data distribution.

This guide describes where to stage your files, how to transfer them to and from your jobs, and general tips and considerations.

## Important considerations and best practices

1. **Use OSDF locations for larger files and containers**: We recommend using the OSDF for files larger than 1 GB (input or output) and all container files. 

1. **OSDF files are cached across the Open Science Pool, so any changes that you make might not be propagated.** After the first file transfer using the OSDF, if you modify a file, the next job might pull the cached version of the file instead of the latest version. To ensure you pull the correct version of a file, give it a unique name every time you modify it, such as a date or version number.

1. **Never submit jobs from the OSDF locations;** always submit jobs from 
   within the `/home` directory. All `log`, `error`, `output`
   files and any other files smaller than the above values should ONLY ever
   exist within the user's `/home` directory.
   
1. **Files placed within a *public* OSDF directory are publicly accessible**,
   discoverable and readable by anyone, via the web. Most default 
   OSDF locations are **not** public, including your personal `/ospool` directory.

## Where to Put Your Files

Data origins and local mount points varies between the different
access points. See the list below for the "Local Path" to use, based on your access point. 

<table>
<tr>
  <th>Access Point</th>
  <th>OSDF Origin</th>
</tr>
<tr>
  <td>ap40.uw.osg-htc.org</td>
  <td>Accessible to user only:
      <ul>
        <li><nobr>Local Path: <code>/ospool/ap40/data/[USERNAME]</code></nobr></li>
        <li><nobr>Base OSDF URL: <code>osdf:///ospool/ap40/data/[USERNAME]</code></nobr></li>
      </ul>
</tr>
<tr>
  <td>ap41.uw.osg-htc.org</td>
  <td>Accessible to user only:
      <ul>
        <li><nobr>Local Path: <code>/ospool/ap41/data/[USERNAME]</code></nobr></li>
        <li><nobr>Base OSDF URL: <code>osdf:///ospool/ap41/data/[USERNAME]</code></nobr></li>
      </ul>
</tr>
<tr>
  <td>All ap##.uw.osg-htc.org</td>
  <td>Accessible to user only:
      <ul>
        <li><nobr>Local Path: <code>/ospool/ap##/data/[USERNAME]</code></nobr></li>
        <li><nobr>Base OSDF URL: <code>osdf:///ospool/ap##/data/[USERNAME]</code></nobr></li>
      </ul>
      Accessible to project group only:
      <ul>
        <li><nobr>Local Path: <code>/ospool/uw-shared/projects/[PROJECT]</code></nobr></li>
        <li><nobr>Base OSDF URL: <code>osdf:///ospool/uw-shared/projects/[PROJECT]</code></nobr></li>
      </ul>
<!--      Public space for projects:
      <ul>
        <li><nobr>Local Path: <code>/ospool/uw-shared/public/[PROJECT]</code></nobr></li>
        <li><nobr>Base OSDF URL: <code>osdf:///ospool/uw-shared/public/[PROJECT]</code></nobr></li>
      </ul>
!-->
</tr>
</table>

<!--
!!! warning "The uw-shared Public directory is currently unavailable"

    As part of the AP20/21 → AP41 migration process, this directory is currently being set up. It may be inaccessible for a short period while setup is underway.
!-->

## Transfer files using the OSDF

### Transfer large input files and containers

To transfer input files from `/ospool` or other locations accessible from the OSDF, use the `transfer_input_files` option. Each item in these directories will need an `osdf://` url. Make sure to customize the base URL based on your Access Point, as described in the [table above](#where-to-put-your-files). 

For example:

* Transfer: one file from `/ospool/apXX/data/`

		transfer_input_files = osdf:///ospool/apXX/data/<username>/InFile.txt
		

* Define the URL and path as variable to transfer multiple files: 

		# Define a variable (example: OSDF_LOCATION) equal to the 
		# path you would like files transferred to, and call this 
		# variable using $(variable)
		OSDF_LOCATION = osdf:///ospool/apXX/data/<username>
		transfer_input_files = $(OSDF_LOCATION)/InputFile.txt, $(OSDF_LOCATION)/database.sql

* Transfer a folder from `/ospool/apXX/data/`

		transfer_input_files = osdf:///ospool/apXX/data/<username>/<folder>?recursive

Please note that for transferring a folder using OSDF `?recursive` needs to added after the folder name. 

### Transfer large output files

To move output files into an OSDF directory, use the **`transfer_output_remaps`** option. If you have multiple items, use semicolons to delimit the list.

For example:

    transfer_output_remaps = "output.txt = osdf:///ospool/apXX/data/<username>/output.txt; output2.txt = osdf:///ospool/apXX/data/<username>/renamed_output.txt"
    
## Related pages

## Related pages

* [Overview: Data on the OSPool](overview.md)
* [Transfer small data to and from /home](file-transfer-via-htcondor.md)
