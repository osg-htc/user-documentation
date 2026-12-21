---
ospool:
  path: htc_workloads/workload_planning/jobdurationcategory.md
---

# Specify maximum job runtimes

If your jobs will run longer than 20 hours, you will need to specify a longer job duration category or refactor your workflow.

## Job Duration Categories
The default maximum job runtime on the OSPool is 20 hours.

| JobDurationCategory | Expected job runtime | Maximum job runtime |
|:---------|:------------|:-------------|
| Medium (default)| <10 hrs | 20 hrs |
| Long | <20 hrs | 40 hrs |

To specify a job duration category, use the `+JobDurationCategory` submit file attribute.

For example:

```
+JobDurationCategory = "long"
```

If your job runs longer than the maximum job runtime, yoru job will go on hold, and you will need to remove, modify, and resubmit your job.

!!! info "Reduced capacity with `"Long"` jobs
    
    **Using `+JobDurationCategory = "long"` can reduce the compute capacity available to your jobs.**
    
    Because the OSPool is largely opportunistic, we will not schedule your jobs on machines that do not have a guaranteed runtime of over 20 hours. If your job will run under 20 hours, use the `Medium` category instead.

## Consider checkpointing

Jobs that [self-checkpoint](../submitting_workloads/checkpointing-on-OSPool.md) at least every 10 hours are an excellent way to take advantage of the available OSPool capacity and allow jobs to run longer than the 40 hour maximum runtime limit. Jobs that complete a checkpoint at least as often as allowed for their JobDurationCategory will not be held.