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
| TestDotnetThreadPool | 1.342 ms | 0.0086 ms | 0.0076 ms |  1.9531 |       - |  31.46 KB |
| TestSmartThreadPool  | 2.821 ms | 0.0049 ms | 0.0046 ms | 46.8750 | 19.5313 |  601.6 KB |
| TestPowerThreadPool  | 2.816 ms | 0.0042 ms | 0.0039 ms | 35.1563 | 11.7188 | 459.42 KB |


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
| TestTask                |  46.66 ms | 0.169 ms | 0.158 ms |  37.43 KB |
| TestPowerThreadPool     |  46.60 ms | 0.192 ms | 0.179 ms | 264.02 KB |
| TestPowerThreadPoolSync | 326.26 ms | 0.937 ms | 0.831 ms |  57.41 KB |