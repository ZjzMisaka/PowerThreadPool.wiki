PowerThreadPool natively supports both synchronous and asynchronous tasks, enabling seamless mixing of sync and async tasks. It provides consistent lifecycle control and result retrieval mechanisms for both synchronous and asynchronous tasks.

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Sync-Async-PlantUML" title="Sync Async PlantUML">
<img alt="image" src="https://github.com/user-attachments/assets/37266939-7d9b-4378-8331-c34763ea18a6" />
</a>

### Synchronous Tasks
PowerThreadPool allows various ways to submit synchronous tasks using the [QueueWorkItem function](PowerPool#queueworkitem-sync-work), including parameterless/parameterized Action, Func, and supports generic parameters and return values.  
```csharp
powerPool.QueueWorkItem(() =>
{
    Thread.Sleep(1000);
});
```

### Asynchronous Tasks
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

PowerThreadPool integrates asynchronous tasks into the unified management system of the thread pool, including scheduling, waiting, grouping, result collection, cancellation, pausing, resuming, and exception handling. This greatly simplifies the complexity of multithreading and asynchronous scenarios in .NET, allowing developers to focus on business logic without worrying about async details.  

All features available to synchronous tasks are also fully supported for asynchronous tasks. PowerThreadPool’s unified management of asynchronous tasks does not sacrifice the essential characteristics of asynchrony; instead, it brings their scheduling and lifecycle under unified thread pool management, achieving "unified entry and control." However, under this unified management, the "thread-independence" of async tasks is preserved—they will not be executed synchronously nor forcibly placed into thread pool threads.  

For third-party libraries that do *not* use `ConfigureAwait(false)`: Although we cannot change their code logic, PTP by default will insert interruption checks between continuations, so `Stop(...)` will still be honored when execution reaches an `await`.  
For third-party libraries that *do* use `ConfigureAwait(false)`:
- If you need control: You can use the overload that accepts a `CancellationToken` and pass it through to the third-party library. When you call a pool-wide `Stop`, or call `Stop` with the current Work’s id as a parameter, the notification will be correctly propagated to this `CancellationToken`.  
- If you don’t need control: You can simply leave it as is, because PTP does not directly manage its continuations, and the third-party library itself does not rely on PTP’s advanced features, so it does not need to be managed.  

<a href="https://github.com/ZjzMisaka/PowerThreadPool/wiki/Async-Swimlane-Diagram" title="Async Swimlane Diagram">
<img src="https://github.com/user-attachments/assets/f1ee50e1-555c-49f1-bb82-f57deaaeba13" />
</a>

### Mixed Execution
PowerThreadPool supports mixing synchronous and asynchronous tasks for unified management. For example:  
```csharp
powerPool.QueueWorkItem(() => {/* synchronous task */});
powerPool.QueueWorkItem(async () => {/* asynchronous task */});
```
All tasks can be paused, resumed, canceled, grouped, and have their results collected through a consistent interface.
  