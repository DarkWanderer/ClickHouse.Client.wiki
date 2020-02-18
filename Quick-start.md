1. Create new console application
1. Install ClickHouse.Client package: `dotnet add ClickHouse.Client` or `Install-Package ClickHouse.Client`
1. Paste following code into Program.cs:
```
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
            using var connection = new ClickHouseConnection("Host=lenovo.local");
            // ExecuteScalarAsync is an async extension which creates command and executes it
            var version = await connection.ExecuteScalarAsync("SELECT version()");
            Console.WriteLine(version);
        }
    }
}
```