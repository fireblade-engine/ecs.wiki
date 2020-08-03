# FamilyDecoding

``` swift
public protocol FamilyDecoding:​ FamilyRequirementsManaging
```

## Inheritance

[`FamilyRequirementsManaging`](./FamilyRequirementsManaging)

## Requirements

## decode(componentsIn:​using:​)

``` swift
static func decode(componentsIn unkeyedContainer:​ inout UnkeyedDecodingContainer, using strategy:​ CodingStrategy) throws -> [Components]
```

## decode(componentsIn:​using:​)

``` swift
static func decode(componentsIn container:​ KeyedDecodingContainer<DynamicCodingKey>, using strategy:​ CodingStrategy) throws -> Components
```
