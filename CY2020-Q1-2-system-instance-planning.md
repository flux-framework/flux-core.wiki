Standalone system instance (size=1) **DONE**
* Imp exec for basic multi-user
* Kvs persistence across restart (if config file identifies persistent storage)
* Job data e.g. `flux jobs -a` persists across restart
* Exit criteria: laptop installation of flux runs a user's work (not the `flux` user), and queued jobs are still queued after flux is restarted.

Curiously long lived small cluster (size=16) due May 29
* One level TBON (1:N)
* Brokers start independently in any order (but don’t fail)
* Leader (rank=0) excluded by config from running jobs
* Cached hwloc
* Scheduler only allocates nodes that are UP
* Flux resource tool lists nodes that are UP
* Flux resource tool allows administrative drain/undrain
* Flux admin tool allows orderly instance shutdown
* Sys admin documentation
* Exit criteria: system instance on 16 nodes of fluke: bring up management then compute; compute then management, exercise drain/undrain while running workload.  Have a sys admin walk through this with documentation.

Curiously long lived larger cluster (size=137) due June 26
* Two level TBON (1:8:16)
* Config file expresses irregular k TBON
* Broker start independently in any order (but don’t fail)
* Not all leaf nodes may be available to come up (automatically drained after timeout)
* Leader (rank 0) and router (rank=1-8) nodes excluded by config from running jobs
* Additional admin docs
* Exit criteria: system instance on all of fluke: bring up TBON levels in all order permutations, run workload with late joining nodes.  Have a sys admin walk through this with documentation

Crashy compute nodes due July 31
* Power off compute node with job on it causes fatal job exception
* Configurable auto drain on crash
* Exit criteria: system instance on all of fluke: run workload while rebooting compute nodes, observe expected job exceptions and configured draining behavior

Rolling software upgrade due Aug 28
* Support restarting leader and router ranks together, but not compute nodes
* Compute nodes detect if instance has been cold started on reconnect
* Running jobs not affected
* Exit criteria: system instance on all of fluke: reboot leader and router ranks together with running workload, observe that jobs continue running