This proposal page is related https://github.com/ovis-hpc/ovis/issues/67 seeking better configuration files.

This feature is desired for LDMS v5 with possibility of back-port to version 4.

# Required/desired features of configuration
## @morrone
* A top-level section devoted to general ldmsd daemon options, such as:
  *  networking options
  *  logging options
  *  thread options
  *  paths to relevant files and plugins
* Sub sections for each plugin
* Plugin configuration should be configuration, not a list of commands.
* daemons should look for the configuration file in a known, standard system location by default. This can be overridden by specifying a different configuration file on the command line.
* It needs to be something reasonably human readable and editable with vi. 
* Syntax/semantic errors need to log with exact location.
* Config files describe the host where they appear, not their peers.
* All options should employ full english words where reasonable. For example: Instead of "dbg" use "debug", and instead of "xprt" use "transport". 
## @baallan
* Syntax check utility taking single file
* Extensible to multiple systemd instances of LDMSD independently configured on the same node.
* Modification to storage policy or store plugins such that wild-card schema specifications are allowed.
* Lint utility taking a set of files (and extra arguments as needed) to verify that:
  * All collected sets get aggregated (or excluded) somewhere. (produce warnings)
  * Port, hostname, and transport definitions fed to aggregators match something upstream. (produce errors)
  * All aggregated sets get stored (or excluded) somewhere. (produce warnings)
* As a sanity check for other tool integration, ensure a mapping exists to JSON and a utility to do it.
* The keyword/value pairs in the format should match (if they exist) exactly the spelling of corresponding keywords in the underlying imperative language (assuming we continue to have ldmsd script). To comply with @morrone's desire for English spelling, v5 will need to stop abbreviating keywords like xprt.
# Syntax opinions collected
* @gentile not JSON
* @morrone not genders and not keyed by host-list expressions
* @morrone suggests TOML https://github.com/toml-lang/toml
* @baallan recollects YAML was not met with enthusiasm previously; indentation should not be significant.
* @baallan suggests that a very relaxed JSON mappable to json is nice.
* @baallan TOML, like JSON, doesn't need all the quoting since data typing is not needed; the [header] neatly eliminates the matching brace editing concerns of @gentile. The [[header]] notation for building arrays of values addresses the lack of arrays in .INI syntax.

# Possible solutions
* @tom95858 v5 is presently incorporating JSON. JSON or any other syntax would need work to define the full vocabulary needed to specify recent and upcoming features (failover, groups, etc, etc).
* @baallan provides a full draft example based on [[Very relaxed json for ldmsd]]
* @morrone provides similar [[Examples based on TOML for ldmsd]].

