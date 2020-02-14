# Symbol

``` swift
public final class Symbol
```

## Nested Types

[`Contextual.Symbol.Extension.CompilationCondition.SourceFile`](Contextual_Symbol_Extension_CompilationCondition_SourceFile)

## Nested Type Aliases

## ID

``` swift
public typealias ID = Identifier
```

## Initializers

## init(from:)

``` swift
public convenience init(from decoder: Decoder) throws
```

## init(file:relativeTo:)

``` swift
public init(file url: URL, relativeTo directory: URL) throws
```

## Properties

## context

``` swift
let context: [Contextual]
```

## declaration

``` swift
let declaration: API
```

## isDocumented

``` swift
var isDocumented: Bool
```

## name

``` swift
var name: String
```

## symbols

``` swift
let symbols: [Symbol]
```

## documentation

``` swift
let documentation: Documentation?
```

## \`extension\`

``` swift
var `extension`: Extension? = context.compactMap { $0 as? Extension }.first
```

## id

``` swift
var id: ID = {
        Identifier(pathComponents: context.compactMap {
            ($0 as? Symbol)?.name ?? ($0 as? Extension)?.extendedType
        }, name: name)
    }()
```

## path

``` swift
let path: String
```

## isPublic

``` swift
var isPublic: Bool
```

## sourceLocation

``` swift
let sourceLocation: SourceLocation?
```

## imports

``` swift
let imports: [Import]
```

## conditions

``` swift
var conditions: [CompilationCondition] = context.compactMap { $0 as? CompilationCondition }
```

## Methods

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```

## \<(lhs:rhs:)

``` swift
public static func <(lhs: Symbol, rhs: Symbol) -> Bool
```

## \==(lhs:rhs:)

``` swift
public static func ==(lhs: Symbol, rhs: Symbol) -> Bool
```

## encode(to:)

``` swift
public func encode(to encoder: Encoder) throws
```
