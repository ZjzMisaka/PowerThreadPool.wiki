Allows for the efficient execution of loops in parallel using multiple threads. This functionality supports indexed loops (`For`), collection-based loops (`ForEach`), and monitoring of the `ConcurrentObservableCollection` (`Watch`).

## For
`For` designed to execute a loop in parallel, iterating over a specified range of indices. It can handle different types of collections and provides flexibility with various overloads.

### Overloads
1. `For(int start, int end, Action<int> body, int step = 1, string groupName = null)`  
    `ForAsync(int start, int end, Func<int, Task> body, int step = 1, string groupName = null)`  
    Executes a loop from `start` to `end` with the specified action to be performed on each index.  
    ```csharp
    // Do something before loop
    powerPool.For(0, 10, (i) => DoSomething(i)).Wait();
    powerPool.ForAsync(0, 10, async (i) => await DoSomething(i)).Wait();
    // Do something after loop
    ```
2. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource> body, int step = 1, string groupName = null)`  
    `ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, Task> body, int step = 1, string groupName = null)`  
    Executes a loop over a collection from `start` to `end`, performing the specified action on each element.
    ```csharp
    // Do something before loop
    powerPool.For(0, 10, list, (item) => DoSomething(item)).Wait();
    powerPool.ForAsync(0, 10, list, async (item) => await DoSomething(item)).Wait();
    // Do something after loop
    ```
3. `For<TSource>(int start, int end, IList<TSource> source, Action<TSource, int> body, int step = 1, string groupName = null)`  
    `ForAsync<TSource>(int start, int end, IList<TSource> source, Func<TSource, int, Task> body, int step = 1, string groupName = null)`  
    Executes a loop over a collection from `start` to `end`, performing the specified action on each element and its index.
    ```csharp
    // Do something before loop
    powerPool.For(0, 10, list, (item, i) => DoSomething(item, i)).Wait();
    powerPool.ForAsync(0, 10, list, async(item, i) => await DoSomething(item, i)).Wait();
    // Do something after loop
    ```

### Parameters
- `start`: The start index of the loop.
- `end`: The end index of the loop.
- `source`: The source collection of elements to be processed in the loop.
- `body`: The action to execute for each loop iteration, receiving an element from the source collection and the iteration index.
- `step` (optional): The step value for each loop iteration. Default is 1.
- `groupName` (optional): The optional name for the group. Default is null.

### Returns
- [Group object](Work-Group#group-control)

## ForEach
`ForEach` is designed to iterate over a collection in parallel, applying a specified action to each element. It is suitable for scenarios where the loop needs to process elements of a collection concurrently.

### Overloads
1. `ForEach<TSource>(IEnumerable<TSource> source, Action<TSource> body, string groupName = null)`  
    `ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, Task> body, string groupName = null)`  
    Executes a loop over a collection, performing the specified action on each element.
    ```csharp
    // Do something before loop
    powerPool.ForEach(list, (item) => DoSomething(item)).Wait();
    powerPool.ForEachAsync(list, async (item) => await DoSomething(item)).Wait();
    // Do something after loop
    ```
2. `ForEach<TSource>(IEnumerable<TSource> source, Action<TSource, int> body, string groupName = null)`  
    `ForEachAsync<TSource>(IEnumerable<TSource> source, Func<TSource, int, Task> body, string groupName = null)`  
    Executes a loop over a collection, performing the specified action on each element and its index.
    ```csharp
    // Do something before loop
    powerPool.ForEach(list, (item, i) => DoSomething(item, i)).Wait();
    powerPool.ForEachAsync(list, async (item, i) => await DoSomething(item, i)).Wait();
    // Do something after loop
    ```

### Parameters
- `source`: The source collection of elements to be processed.
- `body`: The action to execute for each element in the source collection and its index.
- `groupName` (optional): The optional name for the group. Default is null.

### Returns
- [Group object](Work-Group#group-control)

## Watch
`Watch` monitors an observable collection for changes and processes each element using a specified action. This method is particularly useful when you need to handle dynamic collections and perform operations on their elements as changes occur.  
When the collection changes, all elements within the collection will be extracted and passed to the user's action for processing. If the work is canceled, stopped, or an exception occurs, the elements will be added back to the collection.  

### Overloads
1. `Watch<TSource>(ConcurrentObservableCollection<TSource> source, Action<TSource> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)`  
    `WatchAsync<TSource>(ConcurrentObservableCollection<TSource> source, Func<TSource, Task> body, bool addBackWhenWorkCanceled = true, bool addBackWhenWorkStopped = true, bool addBackWhenWorkFailed = true, string groupName = null)`  
    Watches an observable collection for changes and processes each element in the collection using the specified action. 
    ```csharp
    // Do something before watch
    powerPool.Watch(collection, (i) => Dosomething(i));
    powerPool.WatchAsync(collection, async (i) => await Dosomething(i));
    // Do something after watch
    ```

### Parameters
- `source`:  
  The observable collection (`ConcurrentObservableCollection<TSource>`) of elements to be monitored and processed.
- `body`:  
  The action (`Action<TSource>`) to execute for each element in the collection. This function defines the logic to be applied to individual items.
- `addBackWhenWorkCanceled` (optional):  
  If the work is canceled, the elements will be added back to the collection. Default is `true`.
- `addBackWhenWorkStopped` (optional):  
  If the work is stopped, the elements will be added back to the collection. Default is `true`.
- `addBackWhenWorkFailed` (optional):  
  If an exception occurs, the elements will be added back to the collection. Default is `true`.
- `groupName` (optional):  
  A string representing the name of the group. If not provided, a unique identifier will be generated automatically. Default is `null`.

### Returns
- [Group object](Work-Group#group-control)

## StopWatching
`StopWatching` stops monitoring an observable collection for changes. This method is useful when you no longer need to process updates to a collection or when the associated tasks should be halted.

### Overloads
1. `StopWatching<TSource>(ConcurrentObservableCollection<TSource> source, bool keepRunning = false)`  
    Stops watching the observable collection for changes.
    ```csharp
    // After watching
    powerPool.StopWatching(collection);
    ```

2. `ForceStopWatching<TSource>(ConcurrentObservableCollection<TSource> source, bool keepRunning = false)`  
    Force stops watching the observable collection for changes.
    ```csharp
    // After watching
    powerPool.StopWatching(collection);
    ```

### Parameters
- `source`:  
  The observable collection (`ConcurrentObservableCollection<TSource>`) whose monitoring should be stopped.
- `keepRunning` (optional):  
  A boolean indicating whether to allow existing tasks to continue running. Default is `false`.
- `forceStop` (optional):  
  A boolean indicating whether to forcibly stop all ongoing tasks. Default is `false`.