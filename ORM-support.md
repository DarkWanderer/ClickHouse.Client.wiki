ClickHouse.Client provides basic support for Dapper, with following limitations:
* Passing array parameters is not supported due to Dapper [not knowing ClickHouse supports it](https://github.com/StackExchange/Dapper/issues/1463)
* Returning array parameters fails right now, due to unknown issue
* Complex types (Tuple, Nested etc) are not supported in Dapper

To pass parameters in query, [ClickHouse parameter formatting](https://clickhouse.tech/docs/ru/interfaces/cli/) must be used:
`SELECT * FROM table WHERE a = {param:Array(UInt16)}`
`SELECT * FROM table WHERE val = {tuple_in_tuple:Tuple(UInt8, Tuple(String, UInt8))}`