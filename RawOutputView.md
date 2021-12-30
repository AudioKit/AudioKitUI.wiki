# RawOutputView

``` swift
public struct RawOutputView: View 
```

## Inheritance

`View`

## Initializers

### `init(_:bufferSize:strokeColor:isNormalized:scaleFactor:)`

``` swift
public init(_ node: Node? = nil,
                bufferSize: Int = 1024,
                strokeColor: Binding<Color> = .constant(Color.black),
                isNormalized: Binding<Bool> = .constant(false),
                scaleFactor: Binding<CGFloat> = .constant(1.0)) 
```

## Properties

### `body`

``` swift
public var body: some View 
```
