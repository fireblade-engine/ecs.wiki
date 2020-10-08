# ComponentInstanceProvider

This component provider always returns the same instance of the component. The instance
is passed to the provider at initialisation.

``` swift
public final class ComponentInstanceProvider
```

## Inheritance

[`ComponentProvider`](./ComponentProvider)

## Initializers

### `init(instance:)`

Initializer

``` swift
public init(instance: Component)
```

#### Parameters

  - instance: The instance to return whenever a component is requested.

## Properties

### `identifier`

Used to compare this provider with others. Any provider that returns the same component
instance will be regarded as equivalent.

``` swift
var identifier: AnyHashable
```

#### Returns

ObjectIdentifier of instance

## Methods

### `getComponent()`

Used to request a component from this provider

``` swift
public func getComponent() -> Component
```

#### Returns

The instance
