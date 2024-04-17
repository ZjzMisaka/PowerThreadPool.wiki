# PowerThreadPool
![icon](https://github.com/ZjzMisaka/PowerThreadPool/assets/16731853/ee9956be-53b3-404f-aaf6-88c28bd833b3)

![Nuget](https://img.shields.io/nuget/v/PowerThreadPool?style=for-the-badge)
![Nuget](https://img.shields.io/nuget/dt/PowerThreadPool?style=for-the-badge)
![GitHub release (with filter)](https://img.shields.io/github/v/release/ZjzMisaka/PowerThreadPool?style=for-the-badge)
![GitHub Repo stars](https://img.shields.io/github/stars/ZjzMisaka/PowerThreadPool?style=for-the-badge)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/ZjzMisaka/PowerThreadPool/test.yml?style=for-the-badge)
![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool?style=for-the-badge)

An comprehensive and efficient lock-free thread pool with granular work control, flexible concurrency, and robust error handling, alongside an easy-to-use API for diverse task submissions.  

## Download
PowerThreadPool is available as [Nuget Package](https://www.nuget.org/packages/PowerThreadPool/) now.  
Support: Net45+ | Net5.0+ | netstandard2.0+  

## Features
- [Pool Control | Work Control](Work-Control)
    - [Stop](Work-Control#pause-resume-stop)
    - [Pause](Work-Control#pause-resume-stop)
    - [Resume](Work-Control#pause-resume-stop)
    - [Force Stop](Work-Control#force-stop)
    - [Wait](Work-Control#wait)
    - [Cancel](Work-Control#cancel)
- [Work Dependency](Work-Dependency)
- [Thread Pool Sizing](Thread-Pool-Sizing)
    - [Idle Thread Scheduled Destruction](DestroyThreadOption)
    - [Thread Starvation Countermeasures (Long-running Task Support)](Thread-Pool-Sizing#thread-starvation)
- [Work Group](Work-Group)
- [Work Priority | Thread Priority](Priority)
- [Work Timeout | Cumulative Work Timeout](Timeout)
- [Work Callback | Default Callback](Callback)
- [Error Handling](Callback)
- [Events](PowerPool#events)
- [Runtime Status](PowerPool#properties)
- [Load Balancing](https://en.wikipedia.org/wiki/Work_stealing)
- [Lock-Free](https://en.wikipedia.org/wiki/Non-blocking_algorithm)

## Getting started
### Simple example: run a work
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* Some options */ });
powerPool.QueueWorkItem(() => 
{
    // Do something
});
```

### With callback
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* Some options */ });
powerPool.QueueWorkItem(() => 
{
    // Do something
    return result;
}, (res) => 
{
    // Callback of the work
});
```

### With option
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* Some options */ });
powerPool.QueueWorkItem(() => 
{
    // Do something
    return result;
}, new WorkOption()
{
    // Some options
});
```

### Reference
``` csharp
string QueueWorkItem<T1, ...>(Action<T1, ...> action, T1 param1, ..., *);
string QueueWorkItem(Action action, *);
string QueueWorkItem(Action<object[]> action, object[] param, *);
string QueueWorkItem<T1, ..., TResult>(Func<T1, ..., TResult> function, T1 param1, ..., *);
string QueueWorkItem<TResult>(Func<TResult> function, *);
string QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, *);
```
- Asterisk (*) denotes an optional parameter, either a WorkOption or a delegate (Action\<ExecuteResult\<object\>\> or Action\<ExecuteResult\<TResult\>\>), depending on whether the first parameter is an Action or a Func. 
- In places where you see ellipses (...), you can provide up to five generic type parameters. 

## APIs
### [API Summary](API-Summary)  
- #### [PowerPool](PowerPool)  
- #### [ExecuteResult](ExecuteResult)  
- #### [PowerPoolOption](PowerPoolOption)  
- #### [DestroyThreadOption](DestroyThreadOption)  
- #### [WorkOption](WorkOption)  
- #### [TimeoutOption](TimeoutOption)  