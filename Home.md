# Types

  - [ADSRView](./ADSRView):
    A click and draggable view of an ADSR Envelope (Atttack, Decay, Sustain, Release)
    All values are normalised 0-\>1, so scale them how you would like in your callback
  - [ADSRView](./ADSRView):
    A click and draggable view of an ADSR Envelope (Atttack, Decay, Sustain, Release)
  - [KeyboardView](./KeyboardView):
    Clickable keyboard mainly used for AudioKit playgrounds
  - [KeyboardView](./KeyboardView):
    View that displays a piano keyboard
  - [MultitouchGestureRecognizer](./MultitouchGestureRecognizer):
    `UIGestureRecognizer` subclass which tracks the state of individual touches.
  - [FloatPlot](./FloatPlot)
  - [FragmentBuilder](./FragmentBuilder)
  - [RollingViewData](./RollingViewData)
  - [TableView](./TableView):
    Displays the values in the table into a nice graph
  - [TableView](./TableView):
    Displays the values in the table into a nice graph
  - [Waveform](./Waveform):
    Container CALayer based class for multiple CAWaveformLayers
  - [WaveformLayer](./WaveformLayer):
    A CAShapeLayer rendering of a mono waveform. Can be updated on any thread.
  - [WavetableModel](./WavetableModel)
  - [MultitouchGestureRecognizer.Mode](./MultitouchGestureRecognizer_Mode):
    Denotes the way the list of touches is managed.
  - [MultitouchGestureRecognizer.MultitouchState](./MultitouchGestureRecognizer_MultitouchState):
    The current gesture recognizer state, as it pertains to the `sustain` setting.
  - [MetalFragment](./MetalFragment)
  - [ArcKnob](./ArcKnob)
  - [KeyboardWidget](./KeyboardWidget)
  - [Knob](./Knob)
  - [MIDITrackView](./MIDITrackView):
    MIDI track UI similar to the one in your DAW
  - [MusicalDurationStepper](./MusicalDurationStepper)
  - [ReverbPresetStepper](./ReverbPresetStepper)
  - [TapCountingDrumPadGrid](./TapCountingDrumPadGrid)
  - [TempoDraggableStepper](./TempoDraggableStepper)
  - [MultitouchOverlayView](./MultitouchOverlayView)
  - [FFTView](./FFTView)
  - [FloatPlotView](./FloatPlotView)
  - [NodeFFTView](./NodeFFTView)
  - [NodeOutputView](./NodeOutputView)
  - [NodeRollingView](./NodeRollingView)
  - [RawOutputView](./RawOutputView)
  - [WavetableArrayView](./WavetableArrayView)
  - [WavetableView](./WavetableView)

# Protocols

  - [KeyboardDelegate](./KeyboardDelegate):
    Delegate for keyboard events
  - [MultitouchGestureRecognizerDelegate](./MultitouchGestureRecognizerDelegate):
    Extension of `UIGestureRecognizerDelegate` which allows the delegate to receive messages relating to
    individual touches. The `delegate` property can be set to a class
    implementing `MultitouchGestureRecognizerDelegate` and it will receive these messages.

# Global Typealiases

  - [ViewRepresentable](./ViewRepresentable)
  - [ViewRepresentable](./ViewRepresentable)
  - [ADSRCallback](./ADSRCallback):
    Call back for values for attack, decay, sustain, and release parameters
  - [TouchCallback](./TouchCallback)
  - [CrossPlatformColor](./CrossPlatformColor):
    NSColor on macOS
  - [CrossPlatformColor](./CrossPlatformColor):
    UIColor when not on macOS

# Extensions

  - [CGRect](./CGRect)
  - [Color](./Color)
  - [EnvironmentValues](./EnvironmentValues)
