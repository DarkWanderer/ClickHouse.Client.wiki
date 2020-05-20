ClickHouse.Client provides basic support for Dapper, with following limitations:
* Passing array parameters is not supported due to Dapper [not knowing ClickHouse supports it](https://github.com/StackExchange/Dapper/issues/1463)
* Returning array parameters fails right now, due to unknown issue
* Complex types (Tuple, Nested etc) are not supported in Dapper

See also: [[Parameters]]