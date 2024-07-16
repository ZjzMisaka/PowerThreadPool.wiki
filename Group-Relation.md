## Group Relation
Group relation allows establishing parent-child relationships between groups. When performing operations on a parent group, the operations will also include the child groups.

### Setting Group Relations
To set group relations, use the `SetGroupRelation` method. This method establishes a parent-child relationship between two groups.
```csharp
powerPool.SetGroupRelation("GroupA", "GroupB");
```

### Removing Group Relations
To remove group relations, use the `RemoveGroupRelation` method. This method can either remove a specific child group from a parent group or remove all child groups from a parent group.
```csharp
powerPool.RemoveGroupRelation("GroupA"); // Removes all child groups from GroupA
powerPool.RemoveGroupRelation("GroupA", "GroupB"); // Removes GroupB from GroupA's child groups
```

### Resetting Group Relations
To reset all group relations, use the `ResetGroupRelation` method. This method removes all existing parent-child relationships between groups.
```csharp
powerPool.ResetGroupRelation();
```