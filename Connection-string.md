|Parameter name|Description|Value if omitted|
|---|---|---|
|Database|Initial database for connection|`default`|
|Username|Authentication username|`default`|
|Password|Authentication password||
|Host|ClickHouse server address|`localhost`|
|Port|ClickHouse server port|`8123`|
|Driver|**Deprecated** - select driver for use. Values: Binary, JSON, TSV|`Binary`|
|Compression|Enables GZip compression of data|`true` from version 2.0, `false` earlier|
|UseSession|Enables use of server sessions|`false`|
|SessionId|Explicitly set session ID (string)|random GUID|
|Timeout|Sets HTTP timeout duration|`120`|
|Protocol|Sets protocol used (HTTP or HTTPS)|`http`|

Example:
`Host=clickhouse;Port=8123;Username=default;password=;Database=default`

### Note: sessions

`UseSession` flag enables persistence of server session, allowing use of `SET` statements and temp tables. Session will be reset after 60 seconds of inactivity (default timeout). Session lifetime can be extended by setting session settings via ClickHouse statements

`ClickHouseConnection` class normally allows for parallel operation (multiple threads can run queries concurrently). However, enabling `UseSession` flag will limit that to one active query per connection at any moment of time (serverside limitation)

### Note: drivers

Although TSV and JSON drivers are supported, it is strongly recommended to use Binary driver for best experience. TSV and Json drivers may be deprecated in future