If a work throws an exception and fails to execute, the thrown exception will be recorded. This information can be accessed in callbacks or in WorkEnded event.  

**callbacks**
```csharp
powerPool.QueueWorkItem(() =>
{
    throw new Exception("Message");
}, (res) =>
{
    if (res.Status == Status.Failed)
    {
        Console.WriteLine(res.Exception.Message);
    }
});
```
**WorkEnded event**
```csharp
powerPool.WorkEnded += (s, e) =>
{
    if (!e.Succeed)
    {
        Console.WriteLine(e.Exception.Message);
    }
};
```