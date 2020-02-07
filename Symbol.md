# Symbol

``` swift
public final class Symbol
```

## Nested Types

[`Contextual.Symbol.Extension.CompilationCondition.SourceFile`](Contextual_Symbol_Extension_CompilationCondition_SourceFile), [`Contextual.Symbol.Extension.CompilationCondition.SourceFile.Visitor`](Contextual_Symbol_Extension_CompilationCondition_SourceFile_Visitor), [`Symbol.Symbol.Symbol.Symbol.Symbol.CodingKeys`](Symbol_Symbol_Symbol_Symbol_Symbol_CodingKeys)

## Nested Type Aliases

## ID

``` swift
public typealias ID = Identifier
```

## Enumeration Cases

## typealias

``` swift
case typealias
```

## class

``` swift
case class
```

## associatedType

``` swift
case associatedType
```

## sourceLocation

``` swift
case sourceLocation
```

## operator

``` swift
case operator
```

## structure

``` swift
case structure
```

## subscript

``` swift
case subscript
```

## initializer

``` swift
case initializer
```

## variable

``` swift
case variable
```

## unknown

``` swift
case unknown
```

## documentation

``` swift
case documentation
```

## protocol

``` swift
case protocol
```

## case

``` swift
case case
```

## precedenceGroup

``` swift
case precedenceGroup
```

## enumeration

``` swift
case enumeration
```

## function

``` swift
case function
```

## Initializers

## init(file:relativeTo:)

``` swift
init(file url: URL, relativeTo directory: URL) throws
```

## init(file:relativeTo:)

``` swift
public init(file url: URL, relativeTo directory: URL) throws
```

## init(from:)

``` swift
public convenience init(from decoder: Decoder) throws
```

## init(declaration:context:documentation:sourceLocation:)

``` swift
init(declaration: API, context: [Contextual], documentation: Documentation?, sourceLocation: SourceLocation?)
```

## Properties

## declaration

``` swift
let declaration: API
```

## sourceLocation

``` swift
let sourceLocation: SourceLocation?
```

## context

``` swift
let context: [Contextual]
```

## context

``` swift
var context: [Contextual] = []
```

## symbols

``` swift
let symbols: [Symbol]
```

## conditions

``` swift
var conditions: [CompilationCondition] = context.compactMap { $0 as? CompilationCondition }
```

## isDocumented

``` swift
var isDocumented: Bool
```

## documentation

``` swift
let documentation: Documentation?
```

## imports

``` swift
let imports: [Import]
```

## visitedSymbols

``` swift
var visitedSymbols: [Symbol] = []
```

## sourceLocationConverter

``` swift
let sourceLocationConverter: SourceLocationConverter
```

## name

``` swift
var name: String
```

## path

``` swift
let path: String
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

## visitedImports

``` swift
var visitedImports: [Import] = []
```

## isPublic

``` swift
var isPublic: Bool
```

## Methods

## visit(\_:)

``` swift
mutating func visit(_ node: IfConfigDeclSyntax) -> SyntaxVisitorContinueKind
```

## symbol(\_:\_:)

``` swift
func symbol<Node, Declaration>(_ type: Declaration.Type, _ node: Node) -> Symbol where Declaration: API & ExpressibleBySyntax, Node == Declaration.Syntax
```

## visitPost(\_:)

``` swift
mutating func visitPost(_ node: IfConfigClauseSyntax)
```

## push(\_:)

``` swift
mutating func push(_ condition: CompilationCondition)
```

## \==(lhs:rhs:)

``` swift
public static func ==(lhs: Symbol, rhs: Symbol) -> Bool
```

## push(\_:)

``` swift
mutating func push(_ extension: Extension)
```

## visit(\_:)

``` swift
mutating func visit(_ node: ImportDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
mutating func visit(_ node: ExtensionDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
mutating func visit(_ node: IfConfigClauseSyntax) -> SyntaxVisitorContinueKind
```

## symbol(\_:declaration:)

``` swift
func symbol<Node: Syntax>(_ node: Node, declaration: API) -> Symbol
```

## push(\_:)

``` swift
mutating func push(_ symbol: Symbol)
```

## visit(\_:)

``` swift
mutating func visit(_ node: VariableDeclSyntax) -> SyntaxVisitorContinueKind
```

## pop()

``` swift
mutating func pop() -> Contextual?
```

## visitPost(\_:)

``` swift
mutating func visitPost(_ node: ClassDeclSyntax)
```

## encode(to:)

``` swift
public func encode(to encoder: Encoder) throws
```

## visit(\_:)

``` swift
mutating func visit(_ node: ProtocolDeclSyntax) -> SyntaxVisitorContinueKind
```

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```

## push(\_:)

``` swift
mutating func push(_ import: Import)
```

## visitPost(\_:)

``` swift
mutating func visitPost(_ node: ProtocolDeclSyntax)
```

## visit(\_:)

``` swift
mutating func visit(_ node: EnumCaseDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
mutating func visit(_ node: EnumDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
mutating func visit(_ node: FunctionDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
mutating func visit(_ node: ClassDeclSyntax) -> SyntaxVisitorContinueKind
```

## visitPost(\_:)

``` swift
mutating func visitPost(_ node: StructDeclSyntax)
```

## visit(\_:)

``` swift
mutating func visit(_ node: TypealiasDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
mutating func visit(_ node: SubscriptDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
mutating func visit(_ node: PrecedenceGroupDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
mutating func visit(_ node: StructDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
mutating func visit(_ node: InitializerDeclSyntax) -> SyntaxVisitorContinueKind
```

## visitPost(\_:)

``` swift
mutating func visitPost(_ node: EnumDeclSyntax)
```

## visit(\_:)

``` swift
mutating func visit(_ node: AssociatedtypeDeclSyntax) -> SyntaxVisitorContinueKind
```

## \<(lhs:rhs:)

``` swift
public static func <(lhs: Symbol, rhs: Symbol) -> Bool
```

## visitPost(\_:)

``` swift
mutating func visitPost(_ node: ExtensionDeclSyntax)
```
