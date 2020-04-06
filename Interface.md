# Interface

``` swift
public final class Interface: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(imports:symbols:)`

``` swift
public required init(imports: [Import], symbols: [Symbol])
```

## Properties

### `imports`

``` swift
let imports: [Import]
```

### `symbols`

``` swift
let symbols: [Symbol]
```

### `symbolsGroupedByIdentifier`

``` swift
var symbolsGroupedByIdentifier: [Symbol.ID: [Symbol]]
```

### `symbolsGroupedByQualifiedName`

``` swift
var symbolsGroupedByQualifiedName: [String: [Symbol]]
```

### `topLevelSymbols`

``` swift
var topLevelSymbols: [Symbol]
```

### `baseClasses`

``` swift
var baseClasses: [Symbol]
```

### `classHierarchies`

``` swift
var classHierarchies: [Symbol: Set<Symbol>]
```

### `relationships`

``` swift
var relationships: [Relationship]
```

### `relationshipsBySubject`

``` swift
var relationshipsBySubject: [Symbol.ID: [Relationship]]
```

### `relationshipsByObject`

``` swift
var relationshipsByObject: [Symbol.ID: [Relationship]]
```

## Methods

### `members(of:)`

``` swift
public func members(of symbol: Symbol) -> [Symbol]
```

### `requirements(of:)`

``` swift
public func requirements(of symbol: Symbol) -> [Symbol]
```

### `optionalRequirements(of:)`

``` swift
public func optionalRequirements(of symbol: Symbol) -> [Symbol]
```

### `typesInherited(by:)`

``` swift
public func typesInherited(by symbol: Symbol) -> [Symbol]
```

### `typesInheriting(from:)`

``` swift
public func typesInheriting(from symbol: Symbol) -> [Symbol]
```

### `typesConformed(by:)`

``` swift
public func typesConformed(by symbol: Symbol) -> [Symbol]
```

### `typesConforming(to:)`

``` swift
public func typesConforming(to symbol: Symbol) -> [Symbol]
```

### `conditionalCounterparts(of:)`

``` swift
public func conditionalCounterparts(of symbol: Symbol) -> [Symbol]
```
