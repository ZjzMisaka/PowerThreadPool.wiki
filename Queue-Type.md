By setting the QueueType, you can determine whether the thread pool will operate in a first-in-first-out (FIFO) or last-in-first-out (LIFO) manner to meet various business requirements.  
Default is FIFO.  
```csharp
powerPool.PowerPoolOption = new PowerPoolOption()
{
    QueueType = QueueType.LIFO,
};
```