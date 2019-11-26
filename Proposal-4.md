See also issue #116 Lightweight job monitoring support (ljms) and simple user sampler

# Background
Some of the alternative methods to obtain application information are:
* Use caliper (LLNL) and pipe the data blobs via LDMS {if/when this combination is available}
* Use kokkos sampler from LDMS to push binary data sets periodically.
* The shm sampler (aka MPI sampler) to poll shared memory binary data files written by the application.
* For progress detection, tail or filter a run-time user-specified log file.

# Requirements and constraints
See #116 for initial list. Add extra here.

# Possible solutions
* Baseline:
  * Canonical data location in /dev/shm/jobmon/$JOBID.config, $JOBID.progress, $JOBID.env
    * May base directory may be overridden by admin or user supplied environment variable (or argument to scripted utilities).
  * New Samplers
    * TOML jobmon file sampler
    * String-file-blob jobmon sampler with optional at-store decoding.
  * C class library API and supporting wrappers for developers/users to construct or parse data files.
    * Application defines event name/counter pairs for progress. Structured naming ala TOML.
    * App defines scope/name/value tuples for configuration parameter capture.
    * Library captures data types and includes them in text format somehow.
  * Store that is smart enough to just roll with schema changes.
  
# The merits and demerits of the alternatives, preferably based on examples and (where needed) prototype implementations.

# When appropriate, the agreed solution, implementation team, review/test team, and expected release time/version.
