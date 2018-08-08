# Introduction
This page is intended to help users to configure RocksDB in Pravega. 

In Pravega, RocksDB is used as a cache implementation in the [Segment Store](http://pravega.io/docs/latest/segment-store-service/). The Segment Store cache allows events being written to be immediately available in the cache to serve tail reads. As one can easily infer, allowing RocksDB to use more memory space may provide higher operation performance, but at the cost of consuming more memory resources in Segment Store nodes. For this reason, depending on your platform and workload, it may be necessary to appropriately configuring RocksDB to fit your needs.

We tried to simplify the number of RocksDB parameters to be exposed in [Pravega configuration](https://github.com/pravega/pravega/blob/master/config/config.properties). In any case, we recommend you to get familiar with the [basic concepts of RocksDB memory management](https://github.com/facebook/rocksdb/wiki/Memory-usage-in-RocksDB) in order to take informed decisions on the parameters to change.  

# Empirical Results 



