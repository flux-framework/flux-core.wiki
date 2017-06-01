## Multi-user parallel job support for flux-core

**Deliverable**: Functioning parallel job implementation (`wreck` replacement) with support for non-instance-owner job launch, including support for I/O, PMI, exit status collection/reporting, demonstrated capability for containment, at least comparable scalability to `flux-wreckrun`, and including *minimal* jobspec stand-in (e.g. nodes, cores only).

### Tasks

#### flux-security project (7 weeks)

Create new `flux-security` project with minimal libraries and commands for key management and signing, and including the `flux-security-imp` implementation.

 - 1.1 Design minimum APIs for flux-security library (1 week)
 - 1.2 Design tests for those APIs (1 week)
 - 1.3 Document new security features by updating RFCs (1 week)
 - 1.4 Minimum implementation of `flux-security` project, including `flux-security-imp` and all tests (4 weeks)

#### Multi-user job shell implementation (21 weeks)

 - 2.1 Multi-user, private KVS namespaces (8 weeks)
 - 2.2 Multi-user barriers (2 weeks)
 - 2.3 Multi-user reductions (3 weeks)
 - 2.4 Investigate container strategies: systemd, by hand, etc. (1 week)
 - 2.5 Adapt libsubprocess to Flux API (3 weeks)
 - 2.6 Job shell implementation (4 weeks)

#### flux-core and flux-security integration and testing (4 weeks)
 
 - 3.1 Packaging/installation of flux-security (1 week)
 - 3.2 Add test harness or extend existing test harness to test `flux-core` + `flux-security` (3 weeks) 


