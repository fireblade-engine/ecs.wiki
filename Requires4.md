# Requires4

``` swift
public struct Requires4<Comp1, Comp2, Comp3, Comp4>:​ FamilyRequirementsManaging where Comp1:​ Component, Comp2:​ Component, Comp3:​ Component, Comp4:​ Component
```

## Inheritance

[`FamilyDecoding`](./FamilyDecoding), [`FamilyEncoding`](./FamilyEncoding), [`FamilyRequirementsManaging`](./FamilyRequirementsManaging)

## Initializers

### `init(_:​)`

``` swift
public init(_ components:​ (Comp1.Type, Comp2.Type, Comp3.Type, Comp4.Type))
```

## Properties

### `componentTypes`

``` swift
let componentTypes:​ [Component.Type]
```

## Methods

### `components(nexus:​entityId:​)`

``` swift
public static func components(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Comp1, Comp2, Comp3, Comp4)
```

### `entityAndComponents(nexus:​entityId:​)`

``` swift
public static func entityAndComponents(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Entity, Comp1, Comp2, Comp3, Comp4)
```

### `createMember(nexus:​components:​)`

``` swift
public static func createMember(nexus:​ Nexus, components:​ (Comp1, Comp2, Comp3, Comp4)) -> Entity
```

### `relativesDescending(nexus:​parentId:​childId:​)`

``` swift
public static func relativesDescending(nexus:​ Nexus, parentId:​ EntityIdentifier, childId:​ EntityIdentifier) -> (parent:​ (Comp1, Comp2, Comp3, Comp4), child:​ (Comp1, Comp2, Comp3, Comp4))
```
