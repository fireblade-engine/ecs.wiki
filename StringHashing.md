# StringHashing

<https:​//stackoverflow.com/a/52440609>

``` swift
public enum StringHashing
```

## Methods

### `singer_djb2(_:​)`

*Waren Singer djb2*

``` swift
public static func singer_djb2(_ utf8String:​ String) -> UInt64
```

<https:​//stackoverflow.com/a/43149500>

### `bernstein_djb2(_:​)`

*Dan Bernstein djb2*

``` swift
public static func bernstein_djb2(_ string:​ String) -> UInt64
```

This algorithm (k=33) was first reported by dan bernstein many years ago in comp.lang.c.
Another version of this algorithm (now favored by bernstein) uses xor:​ hash(i) = hash(i - 1) \* 33 ^ str\[i\];
The magic of number 33 (why it works better than many other constants, prime or not) has never been adequately explained.

<http:​//www.cse.yorku.ca/~oz/hash.html>

### `sdbm(_:​)`

*sdbm*

``` swift
public static func sdbm(_ string:​ String) -> UInt64
```

This algorithm was created for sdbm (a public-domain reimplementation of ndbm) database library.
It was found to do well in scrambling bits, causing better distribution of the keys and fewer splits.
It also happens to be a good general hashing function with good distribution.

<http:​//www.cse.yorku.ca/~oz/hash.html>
