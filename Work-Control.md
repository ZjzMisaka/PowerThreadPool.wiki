## Pause Resume Stop
Due to the unpredictable behavior caused by Thread.Abort, Thread.Suspend and Thread.Resume, they have been deprecated in newer versions of .NET, therefore the PowerThreadPool library also does not use these API to control a thread.  
Developers can insert PauseIfRequested(), StopIfRequested() or CheckIfRequestedStop() in their work logic (for example, in loops or at nodes of time-consuming logic). When developer calls the Pause, Resume, or Stop functions, the logic will pause, restart, or stop at the position expected by the developer. Developers can use the work ID as the argument for the Pause, Resume, or Stop functions, and in this case, other works will not be affected.  
The threads stopped in this way will be preserved and reused in the future.  

```csharp
string workID = powerPool.QueueWorkItem(() =>
{
    while (true)
    {
        powerPool.PauseIfRequested();
        powerPool.StopIfRequested();
        // Do something
    }
});
```
```csharp
string workID = powerPool.QueueWorkItem(() =>
{
    while (true)
    {
        if (powerPool.CheckIfRequestedStop())
        {
            // Do something before return
            return;
        }
        // Do something
    }
});
```
```csharp
powerPool.Pause();
powerPool.Pause(workID);
powerPool.Pause(workIDList);
powerPool.Resume();
powerPool.Resume(workID);
powerPool.Resume(workIDList);
powerPool.Stop();
powerPool.Stop(workID);
powerPool.Stop(workIDList);
```

### Force Stop
When the Stop function accepts a boolean argument (i.e., forceStop) as true, it can stop the thread even if StopIfRequested() is not inserted into the work logic, because the Thread.Interrupt() and Thread.Join() will be called. The thread pool will immediately terminate the thread after catching a ThreadInterruptedException.  
Although this approach is safer than Thread.Abort, from the perspective of the business logic of the work logic, it can still potentially lead to unpredictable results and cannot guarantee the time consumption of exiting the thread.  
The threads stopped in this way will be destroyed and not preserved.  

```csharp
string workID = powerPool.QueueWorkItem(() =>
{
    while (true)
    {
        // Do something
    }
});
```
```csharp
powerPool.Stop(true);
powerPool.Stop(workID, true);
powerPool.Stop(workIDList, true);
```

## Wait
Developers can block the calling thread until all of the works terminates.
Developers can use the work ID as the argument for the Wait, other works will not be affected.  
```csharp
powerPool.Wait();
powerPool.Wait(workID);
powerPool.Wait(workIDList);
```


## Cancel
Developers can use Cancel function to cancel a work which hasn't been started. 
Developers can use the work ID as the argument for the Cancel, other works will not be affected.  
```csharp
powerPool.Cancel();
powerPool.Cancel(workID);
powerPool.Cancel(workIDList);
```