# [PowerThreadPool](https://github.com/ZjzMisaka/PowerThreadPool)
![icon](https://github.com/ZjzMisaka/PowerThreadPool/assets/16731853/ee9956be-53b3-404f-aaf6-88c28bd833b3)

[![.NET Foundation Seed Project](https://img.shields.io/badge/.NET_Foundation-Seed_Project-512bd4?style=flat-square)](https://github.com/dotnet-foundation/projects/blob/main/readme.md#project-levels)

![Nuget](https://img.shields.io/nuget/v/PowerThreadPool?style=flat-square)
![Nuget](https://img.shields.io/nuget/dt/PowerThreadPool?style=flat-square)
![GitHub release (with filter)](https://img.shields.io/github/v/release/ZjzMisaka/PowerThreadPool?style=flat-square)
![GitHub Repo stars](https://img.shields.io/github/stars/ZjzMisaka/PowerThreadPool?style=flat-square)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/ZjzMisaka/PowerThreadPool/test.yml?style=flat-square)
[![Codecov](https://img.shields.io/codecov/c/github/ZjzMisaka/PowerThreadPool?style=flat-square)](https://app.codecov.io/gh/ZjzMisaka/PowerThreadPool)
[![CodeFactor](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool/badge?style=flat-square)](https://www.codefactor.io/repository/github/zjzmisaka/powerthreadpool)

A comprehensive and efficient low-contention thread pool for easily managing both sync and async workloads. It provides granular work control, flexible concurrency, and robust error handling.  

## Status
This project is currently a Seed Project within the .NET Foundation. This means it is an "up and coming" project supported by the foundation to grow its community and ecosystem.

## Pack
```ps1
powershell -File build.ps1 -Version {Version}
```

## Installation
If you want to include PowerThreadPool in your project, you can [install it directly from NuGet](https://www.nuget.org/packages/PowerThreadPool/).  
Support: Net40+ | Net5.0+ | netstandard2.0+  

## Getting started
### Out-of-the-box: Run a simple work
PTP is designed to be out-of-the-box. For simple works, you can get started without any complex configuration.  
```csharp
PowerPool powerPool = new PowerPool();
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
});
// Async
powerPool.QueueWorkItem(async () =>
{
    // Do something
    // await ...;
});
```

### With callback
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* Some options */ });
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
    return result;
}, (res) => 
{
    // Callback of the work
});
// Async
powerPool.QueueWorkItem(async () =>
{
    // Do something
    // await ...;
}, (res) =>
{
    // Callback of the work
});
```

### With option
```csharp
PowerPool powerPool = new PowerPool(new PowerPoolOption() { /* Some options */ });
// Sync
powerPool.QueueWorkItem(() => 
{
    // Do something
    return result;
}, new WorkOption()
{
    // Some options
});
// Async
powerPool.QueueWorkItem(async () =>
{
    // Do something
    // await ...;
}, new WorkOption()
{
    // Some options
});
```

### Reference
``` csharp
// Sync
WorkID QueueWorkItem<T1, ...>(Action<T1, ...> action, T1 param1, ..., *);
WorkID QueueWorkItem(Action action, *);
WorkID QueueWorkItem(Action<object[]> action, object[] param, *);
WorkID QueueWorkItem<T1, ..., TResult>(Func<T1, ..., TResult> function, T1 param1, ..., *);
WorkID QueueWorkItem<TResult>(Func<TResult> function, *);
WorkID QueueWorkItem<TResult>(Func<object[], TResult> function, object[] param, *);
// Async
WorkID QueueWorkItem<T1, ...>(Func<T1, ..., Task> asyncFunc, T1 param1, ..., _, *);
WorkID QueueWorkItem(Func<Task> asyncFunc, _, *);
WorkID QueueWorkItem(Func<object[], Task> asyncFunc, object[] param, _, *);
WorkID QueueWorkItem<T1, ..., TResult>(Func<T1, ..., Task<TResult>> asyncFunc, T1 param1, ..., _, *);
WorkID QueueWorkItem<TResult>(Func<Task<TResult>> asyncFunc, _, *);
WorkID QueueWorkItem<TResult>(Func<object[], Task<TResult>> asyncFunc, object[] param, _, *);
```

#### Asterisk `*`
1. `WorkOption` | `WorkOption<T>`: The work option to customize the behavior of the work. 
2. `Action<ExecuteResult<T>>`: The callback to be invoked when the work is completed. 

#### Ellipses `...`
1. Up to 5 type parameters are supported.

#### Underscore `_`
1. An `out` parameter (`Task` | `Task<ExecuteResult<TResult>>`) that returns a `Task` representing the asynchronous execution of `asyncFunc`.

## More
[Testing And Performance Analysis](Testing-And-Performance-Analysis) | [Feature Comparison](Feature-Comparison)  
**Get involved**: [Join our growing community](https://github.com/ZjzMisaka/PowerThreadPool/discussions/258)  