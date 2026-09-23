## Unit Testing

PowerThreadPool has been [meticulously tested](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool), achieving 

- 100% test coverage  
    [![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
    [![Codecov](https://codecov.io/gh/ZjzMisaka/PowerThreadPool/graphs/tree.svg?token=9BXRESUAVX)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)  
- Extensive use of Assert  

to ensure robustness and reliability in various scenarios.

## [Benchmark](https://github.com/ZjzMisaka/PowerThreadPool/actions/runs/35727057498)

> self-hosted runner (i5-14600KF)

### BenchmarkSyncWork
Run 1,000 tasks, each task performs 100,000 square root calculations  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method               | Mean     | Error    | StdDev   | Ratio | RatioSD | Allocated | Alloc Ratio |
|--------------------- |---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestDotnetThreadPool | 13.11 ms | 0.222 ms | 0.228 ms |  1.00 |    0.02 |  32.13 KB |        1.00 |
| TestSmartThreadPool  | 12.82 ms | 0.035 ms | 0.027 ms |  0.98 |    0.02 | 555.02 KB |       17.27 |
| TestPowerThreadPool  | 12.91 ms | 0.067 ms | 0.060 ms |  0.98 |    0.02 | 487.36 KB |       15.17 |

### BenchmarkSyncShortWork
Run 1,000,000 tasks, each task performs 10 square root calculations  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                 | Mean       | Error   | StdDev  | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|--------------------------------------- |-----------:|--------:|--------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestDotnetThreadPool                   |   167.8 ms | 3.29 ms | 4.62 ms |  1.00 |    0.04 |  2000.0000 | 1000.0000 |  30.52 MB |        1.00 |
| TestSmartThreadPool                    | 2,193.3 ms | 7.34 ms | 6.51 ms | 13.08 |    0.40 | 44000.0000 |         - | 534.15 MB |       17.50 |
| TestPowerThreadPool                    |   361.3 ms | 2.28 ms | 2.13 ms |  2.15 |    0.07 | 31000.0000 | 1000.0000 | 373.84 MB |       12.25 |
| TestPowerThreadPoolDisableWorkTracking |   298.5 ms | 2.43 ms | 2.28 ms |  1.78 |    0.06 | 27000.0000 | 1000.0000 | 328.07 MB |       10.75 |


### BenchmarkAsyncWork
Run 50 tasks, each task contains 3 `await Task.Delay(10);`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                       | Mean     | Error    | StdDev   | Ratio | RatioSD | Allocated | Alloc Ratio |
|----------------------------- |---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestTask                     | 43.90 ms | 0.753 ms | 0.667 ms |  1.00 |    0.02 |  38.32 KB |        1.00 |
| TestPowerThreadPool          | 44.01 ms | 0.851 ms | 0.836 ms |  1.00 |    0.02 | 113.23 KB |        2.95 |
| TestPowerThreadPoolWaitAsync | 43.79 ms | 0.602 ms | 0.563 ms |  1.00 |    0.02 |  114.7 KB |        2.99 |


### BenchmarkAsyncShortWork
Run 100,000 tasks, each task contains 10 `await Task.Yield();`  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                          | Mean     | Error   | StdDev  | Ratio | RatioSD | Gen0       | Gen1      | Allocated | Alloc Ratio |
|------------------------------------------------ |---------:|--------:|--------:|------:|--------:|-----------:|----------:|----------:|------------:|
| TestTask                                        | 197.9 ms | 2.28 ms | 2.13 ms |  1.00 |    0.01 |  1000.0000 |         - |  24.41 MB |        1.00 |
| TestPowerThreadPool                             | 113.4 ms | 2.22 ms | 3.71 ms |  0.57 |    0.02 | 15000.0000 | 1000.0000 | 183.11 MB |        7.50 |
| TestPowerThreadPoolWaitAsync                    | 123.7 ms | 2.44 ms | 2.81 ms |  0.62 |    0.02 | 15000.0000 | 1000.0000 | 183.11 MB |        7.50 |
| TestPowerThreadPoolWaitAsyncDisableWorkTracking | 114.1 ms | 2.15 ms | 2.01 ms |  0.58 |    0.01 | 15000.0000 | 1000.0000 | 178.54 MB |        7.31 |

### BenchmarkTotalExecutionTimeOfAllPriorityWork
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of these 600 tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|---------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 206.0 ms | 3.99 ms | 5.47 ms | 204.9 ms |  0.99 |    0.05 |   1.71 MB |        0.97 |
| TestPriorityPropagatedViaPerPriorityLane  | 206.2 ms | 3.69 ms | 6.46 ms | 206.0 ms |  0.99 |    0.05 |   1.61 MB |        0.91 |
| TestPriorityPropagatedViaSyncContext      | 207.1 ms | 3.92 ms | 4.36 ms | 207.8 ms |  0.99 |    0.05 |    1.4 MB |        0.79 |
| TestPowerThreadPool                       | 209.1 ms | 4.15 ms | 9.02 ms | 205.0 ms |  1.00 |    0.06 |   1.77 MB |        1.00 |

### BenchmarkTotalExecutionTimeOfHighPriorityWork
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of the 200 high priority tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26200.9457)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2
  Job-NSHNGA : .NET 8.0.31 (8.0.3126.42015), X64 RyuJIT AVX2

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev   | Median   | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|---------:|---------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 209.8 ms |  3.99 ms |  5.05 ms | 209.6 ms |  2.03 |    0.08 |   1.54 MB |        1.22 |
| TestPriorityPropagatedViaPerPriorityLane  | 142.7 ms | 15.24 ms | 44.94 ms | 130.4 ms |  1.38 |    0.43 |   1.55 MB |        1.24 |
| TestPriorityPropagatedViaSyncContext      | 158.5 ms | 15.88 ms | 46.81 ms | 179.1 ms |  1.53 |    0.45 |   1.51 MB |        1.20 |
| TestPowerThreadPool                       | 103.6 ms |  2.03 ms |  3.16 ms | 103.7 ms |  1.00 |    0.04 |   1.26 MB |        1.00 |