# ManagedContiguousArray

``` swift
public struct ManagedContiguousArray<Element>
```

## Inheritance

`Equatable`

## Nested Type Aliases

### `Index`

``` swift
public typealias Index = Int
```

## Initializers

### `init(minCount:​)`

``` swift
public init(minCount:​ Int = 4096)
```

## Properties

### `count`

``` swift
var count:​ Int
```

## Methods

### `insert(_:​at:​)`

``` swift
@discardableResult @inlinable public mutating func insert(_ element:​ Element, at index:​ Int) -> Bool
```

### `contains(_:​)`

``` swift
@inlinable public func contains(_ index:​ Index) -> Bool
```

### `get(at:​)`

``` swift
@inline(__always) public func get(at index:​ Index) -> Element?
```

### `get(unsafeAt:​)`

``` swift
@inline(__always) public func get(unsafeAt index:​ Index) -> Element
```

### `remove(at:​)`

``` swift
@discardableResult @inlinable public mutating func remove(at index:​ Index) -> Bool
```

### `clear(keepingCapacity:​)`

``` swift
@inlinable public mutating func clear(keepingCapacity:​ Bool = false)
```
