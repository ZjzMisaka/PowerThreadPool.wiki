## Unit Testing

PowerThreadPool has been [meticulously tested](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), achieving 

- 100% test coverage  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
    [![Codecov](https://codecov.io/gh/ZjzMisaka/PowerThreadPool/graphs/tree.svg?token=9BXRESUAVX)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Extensive use of Assert  

to ensure robustness and reliability in various scenarios.


## Benchmark

### BenchmarkSyncWork
Run 1,000 tasks, each task performs 100,000 square root calculations  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|--------------------- |---------:|--------:|--------:|------:|----------:|------------:|
| TestDotnetThreadPool | 133.3 ms | 0.61 ms | 0.57 ms |  1.00 |  32.16 KB |        1.00 |
| TestSmartThreadPool  | 133.8 ms | 0.40 ms | 0.34 ms |  1.00 | 555.17 KB |       17.26 |
| TestPowerThreadPool  | 134.1 ms | 0.68 ms | 0.63 ms |  1.01 | 819.65 KB |       25.49 |

### BenchmarkSyncShortWork
Run 1,000,000 tasks, each task performs 10 square root calculations  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean        | Error     | StdDev     | Median     | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|--------------------- |------------:|----------:|-----------:|-----------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestDotnetThreadPool |    98.95 ms |  1.963 ms |   4.268 ms |   100.4 ms |  1.00 |    0.06 |  1000.0000 |         - |  30.52 MB |        1.00 |
| TestSmartThreadPool  | 1,289.04 ms | 42.017 ms | 123.228 ms | 1,289.0 ms | 13.05 |    1.38 | 33000.0000 | 8000.0000 | 541.14 MB |       17.73 |
| TestPowerThreadPool  |   685.10 ms | 13.663 ms |  22.449 ms |   672.8 ms |  6.94 |    0.39 | 41000.0000 |         - | 661.65 MB |       21.68 |


### BenchmarkAsyncWork
Run 50 tasks, each task contains 3 `await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method              | Mean     | Error    | StdDev   | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|-------------------- |---------:|---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestTask            | 42.32 ms | 2.291 ms | 6.755 ms | 44.25 ms |  1.03 |    0.23 |  38.04 KB |        1.00 |
| TestPowerThreadPool | 41.51 ms | 1.781 ms | 5.166 ms | 42.64 ms |  1.01 |    0.20 | 170.35 KB |        4.48 |


### BenchmarkAsyncShortWork
Run 10,000 tasks, each task contains 1 `await Task.Yield();`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method              | Mean      | Error     | StdDev    | Median    | Ratio | RatioSD | Gen0      | Allocated | Alloc Ratio |
|-------------------- |----------:|----------:|----------:|----------:|------:|--------:|----------:|----------:|------------:|
| TestTask            |  3.255 ms | 0.0142 ms | 0.0119 ms |  3.257 ms |  1.00 |    0.00 |         - |   2.44 MB |        1.00 |
| TestPowerThreadPool | 14.788 ms | 2.1516 ms | 6.3439 ms | 11.714 ms |  4.54 |    1.94 | 1000.0000 |  15.98 MB |        6.54 |

### BenchmarkTotalExecutionTimeOfAllPriorityWork
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of these 600 tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 992.7 ms | 3.12 ms | 2.92 ms |  1.00 |   1.58 MB |        0.73 |
| TestPriorityPropagatedViaPerPriorityLane  | 994.1 ms | 3.22 ms | 3.01 ms |  1.00 |   1.74 MB |        0.80 |
| TestPriorityPropagatedViaSyncContext      | 992.9 ms | 4.73 ms | 4.42 ms |  1.00 |   1.59 MB |        0.73 |
| TestPowerThreadPool                       | 990.6 ms | 3.12 ms | 2.60 ms |  1.00 |   2.17 MB |        1.00 |

### BenchmarkTotalExecutionTimeOfHighPriorityWork
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of the 200 high priority tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2
  Job-ZSQMXP : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev    | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|----------:|---------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 972.5 ms | 19.36 ms |  40.41 ms | 988.0 ms |  3.12 |    0.13 |   1.66 MB |        1.43 |
| TestPriorityPropagatedViaPerPriorityLane  | 694.3 ms | 47.86 ms | 141.11 ms | 681.2 ms |  2.22 |    0.45 |   1.56 MB |        1.34 |
| TestPriorityPropagatedViaSyncContext      | 717.1 ms | 44.23 ms | 130.41 ms | 697.3 ms |  2.30 |    0.42 |   1.35 MB |        1.16 |
| TestPowerThreadPool                       | 312.2 ms |  4.04 ms |   3.16 ms | 312.8 ms |  1.00 |    0.01 |   1.16 MB |        1.00 |
