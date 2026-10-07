## Properties
**The maximum number of threads that the thread pool can support.**
```csharp
int MaxThreads;
```
**The option for destroying threads in the thread pool.**
```csharp
DestroyThreadOption DestroyThreadOption;
```
**The total maximum amount of time that all works in the thread pool are permitted to run collectively before they are terminated.**
```csharp
TimeoutOption TimeoutOption;
```
**The default maximum amount of time a work in the pool is allowed to run before it is terminated.**
```csharp
TimeoutOption DefaultWorkTimeoutOption;
```
**After setting, it will be triggered regularly when the pool is in the running state.**
```csharp
RunningTimerOption RunningTimerOption;
```
**The default callback function that is called when a work finishes execution.**
```csharp
Action<ExecuteResult<object>> DefaultCallback;
```
**Indicates whether the pool should begin in a suspended state.**
```csharp
bool StartSuspended;
```
**Should store the work result.**
```csharp
bool ShouldStoreResult;
```
**FIFO, LIFO or Deque.**
```csharp
QueueType QueueType;
```
**Determines whether to clear the records of failed work when the pool starts.**
```csharp
bool ClearFailedWorkRecordWhenPoolStart;
```
**A factory function that creates instances of `IStealablePriorityCollection<T>` of type `WorkItemBase`.**
```csharp
Func<IStealablePriorityCollection<WorkItemBase>> CustomQueueFactory;
```
**The type of work ID to be used.**
```csharp
WorkIDType WorkIDType;
```
**Reject policy.**
```csharp
RejectOption RejectOption;
```
**If true, the thread pool will only steal one work at a time.**
```csharp
bool StealOneWorkOnly;
```
**Indicates whether collection of usage metrics is enabled, including counts and durations.**
```csharp
bool EnableStatisticsCollection;
```
**Enable work tracking.**  
If true, Work can be controlled via WorkID.  
```csharp
bool EnableWorkTracking;
```

## Enums
```csharp
enum QueueType { FIFO, LIFO, Deque };
enum WorkIDType { LongIncrement, Guid };
```