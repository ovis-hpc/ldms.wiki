The easiest way to write a sampler, is to look at an existing one, like meminfo.

### Required Functions ###
Required functions for all samplers are defined in the ldmsd_sampler struct definition, near the bottom of the file. This defines the specific functions to be called at various points. The _get_plugin_ function returns the struct for this plugin.

     static struct ldmsd_sampler meminfo_plugin = {
        .base = {
                .name = SAMP,
                .type = LDMSD_PLUGIN_SAMPLER,
                .term = term,
                .config = config,
                .usage = usage,
        },
        .get_set = get_set,
        .sample = sample,
     };

     struct ldmsd_plugin *get_plugin(ldmsd_msg_log_f pf)
     {
        msglog = pf;
        set = NULL;
        return &meminfo_plugin.base;
     }


About the functions:
* _usage_ - output for the help, which defines the usage.
* _config_ -- called at configuration. 
* _sample_ -- the actual sampling
* _get_set_ -- returns a set. In many cases, a sampler only has a single set, however, this is not a requirement. 
* _term_ -- called when the sampler terminates.
Other:
* _msglog_ -- wrapper call for logging. Log levels are: LDMSD_LDEBUG, LDMSD_LINFO, LDMSD_LWARNING, LDMSD_LERROR, LDMSD_LCRITICAL, LDMSD_LALL.
* _SAMP_ -- #define for the sampler name, for convenience (e.g., "meminfo")


Some details of interest are described in more detail below.

### Config ###
_Config_ is invoked by the config command. Arguments from the config are passed in the _attr_value_list *avl_. They can be extracted by name, as shown below. av_value returns null if there is no attribute with that name:
       
     value = av_value(avl, "num_metrics");
     if (value)
                num_metrics = atoi(value);
     else
                num_metrics = -1;

Certain metrics are common to all samplers, for example _instance_name, producer_name, component_id_. In addition certain items can also be specified to samplers, although they are not metrics, like _schema_. Samplers call various base functions in order to create these metrics or use these values.  _Config_ should call the following function to config the base:
    
    base = base_config(avl, SAMP, SAMP, msglog);

You may want to prevent config from being called multiple times if your code is not prepared to handle the implications of the changes in _config_. For example, if your config creates a metricset, then subsequent calls to _config_ on a running sampler, would have to handle the how these changes impact the current metricset, particularly while sampling is occurring. In many, but not all cases, a sampler has only a single metricset, and thus a call to check for the existence of the set at the beginning of config can guard against this scenario:
    
    if (set) {
                msglog(LDMSD_LERROR, SAMP ": Set already created.\n");
                return EINVAL;
             }

### Creating A MetricSet ###
Generally, a metricset is created by creating the _schema_ and then adding metrics to the _schema_. In many samplers with a well known data source (e.g., _/proc/meminfo_), then, the metricset is created by reading once from the data source to get the names of the metrics and adding them to the _set_.

The process proceeds as follows:

a) Create the _schema_ from the _base_. This will also add the base metrics to the schema:

    schema = base_schema_new(base);
    metric_offset = ldms_schema_metric_count_get(schema);

The last call will tell you how many metrics were added from the _base_. In some cases this may be a useful number to retain, in case you later add values to the metricset based on their position in the _schema_ (we will see this in the sample example below).

b) Open the data source, obtain the metric names, and add them to the _schema_, including their type:
     
    mf = fopen(procfile, "r");
    do {
            s = fgets(lbuf, sizeof(lbuf), mf);
            rc = sscanf(lbuf, "%s %" PRIu64,
                        metric_name, &metric_value);
    
            /* Strip the colon from metric name if present */
            i = strlen(metric_name);
            if (i && metric_name[i-1] == ':')
                    metric_name[i-1] = '\0';

            rc = ldms_schema_metric_add(schema, metric_name, LDMS_V_U64);
            if (rc < 0) {
                    rc = ENOMEM;
                    goto err;
            }
        } while (s);
If _ldms_schema_metric_add_ fails, it will return -1. Otherwise, it will return the positional number of the added metric.

c) Once all the metrics have been added, get the _set_:
 set = base_set_new(base);


### Sample ###

The _sample_ function adds values to the metrics in the set. In addition, some values will been need to be obtained and set for the _base_, for example, the timestamp of the set.

a) We first check to make sure we still have a set:

    if (!set) {
                msglog(LDMSD_LDEBUG, SAMP ": plugin not initialized\n");
                return EINVAL;
              }

b) Next, make the call for the any sample-related activities in the _base_ (e.g., timestamp of the set):

    base_sample_begin(base);

c) In this case, we will add values by position, so use the index taking into account the base metrics, determined back when we created the metricset: 
   
    metric_no = metric_offset;

d) Now process the data source to get the values and set them by position:

    fseek(mf, 0, SEEK_SET);
    do {
            s = fgets(lbuf, sizeof(lbuf), mf);
            rc = sscanf(lbuf, "%s %"PRIu64, metric_name, &v.v_u64);
                
            ldms_metric_set(set, metric_no, &v);
            metric_no++;
        } while (s);

e) Finally, end any transactional information in the base (e.g., the duration of the _sample_):
   
    base_sample_end(base);

### Advanced Topics ###
#### Changing the metrics in a sampler during its lifetime ####
#### Multiple metric sets ####
#### Complex variable types ####
a) vectors
b) vectors of sets
