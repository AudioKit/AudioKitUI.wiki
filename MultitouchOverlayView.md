# MultitouchOverlayView

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public struct MultitouchOverlayView: UIViewRepresentable 
```

</dd>
</dl>

## Inheritance

`UIViewRepresentable`

## Initializers

### `init(callback:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public init(callback cb: @escaping TouchCallback) 
```

</dd>
</dl>

## Properties

### `callback`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public var callback: TouchCallback
```

</dd>
</dl>

## Methods

### `makeUIView(context:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public func makeUIView(context: UIViewRepresentableContext<MultitouchOverlayView>) -> MultitouchOverlayView.UIViewType 
```

</dd>
</dl>

### `updateUIView(_:context:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public func updateUIView(_ uiView: UIView, context: UIViewRepresentableContext<MultitouchOverlayView>) 
```

</dd>
</dl>
