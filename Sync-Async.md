PowerThreadPool natively supports both synchronous and asynchronous tasks, enabling seamless mixing of sync and async tasks. It provides consistent lifecycle control and result retrieval mechanisms for both synchronous and asynchronous tasks.  

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Sync-Async-PlantUML" title="Sync Async PlantUML">
<img alt="image" src="https://github.com/user-attachments/assets/37266939-7d9b-4378-8331-c34763ea18a6" />
</a>

## Synchronous
PowerThreadPool allows various ways to submit synchronous tasks using the [QueueWorkItem function](PowerPool#queueworkitem-sync-work), including parameterless/parameterized Action, Func, and supports generic parameters and return values.  
```csharp
powerPool.QueueWorkItem(() =>
{
    Thread.Sleep(1000);
});
```

## Asynchronous
PowerThreadPool natively supports asynchronous tasks of type `Task` or `Task<TResult>`, which can be submitted via the [QueueWorkItem function](PowerPool#queueworkitem-async-work).  
```csharp
powerPool.QueueWorkItem(async () =>
{
    await Task.Delay(1000);
});
```

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/PTP-Managed-Zone" title="PTP Managed Zone">
<img alt="image" src="https://github.com/user-attachments/assets/f4d9cf19-7a38-41bc-85ad-f92438943b41" />
</a>

PowerThreadPool can bring asynchronous tasks under the same unified management system as synchronous tasks, including scheduling, waiting, grouping, result collection, cancellation, pausing, resuming, and exception handling. This greatly simplifies the complexity of multithreading and async scenarios in .NET, allowing developers to focus on business logic without worrying about async details.  

The capabilities of asynchronous tasks remain consistent with those of synchronous tasks. PowerThreadPool’s unified management of asynchronous tasks does not compromise the essential characteristics of asynchrony; instead, it brings their scheduling and lifecycle under unified thread pool management, achieving "unified entry and unified control."  
Under this unified management, async operations still preserve their thread-independent nature: they release the `Worker` while awaiting incomplete operations and are not converted into long-running blocking `Worker` executions.  

### Why This Design

What PTP essentially does is treat async continuations as `Work` units as well, bringing them back under PTP’s scheduling, control, and statistics system. This enables tasks to benefit from features like pause, stop, etc., and ensures `WorkOption` configurations continue to apply to each managed continuation in an async task (e.g., WorkPriority, ThreadPriority, IsBackground, LongRunning, etc.).  

**Example 1. Settings in `WorkOption` (using WorkPriority as an example):**  
With PTP, a task as a whole can be governed by priority and be scheduled correctly.  
If you simply wrap logic with `Task`, you are usually forced to choose between two unsatisfactory strategies:  
- **"Priority only affects the start"**: this is the most common naive wrapper, where priority only determines the start order of async tasks, but does not affect the execution order of their continuations.  
- **"Lower priority tasks cannot run until all higher priority tasks finish"**: during this time, even if higher priority tasks are awaiting I/O and there are free thread slots, lower priority tasks still cannot interleave. This wastes resources and hurts the concurrency benefits of `async`.  

Looking at the benchmarks: I built several simple, common thread pool instances that support priority-based scheduling, and compared them with PTP by feeding in tasks of varying priorities, then observing the total execution time and the total execution time of high-priority tasks.  
It can be seen that the total execution times are equal, but PTP's total execution time for high-priority tasks is only about one-half to one-third of that of the other implementations.  

**BenchmarkTotalExecutionTimeOfAllPriorityWork**  
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of these 600 tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error   | StdDev  | Ratio | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|--------:|--------:|------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 985.9 ms | 0.26 ms | 0.20 ms |  1.00 |   1.56 MB |        0.80 |
| TestPriorityPropagatedViaPerPriorityLane  | 989.4 ms | 0.51 ms | 0.40 ms |  1.00 |   1.69 MB |        0.87 |
| TestPriorityPropagatedViaSyncContext      | 985.5 ms | 1.23 ms | 1.02 ms |  1.00 |    1.6 MB |        0.82 |
| TestPowerThreadPool                       | 986.0 ms | 0.31 ms | 0.26 ms |  1.00 |   1.95 MB |        1.00 |

**BenchmarkTotalExecutionTimeOfHighPriorityWork**  
First enqueue 50 low priority tasks, then use a loop to enqueue 200 low, medium, and high priority tasks, and compute the total completion time of the 200 high priority tasks.  
```

BenchmarkDotNet v0.14.0, Windows 11 (10.0.26100.33296) (Hyper-V)
Unknown processor
.NET SDK 10.0.401
  [Host]     : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI
  Job-CDYJCI : .NET 8.0.30 (8.0.3026.36720), X64 RyuJIT AVX-512F+CD+BW+DQ+VL+VBMI

InvocationCount=1  UnrollFactor=1  

```
| Method                                    | Mean     | Error    | StdDev    | Ratio | RatioSD | Allocated | Alloc Ratio |
|------------------------------------------ |---------:|---------:|----------:|------:|--------:|----------:|------------:|
| TestPriorityNotPropagatedThreadStaticSeed | 972.3 ms | 19.14 ms |  35.48 ms |  2.82 |    0.12 |   1.53 MB |        1.00 |
| TestPriorityPropagatedViaPerPriorityLane  | 673.8 ms | 51.57 ms | 152.06 ms |  1.96 |    0.44 |   1.54 MB |        1.01 |
| TestPriorityPropagatedViaSyncContext      | 682.8 ms | 38.38 ms | 110.75 ms |  1.98 |    0.32 |   1.57 MB |        1.02 |
| TestPowerThreadPool                       | 344.5 ms |  6.66 ms |   8.18 ms |  1.00 |    0.03 |   1.53 MB |        1.00 |


**Example 2. Control primitives:**  
Control APIs like `PauseIfRequestedAsync` and `StopIfRequested`, which require the current `Worker` context, are generally expected to be called from within a PTP worker.  
For example, `PauseIfRequestedAsync` will throw an `InvalidOperationException` if the current `Worker` cannot be obtained.  
```csharp
// Directly get current thread worker since it is guaranteed to exist
// If not, just let Work execute failed
if (!GetCurrentThreadWorker(out worker))
{
    throw new InvalidOperationException("PauseIfRequested must be called on a PowerPool worker thread.");
}
```
By managing continuations, users can call these primitives anywhere inside their async tasks, without having to wonder why calling `PauseIfRequestedAsync` *inside* the function passed to `QueueWorkItem` results in an `InvalidOperationException`.  

**Example 3. Execution time statistics:**  
Once an async task is split into multiple segments that each run on a `Worker`, PTP can accumulate the actual CPU time spent by these segments on the Worker, rather than including the time spent awaiting external I/O.  
This allows both async and sync tasks to use the same `ExecuteResult` / `WorkEndedEventArgs` to inspect execution statistics, while still preserving the async behavior of *not* occupying threads while waiting on I/O.  

### Third party Code

Although third party code does not rely on PTP’s advanced features, the standard in the .NET ecosystem is still to use `CancellationToken` for basic control and management. In other words, passing a `CancellationToken` when calling third party code is both common and often necessary.  

For third party libraries that do *not* use `ConfigureAwait(false)`: Although we cannot change their internal logic, PTP by default inserts interruption checks between continuations, so `Stop(...)` will still be honored when execution reaches an `await`. Of course, you can also use the overload that accepts a `CancellationToken` and pass that token through to the third party library to extend the control scope.  

For third party libraries that *do* use `ConfigureAwait(false)`:
- **If you need control:** You can use the overload that accepts a `CancellationToken` and pass it through to the third party library. When you call a pool wide `Stop`, or call `Stop` with the current Work’s id as a parameter, the notification will be correctly propagated to this `CancellationToken`.  
- **If you don’t need control:** You can simply leave it as is. PTP does not directly manage the continuations of such third party code, and the third party library itself does not depend on PTP’s advanced features, so it does not need to be managed.  

Whether or not the third party library uses `ConfigureAwait(false)` only affects whether continuations *inside that library* go through the PTP context.  
Regardless of what happens inside the third party library, the continuation after the *entry* `await` will flow back to a PTP Worker. Therefore, you can still correctly use PTP features in these post entry continuations.  

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Async-Swimlane-Diagram" title="Async Swimlane Diagram">
<img src="https://github.com/user-attachments/assets/f1ee50e1-555c-49f1-bb82-f57deaaeba13" />
</a>

**Exception:** If *your own* code calls `ConfigureAwait(false)`, then escaping PTP’s control is inevitable. Before explicitly calling it, you should be fully aware of the consequences; the rest of this document follows the same principle.  

## Mixed Execution
PowerThreadPool supports mixing synchronous and asynchronous tasks for unified management. For example:  
```csharp
powerPool.QueueWorkItem(() => {/* synchronous task */});
powerPool.QueueWorkItem(async () => {/* asynchronous task */});
```
All tasks can be paused, resumed, canceled, grouped, and have their results collected through a consistent interface.