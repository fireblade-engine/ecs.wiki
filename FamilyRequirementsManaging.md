# FamilyRequirementsManaging

``` swift
public protocol FamilyRequirementsManaging
```

## Requirements

## componentTypes

``` swift
var componentTypes:​ [Component.Type]
```

## components(nexus:​entityId:​)

``` swift
static func components(nexus:​ Nexus, entityId:​ EntityIdentifier) -> Components
```

## entityAndComponents(nexus:​entityId:​)

``` swift
static func entityAndComponents(nexus:​ Nexus, entityId:​ EntityIdentifier) -> EntityAndComponents
```

## createMember(nexus:​components:​)

``` swift
static func createMember(nexus:​ Nexus, components:​ Components) -> Entity
```
