# EntityIdentifier

**EntityIdentifier**

``` swift
public struct EntityIdentifier
```

An entity identifier represents the unique identity of an entity.

## Inheritance

`ExpressibleByIntegerLiteral`, `RawRepresentable`

## Nested Type Aliases

### `Identifier`

Entity identifier type.

``` swift
public typealias Identifier = UInt32
```

Provides 4294967295 unique identifiers.

## Initializers

### `init(_:​)`

``` swift
@inlinable public init(_ id:​ Identifier)
```

### `init(rawValue:​)`

``` swift
@inlinable public init(rawValue:​ Identifier)
```

### `init(integerLiteral:​)`

``` swift
public init(integerLiteral value:​ Identifier)
```

## Properties

### `id`

The entity identifier.

``` swift
let id:​ Identifier
```

### `rawValue`

The entity identifier represented as a raw value.

``` swift
var rawValue:​ Identifier
```

### `invalid`

Invalid entity identifier

``` swift
let invalid
```

Used to represent an invalid entity identifier.

### `index`

Provides the entity identifier as an index

``` swift
var index:​ Int
```

This is a convenience property for collection indexing and does not represent the raw identifier.

Use `id` or `rawValue` instead.
