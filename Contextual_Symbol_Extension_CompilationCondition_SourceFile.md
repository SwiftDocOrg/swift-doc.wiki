# Contextual.Symbol.Extension.CompilationCondition.SourceFile

``` swift
public struct SourceFile: Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Contextual`](Contextual)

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

## path

``` swift
let path: String
```

## symbols

``` swift
let symbols: [Symbol]
```
