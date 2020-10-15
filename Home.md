# Types

  - [DynamicCodingKey](./DynamicCodingKey)
  - [ComponentIdentifier](./ComponentIdentifier):
    Identifies a component by it's meta type
  - [Entity](./Entity):
    **Entity**
  - [Entity.ComponentsIterator](./Entity_ComponentsIterator)
  - [EntityIdentifier](./EntityIdentifier):
    **EntityIdentifier**
  - [LinearIncrementingEntityIdGenerator](./LinearIncrementingEntityIdGenerator):
    **Linear incrementing entity id generator**
  - [ComponentInstanceProvider](./ComponentInstanceProvider):
    This component provider always returns the same instance of the component. The instance
    is passed to the provider at initialisation.
  - [ComponentTypeProvider](./ComponentTypeProvider):
    This component provider always returns a new instance of a component. An instance
    is created when requested and is of the type passed in to the initializer.
  - [ComponentSingletonProvider](./ComponentSingletonProvider):
    This component provider always returns the same instance of the component. The instance
    is created when first required and is of the type passed in to the initializer.
  - [DynamicComponentProvider](./DynamicComponentProvider):
    This component provider calls a function to get the component instance. The function must
    return a single component of the appropriate type.
  - [DynamicComponentProvider.Closure](./DynamicComponentProvider_Closure):
    Wrapper for closure to make it hashable via ObjectIdentifier
  - [EntityState](./EntityState):
    Represents a state for an EntityStateMachine. The state contains any number of ComponentProviders which
    are used to add components to the entity when this state is entered.
  - [StateComponentMapping](./StateComponentMapping):
    Used by the EntityState class to create the mappings of components to providers via a fluent interface.
  - [EntityStateMachine](./EntityStateMachine):
    This is a state machine for an entity. The state machine manages a set of states,
    each of which has a set of component providers. When the state machine changes the state, it removes
    components associated with the previous state and adds components associated with the new state.
  - [Family](./Family)
  - [Family.ComponentsIterator](./Family_ComponentsIterator)
  - [Family.EntityIterator](./Family_EntityIterator)
  - [Family.EntityComponentIterator](./Family_EntityComponentIterator)
  - [FamilyMemberBuilderPreview](./FamilyMemberBuilderPreview)
  - [FamilyTraitSet](./FamilyTraitSet)
  - [Requires1](./Requires1)
  - [Requires2](./Requires2)
  - [Requires3](./Requires3)
  - [Requires4](./Requires4)
  - [Requires5](./Requires5)
  - [Requires6](./Requires6)
  - [Requires7](./Requires7)
  - [Requires8](./Requires8)
  - [StringHashing](./StringHashing):
    <https://stackoverflow.com/a/52440609>
  - [ManagedContiguousArray](./ManagedContiguousArray)
  - [ComponentsBuilderPreview](./ComponentsBuilderPreview)
  - [ComponentsBuilder.Context](./ComponentsBuilder_Context)
  - [Nexus.EntitiesIterator](./Nexus_EntitiesIterator)
  - [Nexus](./Nexus)
  - [DefaultCodingStrategy](./DefaultCodingStrategy)
  - [EntityCreated](./EntityCreated)
  - [EntityDestroyed](./EntityDestroyed)
  - [ComponentAdded](./ComponentAdded)
  - [ComponentRemoved](./ComponentRemoved)
  - [FamilyMemberAdded](./FamilyMemberAdded)
  - [FamilyMemberRemoved](./FamilyMemberRemoved)
  - [ChildAdded](./ChildAdded)
  - [ChildRemoved](./ChildRemoved)
  - [Single](./Single)
  - [UnorderedSparseSet](./UnorderedSparseSet):
    An (unordered) sparse set.
  - [UnorderedSparseSet.ElementIterator](./UnorderedSparseSet_ElementIterator)

# Protocols

  - [CodingStrategy](./CodingStrategy)
  - [Component](./Component):
    **Component**
  - [EntityIdentifierGenerator](./EntityIdentifierGenerator):
    **Entity Identifier Generator**
  - [DefaultInitializable](./DefaultInitializable):
    Requires initializer with default values.
    In case of component - makes sure it can be instantiated by component provider
  - [ComponentProvider](./ComponentProvider):
    This is the Interface for component providers. Component providers are used to supply components
    for states within an EntityStateMachine. FirebladeECS includes three standard component providers,
    ComponentTypeProvider, ComponentInstanceProvider and ComponentSingletonProvider. Developers
    may wish to create more.
  - [TopLevelEncoder](./TopLevelEncoder)
  - [TopLevelDecoder](./TopLevelDecoder)
  - [FamilyDecoding](./FamilyDecoding)
  - [FamilyEncoding](./FamilyEncoding)
  - [FamilyRequirementsManaging](./FamilyRequirementsManaging)
  - [RequiringComponents1](./RequiringComponents1)
  - [RequiringComponents2](./RequiringComponents2)
  - [RequiringComponents3](./RequiringComponents3)
  - [RequiringComponents4](./RequiringComponents4)
  - [RequiringComponents5](./RequiringComponents5)
  - [RequiringComponents6](./RequiringComponents6)
  - [RequiringComponents7](./RequiringComponents7)
  - [RequiringComponents8](./RequiringComponents8)
  - [NexusEvent](./NexusEvent)
  - [NexusEventDelegate](./NexusEventDelegate)
  - [SingleComponent](./SingleComponent)

# Global Typealiases

  - [DefaultEntityIdGenerator](./DefaultEntityIdGenerator):
    A default entity identifier generator implementation.
  - [ComponentInitializable](./ComponentInitializable)
  - [FamilyMemberBuilder](./FamilyMemberBuilder)
  - [Family1](./Family1)
  - [Family2](./Family2)
  - [Family3](./Family3)
  - [Family4](./Family4)
  - [Family5](./Family5)
  - [Family6](./Family6)
  - [Family7](./Family7)
  - [Family8](./Family8)
  - [EntityComponentHash](./EntityComponentHash):
    entity id ^ component identifier hash
  - [ComponentTypeHash](./ComponentTypeHash):
    component object identifier hash value
  - [ComponentsBuilder](./ComponentsBuilder)

# Global Functions

  - [hash(combine:​\_:​)](./hash\(combine:_:\)):
    Calculates the combined hash of two values. This implementation is based on boost::hash\_combine.
    Will always produce the same result for the same combination of seed and value during the single run of a program.
  - [hash(combine:​)](./hash\(combine:\)):
    Calculates the combined hash value of the elements. This implementation is based on boost::hash\_range.
    Is sensitive to the order of the elements.
