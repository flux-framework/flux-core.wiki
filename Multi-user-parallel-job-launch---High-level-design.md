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

1.  (**flux-run**)      Process input, emit jobspec
2.  (**flux-run**)      Sign jobspec with flux-security API, emit J
3.  (**flux-run**)      Submit J to job service
4.  (**job service**)   Accept J and pass to any job validator/feasibility service
5.  (**job validator**) Validate J, send OK to job service
7.  (**job service**)   create KVS namespace (**jobns**) with { id, state, J }
8.  (**job service**)   insert jobns into job pool, append "submitted" to state
9   (**job service**)   respond to job submitter with jobid,kvsref
10. (**sched**)         fetch new jobs from job service, prioritize, schedule...
11. (**sched**)         allocate resources to job, write R to jobns
12. (**sched**)         notify job service job is ready
13. (**job service**)   append "runnable" to job state, notify remote exec service
14. (**rexec**)         execute `flux-imp run` on assigned ranks
15. (**rexec**)         append "starting" to job state
16. (**Nximp**)         execute RFC15 protocol, invoke shell as user
17. (**Nxshell**)       connect to jobns, execute local tasks as in J
18. (**Nxshell**)       once all tasks have started, append "running" to job state
19. (**flux-run/shell**) interact via jobns to process IO, signals, exit status
20. (**rexec**)         on first shell exit, append "exiting" to job state
21. (**sched**)         reclaim resources during exiting phase
22. (**rexec**)         after all shells exit, optionally run "epilog" scripts
23. (**rexec**)         append state "completed"
24. (**sched**)         finish reclaiming resources
25. (**job service**)   post-process jobns, remove unneeded data, downsample, etc.
26. (**job service**)   link jobs into main kvs namespace

## Milestone Components

### KVS

 * Support for KVS private namespaces
 * Support "append" operation for KVS values (for job state log, io?)

### Job KVS namespace

 * Iterative improvement of job kvs namespace
   - replace static jobns.state and jobns.<state>-time with job state log of
     { timestamp, state } tuples
   - explicit walltime, nnodes, ntasks, cmdline, cwd, environ replaced with J
   - possibly put output files into separate namespace
   - consider private, non-content backed PMI namespace
   - keep job event log, task exit status aggregation, etc.

### New core services

 * job service
   - Implements job submission service for flux-run, flux-submit
   - Allows registration of stack of modules/plugins/hooks to perform
      optional job feasibilty, verification, etc. before a job is
      ingested.
   - Create kvs namespace for jobs (jobns) which pass feasibility check
   - Implments job fetch method to fetch a chunk of jobs from the job pool
   - post-process completed jobs

 * rexec service (may be part of new job module)
   - Given an R(J), execute `flux imp run` on set of ranks in R, passing R(J) or
      reference to R(J) to imp
   - Support notification of when all remore processes have been started,
      when first "shell" exits, etc.
   - On unexpected failure of remote execution of `flux-imp run`, non-zero shell
      exit, etc, append "failed" to job state, and log reason wh

### Commands
 * flux-run, flux-submit
   - process user input/options/commands and generate jobspec
   - initial check for invalid input
   - monitor jobns for interactive i/o job state transitions, etc

 * flux-job list
   - contact sched to get priority ordered list of submitted jobs
   - optionally retrieve job metadata from job service
   - optional: list information from job records linked into permanent kvs

 * flux-job cancel
   - send cancel request to job service

 * flux-job kill
   - signal propagation to running jobs TBD (shell dependent?)


### flux-security API
 * Support for signing JSON objects and/or generic blobs
 * Support multi-user public/private keypairs, possibly in NFS only for now

### IMP
 * See RFC15
 * Version of IMP that supports invocation of job shell
 * Possibly implement simple container creation?
 * Need to carefully audit IMP operation to ensure enclosing instance cannot
   influence execution of guest user's job
   - How does IMP get path to job shell
   - Should path to job shell be _outside_ of any jobspec, but still signed
     by user? (i.e. equivalent to shebang `!#` line of shell script if
     job shell is considered an interpreter for jobspec)

### job shell
 * Interpret jobspec and launch tasks appropriately
 * Connect to jobns and continue operating similarly to wrexecd, including
    any incremental improvements

### Jobspec
 * Implement suitable near term jobspec API or take snapshot from upstream
    jobspec project.
