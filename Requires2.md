# Requires2

``` swift
public struct Requires2<A, B>:​ FamilyRequirementsManaging where A:​ Component, B:​ Component
```

## Inheritance

[`FamilyRequirementsManaging`](./FamilyRequirementsManaging), [`FamilyEncoding`](./FamilyEncoding), [`FamilyDecoding`](./FamilyDecoding)

## Initializers

### `init(_:​)`

``` swift
public init(_ components:​ (A.Type, B.Type))
```

## Properties

### `componentTypes`

``` swift
let componentTypes:​ [Component.Type]
```

## Methods

### `components(nexus:​entityId:​)`

``` swift
public static func components(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (A, B)
```

### `entityAndComponents(nexus:​entityId:​)`

``` swift
public static func entityAndComponents(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Entity, A, B)
```

### `relativesDescending(nexus:​parentId:​childId:​)`

``` swift
public static func relativesDescending(nexus:​ Nexus, parentId:​ EntityIdentifier, childId:​ EntityIdentifier) -> (parent:​ (A, B), child:​ (A, B))
```

### `createMember(nexus:​components:​)`

``` swift
public static func createMember(nexus:​ Nexus, components:​ (A, B)) -> Entity
```
