# FamilyEncoding

``` swift
public protocol FamilyEncoding:​ FamilyRequirementsManaging
```

## Inheritance

[`FamilyRequirementsManaging`](./FamilyRequirementsManaging)

## Requirements

## encode(componentsArray:​into:​using:​)

``` swift
static func encode(componentsArray:​ [Components], into container:​ inout UnkeyedEncodingContainer, using strategy:​ CodingStrategy) throws
```

## encode(components:​into:​using:​)

``` swift
static func encode(components:​ Components, into container:​ inout KeyedEncodingContainer<DynamicCodingKey>, using strategy:​ CodingStrategy) throws
```
