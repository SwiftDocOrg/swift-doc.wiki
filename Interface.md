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
public let imports: [Import]
```

### `symbols`

``` swift
public let symbols: [Symbol]
```

### `symbolsGroupedByIdentifier`

``` swift
public let symbolsGroupedByIdentifier: [Symbol.ID: [Symbol]]
```

### `symbolsGroupedByQualifiedName`

``` swift
public let symbolsGroupedByQualifiedName: [String: [Symbol]]
```

### `topLevelSymbols`

``` swift
public let topLevelSymbols: [Symbol]
```

### `functionsByOperator`

``` swift
public var functionsByOperator: [Symbol: Set<Symbol>]
```

### `baseClasses`

``` swift
public var baseClasses: [Symbol] 
```

### `classHierarchies`

``` swift
public var classHierarchies: [Symbol: Set<Symbol>] 
```

### `relationships`

``` swift
public let relationships: [Relationship]
```

### `relationshipsBySubject`

``` swift
public let relationshipsBySubject: [Symbol.ID: [Relationship]]
```

### `relationshipsByObject`

``` swift
public let relationshipsByObject: [Symbol.ID: [Relationship]]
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
