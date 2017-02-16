### Chain
Since 0.37.0, Entitas Code Generator does not support chaining when creating entities. Gentitas does.
```csharp
context.CreateEntity()
    .AddName("John")
    .AddAge(47);
```

### Flag using method
Since 0.37.0, Entitas Code Generator does not support flagging using methods. Gentitas does.
```csharp
entity.isSome = true; // In Entitas 0.37.0 you can only that
entity.IsSome(true);
```

### Flag using method without value
```csharp
entity.IsSome(); // Is the same as:
entity.IsSome(true);
```