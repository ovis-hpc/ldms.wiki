```
# mycluster admin node collection config
# transport details
[[transports]]
port = 411
transport = "rdma"
host = "${HOSTNAME}-ib0"

# sampler default details
[samplers]
interval_default = 60000000
offset_default = 0
plugins = [
        "jobid",
        "meminfo",
        "vmstat",
        "procnfs",
        "procstat",
        "procnetdev",
        "sysclassib",
]

[samplers.jobid]
file = "/var/run/ldms.slurm.jobinfo"

[samplers.meminfo]
with_jobid = 1

[samplers.vmstat]
with_jobid = 1

[samplers.procnfs]
with_jobid = 1

[samplers.procstat]
maxcpu = 16
with_jobid = 1
schema = "procstat_16"

[samplers.procnetdev]
with_jobid = 1
ifaces = ["eth0", "eth2", "ib0", "ib1"]

[samplers.sysclassib]
with_jobid = 1
ports = "qib0.1"

samplers.idbase = 110000
```