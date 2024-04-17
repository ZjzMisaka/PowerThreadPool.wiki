|name|summary|result|
|---|---|---|
|QueueWorkItem<...>(...)|Queues a method for execution. The method executes when a thread pool thread becomes available.|work id|
|PauseIfRequested()|Call this function inside the thread logic where you want to pause when user call Pause(...)|-|
|StopIfRequested()|Call this function inside the thread logic where you want to stop when user call Stop(...)|-|
|CheckIfRequestedStop()|Call this function inside the thread logic where you want to check if requested stop (if user call Stop(...))|-|
|Wait()|Blocks the calling thread until all of the works terminates.|-|
|Wait(string id)|Blocks the calling thread until the work terminates.|Return false if the work isn't running|
|Wait(IEnumerable<string> idList)|Blocks the calling thread until the work terminates.|Return a list of ID for work that doesn't running|
|WaitAsync()|Blocks the calling thread until all of the works terminates.|Task|
|WaitAsync(string id)|Blocks the calling thread until the work terminates.|(Task) Return false if the work isn't running|
|WaitAsync(IEnumerable<string> idList)|Blocks the calling thread until the work terminates.|(Task) Return a list of ID for work that doesn't running|
|Stop(bool forceStop = false)|Stop all works. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|Return false if no thread running|
|Stop(string id, bool forceStop = false)|Stop work by id. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|Return false if the work does not exist or has been done|
|Stop(IEnumerable<string> idList, bool forceStop = false)|Stop works by id list. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|Return a list of ID for work that either doesn't exist or hasn't been done|
|StopAsync(bool forceStop = false)|Stop all works. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|(Task) Return false if no thread running|
|StopAsync(string id, bool forceStop = false)|Stop work by id. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|(Task) Return false if the work does not exist or has been done|
|StopAsync(IEnumerable<string> idList, bool forceStop = false)|Stop works by id list. If forceStop is true, Thread.Interrupt() and Thread.Join() will be called.|(Task) Return a list of ID for work that either doesn't exist or hasn't been done|
|Pause()|Pause all threads|-|
|Pause(string id)|Pause thread by id|If the work id exists|
|Pause(IEnumerable<string> idList)|Pause threads by id list|Return a list of IDs for work that doesn't exist|
|Resume(bool resumeThreadPausedById = false)|Resume all threads|-|
|Resume(string id)|Resume thread by id|If the work id exists|
|Resume(IEnumerable<string> idList)|Resume threads by id list|Return a list of IDs for work that doesn't exist|
|Cancel()|Cancel all works that have not started running|-|
|Cancel(string id)|Cancel the work by id if the work has not started running|is succeed|
|GetGroupMemberList()|Get all members of a group|Work id list|
|Dispose()|Will try stop, force stop and kill all of the workers.||