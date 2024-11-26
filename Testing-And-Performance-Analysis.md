## Unit Testing

PowerThreadPool has been [meticulously tested](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), achieving 

- \> 99.5% test coverage  
- Extensive use of Assert  

to ensure robustness and reliability in various scenarios.


## Benchmark

### Report
```

BenchmarkDotNet v0.14.0, Windows 10 (10.0.19045.3570/22H2/2022Update)
13th Gen Intel Core i5-13400, 1 CPU, 16 logical and 10 physical cores
.NET SDK 9.0.100
  [Host]     : .NET 8.0.11 (8.0.1124.51707), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.11 (8.0.1124.51707), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0     | Gen1    | Allocated  |
|--------------------- |---------:|----------:|----------:|---------:|--------:|-----------:|
| TestDotnetThreadPool | 1.993 ms | 0.0167 ms | 0.0156 ms |        - |       - |   31.44 KB |
| TestSmartThreadPool  | 3.516 ms | 0.0034 ms | 0.0031 ms |  50.7813 | 23.4375 |  554.73 KB |
| TestPowerThreadPool  | 3.672 ms | 0.0120 ms | 0.0112 ms | 117.1875 | 62.5000 | 1199.31 KB |

- The .NET ThreadPool has the fastest mean execution time
- The SmartThreadPool shows comparable performance, though slightly faster than PowerThreadPool.
- The slight trade-off in speed is compensated by the extensive feature set offered by PowerThreadPool, which is outlined in page [Feature Comparison](Feature-Comparison).