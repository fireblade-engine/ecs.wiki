# ComponentProvider

This is the Interface for component providers. Component providers are used to supply components
for states within an EntityStateMachine. FirebladeECS includes three standard component providers,
ComponentTypeProvider, ComponentInstanceProvider and ComponentSingletonProvider. Developers
may wish to create more.

``` swift
public protocol ComponentProvider
```

## Requirements

### identifier

Returns an identifier that is used to determine whether two component providers will
return the equivalent components.
If an entity is changing state and the state it is leaving and the state is
entering have components of the same type, then the identifiers of the component
provders are compared. If the two identifiers are the same then the component
is not removed. If they are different, the component from the old state is removed
and a component for the new state is added.

``` swift
var identifier: AnyHashable
```

#### Returns

struct/class instance that conforms to Hashable protocol

### getComponent()

Used to request a component from the provider.

``` swift
func getComponent() -> Component
```

#### Returns

A component for use in the state that the entity is entering
