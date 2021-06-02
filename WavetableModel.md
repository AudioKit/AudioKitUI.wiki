# WavetableModel

``` swift
public class WavetableModel: ObservableObject 
```

## Inheritance

`ObservableObject`

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `floats`

``` swift
@Published public var floats: [Float] = Table(.sine).content
```

## Methods

### `updateNode(_:)`

``` swift
public func updateNode(_ node: DynamicWaveformNode) 
```
