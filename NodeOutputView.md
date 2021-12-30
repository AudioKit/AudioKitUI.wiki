# NodeOutputView

``` swift
public struct NodeOutputView: ViewRepresentable 
```

## Inheritance

`ViewRepresentable`

## Initializers

### `init(_:color:backgroundColor:bufferSize:)`

``` swift
public init(_ node: Node, color: Color = .gray, backgroundColor: Color = .clear, bufferSize: Int = 1024) 
```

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

### `makeUIView(context:)`

<dl>
<dt><code>!((os(macOS)))</code></dt>
<dd>

``` swift
public func makeUIView(context: Context) -> FloatPlot 
```

</dd>
</dl>

### `updateUIView(_:context:)`

<dl>
<dt><code>!((os(macOS)))</code></dt>
<dd>

``` swift
public func updateUIView(_ uiView: FloatPlot, context: Context) 
```

</dd>
</dl>
