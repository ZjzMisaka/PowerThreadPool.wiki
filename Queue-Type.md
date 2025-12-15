## FIFO | LIFO | Deque
By setting the QueueType, you can determine whether the thread pool will operate in a first-in-first-out (FIFO) or last-in-first-out (LIFO) or Deque manner to meet various business requirements.  
Default is FIFO.  
```csharp
powerPool.PowerPoolOption = new PowerPoolOption()
{
    QueueType = QueueType.LIFO,
};
```

## Custom
If PowerPoolOption.CustomQueueFactory is set, regardless of whether QueueType is set or not, PowerThreadPool will use instances of the custom queue type to manage work items.   
The custom queue type must inherit from the `IStealablePriorityCollection<WorkItemBase>` interface, which includes three methods.  
### Functions
**Sets an item with a specified priority in the collection.**  
```csharp
void Set(T item, int priority);
```
**Retrieves and removes the highest priority item from the collection.**  
**The method is typically called by the owner thread to fetch the next work.**  
```csharp
T Get();
```
**Steals and removes the highest priority item from the collection.**  
**This method is typically called by other threads to steal work from the owner thread.**  
```csharp
T Steal();
```
**Discard the lowest priority item from the collection.**
```csharp
T Discard();
```

## EnforceDequeOwnership
If you use `QueueType.Deque` or a similar custom queue that follows the convention of having an owner thread for the deque, set `PowerPoolOption.EnforceDequeOwnership` to `true`.  
This property indicates whether the pool enforces the deque ownership discipline (owner-only bottom ops, others steal from top).  
Because custom queues are unpredictable, PTP does not attempt to automatically determine whether `EnforceDequeOwnership` has been set correctly. Users must decide for themselves whether to enable this option **(even if you select QueueType.Deque, PTP will not auto-detect it or set it for you).**  