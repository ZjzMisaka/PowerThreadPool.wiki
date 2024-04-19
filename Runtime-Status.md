Many fields in the PowerPool class represent the current state of the thread pool, such as the number of active threads.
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
IEnumerable<string> WaitingWorkList;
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
IEnumerable<string> FailedWorkList;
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