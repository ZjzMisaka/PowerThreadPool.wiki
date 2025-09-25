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
| TestDotnetThreadPool | 1.350 ms | 0.0234 ms | 0.0219 ms |  1.9531 |       - |  31.46 KB |
| TestSmartThreadPool  | 2.826 ms | 0.0037 ms | 0.0033 ms | 42.9688 | 39.0625 | 554.73 KB |
| TestPowerThreadPool  | 2.793 ms | 0.0068 ms | 0.0064 ms | 31.2500 |  7.8125 | 428.01 KB |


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
| TestTask                |  46.56 ms | 0.199 ms | 0.186 ms |  37.43 KB |
| TestPowerThreadPool     |  46.52 ms | 0.282 ms | 0.264 ms | 263.78 KB |
| TestPowerThreadPoolSync | 326.07 ms | 1.260 ms | 1.178 ms |  57.37 KB |