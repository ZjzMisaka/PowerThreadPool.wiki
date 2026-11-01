## Properties
**The custom work ID. If set to null, the thread pool generates the work ID according to [PowerPoolOption.WorkIDType](PowerPoolOption) (Long increment by default).**
```csharp
string CustomWorkID;
```
**The group name of the work.**
```csharp
string Group;
```
**The maximum amount of time the work is allowed to run before it is terminated.**
```csharp
TimeoutOption TimeoutOption;
```
**The callback function that is called when the work finishes execution.**
```csharp
Action<ExecuteResult<TResult>> Callback;
```
**The priority level of the work. Works with higher priority (represented by higher numerical values) are executed first.**
```csharp
int WorkPriority;
```
**Specifies the scheduling priority of a System.Threading.Thread.**
```csharp
ThreadPriority ThreadPriority;
```
**Get/Set backgroundness of thread in thread pool.**
```csharp
bool IsBackground;
```
**A set of works that this work depends on. This work will not start until all preceding works have completed execution.**
```csharp
ConcurrentSet<WorkID> Dependencies;
```
**Is [long running work](Thread-Pool-Sizing#thread-starvation).**
```csharp
bool LongRunning;
```
**Retry the work if execute failed.**
```csharp
RetryOption RetryOption;
```
**Should storage the work result.**
```csharp
bool ShouldStoreResult;
```
**Indicates whether the work should be placed in the local worker's queue if possible.**
```csharp
WorkPlacementPolicy WorkPlacementPolicy;
```
**Indicates whether to automatically check for task stop when posting an async continuation.**
```csharp
bool AutoCheckStopOnAsyncTask;
```
**Enable work tracking.**  
If true, Work can be controlled via WorkID.  
```csharp
bool EnableWorkTracking;
```

## Enums
```csharp
enum WorkPlacementPolicy { PreferLocalWorker, PreferIdleThenLocal, PreferIdleThenLeastLoaded };
```