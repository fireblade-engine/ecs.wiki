# UnorderedSparseSet.ElementIterator

``` swift
public struct ElementIterator: IteratorProtocol
```

## Inheritance

`IteratorProtocol`

## Initializers

### `init(_:)`

``` swift
public init(_ sparseSet: UnorderedSparseSet<Element, Key>)
```

## Properties

### `iterator`

``` swift
var iterator: IndexingIterator<ContiguousArray<UnorderedSparseSet<Element, Key>.Entry>>
```

## Methods

### `next()`

``` swift
public mutating func next() -> Element?
```
