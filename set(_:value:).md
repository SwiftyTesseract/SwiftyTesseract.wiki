# set(\_:value:)

For use in tadem with a `Tesseract.ConfigurationBuilder`. Used for setting `Tesseract` variables on initialization
or in it's configuration method.

``` swift
public func set(_ variable: Tesseract.Variable, value: String) -> (TessBaseAPI) -> Void
```

## Parameters

  - variable: The Tesseract.Variable to set
  - value: The value to set

## Returns

A function that takes a pointer to the  Tesseract instance and returns `Void`
