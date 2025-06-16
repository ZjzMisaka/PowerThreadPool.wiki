## Unit Testing

PowerThreadPool has been [meticulously tested](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), achieving 

- 100% test coverage  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Extensive use of Assert  

to ensure robustness and reliability in various scenarios.


## Benchmark

### Sync Report
Run 50 tasks, each task contains three `await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.4061)
Unknown processor
.NET SDK 9.0.201
  [Host]     : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2

```
| Method               | Mean     | Error     | StdDev    | Gen0    | Gen1    | Allocated |
|--------------------- |---------:|----------:|----------:|--------:|--------:|----------:|
| TestDotnetThreadPool | 1.375 ms | 0.0269 ms | 0.0251 ms |  1.9531 |       - |  31.45 KB |
| TestSmartThreadPool  | 2.830 ms | 0.0036 ms | 0.0032 ms | 46.8750 | 19.5313 |  601.6 KB |
| TestPowerThreadPool  | 2.842 ms | 0.0061 ms | 0.0057 ms | 39.0625 | 11.7188 | 499.08 KB |

### Async Report
Run 1,000 tasks, each task performs 100,000 square root calculations  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.4349)
Unknown processor
.NET SDK 9.0.201
  [Host]     : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2
  DefaultJob : .NET 8.0.14 (8.0.1425.11118), X64 RyuJIT AVX2

```
| Method               | Mean        | Error     | StdDev    | Gen0   | Gen1   | Gen2   | Allocated |
|--------------------- |------------:|----------:|----------:|-------:|-------:|-------:|----------:|
| TestDotnetThreadPool | 46,726.6 μs | 158.44 μs | 148.21 μs |      - |      - |      - |  31.91 KB |
| TestSmartThreadPool  |    154.5 μs |   3.03 μs |   8.93 μs | 4.8828 | 4.6387 | 3.1738 |  58.65 KB |
| TestPowerThreadPool  | 46,682.6 μs | 179.31 μs | 158.96 μs |      - |      - |      - | 276.99 KB |