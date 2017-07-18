# Wreck replacement milestone: High level design

## Purpose

The purpose of this milestone is to replace the wreck/wreckrun prototype
currently used to launch parallel workloads with a redesigned job mechanism
which is capable of launching jobs on behalf of users other than the
instance owner.

The wreckrun replacement shall have the following features *at a minumum*:
 * capable of redirection of task output to terminal of caller
 * ability to redirect stdin to one or more job tasksk
 * ability to collect exit status of all tasks
 * support PMI based launch of MPI workloads
 * support forwarding of signals, job cancellation, etc.

## Exit criteria

Exit criteria for this milestone shall be the ability to run parallel
work under systemd instantiated "system instance" on a user's desktop.
As part of development of this milestone an exit criteria test script
will be developed to ensure minumum functionality of the multi-user
parallel job launch, i.e. including MPI job tests, I/O redirection,
etc.

## Parallel job high-level design

In this plan, the global KVS based WRECK job launch design will be 
replaced with a similar scheme which

## Proposed job flow

The following is a high-level description of the proposed job flow
for normal execution of a parallel workload for the milestone design.
This is not a static design and may evolve slightly as milestone plans
develop. 

1.  (flux-run)      Process input, emit jobspec
2.  (flux-run)      Sign jobspec with flux-security API, emit J
3.  (flux-run)      Submit J to job service
4.  (job service)   Accept J and pass to any job validator/feasibility service
5.  (job validator) Validate J, send OK to job service
7.  (job service)   create KVS namespace (jobns) with { id, state, J }
8.  (job service)   insert jobns into job pool, append "submitted" to state
9   (job service)   respond to job submitter with jobid,kvsref
10. (sched)         fetch new jobs from job service, prioritize, schedule...
11. (sched)         allocate resources to job, write R to jobns
12. (sched)         notify job service job is ready 
13. (job service)   append "runnable" to job state, notify remote exec service
14. (rexec)         execute `flux-imp run` on assigned ranks
15. (rexec)         append "starting" to job state
16. (N*imp)         execute RFC15 protocol, invoke shell as user
17. (N*shell)       connect to jobns, execute local tasks as in J
18. (N*shell)       once all tasks have started, append "running" to job state
19. (flux-run/shell) interact via jobns to process IO, signals, exit status
20. (rexec)         on first shell exit, append "exiting" to job state
21. (sched)         reclaim resources during exiting phase 
22. (rexec)         after all shells exit, optionally run "epilog" scripts
23. (rexec)         append state "completed"
24. (sched)         finish reclaiming resources
25. (job service)   post-process jobns, remove unneeded data, downsample, etc.
26. (job service)   link jobs into main kvs namespace

## Other notes

 * job service implemets job.fetch method which allows entities to fetch
   list of new jobs since a given sequence number. If no new jobs are available
   the fetch method will block.
 * jobns.state is a log of job states { timestamp, state} and may require
   new KVS atomic append functionality
 * flux-job cancel contacts job service directly which appends "cancel" to
   job state log (sched, rexec, other entities will thus be notified of 
   cancelation)
 * flux-job list (or queue) contacts sched to get priority ordered list of
   jobs, and uses job service to query any job details

