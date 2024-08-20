## Unit Testing

This thread pool has been meticulously tested, achieving 

- \> 99.5% test coverage  
- Extensive use of Assert  

to ensure robustness and reliability in various scenarios.


## Benchmark

### Report
```

BenchmarkDotNet v0.14.0, Windows 10 (10.0.19044.2364/21H2/November2021Update)
Intel Core i7-8700 CPU 3.20GHz (Coffee Lake), 1 CPU, 12 logical and 6 physical cores
.NET SDK 8.0.100
  [Host]     : .NET 8.0.0 (8.0.23.53103), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.0 (8.0.23.53103), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    |
|--------------------- |---------:|----------:|----------:|
| TestDotnetThreadPool | 4.622 ms | 0.1274 ms | 0.3717 ms |
| TestSmartThreadPool  | 6.329 ms | 0.0747 ms | 0.0662 ms |
| TestPowerThreadPool  | 6.618 ms | 0.0444 ms | 0.0415 ms |

- The .NET ThreadPool has the fastest mean execution time
- The SmartThreadPool shows comparable performance, though slightly faster than PowerThreadPool.
- The slight trade-off in speed is compensated by the extensive feature set offered by PowerThreadPool, which is outlined in page [Feature Comparison](Feature-Comparison).