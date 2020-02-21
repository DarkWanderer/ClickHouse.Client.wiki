1. Create new console application
1. Install ClickHouse.Client package: `dotnet add ClickHouse.Client` or `Install-Package ClickHouse.Client`
1. Paste following code into Program.cs:
```C#
using System;
using System.Threading.Tasks;
using ClickHouse.Client.ADO;
using ClickHouse.Client.Utility;

namespace Clickhouse.Test
{
    class Program
    {
        static async Task Main(string[] args)
        {
            using var connection = new ClickHouseConnection("Host=my.clickhouse");
            // ExecuteScalarAsync is an async extension which creates command and executes it
            var version = await connection.ExecuteScalarAsync("SELECT version()");
            Console.WriteLine(version);
        }
    }
}
```

Example with Dapper:
```C#
using System;
using System.Threading.Tasks;
using ClickHouse.Client.ADO;
using Dapper;

namespace Clickhouse.Test
{
    class Program
    {
        static async Task Main(string[] args)
        {
            using var connection = new ClickHouseConnection("Host=my.clickhouse");

            string sql = "SELECT * FROM system.table_functions";
            var functions = await connection.QueryAsync<string>(sql);

            Console.WriteLine(string.Join('\n', functions));
        }
    }
}
```