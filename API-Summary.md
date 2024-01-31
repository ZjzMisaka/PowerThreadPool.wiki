|name|summary|result|
|---|---|---|
|QueueWorkItem<...>(...)|Queues a method for execution. The method executes when a thread pool thread becomes available.|work id|
|Wait()|Blocks the calling thread until all of the works terminates.|-|
|Wait(string id)|Blocks the calling thread until the work terminates.|Return false if the work isn't running|
|WaitAsync()|Blocks the calling thread until all of the works terminates.|Task|
|WaitAsync(string id)|Blocks the calling thread until the work terminates.|Return false if the work isn't running|
|Stop(bool forceStop = false)|Stop all works. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|Return false if no thread running|
|StopAsync(bool forceStop = false)|Stop all works. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|(Task) Return false if no thread running|
|Stop(string id, bool forceStop = false)|Stop work by id. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|Return false if the work does not exist or has been done|
|StopAsync(string id, bool forceStop = false)|Stop work by id. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|(Task) Return false if the work does not exist or has been done|
|PauseIfRequested()|Call this function inside the thread logic where you want to pause when user call Pause(...)|-|
|StopIfRequested()|Call this function inside the thread logic where you want to stop when user call Stop(...)|-|
|CheckIfRequestedStop()|Call this function inside the thread logic where you want to check if requested stop (if user call Stop(...))|-|
|Pause()|Pause all threads|-|
|Resume(bool resumeThreadPausedById = false)|Resume all threads|-|
|Pause(string id)|Pause thread by id|If the work id exists|
|Resume(string id)|Resume thread by id|If the work id exists|
|Cancel()|Cancel all works that have not started running|-|
|Cancel(string id)|Cancel the work by id if the work has not started running|is succeed|
|Dispose()|Will try stop, force stop and kill all of the workers. ||