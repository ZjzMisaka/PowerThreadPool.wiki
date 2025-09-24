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

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6584)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 1.357 ms | 0.0119 ms | 0.0111 ms |  1.9531 |       - |  31.46 KB |
| TestSmartThreadPool  | 2.821 ms | 0.0045 ms | 0.0042 ms | 46.8750 | 19.5313 |  601.6 KB |
| TestPowerThreadPool  | 2.795 ms | 0.0055 ms | 0.0051 ms | 35.1563 |  7.8125 | 451.46 KB |


### Async Report
Run 50 tasks, each task contains three `await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6584)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method                  | Mean      | Error    | StdDev   | Allocated |
|------------------------ |----------:|---------:|---------:|----------:|
| TestTask                |  46.47 ms | 0.266 ms | 0.235 ms |  37.43 KB |
| TestPowerThreadPool     |  46.42 ms | 0.288 ms | 0.270 ms | 263.94 KB |
| TestPowerThreadPoolSync | 325.16 ms | 1.714 ms | 1.604 ms |  57.41 KB |