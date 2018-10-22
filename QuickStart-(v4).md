v4 page is currently under construction.

== Prerequisites ==
== Getting the Source ==
TDB
== Building the Source ==
* Go to your source directory
 cd <<checkout dir>>
* Run autogen.sh
 ./autogen.sh
* Configure and Build (Builds default linux samplers. Build installation directory is prefix)
 mkdir build
 cd build
 ../configure --prefix=/Build/OVIS-4.x
 make
 make install

== Basic Configuration ==
=== Environment ===
* Set up environment.
 TOP=<absolute_path>/Build/OVIS-4.x
 export LD_LIBRARY_PATH=$TOP/lib/:$TOP/lib:$LD_LIBRARY_PATH
 export LDMSD_PLUGIN_LIBPATH=$TOP/lib/ovis-ldms/
 export ZAP_LIBPATH=$TOP/lib/ovis-lib/
 export PATH=$TOP/sbin:$TOP/bin:$PATH
 export PYTHONPATH=$TOP/lib/python2.7/site-packages/
=== Transport Architecture ===
=== Samplers ===
* Make a configuration file (called meminfo.conf) to load the meminfo sampler with the following contents:
 load name=meminfo
 config name=meminfo producer=${HOSTNAME} instance=${HOSTNAME}/meminfo component_id=${COMPONENT_ID} schema=meminfo job_set=${HOSTNAME}/jobinfo
 start name=meminfo interval=${SAMPLE_INTERVAL} offset=${SAMPLE_OFFSET}
=== Stores ===
== Basic Running LDMS ==
=== Environment Variables ===
=== Starting LDMS Daemons ===
=== Querying LDMS Daemons ===
=== Examining LDMS Stores ===