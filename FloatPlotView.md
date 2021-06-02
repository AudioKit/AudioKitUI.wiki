# FloatPlotView

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
public struct FloatPlotView: NSViewRepresentable 
```

</dd>
</dl>

## Inheritance

`NSViewRepresentable`

## Initializers

### `init(dataCallback:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
public init(dataCallback: @escaping () -> [Float]) 
```

</dd>
</dl>

## Methods

### `makeNSView(context:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
public func makeNSView(context: Context) -> FloatPlot 
```

</dd>
</dl>

### `updateNSView(_:context:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
public func updateNSView(_ nsView: FloatPlot, context: Context) 
```

</dd>
</dl>
