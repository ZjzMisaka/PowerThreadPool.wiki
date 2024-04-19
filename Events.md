PowerThreadPool supports many events, making it convenient to manage the entire thread pool or individual works.  
```csharp
event PoolStartedEventHandler PoolStarted;
```
```csharp
event PoolIdledEventHandler PoolIdled;
```
```csharp
event WorkStartedEventHandler WorkStarted;
```
```csharp
event WorkEndedEventHandler WorkEnded;
```
```csharp
event PoolTimedOutEventHandler PoolTimedOut;
```
```csharp
event WorkTimedOutEventHandler WorkTimedOut;
```
```csharp
event WorkStoppedEventHandler WorkStopped;
```
```csharp
event WorkCanceledEventHandler WorkCanceled;
```