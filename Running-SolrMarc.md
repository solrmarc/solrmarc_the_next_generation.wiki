### The Old Config Properties file
The previous versions of SolrMarc would be provided with a configuration properties file, and a file of MARC records as inputs.  The configuration file would: 
 - define specifics of how the MARC records being read should be pre-processed
 - define where locally defined custom methods could be found
 - define what directories should be searched for scripts and translations maps
 - define how to connect to the Solr index
 - define which other property file(s) contain the actual index specifications.  
While it was useful to have all of these definitions in one place, having multiple, slightly different configurations is cumbersome, and requires several near-duplicate configuration files. 

### Command line options 
For the sake of backwards-compatibility, this new version of SolrMarc can read and operate from the the same configuration property files.  However you can also specify each of those settings independently via command line arguments.  

     -reader_opts "file containing MARC Reader options"
     -dir  "directory to look in for scripts, mixins, and translation maps"
     -solrURL "URL of Remote Solr to use"
     -config "index specification file to use"

### Other command line options
    -solrj "directory to look in for jars required for SolrJ" (defaults to lib-solrj)
    -lib_local  "directory to look in for additional jars and libraries" (defaults to lib_local)