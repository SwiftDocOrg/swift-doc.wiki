# Symbol

``` swift
public final class Symbol
```

## Inheritance

`Codable`, `Comparable`, `CustomDebugStringConvertible`, `Equatable`, `Hashable`

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = Identifier
```

## Initializers

### `init(from:)`

``` swift
public convenience init(from decoder: Decoder) throws
```

## Properties

### `id`

``` swift
let id: ID
```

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
let declaration: [Token]
```

### `documentation`

``` swift
let documentation: Documentation?
```

### `sourceRange`

``` swift
let sourceRange: SourceRange?
```

### `sourceLocation`

``` swift
var sourceLocation: SourceLocation?
```

### `` `extension` ``

``` swift
var `extension`: Extension? = context.compactMap { $0 as? Extension }.first
```

### `conditions`

``` swift
var conditions: [CompilationCondition]
```

### `name`

``` swift
var name: String
```

### `kind`

``` swift
var kind: String
```

### `isPublic`

``` swift
var isPublic: Bool
```

### `isPrivate`

``` swift
var isPrivate: Bool
```

### `isInternal`

``` swift
var isInternal: Bool
```

### `isDocumented`

``` swift
var isDocumented: Bool
```

### `debugDescription`

``` swift
var debugDescription: String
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
