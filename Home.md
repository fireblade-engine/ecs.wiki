# Types

  - [DynamicCodingKey](./DynamicCodingKey)
  - [ComponentIdentifier](./ComponentIdentifier):​
    Identifies a component by it's meta type
  - [Entity](./Entity):​
    **Entity**
  - [Entity.ComponentsIterator](./Entity_ComponentsIterator)
  - [EntityIdentifier](./EntityIdentifier):​
    **EntityIdentifier**
  - [DefaultEntityIdGenerator](./DefaultEntityIdGenerator):​
    A default entity identifier generator implementation.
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
  - [StringHashing](./StringHashing):​
    <https:​//stackoverflow.com/a/52440609>
  - [ManagedContiguousArray](./ManagedContiguousArray)
  - [ComponentsBuilderPreview](./ComponentsBuilderPreview)
  - [ComponentsBuilder.Context](./ComponentsBuilder_Context)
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
  - [UnorderedSparseSet](./UnorderedSparseSet):​
    An (unordered) sparse set.
  - [UnorderedSparseSet.ElementIterator](./UnorderedSparseSet_ElementIterator)

# Protocols

  - [CodingStrategy](./CodingStrategy)
  - [Component](./Component):​
    **Component**
  - [EntityIdentifierGenerator](./EntityIdentifierGenerator):​
    An entity identifier generator provides new entity
    identifiers on entity creation.
    It also allows entity ids to be marked for re-use.
    Entity identifiers must be unique.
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

  - [FamilyMemberBuilder](./FamilyMemberBuilder)
  - [Family1](./Family1)
  - [Family2](./Family2)
  - [Family3](./Family3)
  - [Family4](./Family4)
  - [Family5](./Family5)
  - [Family6](./Family6)
  - [Family7](./Family7)
  - [Family8](./Family8)
  - [EntityComponentHash](./EntityComponentHash):​
    entity id ^ component identifier hash
  - [ComponentTypeHash](./ComponentTypeHash):​
    component object identifier hash value
  - [ComponentsBuilder](./ComponentsBuilder)

# Global Functions

  - [hash(combine:​\_:​)](./hash\(combine:​_:​\)):​
    Calculates the combined hash of two values. This implementation is based on boost:​:​hash\_combine.
    Will always produce the same result for the same combination of seed and value during the single run of a program.
  - [hash(combine:​)](./hash\(combine:​\)):​
    Calculates the combined hash value of the elements. This implementation is based on boost:​:​hash\_range.
    Is sensitive to the order of the elements.
  - [hash(combine:​)](./hash\(combine:​\)):​
    Calculates the combined hash value of the elements. This implementation is based on boost:​:​hash\_range.
    Is sensitive to the order of the elements.
