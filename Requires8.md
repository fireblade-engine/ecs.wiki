# Requires8

``` swift
public struct Requires8<Comp1, Comp2, Comp3, Comp4, Comp5, Comp6, Comp7, Comp8>:​ FamilyRequirementsManaging where Comp1:​ Component, Comp2:​ Component, Comp3:​ Component, Comp4:​ Component, Comp5:​ Component, Comp6:​ Component, Comp7:​ Component, Comp8:​ Component
```

## Inheritance

[`FamilyDecoding`](./FamilyDecoding), [`FamilyEncoding`](./FamilyEncoding), [`FamilyRequirementsManaging`](./FamilyRequirementsManaging)

## Initializers

### `init(_:​)`

``` swift
public init(_ components:​ (Comp1.Type, Comp2.Type, Comp3.Type, Comp4.Type, Comp5.Type, Comp6.Type, Comp7.Type, Comp8.Type))
```

## Properties

### `componentTypes`

``` swift
let componentTypes:​ [Component.Type]
```

## Methods

### `components(nexus:​entityId:​)`

``` swift
public static func components(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Comp1, Comp2, Comp3, Comp4, Comp5, Comp6, Comp7, Comp8)
```

### `entityAndComponents(nexus:​entityId:​)`

``` swift
public static func entityAndComponents(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Entity, Comp1, Comp2, Comp3, Comp4, Comp5, Comp6, Comp7, Comp8)
```

### `createMember(nexus:​components:​)`

``` swift
public static func createMember(nexus:​ Nexus, components:​ (Comp1, Comp2, Comp3, Comp4, Comp5, Comp6, Comp7, Comp8)) -> Entity
```

### `relativesDescending(nexus:​parentId:​childId:​)`

``` swift
public static func relativesDescending(nexus:​ Nexus, parentId:​ EntityIdentifier, childId:​ EntityIdentifier) -> (parent:​ (Comp1, Comp2, Comp3, Comp4, Comp5, Comp6, Comp7, Comp8), child:​ (Comp1, Comp2, Comp3, Comp4, Comp5, Comp6, Comp7, Comp8))
```
