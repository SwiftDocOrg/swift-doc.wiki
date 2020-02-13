# Module

``` swift
public class Module: Codable
```

## Inheritance

`Codable`

## Initializers

## init(name:sourceFiles:)

``` swift
public init(name: String = "Anonymous", sourceFiles: [SourceFile])
```

## Properties

## symbols

``` swift
let symbols: [Symbol]
```

## relationships

``` swift
var relationships: [Relationship] = {
        var relationships: Set<Relationship> = []
        for symbol in symbols {
            let `extension` = symbol.context.compactMap({ $0 as? Extension }).first

            if let container = symbol.context.compactMap({ $0 as? Symbol }).last {
                let predicate: Relationship.Predicate

                switch container.declaration {
                case is Protocol:
                    if symbol.declaration.modifiers.contains(where: { $0.name == "optional" }) {
                        predicate = .optionalRequirementOf
                    } else {
                        predicate = .requirementOf
                    }
                default:
                    predicate = .memberOf
                }

                relationships.insert(Relationship(subject: symbol, predicate: predicate, object: container))
            }

            if let `extension` = `extension` {
                for extended in symbols.filter({ $0.declaration is Type &&  $0.id.matches(`extension`.extendedType) }) {
                    let predicate: Relationship.Predicate
                    switch extended.declaration {
                    case is Protocol:
                        predicate = .defaultImplementationOf
                    default:
                        predicate = .memberOf
                    }

                    relationships.insert(Relationship(subject: symbol, predicate: predicate, object: extended))
                }
            }

            if let type = symbol.declaration as? Type {
                let inheritance = Set((type.inheritance + (`extension`?.inheritance ?? [])).flatMap { $0.split(separator: "&").map { $0.trimmingCharacters(in: .whitespaces) } })
                for name in inheritance {
                    let inheritedTypes = symbols.filter({ ($0.declaration is Class || $0.declaration is Protocol) && $0.id.matches(name) })
                    if inheritedTypes.isEmpty {
                        let inherited = Symbol(declaration: Unknown(name: name), context: [], documentation: nil, sourceLocation: nil)
                        relationships.insert(Relationship(subject: symbol, predicate: .inheritsFrom, object: inherited))
                    } else {
                        for inherited in inheritedTypes {
                            let predicate: Relationship.Predicate
                            if symbol.declaration is Class, inherited.declaration is Class {
                                predicate = .inheritsFrom
                            } else {
                                predicate = .conformsTo
                            }

                            relationships.insert(Relationship(subject: symbol, predicate: predicate, object: inherited))
                        }
                    }
                }
            }
        }

        return Array(relationships)
    }()
```

## topLevelSymbols

``` swift
var topLevelSymbols: [Symbol] = {
        return symbols.filter { $0.declaration is Type || $0.id.pathComponents.isEmpty }
    }()
```

## baseClasses

``` swift
var baseClasses: [Symbol] = {
        return symbols.filter { $0.declaration is Class &&
                                typesInherited(by: $0).isEmpty }
    }()
```

## name

``` swift
let name: String
```

## sourceFiles

``` swift
let sourceFiles: [SourceFile]
```

## Methods

## optionalRequirements(of:)

``` swift
public func optionalRequirements(of symbol: Symbol) -> [Symbol]
```

## typesConformed(by:)

``` swift
public func typesConformed(by symbol: Symbol) -> [Symbol]
```

## members(of:)

``` swift
public func members(of symbol: Symbol) -> [Symbol]
```

## requirements(of:)

``` swift
public func requirements(of symbol: Symbol) -> [Symbol]
```

## typesInheriting(from:)

``` swift
public func typesInheriting(from symbol: Symbol) -> [Symbol]
```

## typesInherited(by:)

``` swift
public func typesInherited(by symbol: Symbol) -> [Symbol]
```

## conditionalCounterparts(of:)

``` swift
public func conditionalCounterparts(of symbol: Symbol) -> [Symbol]
```

## typesConforming(to:)

``` swift
public func typesConforming(to symbol: Symbol) -> [Symbol]
```
