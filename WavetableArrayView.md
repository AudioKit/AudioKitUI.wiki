# WavetableArrayView

``` swift
public struct WavetableArrayView: View 
```

## Inheritance

`View`

## Initializers

### `init(_:selectedValue:realWavetables:backgroundColor:arrayStrokeColor:selectedStrokeColor:fillColor:)`

``` swift
public init(_ node: DynamicWaveformNode,
                selectedValue: Binding<AUValue>,
                realWavetables: [AudioKit.Table],
                backgroundColor: Color = Color.black,
                arrayStrokeColor: Color = Color.white.opacity(0.4),
                selectedStrokeColor: Color = Color.white.opacity(1.0),
                fillColor: Color = Color.green.opacity(0.7))
```

## Properties

### `body`

``` swift
public var body: some View 
```
