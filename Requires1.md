# Requires1

``` swift
public struct Requires1<A>:​ FamilyRequirementsManaging where A:​ Component
```

## Inheritance

[`FamilyRequirementsManaging`](./FamilyRequirementsManaging), [`FamilyEncoding`](./FamilyEncoding), [`FamilyDecoding`](./FamilyDecoding)

## Initializers

### `init(_:​)`

``` swift
public init(_ components:​ A.Type)
```

## Properties

### `componentTypes`

``` swift
let componentTypes:​ [Component.Type]
```

## Methods

### `components(nexus:​entityId:​)`

``` swift
public static func components(nexus:​ Nexus, entityId:​ EntityIdentifier) -> A
```

### `entityAndComponents(nexus:​entityId:​)`

``` swift
public static func entityAndComponents(nexus:​ Nexus, entityId:​ EntityIdentifier) -> (Entity, A)
```

### `relativesDescending(nexus:​parentId:​childId:​)`

``` swift
public static func relativesDescending(nexus:​ Nexus, parentId:​ EntityIdentifier, childId:​ EntityIdentifier) -> (parent:​ A, child:​ A)
```

### `createMember(nexus:​components:​)`

``` swift
public static func createMember(nexus:​ Nexus, components:​ A) -> Entity
```
