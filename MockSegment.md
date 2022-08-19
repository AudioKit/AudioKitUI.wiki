# MockSegment

``` swift
public struct MockSegment: ViewableSegment, StreamableAudioSegment 
```

## Inheritance

`StreamableAudioSegment`, [`ViewableSegment`](./ViewableSegment)

## Initializers

### `init(audioFileURL:playbackStartTime:rmsFramesPerSecond:)`

``` swift
public init(audioFileURL: URL, playbackStartTime: TimeInterval, rmsFramesPerSecond: Double) throws 
```

## Properties

### `id`

``` swift
public var id 
```

### `audioFile`

``` swift
public var audioFile: AVAudioFile
```

### `playbackStartTime`

``` swift
public var playbackStartTime: TimeInterval
```

### `fileStartTime`

``` swift
public var fileStartTime: TimeInterval = 0
```

### `fileEndTime`

``` swift
public var fileEndTime: TimeInterval
```

### `completionHandler`

``` swift
public var completionHandler: AVAudioNodeCompletionHandler?
```

### `rmsValues`

``` swift
public var rmsValues: [Float]
```

### `playbackEndTime`

``` swift
public var playbackEndTime: TimeInterval 
```
