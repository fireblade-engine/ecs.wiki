# Requires5

``` swift
public struct Requires5<A, B, C, D, E>:​ FamilyRequirementsManaging where A:​ Component, B:​ Component, C:​ Component, D:​ Component, E:​ Component
```

## Inheritance

[`FamilyRequirementsManaging`](./FamilyRequirementsManaging), [`FamilyEncoding`](./FamilyEncoding), [`FamilyDecoding`](./FamilyDecoding)

## Initializers

### `init(_:​)`

``` swift
public init(_ types:​ (A.Type, B.Type, C.Type, D.Type, E.Type))
```

## Properties

### `componentTypes`

``` swift
let componentTypes:​ [Component.Type]
```

## Methods

### `components(nexus:​entityId:​)`

``` swift
public static func components(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (A, B, C, D, E)
```

### `entityAndComponents(nexus:​entityId:​)`

``` swift
public static func entityAndComponents(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Entity, A, B, C, D, E)
```

### `relativesDescending(nexus:​parentId:​childId:​)`

``` swift
public static func relativesDescending(nexus:​ Nexus, parentId:​ EntityIdentifier, childId:​ EntityIdentifier) -> (parent:​ (A, B, C, D, E), child:​ (A, B, C, D, E))
```

### `createMember(nexus:​components:​)`

``` swift
public static func createMember(nexus:​ Nexus, components:​ (A, B, C, D, E)) -> Entity
```
