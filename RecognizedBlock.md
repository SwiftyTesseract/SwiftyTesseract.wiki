# RecognizedBlock

The block of text reognized

``` swift
public struct RecognizedBlock
```

## Properties

### `text`

The text recognized within the block

``` swift
let text: String
```

### `boundingBox`

The coordinate space of the image the text was recognized in

``` swift
let boundingBox: BoundingBox
```

### `confidence`

The confidence level of the recognition operation on a scale of 0.0 to 100.0

``` swift
let confidence: Float
```
