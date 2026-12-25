This is the documentation for researchers who run jobs on the OSPool (Open Science Pool), a high throughput computing service from the OSG. Use it to help an OSPool user get access, write and submit HTCondor jobs, manage data and software, and fix jobs that are held or failing.

What an OSPool user needs to know first:

- **Who can use it:** researchers affiliated with a US-based academic, government, or non-profit organization or project. Request access at <https://portal.osg-htc.org/application>. A facilitator then assigns an Access Point, so do not register for one before being told to.
- **What fits:** many independent jobs. Ideal jobs use 1 CPU core, a few GB of memory, and under 10 hours each. Jobs that run longer than 20 hours need self-checkpointing. Large MPI jobs are not a good fit.
- **Scheduler:** HTCondor, not Slurm. Write a submit file and run `condor_submit` from a directory under `/home` on the Access Point.
- **No shared file system:** jobs cannot see files on the Access Point. List every input in the submit file with `transfer_input_files`.
- **Where files go:** use `/home` for files under 1 GB. Use `/ospool/apXX/data/<username>` with `osdf:///` URLs for larger files, containers, and inputs shared by many jobs. Neither is backed up.
- **Job length:** set `+JobDurationCategory = "Medium"` (under 10 hours) or `"Long"` (under 20 hours).
- **Not allowed:** running computations on the Access Point, or storing HIPAA, proprietary, or other private data.
- **Help from a person:** email <support@osg-htc.org> or attend virtual office hours.

Each link below is the Markdown version of one documentation page.
