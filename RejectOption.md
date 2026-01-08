## Properties
**Thread queue limit.**  
**If the queue is full, the reject policy will be used.**
```csharp
int ThreadQueueLimit;
```
**Reject type.**
```csharp
RejectType RejectType;
```
## Enums
```csharp
enum RejectType { AbortPolicy, CallerRunsPolicy, DiscardPolicy, DiscardQueuedPolicy };
```