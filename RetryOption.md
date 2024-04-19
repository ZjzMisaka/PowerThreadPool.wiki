## Properties
**ImmediateRetry or Requeue.**
```csharp
RetryBehavior RetryBehavior;
```
**Unlimited or Limited.**
```csharp
RetryPolicy RetryPolicy;
```
**Max retry count.**
**Enable id RetryPolicy is Limited.**
```csharp
int MaxRetryCount;
```
## Enums
```csharp
enum RetryBehavior { ImmediateRetry, Requeue };
```
```csharp
enum RetryPolicy { Limited, Unlimited };
```