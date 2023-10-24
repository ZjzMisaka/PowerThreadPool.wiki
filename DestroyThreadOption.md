## Properties
**The amount of time a thread is kept alive after it finishes execution. If a new task is received within this time, the thread is reused; otherwise, it is destroyed.**
```csharp
int KeepAliveTime; // Get, Set
```
**The minimum number of threads that the thread pool should maintain at all times.**
```csharp
int MinThreads; // Get, Set
```