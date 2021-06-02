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

### `init(delegate:firstOctave:octaveCount:)`

``` swift
public init(delegate: KeyboardDelegate? = nil, firstOctave: Int = 2, octaveCount: Int = 2) 
```

## Properties

### `firstOctave`

``` swift
public var firstOctave = 2
```

### `octaveCount`

``` swift
public var octaveCount = 2
```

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
