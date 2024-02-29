The page aggregates well-known and best practices regarding to Kubernetes cluster and everything around it.

### General recommendations to choose the right size of the nodes and usage of containers request and limits
* Any single container is a part of a solution that could be part of a scope of solutions. The optimization task could not be estimated from global perspective.
* Any requests and limits should be chosen according to the profile of workload deep understanding the internal machinery of the particular service that is running inside container
* Pay attention to the resources that container consumes during the startup and a regular consumption.
* It's needed to monitor CPU consumption and service response time to adjust CPU requests and limits during the service lifecycle.
* The right node size is not only a sum of containers CPU/Memory consumption. The node needs reservation for operating system processes and Kubernetes management processes. Moreover, node size should include some amount of resources to consume before the auto scaling system runs the new nodes in case of triggering.
* The strict container allocation to the node according to the labels as well as random container allocation are two opposites that work for a very limited cases. The first one leads to insufficient loading of nodes resources the second one to eviction some containers or pending processes.
* It's possible not to use CPU limits with appropriate CPU requests for all of the containers on the particular nodes, but it might contradict to Limit Ranges that are applied on the cluster.
* CPU usage metrics are stored in `/sys/fs/cgroup/` folder. Each container has its own subfolder (the container runtime could create additional subfolders). The `cpu.stat` file has the following metrics: `nr_periods`, `nr_throttled`, `throttled_time`. These metrics could be used in CPU request calculation.
