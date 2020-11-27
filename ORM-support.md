# Dapper

ClickHouse.Client provides basic support for Dapper. Simple parameters and type mapping do work. However, there are also limitations:

* Dapper supports ClickHouse array parameters starting from version 2.0.78
* Dapper cannot correctly return array types right now: [PR#1467](https://github.com/StackExchange/Dapper/pull/1467)
* Complex types (Arrays, IPv4, IPv6, Nullable, Tuple, Nested etc) and Date are not supported in Dapper itself