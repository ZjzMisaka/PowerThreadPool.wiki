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

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.6899)
Unknown processor
.NET SDK 9.0.304
  [Host]     : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.19 (8.0.1925.36514), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 2.718 ms | 0.0110 ms | 0.0091 ms |       - |       - |  31.46 KB |
| TestSmartThreadPool  | 2.826 ms | 0.0028 ms | 0.0026 ms | 42.9688 | 39.0625 | 554.72 KB |
| TestPowerThreadPool  | 2.793 ms | 0.0064 ms | 0.0060 ms | 31.2500 |  7.8125 | 428.31 KB |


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
| TestTask                |  46.58 ms | 0.246 ms | 0.230 ms |  37.43 KB |
| TestPowerThreadPool     |  46.48 ms | 0.151 ms | 0.126 ms |  263.8 KB |
| TestPowerThreadPoolSync | 325.98 ms | 1.151 ms | 1.077 ms |  57.59 KB |