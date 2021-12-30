# MIDITrackView

MIDI track UI similar to the one in your DAW

``` swift
public struct MIDITrackView: View 
```

## Inheritance

`View`

## Initializers

### `init(trackWidth:trackHeight:fileURL:noteZoom:)`

``` swift
public init(trackWidth: CGFloat, trackHeight: CGFloat, fileURL: URL, noteZoom: CGFloat = 50_000) 
```

## Properties

### `isPlaying`

``` swift
@State public var isPlaying = false
```

### `fileURL`

``` swift
public var fileURL: URL
```

### `noteZoom`

Sets the zoom level of the track

``` swift
public var noteZoom: CGFloat = 50_000
```

### `body`

``` swift
public var body: some View 
```
