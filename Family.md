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

### `count`

Returns the number of family member entities.

``` swift
var count:​ Int
```

### `isEmpty`

True if this family has no members; false otherwise.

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

### `destroyMembers()`

Destroy all member entities of this family.

``` swift
@discardableResult public func destroyMembers() -> Bool
```

#### Returns

True if entities where destroyed, false otherwise.

### `createMember(using:​)`

Create a member entity with the given components assigned.

``` swift
@discardableResult public func createMember(using builder:​ () -> R.Components) -> Entity
```

#### Parameters

  - builder:​ - builder:​ The family member builder.

#### Returns

The newly created member entity.

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Family<R>, rhs:​ Family<R>) -> Bool
```

### `makeIterator()`

``` swift
public func makeIterator() -> ComponentsIterator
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
