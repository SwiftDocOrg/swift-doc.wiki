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

## init(file:relativeTo:)

``` swift
public init(file url: URL, relativeTo directory: URL) throws
```

## init(from:)

``` swift
public convenience init(from decoder: Decoder) throws
```

## Properties

## sourceLocation

``` swift
let sourceLocation: SourceLocation?
```

## imports

``` swift
let imports: [Import]
```

## isDocumented

``` swift
var isDocumented: Bool
```

## name

``` swift
var name: String
```

## declaration

``` swift
let declaration: API
```

## conditions

``` swift
var conditions: [CompilationCondition] = context.compactMap { $0 as? CompilationCondition }
```

## symbols

``` swift
let symbols: [Symbol]
```

## id

``` swift
var id: ID = {
        Identifier(pathComponents: context.compactMap {
            ($0 as? Symbol)?.name ?? ($0 as? Extension)?.extendedType
        }, name: name)
    }()
```

## \`extension\`

``` swift
var `extension`: Extension? = context.compactMap { $0 as? Extension }.first
```

## context

``` swift
let context: [Contextual]
```

## documentation

``` swift
let documentation: Documentation?
```

## path

``` swift
let path: String
```

## isPublic

``` swift
var isPublic: Bool
```

## Methods

## encode(to:)

``` swift
public func encode(to encoder: Encoder) throws
```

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
