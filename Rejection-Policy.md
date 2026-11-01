## Overview

When a thread pool reaches its maximum capacity (all threads are busy and their work queues are full), it cannot immediately accept new work items. At this point, the thread pool must decide what to do with additional submissions. This is controlled by the **RejectOption** setting, which includes a queue size limit and a rejection policy (`RejectType`).

The following rejection policies are supported:

| Policy                | Description                                                                                 |
|-----------------------|---------------------------------------------------------------------------------------------|
| **Abort**           | The pool rejects the new work and throws an `WorkRejectedException`.                                   |
| **CallerRuns**      | The calling thread runs the work synchronously.                                          |
| **Discard**         | The new work is simply discarded and lost.                                               |
| **DiscardQueued**   | The queued task in the thread queue is discarded to make space for the new task.         |

---

## Supported Rejection Policies

### 1. Abort

- **Behavior:**  
  When the pool is full, any new work submission is rejected by throwing a `WorkRejectedException`.
- **Typical Use Case:**  
  For applications where it is important to never silently lose work, and where the caller can handle rejections or backpressure.
- **Effect:**  
  The submitting code will receive an exception immediately.

### 2. CallerRuns

- **Behavior:**  
  Instead of queuing the new work, the thread that calls the submission method will execute the work itself, **synchronously**.
- **Typical Use Case:**  
  Used to slow down the rate of task submissions by making the caller participate in task execution, thus providing natural feedback and throttling.
- **Effect:**  
  The submitting thread blocks until the work completes.

### 3. Discard

- **Behavior:**  
  The new work is **silently discarded** and will not be executed or queued.
- **Typical Use Case:**  
  Suitable for scenarios where it is acceptable to lose tasks under heavy load, such as periodic status updates or logging where occasional loss is not critical.
- **Effect:**  
  The task is lost; the caller is **not notified**.

### 4. DiscardQueued

- **Behavior:**  
  The queued work item in the thread queue is removed (discarded), and the new work is inserted in its place.
- **Typical Use Case:**  
  Useful when newer tasks are more relevant than older ones, such as updating UI state or the latest sensor values.
- **Effect:**  
  The queued task is dropped; the new task is queued. The discarding rules depend on the queue implementation, such as priority-based rules.  

---

## Policy Configuration

The rejection strategy is set through the `PowerPoolOption.RejectOption` property of the thread pool options.  
It includes:

- `ThreadQueueLimit` (int):  
  The maximum number of queued tasks per thread before the rejection policy is triggered.
- `RejectType` (`Abort`, `CallerRuns`, `Discard`, `DiscardQueued`):  
  Specifies which rejection policy to apply.

**Example:**  
```csharp
var options = new PowerPoolOption
{
    RejectOption = new RejectOption
    {
        ThreadQueueLimit = 100,
        RejectType = RejectType.Abort
    }
};
var pool = new PowerPool(options);
```

---

## Summary Table

| Policy Name         | Exception Thrown | Silent?   | Work Executed by Caller? | Queued Discarded? | Submission Blocks? |
|---------------------|:---------------:|:---------:|:-----------------------:|:-----------------:|:------------------:|
| Abort         | Yes              | No        | No                      | No                | No                 |
| CallerRuns    | No               | No        | Yes                     | No                | Yes                |
| Discard       | No               | Yes       | No                      | No                | No                 |
| DiscardQueued | No               | No        | No                      | Yes               | No                 |

---

## Best Practices

- Use **Abort** for critical workloads where silent loss of tasks is unacceptable.
- Use **CallerRuns** to provide backpressure and avoid unlimited queuing.
- Use **Discard** only for non-essential or redundant tasks.
- Use **DiscardQueued** when you want to retain the current task.

---

## Related Events

If a handler is attached, the `WorkRejected` event will be triggered whenever a work item is rejected, regardless of policy. This allows for logging or other custom handling of rejections.

If a work is discarded, the `WorkDiscarded` event will be triggered.