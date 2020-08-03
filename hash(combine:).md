# hash(combine:​)

Calculates the combined hash value of the elements. This implementation is based on boost:​:​hash\_range.
Is sensitive to the order of the elements.

``` swift
public func hash<S:​ Sequence>(combine hashValues:​ S) -> Int where S.Element == Int
```

## Parameters

  - hashValues:​ - hashValues:​ sequence of hash values to combine.

## Returns

combined hash value.

# hash(combine:​)

Calculates the combined hash value of the elements. This implementation is based on boost:​:​hash\_range.
Is sensitive to the order of the elements.

``` swift
public func hash<H:​ Sequence>(combine hashValues:​ H) -> Int where H.Element:​ Hashable
```

## Parameters

  - hashValues:​ - hashValues:​ sequence of hash values to combine.

## Returns

combined hash value.
