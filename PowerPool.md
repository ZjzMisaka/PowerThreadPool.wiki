## Properties
**PowerPoolOption**
```csharp
PowerPoolOption PowerPoolOption;
```
**Indicates whether to perform pool idle check**
```csharp
bool EnablePoolIdleCheck;
```
[Get only]  
**Thread pool is running or not**
```csharp
bool PoolRunning;
```
[Get only]  
**Thread pool is stopping (when user call Stop(...)) or not.**  
**When thread pool idled, PoolStopping becomes false.**  
```csharp
bool PoolStopping;
```
[Get only]  
**Idle worker count**
```csharp
int IdleWorkerCount;
```
[Get only]  
**Waiting work count**
```csharp
int WaitingWorkCount;
```
[Get only]  
**ID list of waiting works**
```csharp
IEnumerable<WorkID> WaitingWorkList;
```
[Get only]  
**Failed work count**  
Will be reset to zero when the thread pool starts again
```csharp
int FailedWorkCount;
```
[Get only]  
**ID list of failed works**  
Will be cleared when the thread pool starts again
```csharp
IEnumerable<WorkID> FailedWorkList;
```
[Get only]  
**Running worker count**
```csharp
int RunningWorkerCount;
```
[Get only]  
**Alive worker count**
```csharp
int AliveWorkerCount;
```
[Get only]  
**Long running worker count**
```csharp
int LongRunningWorkerCount;
```
[Get only]  
**The total time spent in the queue (ms).**  
Will be reset when the thread pool starts again.
```csharp
long TotalQueueTime;
```
[Get only]  
**The total time taken for execution (ms).**  
Will be reset when the thread pool starts again.
```csharp
long TotalExecuteTime;
```
[Get only]  
**The average time spent in the queue (ms).**  
Will be reset when the thread pool starts again.
```csharp
long AverageQueueTime;
```
[Get only]  
**The average time taken for execution (ms).**  
Will be reset when the thread pool starts again.
```csharp
long AverageExecuteTime;
```
[Get only]  
**The average elapsed time from start queue to finish (ms).**  
Will be reset when the thread pool starts again.
```csharp
long AverageElapsedTime;
```
[Get only]  
**The total elapsed time from start queue to finish (ms).**  
Will be reset when the thread pool starts again.
```csharp
long TotalElapsedTime;
```
[Get only]  
**Pool runtime duration.**  
Will be reset when the thread pool starts again.  
```csharp
TimeSpan RuntimeDuration;
```
## Events
```csharp
event EventHandler<EventArgs> PoolStarted;
```
```csharp
event EventHandler<PoolIdledEventArgs> PoolIdled;
```
```csharp
event EventHandler<RunningWorkerCountChangedEventArgs> RunningWorkerCountChanged;
```
```csharp
event EventHandler<WorkStartedEventArgs> WorkStarted;
```
```csharp
event EventHandler<WorkEndedEventArgs> WorkEnded;
```
```csharp
event EventHandler<EventArgs>PoolTimedOut;
```
```csharp
event EventHandler<WorkTimedOutEventArgs>WorkTimedOut;
```
```csharp
event EventHandler<WorkStoppedEventArgs> WorkStopped;
```
```csharp
event EventHandler<WorkCanceledEventArgs> WorkCanceled;
```
```csharp
event EventHandler<ErrorOccurredEventArgs> ErrorOccurred;
```
## Methods
**Read the [API Summary](API-Summary) here.**
### QueueWorkItem
```csharp
WorkID QueueWorkItem<T1>(Action<T1> action, T1 param1, Action<ExecuteResult<object>> callBack = null);
WorkID QueueWorkItem<T1>(Action<T1> action, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2>(Action<T1, T2> action, T1 param1, T2 param2, Action<ExecuteResult<object>> callBack = null);
WorkID QueueWorkItem<T1, T2>(Action<T1, T2> action, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3> action, T1 param1, T2 param2, T3 param3, Action<ExecuteResult<object>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3>(Action<T1, T2, T3> action, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4> action, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResult<object>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4>(Action<T1, T2, T3, T4> action, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResult<object>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5>(Action<T1, T2, T3, T4, T5> action, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem(Action action, Action<ExecuteResult<object>> callBack = null);
WorkID QueueWorkItem(Action action, WorkOption option);
WorkID QueueWorkItem(Action<object[]> action, object[] param, Action<ExecuteResult<object>> callBack = null);
WorkID QueueWorkItem(Action<object[]> action, object[] param, WorkOption option);
WorkID QueueWorkItem<T1, TResult>(Func<T1, TResult> function, T1 param1, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, TResult>(Func<T1, TResult> function, T1 param1, WorkOption option);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, TResult> function, T1 param1, T2 param2, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, TResult>(Func<T1, T2, TResult> function, T1 param1, T2 param2, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, TResult> function, T1 param1, T2 param2, T3 param3, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, TResult>(Func<T1, T2, T3, TResult> function, T1 param1, T2 param2, T3 param3, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, TResult>(Func<T1, T2, T3, T4, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, WorkOption option);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<T1, T2, T3, T4, T5, TResult>(Func<T1, T2, T3, T4, T5, TResult> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<TResult> function, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<TResult> function, WorkOption option);
WorkID QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, WorkOption option);
```
### QueueWorkItemAsync
```csharp
WorkID QueueWorkItemAsync(Func<Task> asyncFunc, Action<ExecuteResult<object>> callBack = null);
WorkID QueueWorkItemAsync(Func<Task> asyncFunc, WorkOption option);
WorkID QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, WorkOption<TResult> option);
WorkID QueueWorkItemAsync(Func<Task> asyncFunc, out Task task, Action<ExecuteResult<object>> callBack = null);
WorkID QueueWorkItemAsync(Func<Task> asyncFunc, out Task task, WorkOption option);
WorkID QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, Action<ExecuteResult<TResult>> callBack = null);
WorkID QueueWorkItemAsync<TResult>(Func<Task<TResult>> asyncFunc, out Task<ExecuteResult<TResult>> task, WorkOption<TResult> option);
```
### Control
```csharp
void PauseIfRequested();
void StopIfRequested(Func<bool> beforeStop = null);
bool CheckIfRequestedStop();
void Wait(bool helpWhileWaiting = false);
void Wait(CancellationToken cancellationToken, bool helpWhileWaiting = false);
bool Wait(WorkID id, bool helpWhileWaiting = false);
bool Wait(WorkID id, CancellationToken cancellationToken, bool helpWhileWaiting = false);
List<WorkID> Wait(IEnumerable<WorkID> idList, bool helpWhileWaiting = false);
List<WorkID> Wait(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool helpWhileWaiting = false);
async Task WaitAsync(bool helpWhileWaiting = false);
async Task WaitAsync(CancellationToken cancellationToken, bool helpWhileWaiting = false);
async Task<bool> WaitAsync(WorkID id, bool helpWhileWaiting = false);
async Task<bool> WaitAsync(WorkID id, CancellationToken cancellationToken, bool helpWhileWaiting = false);
async Task<IEnumerable<WorkID>> WaitAsync(IEnumerable<WorkID> idList, bool helpWhileWaiting = false);
async Task<IEnumerable<WorkID>> WaitAsync(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool helpWhileWaiting = false);
ExecuteResult<TResult> Fetch<TResult>(WorkID id, bool removeAfterFetch = false, bool helpWhileWaiting = false);
ExecuteResult<TResult> Fetch<TResult>(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false);
ExecuteResult<object> Fetch(WorkID id, bool removeAfterFetch = false, bool helpWhileWaiting = false);
ExecuteResult<object> Fetch(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<TResult>> Fetch<TResult>(IEnumerable<WorkID> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<TResult>> Fetch<TResult>(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<object>> Fetch(IEnumerable<WorkID> idList, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<object>> Fetch(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false);
List<ExecuteResult<TResult>> Fetch<TResult>(Func<ExecuteResult<TResult>, bool> predicate, bool removeAfterFetch = false, bool helpWhileWaiting = false);
async Task<ExecuteResult<TResult>> FetchAsync<TResult>(WorkID id, bool removeAfterFetch = false);
async Task<ExecuteResult<TResult>> FetchAsync<TResult>(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false);
async Task<ExecuteResult<object>> FetchAsync(WorkID id, bool removeAfterFetch = false);
async Task<ExecuteResult<object>> FetchAsync(WorkID id, CancellationToken cancellationToken, bool removeAfterFetch = false);
async Task<List<ExecuteResult<TResult>>> FetchAsync<TResult>(IEnumerable<WorkID> idList, bool removeAfterFetch = false);
async Task<List<ExecuteResult<TResult>>> FetchAsync<TResult>(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false);
async Task<List<ExecuteResult<object>>> FetchAsync(IEnumerable<WorkID> idList, bool removeAfterFetch = false);
async Task<List<ExecuteResult<object>>> FetchAsync(IEnumerable<WorkID> idList, CancellationToken cancellationToken, bool removeAfterFetch = false);
bool Stop();
bool ForceStop();
bool Stop(WorkID id);
bool ForceStop(WorkID id);
List<WorkID> Stop(IEnumerable<WorkID> idList);
List<WorkID> ForceStop(IEnumerable<WorkID> idList);
void Pause();
bool Pause(WorkID id);
List<WorkID> Pause(IEnumerable<WorkID> idList);
void Resume(bool resumeWorkPausedByID = false);
bool Resume(WorkIDid);
List<WorkID> Resume(IEnumerable<WorkID> idList);
void Cancel();
bool Cancel(WorkIDid);
List<WorkID> Cancel(IEnumerable<WorkID> idList);
```
### Group
```csharp
Group GetGroup(string groupName);
IEnumerable<WorkID> GetGroupMemberList(string groupName);
bool AddWorkToGroup(string groupName, WorkID workID);
bool RemoveWorkFromGroup(string groupName, WorkID workID);
void SetGroupRelation(string parentGroup, string childGroup);
bool RemoveGroupRelation(string parentGroup, string childGroup = null);
void ResetGroupRelation();
```
### Parallel
```csharp
Group For(int start, int end, Action<int> body, int step = 1, string groupName = null);
Group ForAsync(int start, int end, Func<int, Task> body, int step = 1, string groupName = null)
Group For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null);
Group ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, Task> body, int step = 1, string groupName = null)
Group For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null);
Group ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, int, Task> body, int step = 1, string groupName = null)
Group ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null);
Group ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, Task> body, string groupName = null)
Group ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null);
Group ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, int, Task> body, string groupName = null)
Group Watch<TSource>(ConcurrentObservableCollection<TSource> source, Action<TSource> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)
Group WatchAsync<TSource>(ConcurrentObservableCollection<TSource> source, Func<TSource, Task> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)
```
### Other
```csharp
void Start();
void ClearResultStorage();
void ClearResultStorage(WorkID workID);
void ClearResultStorage(IEnumerable<WorkID> workIDList);
void ClearFailedWorkRecord();
void Dispose();
```