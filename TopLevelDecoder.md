# TopLevelDecoder

``` swift
public protocol TopLevelDecoder
```

## Requirements

## decode(\_:​from:​)

Decodes an instance of the indicated type.

``` swift
func decode<T>(_ type:​ T.Type, from:​ Self.Input) throws -> T where T:​ Decodable
```

## userInfo

Contextual user-provided information for use during decoding.

``` swift
var userInfo:​ [CodingUserInfoKey:​ Any]
```
