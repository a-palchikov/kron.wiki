![Design diagram](http://uml.mvnsearch.org/github/a-palchikov/kron/blob/master/model/old_design.puml)

Initial design came about mostly as a result of my lack of any previous experience designing a distributed system.
In it, when the master schedules a job - it does so by posting it to the persistent store. The store then broadcasts these changes to all worker nodes. A worker will then decide if it should handle the job - either by matching on some metadata or by matching available resources against the requested set.

A more sophisticated approach (akin to mesos) is based on `Resource Offers`:
 
![Design diagram](http://uml.mvnsearch.org/github/a-palchikov/kron/blob/master/model/design.puml)

Each slave has a set of resources it can offer. A special master `Allocator` module manages the resources available across the cluster and matches them against resource requirements for each submitted job.

Otherwise, the cluster is using a sort of RAFT implementation to manage nodes with scheduler/worker nodes being interchangeable - if the current scheduler fails, any worker can pick up and continue as the new scheduler.
The system presumes availability of some persistent storage.