# Entity

**Entity**

``` swift
public struct Entity
```

An entity is a general purpose object.
It only consists of a unique id (EntityIdentifier).
Components can be assigned to an entity to give it behavior or functionality.
An entity creates the relationship between all it's assigned components.

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `Equatable`

## Properties

### `identifier`

The unique entity identifier.

``` swift
var identifier:​ EntityIdentifier
```

### `numComponents`

Returns the number of components for this entity.

``` swift
var numComponents:​ Int
```

### `hasComponents`

Checks if this entity has any components.

``` swift
var hasComponents:​ Bool
```

### `numChildren`

Returns the number of children for this entity.

``` swift
var numChildren:​ Int
```

### `description`

``` swift
var description:​ String
```

### `debugDescription`

``` swift
var debugDescription:​ String
```

## Methods

### `get()`

``` swift
@inlinable public func get<C>() -> C? where C:​ Component
```

### `get(component:​)`

``` swift
@inlinable public func get<A>(component compType:​ A.Type = A.self) -> A? where A:​ Component
```

### `get(components:​_:​)`

``` swift
@inlinable public func get<A, B>(components _:​ A.Type, _:​ B.Type) -> (A?, B?) where A:​ Component, B:​ Component
```

### `get(components:​_:​_:​)`

``` swift
@inlinable public func get<A, B, C>(components _:​ A.Type, _:​ B.Type, _:​ C.Type) -> (A?, B?, C?) where A:​ Component, B:​ Component, C:​ Component
```

### `has(_:​)`

Checks if a component with given type is assigned to this entity.

``` swift
public func has<C>(_ type:​ C.Type) -> Bool where C:​ Component
```

#### Parameters

  - type:​ - type:​ the component type.

### `has(_:​)`

Checks if a component with a given component identifier is assigned to this entity.

``` swift
public func has(_ compId:​ ComponentIdentifier) -> Bool
```

#### Parameters

  - compId:​ - compId:​ the component identifier.

### `assign(_:​)`

Add one or more components to this entity.

``` swift
@discardableResult public func assign(_ components:​ Component) -> Entity
```

#### Parameters

  - components:​ - components:​ one or more components.

### `assign(_:​)`

Add a component to this entity.

``` swift
@discardableResult public func assign(_ component:​ Component) -> Entity
```

#### Parameters

  - component:​ - component:​ a component.

### `assign(_:​)`

Add a typed component to this entity.

``` swift
@discardableResult public func assign<C>(_ component:​ C) -> Entity where C:​ Component
```

#### Parameters

  - component:​ - component:​ the typed component.

### `remove(_:​)`

Remove a component from this entity.

``` swift
@discardableResult public func remove<C>(_ component:​ C) -> Entity where C:​ Component
```

#### Parameters

  - component:​ - component:​ the component.

### `remove(_:​)`

Remove a component by type from this entity.

``` swift
@discardableResult public func remove<C>(_ compType:​ C.Type) -> Entity where C:​ Component
```

#### Parameters

  - compType:​ - compType:​ the component type.

### `remove(_:​)`

Remove a component by id from this entity.

``` swift
@discardableResult public func remove(_ compId:​ ComponentIdentifier) -> Entity
```

#### Parameters

  - compId:​ - compId:​ the component id.

### `removeAll()`

Remove all components from this entity.

``` swift
public func removeAll()
```

### `destroy()`

Destroy this entity.

``` swift
public func destroy()
```

### `addChild(_:​)`

Add an entity as child.

``` swift
@discardableResult @available(*, deprecated, message:​ "This will be removed in the next minor update.") public func addChild(_ entity:​ Entity) -> Bool
```

#### Parameters

  - entity:​ - entity:​ The child entity.

### `removeChild(_:​)`

Remove entity as child.

``` swift
@discardableResult @available(*, deprecated, message:​ "This will be removed in the next minor update.") public func removeChild(_ entity:​ Entity) -> Bool
```

#### Parameters

  - entity:​ - entity:​ The child entity.

### `removeAllChildren()`

Removes all children from this entity.

``` swift
@available(*, deprecated, message:​ "This will be removed in the next minor update.") public func removeAllChildren()
```

### `makeComponentsIterator()`

Returns an iterator over all components of this entity.

``` swift
@inlinable public func makeComponentsIterator() -> ComponentsIterator
```

### `allComponents()`

Returns a sequence of all componenents of this entity.

``` swift
@inlinable public func allComponents() -> AnySequence<Component>
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Entity, rhs:​ Entity) -> Bool
```
