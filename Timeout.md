**PowerPoolOption.TimeoutOption**: Represents the maximum amount of time that all works in a thread pool can run collectively before they are terminated. It includes a duration in milliseconds (ms) and a boolean flag for [forcefully stopping the work](Work-Control#force-stop).

**PowerPoolOption.DefaultWorkTimeoutOption**: Represents the default maximum amount of time a work in the pool can run before it is terminated. It includes a duration in milliseconds (ms) and a boolean flag for [forcefully stopping the work](Work-Control#force-stop).

```csharp
PowerPool powerPool = new PowerPool();
powerPool.PowerPoolOption = new PowerPoolOption()
{
    TimeoutOption = new TimeoutOption() { Duration = 10000, ForceStop = false },
    DefaultWorkTimeoutOption = new TimeoutOption() { Duration = 3000, ForceStop = false },
};
```

**WorkOption.TimeoutOption**: Represents the maximum amount of time a specific work can run before it is terminated. It includes a duration in milliseconds (ms) and a boolean flag for [forcefully stopping the work](Work-Control#force-stop).

```csharp
powerPool.QueueWorkItem(() => 
{
    // Do something
}, new WorkOption()
{
    TimeoutOption = new TimeoutOption() { Duration = 2000, ForceStop = true }
});
```

