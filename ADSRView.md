# ADSRView

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

A click and draggable view of an ADSR Envelope (Atttack, Decay, Sustain, Release)

``` swift
public class ADSRView: NSView 
```

</dd>
</dl>

## Inheritance

`NSView`, `UIView`

## Nested Type Aliases

### `ADSRCallback`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Type of function to call when values of the ADSR have changed

``` swift
public typealias ADSRCallback = (Float, Float, Float, Float) -> Void
```

</dd>
</dl>

## Initializers

### `init(callback:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Initialize the view, usually with a callback

``` swift
public init(callback: ADSRCallback? = nil) 
```

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Initialization of the view from within interface builder

``` swift
public required init?(coder aDecoder: NSCoder) 
```

</dd>
</dl>

### `init(frame:callback:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Initialize with size and callback

``` swift
public init(frame: CGRect = CGRect(width: 440, height: 150),
                callback: @escaping ADSRCallback) 
```

#### Parameters

  - frame: View size
  - callback: Callback to call as values change

</dd>
</dl>

### `init?(coder:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Required,  but unimplemented initializer

``` swift
public required init?(coder aDecoder: NSCoder) 
```

#### Parameters

  - aDecoder: Decoder

</dd>
</dl>

## Properties

### `attack`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Attack amount, Default:​ 0.5

``` swift
open var attack: Float = 0.5 
```

</dd>
</dl>

### `decay`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Decay amount, Default:​ 0.5

``` swift
open var decay: Float = 0.5 
```

</dd>
</dl>

### `sustain`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Sustain Level (0-1), Default:​ 0.5

``` swift
open var sustain: Float = 0.5 
```

</dd>
</dl>

### `release`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Release amount, Default:​ 0.5

``` swift
open var release: Float = 0.5 
```

</dd>
</dl>

### `dragSlew`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

How much to slow the  drag - lower is slower, Default:​ 0.005

``` swift
open var dragSlew: Float = 0.005
```

</dd>
</dl>

### `attackCurve`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

How much curve to apply to the attack section - 0 = no curve, 1 = full curve, Default:​ 1.0

``` swift
open var attackCurve: Float = 1.0 
```

</dd>
</dl>

### `decayCurve`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

How much curve to apply to the decay section - 0 = no curve, 1 = full curve, Default:​ 1.0

``` swift
open var decayCurve: Float = 1.0 
```

</dd>
</dl>

### `releaseCurve`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

How much curve to apply to the release section - 0 = no curve, 1 = full curve, Default:​ 1.0

``` swift
open var releaseCurve: Float = 1.0 
```

</dd>
</dl>

### `useGradient`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Use gradient or solid color sections, Default:​ false

``` swift
open var useGradient: Bool = false 
```

</dd>
</dl>

### `attackPaddingPercent`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

How much area to leave before attack to allow manipulation if attack == 0

``` swift
open var attackPaddingPercent: CGFloat = 0.06
```

</dd>
</dl>

### `releasePaddingPercent`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

How much area to leave after release

``` swift
open var releasePaddingPercent: CGFloat = 0.01
```

</dd>
</dl>

### `callback`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Function to call when the values of the ADSR changes

``` swift
open var callback: ADSRCallback?
```

</dd>
</dl>

### `attackColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

/ Color Declarations
Color in the attack portion of the UI element

``` swift
@IBInspectable open var attackColor: UIColor = #colorLiteral(red: 0.767, green: 0.000, blue: 0.000, alpha: 1.000)
```

</dd>
</dl>

### `decayColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Color in the decay portion of the UI element

``` swift
@IBInspectable open var decayColor: UIColor = #colorLiteral(red: 0.942, green: 0.648, blue: 0.000, alpha: 1.000)
```

</dd>
</dl>

### `sustainColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Color in the sustain portion of the UI element

``` swift
@IBInspectable open var sustainColor: UIColor = #colorLiteral(red: 0.320, green: 0.800, blue: 0.616, alpha: 1.000)
```

</dd>
</dl>

### `releaseColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Color in the release portion of the UI element

``` swift
@IBInspectable open var releaseColor: UIColor = #colorLiteral(red: 0.720, green: 0.519, blue: 0.888, alpha: 1.000)
```

</dd>
</dl>

### `bgColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Background color

``` swift
@IBInspectable open var bgColor: UIColor = .clear
```

</dd>
</dl>

### `curveStrokeWidth`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Width of the envelope curve

``` swift
@IBInspectable open var curveStrokeWidth: CGFloat = 2
```

</dd>
</dl>

### `curveColor`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Color of the envelope curve

``` swift
@IBInspectable open var curveColor: UIColor = .black
```

</dd>
</dl>

### `intrinsicContentSize`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Size of the view

``` swift
override public var intrinsicContentSize: CGSize 
```

</dd>
</dl>

### `requiresConstraintBasedLayout`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Requeire a constraint based layout with interface builder

``` swift
override public class var requiresConstraintBasedLayout: Bool 
```

</dd>
</dl>

### `attackDuration`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Attack Duration

``` swift
public var attackDuration: AUValue = 0.1
```

</dd>
</dl>

### `decayDuration`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Decay Duration

``` swift
public var decayDuration: AUValue = 0.1
```

</dd>
</dl>

### `sustainLevel`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Sustain Level

``` swift
public var sustainLevel: AUValue = 0.1
```

</dd>
</dl>

### `releaseDuration`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Release Duration

``` swift
public var releaseDuration: AUValue = 0.1
```

</dd>
</dl>

### `backgroundColor`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Background Color

``` swift
public var backgroundColor = NSColor.black
```

</dd>
</dl>

### `callback`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Callback to call as parameters change

``` swift
public var callback: ADSRCallback
```

</dd>
</dl>

## Methods

### `setAllCurves(curve:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public func setAllCurves(curve: Float) 
```

</dd>
</dl>

### `setAllColors(color:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public func setAllColors(color: UIColor) 
```

</dd>
</dl>

### `prepareForInterfaceBuilder()`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Perform necessary operation to allow the view to be rendered in interface builder

``` swift
override public func prepareForInterfaceBuilder() 
```

</dd>
</dl>

### `touchesBegan(_:with:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Handle new touches

``` swift
override public func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) 
```

</dd>
</dl>

### `touchesMoved(_:with:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Handle moving touches

``` swift
override public func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) 
```

</dd>
</dl>

### `draw(_:)`

<dl>
<dt><code>!os(macOS) || targetEnvironment(macCatalyst)</code></dt>
<dd>

Draw the view

``` swift
override public func draw(_ rect: CGRect) 
```

</dd>
</dl>

### `mouseDown(with:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

React to mouse down

``` swift
override public func mouseDown(with theEvent: NSEvent) 
```

</dd>
</dl>

### `mouseDragged(with:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

React to mouse dragging

``` swift
override public func mouseDragged(with theEvent: NSEvent) 
```

</dd>
</dl>

### `draw(_:)`

<dl>
<dt><code>!((!os(macOS) || targetEnvironment(macCatalyst)))</code></dt>
<dd>

Draw the ADSR View

``` swift
override public func draw(_ rect: CGRect) 
```

#### Parameters

  - rect: Rectangle to draw in

</dd>
</dl>
