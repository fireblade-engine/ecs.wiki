# DefaultEntityIdGenerator

A default entity identifier generator implementation.

``` swift
public struct DefaultEntityIdGenerator:​ EntityIdentifierGenerator
```

Provides entity ids starting at `0` incrementing until `UInt32.max`.

## Inheritance

[`EntityIdentifierGenerator`](./EntityIdentifierGenerator)

## Initializers

### `init()`

``` swift
@inlinable public init()
```

### `init(inUse:​)`

``` swift
@inlinable public init(inUse entityIds:​ [EntityIdentifier])
```

## Methods

### `nextId()`

``` swift
@inlinable public func nextId() -> EntityIdentifier
```

### `markUnused(entityId:​)`

``` swift
@inlinable public func markUnused(entityId:​ EntityIdentifier)
```
