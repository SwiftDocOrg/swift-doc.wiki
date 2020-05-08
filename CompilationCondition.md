# CompilationCondition

``` swift
public struct CompilationCondition: Hashable, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`, `Hashable`

## Initializers

### `init(block:branch:)`

``` swift
init(block: ConditionalCompilationBlock, branch: ConditionalCompilationBlock.Branch)
```

## Properties

### `block`

``` swift
let block: ConditionalCompilationBlock
```

### `branch`

``` swift
let branch: ConditionalCompilationBlock.Branch
```

### `description`

``` swift
var description: String
```
