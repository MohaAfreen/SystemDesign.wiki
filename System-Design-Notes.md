Types of applications:
Data Intensive   ->  mostly deal with storing data, processing and fetching the data
Compute Intensive -> Involves complex mathematical computations for example applications which involves scientific calucations that require more GPU power.

Factors to consider for designing data intensive application
1. Reliability -> System is expected to work even if something goes wrong. 
2. Scalability -> System should beable to handle unexpected loads
3. Maintainability -> Design systems with simplicity so that maintaining becomes easy in future.

Reliability:
The things that could go wrong are considered as faults. They can be 
Hardware faults ex: Hard disk crashes, power grid blackouts
Software faults ex: software bugs that could cause system crashes and cascading failures
Human errors ex: configuration mismatches done by operations team

Scalability:
How the system will react to increased load
There are several parameters that are considered as load. 
Some of them are Response times, read to write ratios, throughputs, latency
throughput means the number of requests processed per second.
Response times are usually measured in percentiles. 5oth,99th,99.9th percentile
99.9 -> out of 1000 requests, time taken by 999 requests is considered.

Approaches to cope up with load are vertical scaling (increasing the computing capacity of single system) or horizontal scaling (increasing the servers or machines).

Maintainability:
It involves fixing bugs, adapting to new use cases, repaying techincal debt and adding new featues.
technical debt means rework that heppens when you choose a quick-fast solution than a long term solution or design
priciples to consider to make system maintainable are evolvability, simplicity and operability








