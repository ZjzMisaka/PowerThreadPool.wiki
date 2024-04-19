Developers can set a Group for a work using [WorkOption.Group](https://github.com/ZjzMisaka/PowerThreadPool/wiki/WorkOption).  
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
powerPool.Wait(powerPool.GetGroupMemberList("GroupName"));
```