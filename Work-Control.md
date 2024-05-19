## Pause Resume Stop
Due to the unpredictable behavior caused by Thread.Abort, Thread.Suspend and Thread.Resume, they have been deprecated in newer versions of .NET, therefore the PowerThreadPool library also does not use these API to control a thread.  
PowerThreadPool encapsulates operations of `CancellationTokenSource` and `ManualResetEvent`, implementing cooperative thread pool and work control.  
`PauseIfRequested()`, `StopIfRequested()`, or `CheckIfRequestedStop()` can be inserted into work logic (for example, in loops or at nodes of time-consuming logic) to manage execution flow. When Pause, Resume, or Stop functions are called, the logic will pause, restart, or stop at the desired position. Specifying the work ID as the argument for these functions ensures that other works are not affected.   
- **PauseIfRequested()**: Call this function inside the work logic where you want to pause when user call Pause(...)
- **StopIfRequested()**: Call this function inside the work logic where you want to stop when user call Stop(...)  
To exit the logic, the function will throw a `PowerThreadPool.Exceptions.WorkStopException`. Do not catch it.  
If you do not want to exit the logic in this way (for example, if you have some unmanaged resources that need to be released before exiting), it is recommended to use CheckIfRequestedStop.
- **CheckIfRequestedStop()**: Call this function inside the work logic where you want to check if requested stop (if user call Stop(...))  
When returning true, you can perform some pre operations (such as releasing unmanaged resources) and then safely exit the logic. You can even choose to ignore the stop request depending on the situation.  
Stopping the work in this manner will not trigger the `WorkStopped` event, but will instead be regarded as the work having been completed normally.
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
When the Stop function accepts a boolean argument (i.e., forceStop) as true, it can stop the thread even if `StopIfRequested()` is not inserted into the work logic, because the `Thread.Interrupt()` will be called. The thread pool will immediately terminate the thread after catching a ThreadInterruptedException.  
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
The calling thread can be blocked until all of the works terminate.  
The work ID can be used as the argument for the Wait, ensuring that other works are not affected.  
Its asynchronous version is `WaitAsync`.  
```csharp
powerPool.Wait();
powerPool.Wait(workID);
powerPool.Wait(workIDList);
```

## Fetch
After calling, the [execution result](ExecuteResult) will be returned after the work is completed.  
WorkID or workIDList parameter is necessary.  
Using `Fetch` cannot retrieve the results of works that have already completed because, to prevent memory overflow, the thread pool does not save the results of work execution by default, unless the `WorkOption.StorageResult` setting is set to true.  
When `WorkOption.StorageResult` is set to true, the thread pool will save the results of work execution. Depending on the setting of `PowerPoolOption.ClearResultStorageWhenPoolStart`, it can determine the method of clearing the saved results. Thus, the results of works that have already completed can be retrieved by calling `Fetch`.  
Its asynchronous version is `FetchAsync`.  
```csharp
powerPool.Fetch(workID);
powerPool.Fetch(workIDList);
```

## Cancel
The Cancel function can be used to cancel a work which hasn't been started.  
The work ID can be used as the argument for the Cancel, ensuring that other works are not affected.  
```csharp
powerPool.Cancel();
powerPool.Cancel(workID);
powerPool.Cancel(workIDList);
```