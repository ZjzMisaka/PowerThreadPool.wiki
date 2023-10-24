## Properties
[Get only] **Work id.**
```csharp
string ID;
```
[Get only] **Result of the work.**
```csharp
TResult Result;
```
[Get only] **Succeed or failed.**
```csharp
Status Status;
```
[Get only] **If failed, Exception will be setted here.**
```csharp
Exception Exception;
```
## Status
```csharp
enum Status { Succeed, Failed }
```