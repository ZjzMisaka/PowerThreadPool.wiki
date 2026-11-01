## Properties
[Get only] **Work id.**
```csharp
WorkID ID;
```
[Get only] **Result of the work.**
```csharp
TResult Result;
```
[Get only] **Status of the work.**
```csharp
WorkStatus Status;
```
[Get only] **Is result found.**
```csharp
bool IsFound;
```
[Get only] **If failed, the exception will be stored here.**
```csharp
Exception Exception;
```
[Get only] **Queue datetime.**
```csharp
DateTime QueueDateTime;
```
[Get only] **Start datetime.**
```csharp
public DateTime StartDateTime;
```
[Get only] **End datetime.**
```csharp
public DateTime EndDateTime;
```
[Get only]  
**Measures the total wall-clock time that the work’s code runs on workers,**  
**excluding time spent awaiting external I/O or being suspended off-thread.**  
```csharp
public long Duration;
```
[Get only] **Retry information.**
```csharp
public RetryInfo RetryInfo;
```
## Enums
```csharp
enum WorkStatus { Succeeded, Failed, Canceled, Stopped, ForceStopped };
```