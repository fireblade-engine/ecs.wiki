# TopLevelEncoder

``` swift
public protocol TopLevelEncoder
```

## Requirements

## encode(\_:​)

Encodes an instance of the indicated type.

``` swift
func encode<T>(_ value:​ T) throws -> Self.Output where T:​ Encodable
```

### Parameters

  - value:​ - value:​ The instance to encode.

## userInfo

Contextual user-provided information for use during decoding.

``` swift
var userInfo:​ [CodingUserInfoKey:​ Any]
```
