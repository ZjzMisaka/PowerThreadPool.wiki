If WorkOption.Dependencies is set, the work will not start until all preceding works have completed execution.  

```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption { ShouldStoreResult = true });

WorkID id0 = powerPool.QueueWorkItem(() =>
{
    //Do something
});
WorkID id1 = powerPool.QueueWorkItem(() =>
{
    //Do something
});

powerPool.QueueWorkItem(() =>
{
    //Do something
},
new WorkOption()
{
    Dependencies = new ConcurrentSet<WorkID>() { id0, id1 }
});
```

Using `WorkOption.Dependencies` requires `PowerPoolOption.ShouldStoreResult` to be enabled (`true`); otherwise an `InvalidOperationException` is thrown when the work is queued, because a dependency whose preceding work has already finished can never be resolved without the stored results.  
If a preceding work has already finished with a failed status, the dependent work fails immediately and its result is stored with `WorkStatus.Failed`.  

If a circular dependency is detected when submitting the task, a `CycleDetectedException` will be thrown.  