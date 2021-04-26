# SourceFile

``` swift
public struct SourceFile: Hashable, Codable 
```

## Inheritance

`Codable`, `Hashable`

## Initializers

### `init(file:relativeTo:)`

``` swift
public init(file url: URL, relativeTo directory: URL) throws 
```

## Properties

### `path`

``` swift
public let path: String
```

### `symbols`

``` swift
public let symbols: [Symbol]
```

### `imports`

``` swift
public let imports: [Import]
```
