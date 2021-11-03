# FFTView

``` swift
public struct FFTView: View 
```

## Inheritance

`View`

## Initializers

### `init(_:linearGradient:paddingFraction:includeCaps:numberOfBars:maxAmplitude:minAmplitude:backgroundColor:)`

``` swift
public init(_ node: Node,
                linearGradient: LinearGradient = LinearGradient(gradient: Gradient(colors: [.red, .yellow, .green]),
                                                                startPoint: .top,
                                                                endPoint: .center),
                paddingFraction: CGFloat = 0.2,
                includeCaps: Bool = true,
                numberOfBars: Int = 50,
                maxAmplitude: Double = -10.0,
                minAmplitude: Double = -150.0,
                backgroundColor: Color = Color.black)
```

## Properties

### `body`

``` swift
public var body: some View 
```
