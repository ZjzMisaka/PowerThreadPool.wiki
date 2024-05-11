A Group can be set for a work using [WorkOption.Group](https://github.com/ZjzMisaka/PowerThreadPool/wiki/WorkOption).  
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
powerPool.Wait(powerPool.GetGroupMemberList("GroupName"));
```