# Requires1

``` swift
public struct Requires1<Comp1>:​ FamilyRequirementsManaging where Comp1:​ Component
```

## Inheritance

[`FamilyDecoding`](./FamilyDecoding), [`FamilyEncoding`](./FamilyEncoding), [`FamilyRequirementsManaging`](./FamilyRequirementsManaging)

## Initializers

### `init(_:​)`

``` swift
public init(_ components:​ (Comp1.Type))
```

## Properties

### `componentTypes`

``` swift
let componentTypes:​ [Component.Type]
```

## Methods

### `components(nexus:​entityId:​)`

``` swift
public static func components(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Comp1)
```

### `entityAndComponents(nexus:​entityId:​)`

``` swift
public static func entityAndComponents(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Entity, Comp1)
```

### `createMember(nexus:​components:​)`

``` swift
public static func createMember(nexus:​ Nexus, components:​ (Comp1)) -> Entity
```

### `relativesDescending(nexus:​parentId:​childId:​)`

``` swift
public static func relativesDescending(nexus:​ Nexus, parentId:​ EntityIdentifier, childId:​ EntityIdentifier) -> (parent:​ (Comp1), child:​ (Comp1))
```
