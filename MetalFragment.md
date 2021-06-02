# MetalFragment

``` swift
public enum MetalFragment: String 
```

## Inheritance

`String`

## Enumeration Cases

### `mirror`

``` swift
case mirror = """
    float sample = waveform.sample(s, in.t.x).x;

    half4 backgroundColor{0,0,0,1};
    half4 foregroundColor{1,0.2,0.2,1};

    float y = (in.t.y - .5);
    float d = fmax(fabs(y) - fabs(sample), 0);
    float alpha = smoothstep(0.01, 0.04, d);
    return { mix(foregroundColor, backgroundColor, alpha) };
    """
```
