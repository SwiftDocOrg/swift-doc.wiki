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

## context

``` swift
var context: [Contextual] = []
```

## conditions

``` swift
var conditions: [CompilationCondition] = context.compactMap { $0 as? CompilationCondition }
```

## context

``` swift
let context: [Contextual]
```

## imports

``` swift
let imports: [Import]
```

## isDocumented

``` swift
var isDocumented: Bool
```

## visitedSymbols

``` swift
var visitedSymbols: [Symbol] = []
```

## path

``` swift
let path: String
```

## name

``` swift
var name: String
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

## visitedImports

``` swift
var visitedImports: [Import] = []
```

## sourceLocationConverter

``` swift
let sourceLocationConverter: SourceLocationConverter
```

## \`extension\`

``` swift
var `extension`: Extension? = context.compactMap { $0 as? Extension }.first
```

## sourceLocation

``` swift
let sourceLocation: SourceLocation?
```

## declaration

``` swift
let declaration: API
```

## isPublic

``` swift
var isPublic: Bool
```

## symbols

``` swift
let symbols: [Symbol]
```

## Methods

## visit(\_:)

``` swift
override func visit(_ node: IfConfigClauseSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: IfConfigDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: TypealiasDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: PrecedenceGroupDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: EnumCaseDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: EnumDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: InitializerDeclSyntax) -> SyntaxVisitorContinueKind
```

## visitPost(\_:)

``` swift
override func visitPost(_ node: EnumDeclSyntax)
```

## push(\_:)

``` swift
func push(_ extension: Extension)
```

## pop()

``` swift
func pop() -> Contextual?
```

## visit(\_:)

``` swift
override func visit(_ node: AssociatedtypeDeclSyntax) -> SyntaxVisitorContinueKind
```

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```

## symbol(\_:\_:)

``` swift
func symbol<Node, Declaration>(_ type: Declaration.Type, _ node: Node) -> Symbol? where Declaration: API & ExpressibleBySyntax, Node == Declaration.Syntax
```

## visit(\_:)

``` swift
override func visit(_ node: ProtocolDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: ExtensionDeclSyntax) -> SyntaxVisitorContinueKind
```

## encode(to:)

``` swift
public func encode(to encoder: Encoder) throws
```

## visit(\_:)

``` swift
override func visit(_ node: StructDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: VariableDeclSyntax) -> SyntaxVisitorContinueKind
```

## visitPost(\_:)

``` swift
override func visitPost(_ node: ExtensionDeclSyntax)
```

## visitPost(\_:)

``` swift
override func visitPost(_ node: ProtocolDeclSyntax)
```

## visitPost(\_:)

``` swift
override func visitPost(_ node: IfConfigClauseSyntax)
```

## push(\_:)

``` swift
func push(_ symbol: Symbol?)
```

## visit(\_:)

``` swift
override func visit(_ node: FunctionDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: SubscriptDeclSyntax) -> SyntaxVisitorContinueKind
```

## visit(\_:)

``` swift
override func visit(_ node: ClassDeclSyntax) -> SyntaxVisitorContinueKind
```

## symbol(\_:declaration:)

``` swift
func symbol<Node: SyntaxProtocol>(_ node: Node, declaration: API) -> Symbol?
```

## \<(lhs:rhs:)

``` swift
public static func <(lhs: Symbol, rhs: Symbol) -> Bool
```

## visit(\_:)

``` swift
override func visit(_ node: ImportDeclSyntax) -> SyntaxVisitorContinueKind
```

## visitPost(\_:)

``` swift
override func visitPost(_ node: StructDeclSyntax)
```

## push(\_:)

``` swift
func push(_ import: Import)
```

## push(\_:)

``` swift
func push(_ condition: CompilationCondition)
```

## \==(lhs:rhs:)

``` swift
public static func ==(lhs: Symbol, rhs: Symbol) -> Bool
```

## visitPost(\_:)

``` swift
override func visitPost(_ node: ClassDeclSyntax)
```
