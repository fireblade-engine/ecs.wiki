# DynamicComponentProvider

This component provider calls a function to get the component instance. The function must
return a single component of the appropriate type.

``` swift
public final class DynamicComponentProvider<C: Component>
```

## Inheritance

[`ComponentProvider`](./ComponentProvider)

## Initializers

### `init(closure:)`

Initializer

``` swift
public init(closure: Closure)
```

#### Parameters

  - closure: Instance of Closure class. A wrapper around closure that will return the component instance when called.

## Properties

### `identifier`

Used to compare this provider with others. Any provider that uses the function or method
closure to provide the instance is regarded as equivalent.

``` swift
var identifier: AnyHashable
```

#### Returns

ObjectIdentifier of closure

## Methods

### `getComponent()`

Used to request a component from this provider

``` swift
public func getComponent() -> Component
```

#### Returns

The instance returned by calling the closure
