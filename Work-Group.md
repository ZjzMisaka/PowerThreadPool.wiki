A Group can be set for a work using [`WorkOption.Group`](WorkOption).  
```csharp
powerPool.QueueWorkItem(() =>
{
    // Do something
}, new WorkOption()
{
    Group = "GroupName"
});
```
This way, the execution of works can be controlled in batches through the already set group.  
```csharp
powerPool.GetGroup("GroupName").Wait();
powerPool.Wait(powerPool.GetGroupMemberSet("GroupName"));
```
### Group Object
`PowerPool.GetGroup(string groupName)` will return a group object, which have funcions for control the works belonging to the group.  
### Properties
[Get only]  
**Group name**
```csharp
string Name;
```
[Get only]  
**Gets the set of work IDs that are current members of the group identified by this instance.**
```csharp
ConcurrentSet<WorkID> MemberSet;
```
[Get only]  
**Gets the total number of members.**
```csharp
int MemberCount;
```
### Group Control
The group object has the following functions for group control, similar to the [pool and work control](Work-Control).  
|name|summary|result|
|---|---|---|
|Add(WorkID workID)|Add work to group.|Returns false if the work does not exist. <br />Modifies WorkOption.Group.|
|Remove(WorkID workID)|Remove work from group.|Returns false if work does not exist, or if the work does not belong to the group|
|Wait(bool helpWhileWaiting = false)|Wait until all the work belonging to the group is done.||
|Wait(CancellationToken cancellationToken, bool helpWhileWaiting = false)|Wait until all the work belonging to the group is done.||
|WaitAsync(bool helpWhileWaiting = false)|Wait until all the work belonging to the group is done.||
|WaitAsync(CancellationToken cancellationToken, bool helpWhileWaiting = false)|Wait until all the work belonging to the group is done.||
|Fetch<TResult>(bool removeAfterFetch = false, bool helpWhileWaiting = false)|Fetch the work result.|Return a list of work result|
|Fetch<TResult>(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|Fetch the work result.|Return a list of work result|
|Fetch(bool removeAfterFetch = false, bool helpWhileWaiting = false)|Fetch the work result.|Return a list of work result|
|Fetch(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|Fetch the work result.|Return a list of work result|
|Fetch<TResult>(Func<ExecuteResult<TResult>, bool> predicate, bool removeAfterFetch = false, bool helpWhileWaiting = false)|Fetch the work result.|Return a list of work result|
|FetchAsync<TResult>(bool removeAfterFetch = false, bool helpWhileWaiting = false)|Fetch the work result.|Return a list of work result|
|FetchAsync<TResult>(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|Fetch the work result.|Return a list of work result|
|FetchAsync(bool removeAfterFetch = false, bool helpWhileWaiting = false)|Fetch the work result.|Return a list of work result|
|FetchAsync(CancellationToken cancellationToken, bool removeAfterFetch = false, bool helpWhileWaiting = false)|Fetch the work result.|Return a list of work result|
|Stop()|Stop all the work belonging to the group.|Return false if no thread running|
|ForceStop()|Force stop all the work belonging to the group.|Return false if no thread running|
|Pause()|Pause all the work belonging to the group.|Return a list of IDs for work that doesn't exist|
|Resume()|Resume all the work belonging to the group.|Return a list of IDs for work that doesn't exist|
|Cancel()|Cancel all the work belonging to the group.|Return a list of IDs for work that doesn't exist|