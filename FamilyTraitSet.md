# FamilyTraitSet

``` swift
public struct FamilyTraitSet
```

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `Equatable`, `Hashable`

## Initializers

### `init(requiresAll:​excludesAll:​)`

``` swift
public init(requiresAll:​ [Component.Type], excludesAll:​ [Component.Type])
```

## Properties

### `requiresAll`

``` swift
let requiresAll:​ Set<ComponentIdentifier>
```

### `excludesAll`

``` swift
let excludesAll:​ Set<ComponentIdentifier>
```

### `setHash`

``` swift
let setHash:​ Int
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

### `isMatch(components:​)`

``` swift
@inlinable public func isMatch(components:​ Set<ComponentIdentifier>) -> Bool
```

### `hasAll(_:​)`

``` swift
@inlinable public func hasAll(_ components:​ Set<ComponentIdentifier>) -> Bool
```

### `hasNone(_:​)`

``` swift
@inlinable public func hasNone(_ components:​ Set<ComponentIdentifier>) -> Bool
```

### `isValid(requiresAll:​excludesAll:​)`

``` swift
@inlinable public static func isValid(requiresAll:​ Set<ComponentIdentifier>, excludesAll:​ Set<ComponentIdentifier>) -> Bool
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ FamilyTraitSet, rhs:​ FamilyTraitSet) -> Bool
```

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```
