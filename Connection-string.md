|Parameter name|Description|Value if omitted|
|---|---|---|
|Database|Initial database for connection|`default`|
|Username|Authentication username|`default`|
|Password|Authentication password||
|Host|ClickHouse server address|`localhost`|
|Port|ClickHouse server port|`8123`|
|Driver|select driver for use. Values: Binary, JSON, TSV|`Binary`|
|Compression|Enables or disables compression of data|`false`|
|UseSession|Enables use of server session, allowing to use|`false`|

Example:
`Host=clickhouse;Port=8123;Username=default;password=;Database=default`

### Note on sessions

`ClickHouseConnection` class normally allows for parallel operation (multiple threads can run queries concurrently). However, enabling `UseSession` flag will limit that to one active query per connection at any moment of time (serverside limitation)