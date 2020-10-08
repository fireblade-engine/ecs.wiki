# DynamicComponentProvider.Closure

Wrapper for closure to make it hashable via ObjectIdentifier

``` swift
public final class Closure
```

## Initializers

### `init(provideComponent:)`

Initializer

``` swift
public init(provideComponent: @escaping () -> C)
```

#### Parameters

  - provideComponent: Swift closure returning component of the appropriate type
