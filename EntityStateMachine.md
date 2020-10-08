# EntityStateMachine

This is a state machine for an entity. The state machine manages a set of states,
each of which has a set of component providers. When the state machine changes the state, it removes
components associated with the previous state and adds components associated with the new state.

``` swift
public class EntityStateMachine<StateIdentifier: Hashable>
```

## Parameters

  - StateIdentifier: Generic hashable state name type

## Initializers

### `init(entity:)`

Initializer. Creates an EntityStateMachine.

``` swift
public init(entity: Entity)
```

## Properties

### `entity`

The entity whose state machine this is

``` swift
var entity: Entity
```

## Methods

### `addState(name:state:)`

Add a state to this state machine.

``` swift
@discardableResult public func addState(name: StateIdentifier, state: EntityState) -> Self
```

#### Parameters

  - name: The name of this state - used to identify it later in the changeState method call.
  - state: The state.

#### Returns

This state machine, so methods can be chained.

### `createState(name:)`

Create a new state in this state machine.

``` swift
public func createState(name: StateIdentifier) -> EntityState
```

#### Parameters

  - name: The name of the new state - used to identify it later in the changeState method call.

#### Returns

The new EntityState object that is the state. This will need to be configured with the appropriate component providers.

### `changeState(name:)`

Change to a new state. The components from the old state will be removed and the components
for the new state will be added.

``` swift
public func changeState(name: StateIdentifier)
```

#### Parameters

  - name: The name of the state to change to.
