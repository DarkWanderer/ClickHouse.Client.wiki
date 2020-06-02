Clickhouse.Client uses streaming when reading data (without using extra memory), and parallel batch processing when using `BulkCopy`.

It is strongly recommended to enable compression as uncompressed stream can easily saturate 1Gbit/s network. Starting from version 2.0, compression will be turned on by default.