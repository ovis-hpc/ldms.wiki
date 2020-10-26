Initial construction in progress. ignore for now.

# Expanded Log Filtering in LDMS, supporting libraries, and plugins

## Background
Logging in LDMSD has scaling and other developer-visible issues that have been identified.
This proposal aims to produce an API and recommended use pattern to alleviate the issues.
Prior discussion of logging changes took place as part of https://github.com/ovis-hpc/ovis/pull/448 .
Ben Allan presented some slides at the 10/26/2020 LDMS User's Group teleconference, which have been
adapted into this page.
### Issues noted with the current API:
* Logs very large (GB/minute), dependent on level.
* Lack of filtering, except by global threshold, leading to incorrectly high or low priority settings in code.
* Lack of scope-based filtering.
* Too many (?) destination options: stdout, log file, syslog.

## Requirements and constraints
* The LDMS daemon should allow the code developers to group related log messages by facility identifier (a string name and 1:1 integer tag) so that users can specify output filtering specific to that facility.
* The LDMS daemon should be user-configurable to emit messages at only the priority levels and facilities of interest to the user.
* Determining whether a message shall be logged or not at the time the log() operation is called must be O(1) in time cost.
* Memory required to manage the log filtering shall be O(N) in memory, where N is the number of unique facility names.
* The API shall be thread-safe.
* The API shall be compatible with third party plugins defining their own named facilities that are not known at compilation time of the ldmsd program.
* The API implementation shall be scalable to a large number of facilities, so as to allow defining per-instance facilities and not just per-class or per-file facilities.
### Recommendations:
The following are dependent on the developer of a specific facility, not the logging library.
* Facility names should be reproducible from one execution to the next, to facilitate reusable configuration files and debugging.
* Facility names should be dot-hierarchical, with more specific scopes coming last in the name, e.g. a specific sampler instance might be sampler.$Plugin.$instance or sampler.meminfo.node25. This enables wildcard matching of facility names with a similar scope, e.g. filter: "sampler.%=debug".
* Facility names should not contain square brackets [] or commas, so that HPC node list formats can be used for defining filters. E.g. sampler.stream.node[1-5,7] 


## Possible solutions

## The merits and demerits of the alternatives, preferably based on examples and (where needed) prototype implementations.

## (Eventually) the agreed solution, implementation team, review/test team, go here.