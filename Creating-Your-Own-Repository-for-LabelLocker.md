LabelLocker is designed to be flexible and extendable, allowing users to implement custom repositories to manage label data. This is particularly useful if you wish to use a storage mechanism other than Entity Framework Core. This guide demonstrates how to create a custom repository by implementing the `ILabelRepository` interface, using an in-memory store as an example.

## Step 1: Implement `ILabelRepository`

Start by creating a class that implements the `ILabelRepository` interface. This interface requires implementing two methods: `FindLabelAsync` to retrieve labels and `AddOrUpdateLabelAsync` to add or update labels.

```csharp
using LabelLocker.Repositories;
using LabelLocker.Repositories.Entities;
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading.Tasks;

public class InMemoryLabelRepository : ILabelRepository
{
    private readonly Dictionary<string, LabelEntity> _labels = new();
    private readonly object _lock = new object();
}
```

## Step 2: Implement `FindLabelAsync`

Implement the `FindLabelAsync` method to asynchronously find a label by its name. In the in-memory example, this involves looking up the label in a dictionary.

```csharp
public Task<LabelEntity?> FindLabelAsync(string label)
{
    lock (_lock)
    {
        _labels.TryGetValue(label, out var labelEntity);
        return Task.FromResult(labelEntity);
    }
}
```

## Step 3: Implement `AddOrUpdateLabelAsync`

Implement the `AddOrUpdateLabelAsync` method to add a new label or update an existing one. This method should handle optimistic concurrency by checking if the existing label's reservation token matches the one provided. If not, it simulates a concurrency conflict.

```csharp
public Task<byte[]?> AddOrUpdateLabelAsync(LabelEntity labelEntity)
{
    if (labelEntity == null) throw new ArgumentNullException(nameof(labelEntity));

    lock (_lock)
    {
        _labels.TryGetValue(labelEntity.Name, out var existing);
        if (existing != null && !existing.ReservationToken.SequenceEqual(labelEntity.ReservationToken))
        {
            return Task.FromResult<byte[]?>(null); // Simulate optimistic concurrency failure
        }

        var clone = Clone(existing ?? labelEntity);
        clone.ReservationToken = Encoding.UTF8.GetBytes(Guid.NewGuid().ToString());
        _labels[clone.Name] = clone;

        return Task.FromResult(clone?.ReservationToken);
    }
}
```

## Step 4: Clone Utility Method

Since the in-memory store directly manipulates objects in memory, create a utility method to clone `LabelEntity` instances. This prevents modifications to the stored entities from affecting the entities returned by the repository methods.

```csharp
private static LabelEntity Clone(LabelEntity labelEntity)
{
    return new LabelEntity
    {
        Id = labelEntity.Id,
        Name = labelEntity.Name,
        State = labelEntity.State,
        ReservationToken = (byte[])labelEntity.ReservationToken.Clone()
    };
}
```

## Conclusion

By implementing the `ILabelRepository` interface, you can integrate LabelLocker with any data storage mechanism, providing flexibility and control over how labels are managed in your application. This example demonstrates creating an in-memory repository, but the same principles apply to other storage solutions.

For further details and examples, refer to the [LabelLocker documentation](https://github.com/richard-doucet75/LabelLocker/wiki).