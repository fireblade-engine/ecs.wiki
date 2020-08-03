# Nexus

``` swift
public final class Nexus
```

## Inheritance

`CustomDebugStringConvertible`

## Initializers

### `init()`

``` swift
public convenience init()
```

## Properties

### `numComponents`

``` swift
var numComponents:​ Int
```

### `numEntities`

Number of entities in nexus.

``` swift
var numEntities:​ Int
```

### `numFamilies`

``` swift
var numFamilies:​ Int
```

### `codingStrategy`

``` swift
var codingStrategy:​ CodingStrategy
```

### `delegate`

``` swift
var delegate:​ NexusEventDelegate?
```

### `debugDescription`

``` swift
var debugDescription:​ String
```

## Methods

### `family(requires:​excludesAll:​)`

``` swift
public func family<A>(requires componentA:​ A.Type, excludesAll excludedComponents:​ Component.Type) -> Family1<A> where A:​ Component
```

### `family(requiresAll:​_:​excludesAll:​)`

``` swift
public func family<A, B>(requiresAll componentA:​ A.Type, _ componentB:​ B.Type, excludesAll excludedComponents:​ Component.Type) -> Family2<A, B> where A:​ Component, B:​ Component
```

### `family(requiresAll:​_:​_:​excludesAll:​)`

``` swift
public func family<A, B, C>(requiresAll componentA:​ A.Type, _ componentB:​ B.Type, _ componentC:​ C.Type, excludesAll excludedComponents:​ Component.Type) -> Family3<A, B, C> where A:​ Component, B:​ Component, C:​ Component
```

### `family(requiresAll:​_:​_:​_:​excludesAll:​)`

``` swift
public func family<A, B, C, D>(requiresAll componentA:​ A.Type, _ componentB:​ B.Type, _ componentC:​ C.Type, _ componentD:​ D.Type, excludesAll excludedComponents:​ Component.Type) -> Family4<A, B, C, D> where A:​ Component, B:​ Component, C:​ Component, D:​ Component
```

### `family(requiresAll:​_:​_:​_:​_:​excludesAll:​)`

``` swift
public func family<A, B, C, D, E>(requiresAll componentA:​ A.Type, _ componentB:​ B.Type, _ componentC:​ C.Type, _ componentD:​ D.Type, _ componentE:​ E.Type, excludesAll excludedComponents:​ Component.Type) -> Family5<A, B, C, D, E> where A:​ Component, B:​ Component, C:​ Component, D:​ Component, E:​ Component
```

### `has(componentId:​entityId:​)`

``` swift
public final func has(componentId:​ ComponentIdentifier, entityId:​ EntityIdentifier) -> Bool
```

### `count(components:​)`

``` swift
public final func count(components entityId:​ EntityIdentifier) -> Int
```

### `assign(component:​to:​)`

``` swift
public final func assign(component:​ Component, to entity:​ Entity)
```

### `assign(component:​to:​)`

``` swift
public final func assign<C>(component:​ C, to entity:​ Entity) where C:​ Component
```

### `get(component:​for:​)`

``` swift
@inlinable public final func get(component componentId:​ ComponentIdentifier, for entityId:​ EntityIdentifier) -> Component?
```

### `get(unsafeComponent:​for:​)`

``` swift
@inlinable public final func get(unsafeComponent componentId:​ ComponentIdentifier, for entityId:​ EntityIdentifier) -> Component
```

### `get(for:​)`

``` swift
@inlinable public final func get<C>(for entityId:​ EntityIdentifier) -> C? where C:​ Component
```

### `get(unsafeComponentFor:​)`

``` swift
@inlinable public final func get<C>(unsafeComponentFor entityId:​ EntityIdentifier) -> C where C:​ Component
```

### `get(components:​)`

``` swift
@inlinable public final func get(components entityId:​ EntityIdentifier) -> Set<ComponentIdentifier>?
```

### `remove(component:​from:​)`

``` swift
@discardableResult public final func remove(component componentId:​ ComponentIdentifier, from entityId:​ EntityIdentifier) -> Bool
```

### `removeAll(components:​)`

``` swift
@discardableResult public final func removeAll(components entityId:​ EntityIdentifier) -> Bool
```

### `get(componentId:​entityId:​)`

``` swift
@inlinable public final func get<C>(componentId:​ ComponentIdentifier, entityId:​ EntityIdentifier) -> C? where C:​ Component
```

### `createEntity(using:​)`

Create an entity assigning one component.

``` swift
@discardableResult public func createEntity(using builder:​ () -> Component) -> Entity
```

Usage:​

``` 
let newEntity = nexus.createEntity {
   Position(x:​ 1, y:​ 2)
}
```

#### Parameters

  - builder:​ - builder:​ The component builder.

#### Returns

The newly created entity with the provided component assigned.

### `createEntity(using:​)`

Create an entity assigning multiple components.

