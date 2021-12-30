# FFTView

``` swift
public struct FFTView: View 
```

## Inheritance

`View`

## Initializers

### `init(_:linearGradient:paddingFraction:includeCaps:validBinCount:barCount:maxAmplitude:minAmplitude:backgroundColor:)`

``` swift
public init(_ node: Node,
                linearGradient: LinearGradient = LinearGradient(gradient: Gradient(colors: [.red, .yellow, .green]),
                                                                startPoint: .top,
                                                                endPoint: .center),
                paddingFraction: CGFloat = 0.2,
                includeCaps: Bool = true,
                validBinCount: FFTValidBinCount? = nil,
                barCount: Int? = nil,
                maxAmplitude: Float = -10.0,
                minAmplitude: Float = -150.0,
                backgroundColor: Color = Color.black)
```

## Properties

### `body`

``` swift
public var body: some View 
```
