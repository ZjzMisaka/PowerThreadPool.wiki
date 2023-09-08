If WorkOption.Dependents is set, the work will not start until all dependent works have completed execution.  

```csharp
string id0 = powerPool.QueueWorkItem(() =>
{
    //Do something
});
string id1 = powerPool.QueueWorkItem(() =>
{
    //Do something
});

powerPool.QueueWorkItem(() =>
{
    //Do something
},
new WorkOption()
{
    Dependents = new ConcurrentSet<string>() { id0, id1 }
});
```