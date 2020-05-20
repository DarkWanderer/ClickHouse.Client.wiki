To pass parameters in query, [ClickHouse parameter formatting](https://clickhouse.tech/docs/ru/interfaces/cli/) must be used, in following form:
`{<name>:<data type>}`

### Examples

`SELECT * FROM table WHERE a = {param:Array(UInt16)}`

`SELECT * FROM table WHERE val = {tuple_in_tuple:Tuple(UInt8, Tuple(String, UInt8))}`