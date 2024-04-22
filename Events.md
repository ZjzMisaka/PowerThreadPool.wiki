PowerThreadPool supports many events, making it convenient to manage the entire thread pool or individual works.  
```csharp
event EventHandler<EventArgs> PoolStarted;
```
```csharp
event EventHandler<EventArgs> PoolIdled;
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