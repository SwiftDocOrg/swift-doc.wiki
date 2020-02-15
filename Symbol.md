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

## \`extension\`

``` swift
var `extension`: Extension? = context.compactMap { $0 as? Extension }.first
```

## conditions

``` swift
var conditions: [CompilationCondition] = context.compactMap { $0 as? CompilationCondition }
```

## context

``` swift
let context: [Contextual]
```

## declaration

``` swift
let declaration: API
```

## documentation

``` swift
let documentation: Documentation?
```

## id

``` swift
var id: ID = {
        Identifier(pathComponents: context.compactMap {
            ($0 as? Symbol)?.name ?? ($0 as? Extension)?.extendedType
        }, name: name)
    }()
```

## imports

``` swift
let imports: [Import]
```

## isDocumented

``` swift
var isDocumented: Bool
```

## isPublic

``` swift
var isPublic: Bool
```

## name

``` swift
var name: String
```

## path

``` swift
let path: String
```

## sourceLocation

``` swift
let sourceLocation: SourceLocation?
```

## symbols

``` swift
let symbols: [Symbol]
```

## Methods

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

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```
