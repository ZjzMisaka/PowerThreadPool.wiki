## Unit Testing

PowerThreadPool has been [meticulously tested](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), the basic requirements are as follows:

- ~100% test coverage  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
    [![Codecov](https://codecov.io/gh/ZjzMisaka/PowerThreadPool/graphs/tree.svg?token=9BXRESUAVX)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Extensive use of Assert  

to ensure robustness and reliability in various scenarios.

## Benchmark

> self-hosted runner (i5-14600KF)

### BenchmarkSyncWork
Run 1,000 tasks, each task performs 100,000 square root calculations  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-SOTFRD : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error    | StdDev   | Ratio | Allocated | Alloc Ratio |
|--------------------- |---------:|---------:|---------:|------:|----------:|------------:|
| TestDotnetThreadPool | 12.95 ms | 0.126 ms | 0.118 ms |  1.00 |  32.13 KB |        1.00 |
| TestSmartThreadPool  | 12.87 ms | 0.025 ms | 0.021 ms |  0.99 | 555.02 KB |       17.27 |
| TestPowerThreadPool  | 12.84 ms | 0.038 ms | 0.034 ms |  0.99 | 487.08 KB |       15.16 |

### BenchmarkSyncShortWork
Run 1,000,000 tasks, each task performs 10 square root calculations  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-SOTFRD : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                 | Mean       | Error    | StdDev   | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|--------------------------------------- |-----------:|---------:|---------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestDotnetThreadPool                   |   160.8 ms |  2.90 ms |  2.57 ms |  1.00 |    0.02 |  2000.0000 | 1000.0000 |  30.52 MB |        1.00 |
| TestSmartThreadPool                    | 2,171.4 ms | 23.77 ms | 19.85 ms | 13.51 |    0.24 | 44000.0000 |         - | 534.25 MB |       17.51 |
| TestPowerThreadPool                    |   361.2 ms |  2.19 ms |  2.05 ms |  2.25 |    0.04 | 31000.0000 | 1000.0000 | 373.84 MB |       12.25 |
| TestPowerThreadPoolDisableWorkTracking |   295.7 ms |  1.90 ms |  1.68 ms |  1.84 |    0.03 | 27000.0000 | 1000.0000 | 328.07 MB |       10.75 |


### BenchmarkAsyncWork
Run 50 tasks, each task contains 3 `await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-SOTFRD : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                       | Mean     | Error    | StdDev   | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------------------------- |---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestTask                     | 43.88 ms | 0.836 ms | 0.821 ms |  1.00 |    0.03 |  37.71 KB |        1.00 |
| TestPowerThreadPool          | 43.39 ms | 0.829 ms | 0.851 ms |  0.99 |    0.03 | 117.16 KB |        3.11 |
| TestPowerThreadPoolWaitAsync | 44.04 ms | 0.561 ms | 0.525 ms |  1.00 |    0.02 | 118.58 KB |        3.14 |


### BenchmarkAsyncShortWork
Run 100,000 tasks, each task contains 10 `await Task.Yield();`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-FJAJRE : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                          | Mean      | Error    | StdDev   | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|------------------------------------------------ |----------:|---------:|---------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestTask                                        | 193.80 ms | 3.009 ms | 2.349 ms |  1.00 |    0.02 |  1000.0000 |         - |  24.41 MB |        1.00 |
| TestPowerThreadPool                             |  44.23 ms | 0.578 ms | 0.512 ms |  0.23 |    0.00 | 15000.0000 | 1000.0000 | 183.11 MB |        7.50 |
| TestPowerThreadPoolWaitAsync                    |  44.90 ms | 0.832 ms | 0.779 ms |  0.23 |    0.00 | 15000.0000 | 1000.0000 | 183.11 MB |        7.50 |
| TestPowerThreadPoolWaitAsyncDisableWorkTracking |  41.93 ms | 0.791 ms | 0.740 ms |  0.22 |    0.00 | 15000.0000 | 1000.0000 | 178.53 MB |        7.31 |

### BenchmarkTotalExecutionTimeOfAllPriorityWork
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of these 600 tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-SOTFRD : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 204.7 ms | 4.07 ms | 5.57 ms |  1.01 |    0.03 |   1.53 MB |        0.85 |
| TestPriorityPropagatedViaPerPriorityLane  | 206.4 ms | 4.05 ms | 4.33 ms |  1.01 |    0.03 |   1.67 MB |        0.93 |
| TestPriorityPropagatedViaSyncContext      | 211.1 ms | 4.17 ms | 7.52 ms |  1.04 |    0.04 |   1.86 MB |        1.04 |
| TestPowerThreadPool                       | 203.8 ms | 3.73 ms | 4.29 ms |  1.00 |    0.03 |   1.79 MB |        1.00 |

### BenchmarkTotalExecutionTimeOfHighPriorityWork
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of the 200 high priority tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-SOTFRD : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev   | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 202.9 ms |  3.18 ms |  3.12 ms | 202.7 ms |  1.94 |    0.07 |   1.55 MB |        1.24 |
| TestPriorityPropagatedViaPerPriorityLane  | 141.3 ms | 15.00 ms | 44.22 ms | 134.8 ms |  1.35 |    0.42 |   1.55 MB |        1.23 |
| TestPriorityPropagatedViaSyncContext      | 168.1 ms | 14.44 ms | 42.59 ms | 197.9 ms |  1.61 |    0.41 |   1.84 MB |        1.47 |
| TestPowerThreadPool                       | 104.7 ms |  2.09 ms |  3.76 ms | 104.6 ms |  1.00 |    0.05 |   1.25 MB |        1.00 |