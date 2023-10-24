## Properties
**The maximum number of threads that the thread pool can support.**
```csharp
int MaxThreads; // Get, Set
```
**The option for destroying threads in the thread pool.**
```csharp
DestroyThreadOption DestroyThreadOption; // Get, Set
```
**The total maximum amount of time that all works in the thread pool are permitted to run collectively before they are terminated.**
```csharp
TimeoutOption Timeout; // Get, Set
```
**The default maximum amount of time a work in the pool is allowed to run before it is terminated.**
```csharp
TimeoutOption DefaultWorkTimeout; // Get, Set
```
**The default callback function that is called when a work finishes execution.**
```csharp
Action<ExecuteResult<object>> DefaultCallback; // Get, Set
```