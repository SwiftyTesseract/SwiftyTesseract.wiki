# BoundingBox

The coordinate space of a recognized block of text

``` swift
public struct BoundingBox
```

## Properties

### `left`

The leftmost point of the bounding box of the reconigzed block in the coordinate space of the image

``` swift
var left: Int32 = 0
```

### `top`

The topmost point of the bounding box of the reconigzed block in the coordinate space of the image

``` swift
var top: Int32 = 0
```

### `right`

The rightmost point of the bounding box of the recognized block in the coordinate space of the image

``` swift
var right: Int32 = 0
```

### `bottom`

The bottomost point of the bounding box  of the recognized block in the coordinate space of the image

``` swift
var bottom: Int32 = 0
```

### `cgRect`

<dl>
<dt><code>canImport(CoreGraphics)</code></dt>
<dd>

The CGRect of the bounding box. Assumes an upper-left origin (most often the case on iOS).

``` swift
var cgRect: CGRect
```

</dd>
</dl>
