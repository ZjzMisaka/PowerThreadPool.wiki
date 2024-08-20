| Feature | PowerThreadPool | SmartThreadPool | TPL | .NET ThreadPool |
| --- | --- | --- | --- | --- |
| Stop | Yes | Yes (NET Framework Only) |  |  |
| Pause | Yes | |  |  |
| Resume | Yes |  |  |  |
| Fetch | Yes |  |  |  |
| Cancel | Yes | Yes | Yes |  |
| Wait| Yes | Yes | Yes |  |
| Idle Thread Destruction | Yes | Yes | Yes | Yes |
| Thread Starvation Handling | Yes |  |  |  |
| Work/Default Callback | Yes | Yes | Yes |  |
| Parallel For/ForEach | Yes |  | Yes |  |
| Work Priority | Yes | Yes |  |  |
| Thread Priority | Yes | Yes |  | Yes |
| Retry on Error | Yes |  |  |  |
| Work/Cumulative Timeout | Yes | Yes |  |  |
| Work Dependency | Yes |  |  |  |
| Work Grouping | Yes |  |  |  |
| Events | Yes | Yes |  |  |
| Runtime Status | Yes | Yes |  | Limited |
| FIFO/LIFO Queue | Yes | Yes |  |  |
| Work Stealing | Yes |  | Yes | Yes (After .NET Framework 4.0) |
| Lock-Free Algorithm | Yes |  |  |  |