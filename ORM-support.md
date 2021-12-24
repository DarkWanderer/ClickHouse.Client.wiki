# Dapper

ClickHouse.Client provides support for Dapper, with an exception for specialized types (Arrays, IPv4, IPv6, Nullable, Tuple, Nested etc) and Date, which are not supported in Dapper itself

* Dapper supports ClickHouse array parameters starting from version 2.0.78
* Dapper cannot correctly return array types right now: [PR#1467](https://github.com/StackExchange/Dapper/pull/1467)

Parameters need to be passed as `Dictionary<string, object>`. Following will work:
```
connection.QueryAsync<string>("select {p1:Int32}", new Dictionary<string, object> { { "p1", 42 } });
```
Following will not:
```
connection.QueryAsync<string>("select {p1:Int32}", new { p1 = 42 });
```

# EntityFramework.Core

`ClickHouse.Client` does not have direct support for `EntityFramework.Core`, but there are [external libraries](https://github.com/denis-ivanov/EntityFrameworkCore.ClickHouse) which provide this functionality