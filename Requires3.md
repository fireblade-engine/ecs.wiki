# Requires3

``` swift
public struct Requires3<A, B, C>:​ FamilyRequirementsManaging where A:​ Component, B:​ Component, C:​ Component
```

## Inheritance

[`FamilyRequirementsManaging`](./FamilyRequirementsManaging), [`FamilyEncoding`](./FamilyEncoding), [`FamilyDecoding`](./FamilyDecoding)

## Initializers

### `init(_:​)`

``` swift
public init(_ types:​ (A.Type, B.Type, C.Type))
```

## Properties

### `componentTypes`

``` swift
let componentTypes:​ [Component.Type]
```

## Methods

### `components(nexus:​entityId:​)`

``` swift
public static func components(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (A, B, C)
```

### `entityAndComponents(nexus:​entityId:​)`

``` swift
public static func entityAndComponents(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Entity, A, B, C)
```

### `relativesDescending(nexus:​parentId:​childId:​)`

``` swift
public static func relativesDescending(nexus:​ Nexus, parentId:​ EntityIdentifier, childId:​ EntityIdentifier) -> (parent:​ (A, B, C), child:​ (A, B, C))
```

### `createMember(nexus:​components:​)`

``` swift
public static func createMember(nexus:​ Nexus, components:​ (A, B, C)) -> Entity
```
