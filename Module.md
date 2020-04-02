# Module

``` swift
public final class Module: Codable
```

## Inheritance

`Codable`

## Initializers

## init(name:sourceFiles:)

``` swift
public required init(name: String = "Anonymous", sourceFiles: [SourceFile])
```

## init(name:paths:)

``` swift
public convenience init(name: String = "Anonymous", paths: [String]) throws
```

## Properties

## name

``` swift
let name: String
```

## sourceFiles

``` swift
let sourceFiles: [SourceFile]
```

## interface

``` swift
var interface: Interface = {
        let imports = sourceFiles.flatMap { $0.imports }
        let symbols = sourceFiles.flatMap { $0.symbols }
        return Interface(imports: imports, symbols: symbols)
    }()
```
