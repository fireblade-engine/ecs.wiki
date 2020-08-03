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

## relativesDescending(nexus:​parentId:​childId:​)

``` swift
static func relativesDescending(nexus:​ Nexus, parentId:​ EntityIdentifier, childId:​ EntityIdentifier) -> RelativesDescending
```

## createMember(nexus:​components:​)

``` swift
static func createMember(nexus:​ Nexus, components:​ Components) -> Entity
```
