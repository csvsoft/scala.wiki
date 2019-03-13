## Lambda Data Process Architecture
Lambada architecture is a data-process architecture that is designed to handle massive-quantities of data by taking advantage of both batch-process and real-time process. It tries to balance the throughput, latency and fault-tolerance:
Batch process will provide comprehensive , complete and accurate views of data, while simultaneously real-time process provides the online real time data.

It consists of three layers:
* Batch
* Speed 
* Service -- the place store the data 
  * Druid for both batch and speed
  * NoSQL DB for speed Cassandra,HBase,MongoDB etc.
  * Apache Hive, Impala