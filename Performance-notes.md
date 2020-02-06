Clickhouse.Client uses streaming when reading data (without using extra memory), and parallel batch processing when using `BulkCopy`. 

Streaming is able to saturate 1Gbit/s network uncompressed, and uses around 40-50Mbit/s in compressed mode. Note that complex types (Tuple, Array) may reduce read performance due to extra allocations/boxing