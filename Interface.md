# Interface

``` swift
public final class Interface
```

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
let symbolsGroupedByIdentifier: [Symbol.ID: [Symbol]]
```

### `symbolsGroupedByQualifiedName`

``` swift
let symbolsGroupedByQualifiedName: [String: [Symbol]]
```

### `topLevelSymbols`

``` swift
let topLevelSymbols: [Symbol]
```

### `functionsByOperator`

``` swift
var functionsByOperator: [Symbol: Set<Symbol>]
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
let relationships: [Relationship]
```

### `relationshipsBySubject`

``` swift
let relationshipsBySubject: [Symbol.ID: [Relationship]]
```

### `relationshipsByObject`

``` swift
let relationshipsByObject: [Symbol.ID: [Relationship]]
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

### `defaultImplementations(of:)`

``` swift
public func defaultImplementations(of symbol: Symbol) -> [Symbol]
```

### `symbols(named:resolvingTypealiases:)`

``` swift
public func symbols(named name: String, resolvingTypealiases: Bool) -> [Symbol]
```
