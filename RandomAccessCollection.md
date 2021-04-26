# Extensions on RandomAccessCollection

## Methods

### `parallelMap(_:)`

``` swift
func parallelMap<T>(_ transform: (Element) throws -> T) throws -> [T] 
```

### `parallelCompactMap(transform:)`

``` swift
func parallelCompactMap<T>(transform: (Element) throws -> T?) throws -> [T] 
```

### `parallelFlatMap(transform:)`

``` swift
func parallelFlatMap<T>(transform: (Element) throws -> [T]) throws -> [T] 
```

### `parallelForEach(_:)`

``` swift
func parallelForEach(_ body: (Element) throws -> Void) throws 
```
