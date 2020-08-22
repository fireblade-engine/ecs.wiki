# EntityIdentifierGenerator

**Entity Identifier Generator**

``` swift
public protocol EntityIdentifierGenerator
```

An entity identifier generator provides new entity identifiers on entity creation.
It also allows entity ids to be marked as unused (to be re-usable).

You should strive to keep entity ids tightly packed around `EntityIdentifier.Identifier.min` since it has an influence on the underlying memory layout.

## Requirements

## nextId()

Provides the next unused entity identifier.

``` swift
func nextId() -> EntityIdentifier
```

The provided entity identifier must be unique during runtime.

## markUnused(entityId:​)

Marks the given entity identifier as free and ready for re-use.

``` swift
func markUnused(entityId:​ EntityIdentifier)
```

Unused entity identifiers will again be provided with `nextId()`.

### Parameters

  - entityId:​ - entityId:​ The entity id to be marked as unused.
