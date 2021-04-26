# Identifier

``` swift
public struct Identifier: Hashable 
```

## Inheritance

`CustomStringConvertible`, `Hashable`

## Initializers

### `init(context:name:)`

``` swift
public init(context: [String], name: String) 
```

## Properties

### `context`

``` swift
public let context: [String]
```

### `name`

``` swift
public let name: String
```

### `pathComponents`

``` swift
public let pathComponents: [String]
```

### `description`

``` swift
public var description: String 
```

## Methods

### `matches(_:)`

``` swift
public func matches(_ string: String) -> Bool 
```

### `matches(_:)`

``` swift
public func matches(_ pathComponents: [Substring]) -> Bool 
```

### `matches(_:)`

``` swift
public func matches(_ pathComponents: [String]) -> Bool 
```