``` swift
@discardableResult public func createEntity(using builder:​ () -> [Component]) -> Entity
```

Usage:​

``` 
let newEntity = nexus.createEntity {
   Position(x:​ 1, y:​ 2)
   Name(name:​ "Some name")
}
```

#### Parameters

  - builder:​ - builder:​ The component builder.

#### Returns

The newly created entity with the provided components assigned.

### `createEntities(count:​using:​)`

Create multiple entities assigning one component each.

``` swift
@discardableResult public func createEntities(count:​ Int, using builder:​ (ComponentsBuilder.Context) -> Component) -> [Entity]
```

Usage:​

``` 
let newEntities = nexus.createEntities(count:​ 100) { ctx in
   Velocity(a:​ Float(ctx.index))
}
```

#### Parameters

  - count:​ - count:​ The count of entities to create.
  - builder:​ - builder:​ The component builder providing context.

#### Returns

The newly created entities with the provided component assigned.

### `createEntities(count:​using:​)`

Create multiple entities assigning multiple components each.

``` swift
@discardableResult public func createEntities(count:​ Int, using builder:​ (ComponentsBuilder.Context) -> [Component]) -> [Entity]
```

Usage:​

``` 
let newEntities = nexus.createEntities(count:​ 100) { ctx in
   Position(x:​ ctx.index, y:​ ctx.index)
   Name(name:​ "\(ctx.index)")
}
```

#### Parameters

  - count:​ - count:​ The count of entities to create.
  - builder:​ - builder:​ The component builder providing context.

#### Returns

The newly created entities with the provided components assigned.

### `createEntity()`

``` swift
@discardableResult public func createEntity() -> Entity
```

### `createEntity(with:​)`

``` swift
@discardableResult public func createEntity(with components:​ Component) -> Entity
```

### `createEntity(with:​)`

``` swift
@discardableResult public func createEntity<C>(with components:​ C) -> Entity where C:​ Collection, C.Element == Component
```

### `exists(entity:​)`

``` swift
public func exists(entity entityId:​ EntityIdentifier) -> Bool
```

### `get(entity:​)`

``` swift
public func get(entity entityId:​ EntityIdentifier) -> Entity?
```

### `get(unsafeEntity:​)`

``` swift
public func get(unsafeEntity entityId:​ EntityIdentifier) -> Entity
```

### `destroy(entity:​)`

``` swift
@discardableResult public func destroy(entity:​ Entity) -> Bool
```

### `destroy(entityId:​)`

``` swift
@discardableResult public func destroy(entityId:​ EntityIdentifier) -> Bool
```

### `canBecomeMember(_:​in:​)`

``` swift
public func canBecomeMember(_ entity:​ Entity, in traits:​ FamilyTraitSet) -> Bool
```

### `members(withFamilyTraits:​)`

``` swift
public func members(withFamilyTraits traits:​ FamilyTraitSet) -> UnorderedSparseSet<EntityIdentifier, EntityIdentifier.Idx>
```

### `isMember(_:​in:​)`

``` swift
public func isMember(_ entity:​ Entity, in family:​ FamilyTraitSet) -> Bool
```

### `isMember(_:​in:​)`

``` swift
public func isMember(_ entityId:​ EntityIdentifier, in family:​ FamilyTraitSet) -> Bool
```

### `isMember(entity:​inFamilyWithTraits:​)`

``` swift
public func isMember(entity entityId:​ EntityIdentifier, inFamilyWithTraits traits:​ FamilyTraitSet) -> Bool
```

### `addChild(_:​to:​)`

``` swift
@available(*, deprecated, message:​ "This will be removed in the next minor update.") public final func addChild(_ child:​ Entity, to parent:​ Entity) -> Bool
```

### `removeChild(_:​from:​)`

``` swift
@available(*, deprecated, message:​ "This will be removed in the next minor update.") public final func removeChild(_ child:​ Entity, from parent:​ Entity) -> Bool
```

### `removeChild(_:​from:​)`

``` swift
@available(*, deprecated, message:​ "This will be removed in the next minor update.") @discardableResult public final func removeChild(_ child:​ EntityIdentifier, from parent:​ EntityIdentifier) -> Bool
```

### `removeAllChildren(from:​)`

``` swift
@available(*, deprecated, message:​ "This will be removed in the next minor update.") public final func removeAllChildren(from parent:​ Entity)
```

### `removeAllChildren(from:​)`

``` swift
@available(*, deprecated, message:​ "This will be removed in the next minor update.") public final func removeAllChildren(from parentId:​ EntityIdentifier)
```

### `numChildren(for:​)`

``` swift
@available(*, deprecated, message:​ "This will be removed in the next minor update.") public final func numChildren(for entity:​ Entity) -> Int
```

### `clear()`

``` swift
public final func clear()
```

### `single(_:​)`

``` swift
public func single<S>(_ component:​ S.Type) -> Single<S> where S:​ SingleComponent
```
