With the various efforts to build out Flux, the following discussion is an attempt to tie it all together to meet user requirements and usage scenarios.  We start with first principles of Flux and gradually delve into greater detail.

## First Principles

1. Flux is built on a communication framework that supports a variety of messaging models
2. The Flux framework consists of a plugin architecture that supports the loading of modules, each designed for specific functionality.
3. The Flux resource model defines a flexible and extensible means for describing resources as well as resource relationships.
4. The Flux instance concept supports running a Flux instance as a child of a parent Flux instance with no limit to the depth of the hierarchy.
5. Job Scheduling is implemented as a Flux module

## Flux Entities
1. Content Storage.  [RFC 10](https://github.com/flux-framework/rfc/blob/master/spec_10.adoc)
2. Key Value Store.  [RFC 11](https://github.com/flux-framework/rfc/blob/master/spec_11.adoc)
3. Independent Minister of Privilege.  [RFC 15](https://github.com/flux-framework/rfc/blob/master/spec_15.adoc)
4. Resources.  [RFC 4](https://github.com/flux-framework/rfc/blob/master/spec_4.adoc), (RFC 16)
5. Canonical Job Specification.  [RFC 14](https://github.com/flux-framework/rfc/blob/master/spec_14.adoc)
6. Instances and Programs.  [RFC 8](https://github.com/flux-framework/rfc/blob/master/spec_8.adoc)

## Hierarchical Scheduling Use Cases

1. Cluster/queue/reservation emulation.  User submit job to the Flux instance running at the cluster level.  Job is passed to system-instantiated, child instances (running as the “flux” user) on subsets of the cluster’s resources.  This effectively replicates the existing models of queues and reservations.  Reservations are created by the system administrator to allow for dedicated application time (DATs).  The IMP is used to create a Flux instance running as the user who submitted the job.
2. Interactive job.  User submits job to the Flux instance running at the cluster level.  Job is passed to system-instantiated, child instances as in use case #1.  Prompt appears when job runs and user is able to launch Flux programs interactively.
-  a. In once scenario, uses specifies the number of tasks and the exact resources (or ranks) on which to run those tasks.
-  b. In an alternate scenario, user specifies resource quantities (like number of nodes, cores, memory, and gpus) and a simple scheduler intervenes to select the specific resources on which to launch the tasks.
3. UQ jobs.  User submits job to the Flux instance running at the cluster level, and an Flux instance is created as in use case #1.  Once that Flux instance begins, it loads a UQ-tuned Flux scheduler module (yet to be designed).  The instance then submits the large number of UQ jobs to its Flux scheduler and these jobs are queued.  The scheduler then goes through the queue, launching Flux programs on the resources within its instance as they become available.
4. Guest users.  User submits job as in use case #1.  When job runs, user authorizes guest users to run Flux programs across the resources contained within the submitting user’s Flux instance.  This is an alternate means for implementing a DAT.

## Big Questions
1. We see the need for an ingest agent who receives the jobs submitted by invoking “flux submit” and adds these jobs to a queue.  While the queue of jobs should probably be housed in the content store (or KVS?), where should the ingest agent reside?  Flux-core?  This ingest agent would need access to the resources allocated to the enclosing instance in order to reject job requests for resources that will never be available.  The inject agent may also need to consult the loaded scheduler to use info it has to accept or reject the job at submit time.
2. Currently the resource representation is contained within the flux-sched project.  And we have plans for a new flux-resource project which will own all things resources:  loading them (or receiving them from the parent instance), searching them, and keeping their state up to date.  We have identified the following clients of the flux-resource:  flux-sched, flux-core, and the injest agent.  Is this this plan still sound?
3. We want to define the options available when no scheduler is loaded.  Should users be able to invoke “flux run” on resources contained within the enclosing instance (per Use Case 2a above)?
4. Do we need a “dumb scheduler” option to flux-sched or an option to make the flux-sched more simple and single focused?  This might be a candidate to implement the simple scheduling needs of Use Case 2b above.
