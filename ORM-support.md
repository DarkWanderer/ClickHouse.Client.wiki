ClickHouse.Client provides basic support for Dapper, with following limitations:
* Passing array parameters is not supported due to Dapper [not knowing ClickHouse supports it](https://github.com/StackExchange/Dapper/issues/1463)
* Returning complex types (Arrays, IPv4, IPv6, Nullable, Tuple, Nested etc) and Date are not supported in Dapper itself

See also: [[Parameters]]