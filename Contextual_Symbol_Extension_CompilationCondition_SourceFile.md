# Contextual.Symbol.Extension.CompilationCondition.SourceFile

``` swift
public struct SourceFile: Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Contextual`](Contextual)

## Nested Types

[`Contextual.Symbol.Extension.CompilationCondition.SourceFile.Visitor`](Contextual_Symbol_Extension_CompilationCondition_SourceFile_Visitor)

## Initializers

## init(file:relativeTo:)

``` swift
public init(file url: URL, relativeTo directory: URL) throws
```

## Properties

## imports

``` swift
let imports: [Import]
```

## symbols

``` swift
let symbols: [Symbol]
```

## path

``` swift
let path: String
```
