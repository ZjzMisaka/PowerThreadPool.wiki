## Properties
**The maximum amount of time (ms)**
```csharp
int Duration;
```
**If ShouldStop is true, the work will be stopped when the timeout is reached.**  
Default is true.  
```csharp
bool ShouldStop;
```
**If ForceStop is true, Thread.Interrupt() will be called when the timeout is reached.**  
Default is false.  
```csharp
bool ForceStop;
```