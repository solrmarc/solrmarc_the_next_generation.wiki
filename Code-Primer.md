The Top-level classes that run SolrMarc are in the package org.solrmarc.driver
 - Boot.java              The top-level Main routine that dynamically loads the required jars, and then call the main routine specified as the first command line argument
 
 - BootableMain.java      The base class for main routines that can be called by the Boot class.  Does all of the command-line argument processing, and additional dynamic jar loading.

 - ConfigDriver.java
IndexDriver.java

Indexer.java

ThreadedIndexer.java

MarcReaderThread.java
ChunkIndexerWorker.java
IndexerWorker.java

RecordAndDoc.java
