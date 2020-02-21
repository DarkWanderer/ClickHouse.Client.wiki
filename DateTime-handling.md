`ClickHouse.Client` tries to correctly handle timezones and `DateTime.Kind` property. Specifically, with Binary driver:
* `DateTime` values are returned as UTC. User can then convert them themselves or use `ToLocalTime()` method on `DateTime` instance
* When inserting, `DateTime` values are handled in following way:
  * `UTC` `DateTime`s are inserted 'as is', because ClickHouse stores them in UTC internally
  * `Local` `DateTime`s are converted to UTC
  * `Unspecified` `DateTime` is considered to be in target column's timezone, and hence is converted to UTC according to that timezone
  