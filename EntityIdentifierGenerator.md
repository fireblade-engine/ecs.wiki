# EntityIdentifierGenerator

An entity identifier generator provides new entity
identifiers on entity creation.
It also allows entity ids to be marked for re-use.
Entity identifiers must be unique.

``` swift
public protocol EntityIdentifierGenerator
```

## Requirements

## nextId()

Provides the next unused entity identifier.

``` swift
func nextId() -> EntityIdentifier
```

The provided entity identifier is at least unique during runtime.

## markUnused(entityId:​)

Marks the given entity identifier as free and ready for re-use.

``` swift
func markUnused(entityId:​ EntityIdentifier)
```

Unused entity identifiers will again be provided with `nextId()`.

### Parameters

  - entityId:​ - entityId:​ The entity id to be marked as unused.
