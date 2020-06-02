# Dapper

ClickHouse.Client provides basic support for Dapper. Simple parameters and type mapping do work. However, there are also limitations:

* Dapper does not know ClickHouse supports array parameters: [PR#1462](https://github.com/StackExchange/Dapper/pull/1462)
* Dapper cannot correctly return array types right now: [PR#1467](https://github.com/StackExchange/Dapper/pull/1467)
* Complex types (Arrays, IPv4, IPv6, Nullable, Tuple, Nested etc) and Date are not supported in Dapper itself

See also: [[Parameters]]