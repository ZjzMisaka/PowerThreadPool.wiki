## Unit Testing

PowerThreadPool has been [meticulously tested](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), achieving 

- 100% test coverage  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Extensive use of Assert  

to ensure robustness and reliability in various scenarios.


## Benchmark

### Sync Report
Run 1,000 tasks, each task performs 100,000 square root calculations  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.4946)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 1.379 ms | 0.0226 ms | 0.0211 ms |  1.9531 |       - |  31.45 KB |
| TestSmartThreadPool  | 2.824 ms | 0.0056 ms | 0.0047 ms | 46.8750 | 19.5313 |  601.6 KB |
| TestPowerThreadPool  | 2.811 ms | 0.0047 ms | 0.0040 ms | 35.1563 | 11.7188 | 470.48 KB |


### Async Report
Run 50 tasks, each task contains three `await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.4946)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method                  | Mean      | Error    | StdDev   | Allocated |
|------------------------ |----------:|---------:|---------:|----------:|
| TestTask                |  46.31 ms | 0.187 ms | 0.166 ms |  37.43 KB |
| TestPowerThreadPool     |  46.27 ms | 0.215 ms | 0.190 ms |  280.2 KB |
| TestPowerThreadPoolSync | 325.39 ms | 1.286 ms | 1.203 ms |  57.71 KB |