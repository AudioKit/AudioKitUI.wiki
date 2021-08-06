# KeyboardWidget

``` swift
public struct KeyboardWidget: ViewRepresentable 
```

## Inheritance

`ViewRepresentable`

## Nested Type Aliases

### `UIViewType`

``` swift
public typealias UIViewType = KeyboardView
```

## Initializers

### `init(delegate:firstOctave:octaveCount:polyphonicMode:)`

``` swift
public init(delegate: KeyboardDelegate? = nil, firstOctave: Int, octaveCount: Int, polyphonicMode: Bool) 
```

## Properties

### `delegate`

``` swift
public var delegate: KeyboardDelegate?
```

## Methods

### `makeNSView(context:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
public func makeNSView(context: Context) -> KeyboardView 
```

</dd>
</dl>

### `updateNSView(_:context:)`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
public func updateNSView(_ nsView: KeyboardView, context: Context) 
```

</dd>
</dl>

### `makeUIView(context:)`

<dl>
<dt><code>!((os(macOS)))</code></dt>
<dd>

``` swift
public func makeUIView(context: Context) -> KeyboardView 
```

</dd>
</dl>

### `updateUIView(_:context:)`

<dl>
<dt><code>!((os(macOS)))</code></dt>
<dd>

``` swift
public func updateUIView(_ uiView: KeyboardView, context: Context) 
```

</dd>
</dl>
