## Properties
```csharp
// Work id.
string ID; // Get
// Result of the work.
TResult Result; // Get
// Succeed or failed.
Status Status; // Get
// If failed, Exception will be setted here.
Exception Exception; // Get
```
## Status
```csharp
enum Status { Succeed, Failed }
```