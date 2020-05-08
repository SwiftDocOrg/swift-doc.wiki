# Symbol

``` swift
public final class Symbol
```

## Inheritance

`Codable`, `Comparable`, `Equatable`, `Hashable`

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = Identifier
```

## Initializers

### `init(api:context:declaration:documentation:sourceLocation:)`

``` swift
init(api: API, context: [Contextual], declaration: String?, documentation: Documentation?, sourceLocation: SourceLocation?)
```

### `init(from:)`

``` swift
public convenience init(from decoder: Decoder) throws
```

## Properties

### `api`

``` swift
let api: API
```

### `context`

``` swift
let context: [Contextual]
```

### `declaration`

``` swift
let declaration: String
```

### `documentation`

``` swift
let documentation: Documentation?
```

### `sourceLocation`

``` swift
let sourceLocation: SourceLocation?
```

### `` `extension` ``

``` swift
var `extension`: Extension?
```

### `conditions`

``` swift
var conditions: [CompilationCondition]
```

### `name`

``` swift
var name: String
```

### `id`

``` swift
var id: ID
```

### `isPublic`

``` swift
var isPublic: Bool
```

### `isDocumented`

``` swift
var isDocumented: Bool
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Symbol, rhs: Symbol) -> Bool
```

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: Symbol, rhs: Symbol) -> Bool
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher)
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
