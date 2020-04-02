# Symbol

``` swift
public final class Symbol
```

## Inheritance

`Codable`, `Comparable`, [`Contextual`](Contextual), `Equatable`, `Hashable`

## Nested Type Aliases

## ID

``` swift
public typealias ID = Identifier
```

## Initializers

## init(file:relativeTo:)

``` swift
public init(file url: URL, relativeTo directory: URL) throws
```

## init(from:)

``` swift
public convenience init(from decoder: Decoder) throws
```

## Properties

## path

``` swift
let path: String
```

## symbols

``` swift
let symbols: [Symbol]
```

## imports

``` swift
let imports: [Import]
```

## api

``` swift
let api: API
```

## context

``` swift
let context: [Contextual]
```

## declaration

``` swift
let declaration: String
```

## documentation

``` swift
let documentation: Documentation?
```

## sourceLocation

``` swift
let sourceLocation: SourceLocation?
```

## \`extension\`

``` swift
var `extension`: Extension? = context.compactMap { $0 as? Extension }.first
```

## conditions

``` swift
var conditions: [CompilationCondition] = context.compactMap { $0 as? CompilationCondition }
```

## name

``` swift
var name: String
```

## id

``` swift
var id: ID = {
        Identifier(pathComponents: context.compactMap {
            ($0 as? Symbol)?.name ?? ($0 as? Extension)?.extendedType
        }, name: name)
    }()
```

## isPublic

``` swift
var isPublic: Bool
```

## isDocumented

``` swift
var isDocumented: Bool
```

## Methods

## \==(lhs:rhs:)

``` swift
public static func ==(lhs: Symbol, rhs: Symbol) -> Bool
```

## \<(lhs:rhs:)

``` swift
public static func <(lhs: Symbol, rhs: Symbol) -> Bool
```

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```

## encode(to:)

``` swift
public func encode(to encoder: Encoder) throws
```
