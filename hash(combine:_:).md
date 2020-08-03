# hash(combine:​\_:​)

Calculates the combined hash of two values. This implementation is based on boost:​:​hash\_combine.
Will always produce the same result for the same combination of seed and value during the single run of a program.

``` swift
public func hash(combine seed:​ Int, _ value:​ Int) -> Int
```

## Parameters

  - seed:​ - seed:​ seed hash.
  - value:​ - value:​ value to be combined with seed hash.

## Returns

combined hash value.
