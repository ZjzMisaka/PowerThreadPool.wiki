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
[Get only] **queue datetime.**
```csharp
DateTime QueueDateTime;
```
[Get only] **start datetime.**
```csharp
public DateTime StartDateTime;
```
[Get only] **end datetime.**
```csharp
public DateTime EndDateTime;
```
## Status
```csharp
enum Status { Succeed, Failed, Canceled, Stopped, ForceStopped }
```