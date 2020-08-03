# DefaultCodingStrategy

``` swift
public struct DefaultCodingStrategy:​ CodingStrategy
```

## Inheritance

[`CodingStrategy`](./CodingStrategy)

## Initializers

### `init()`

``` swift
public init()
```

## Methods

### `codingKey(for:​)`

``` swift
public func codingKey<C>(for componentType:​ C.Type) -> DynamicCodingKey where C:​ Component
```
