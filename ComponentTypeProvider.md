# ComponentTypeProvider

This component provider always returns a new instance of a component. An instance
is created when requested and is of the type passed in to the initializer.

``` swift
public final class ComponentTypeProvider
```

## Inheritance

[`ComponentProvider`](./ComponentProvider)

## Initializers

### `init(type:)`

Initializer

``` swift
public init(type: ComponentInitializable.Type)
```

#### Parameters

  - type: The type of the instances to be created

## Properties

### `identifier`

Used to compare this provider with others. Any ComponentTypeProvider that returns
the same type will be regarded as equivalent.

``` swift
let identifier: AnyHashable
```

#### Returns

ObjectIdentifier of the type of the instances created

## Methods

### `getComponent()`

Used to request a component from this provider

``` swift
public func getComponent() -> Component
```

#### Returns

A new instance of the type provided in the initializer
