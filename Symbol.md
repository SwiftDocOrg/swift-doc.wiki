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
public let id: ID
```

### `api`

``` swift
public let api: API
```

### `context`

``` swift
public let context: [Contextual]
```

### `declaration`

``` swift
public let declaration: [Token]
```

### `documentation`

``` swift
public let documentation: Documentation?
```

### `sourceRange`

``` swift
public let sourceRange: SourceRange?
```

### `sourceLocation`

``` swift
@available(swift, deprecated: 0.0.1, message: "Use sourceRange instead")
    public var sourceLocation: SourceLocation? 
```

### `` `extension` ``

``` swift
public private(set) lazy var `extension`: Extension? = context.compactMap { $0 as? Extension }.first
```

### `conditions`

``` swift
public private(set) lazy var conditions: [CompilationCondition] 
```

### `name`

``` swift
public var name: String 
```

### `kind`

``` swift
public var kind: String 
```

### `isPublic`

``` swift
public var isPublic: Bool 
```

### `isPrivate`

``` swift
public var isPrivate: Bool 
```

### `isInternal`

``` swift
public var isInternal: Bool 
```

### `isDocumented`

``` swift
public var isDocumented: Bool 
```

### `debugDescription`

``` swift
public var debugDescription: String 
```

## Methods

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

## Operators

### `==`

``` swift
public static func == (lhs: Symbol, rhs: Symbol) -> Bool 
```

### `<`

``` swift
public static func < (lhs: Symbol, rhs: Symbol) -> Bool 
```
