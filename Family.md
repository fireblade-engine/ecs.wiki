# Family

``` swift
public struct Family<R> where R:​ FamilyRequirementsManaging
```

## Inheritance

`Equatable`, `Sequence`

## Initializers

### `init(nexus:​requiresAll:​excludesAll:​)`

``` swift
public init(nexus:​ Nexus, requiresAll:​ @autoclosure () -> R.ComponentTypes, excludesAll:​ [Component.Type])
```

## Properties

### `traits`

``` swift
let traits:​ FamilyTraitSet
```

### `memberIds`

``` swift
var memberIds:​ UnorderedSparseSet<EntityIdentifier, EntityIdentifier.Idx>
```

### `count`

``` swift
var count:​ Int
```

### `isEmpty`

``` swift
var isEmpty:​ Bool
```

### `entities`

``` swift
var entities:​ EntityIterator
```

### `entityAndComponents`

``` swift
var entityAndComponents:​ EntityComponentIterator
```

## Methods

### `canBecomeMember(_:​)`

``` swift
@inlinable public func canBecomeMember(_ entity:​ Entity) -> Bool
```

### `isMember(_:​)`

``` swift
@inlinable public func isMember(_ entity:​ Entity) -> Bool
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Family<R>, rhs:​ Family<R>) -> Bool
```

### `makeIterator()`

``` swift
__consuming public func makeIterator() -> ComponentsIterator
```

### `descendRelatives(from:​)`

``` swift
@inlinable public func descendRelatives(from root:​ Entity) -> RelativesIterator
```

### `createMember(with:​)`

Create a new entity with components required by this family.

``` swift
@discardableResult public func createMember(with components:​ R.Components) -> Entity
```

Since the created entity will meet the requirements of this family it
will automatically become member of this family.

#### Parameters

  - components:​ - components:​ The components required by this family.

#### Returns

The newly created entity.
