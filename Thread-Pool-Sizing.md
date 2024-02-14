Developers can set the maximum number of threads through PowerPoolOption.MaxThreads (the default value is the number of processor cores * 2), at which point the number of threads maintained by the thread pool will stabilize at this count, until the [DestroyThreadOption](DestroyThreadOption) property is set.

In DestroyThreadOption, you can set the minimum number of threads and the time a thread is kept idle. If it still has not been assigned a work after this time, the thread will be released.

```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption()
{
    MaxThreads = 8,
    DestroyThreadOption = new DestroyThreadOption() { MinThreads = 4, KeepAliveTime = 3000 }
});
```

### thread starvation
If there are long-running works (i.e., works where WorkOption.LongRunning is true), the maximum number of threads in the thread pool will be MaxThreads plus the number of long-running works. This design specifically addresses thread starvation by allowing long-running works to operate on additional threads, ensuring that short-term works retain access to the thread pool and can be processed without undue delay.