# Tesseract.Error

``` swift
public struct Error: Swift.Error, Equatable
```

## Inheritance

`Equatable`, `Swift.Error`

## Initializers

### `init(_:)`

``` swift
public init(_ message: String)
```

## Properties

### `message`

``` swift
let message: String
```

### `imageConversionError`

``` swift
let imageConversionError
```

### `unableToExtractTextFromImage`

``` swift
let unableToExtractTextFromImage
```

### `unableToRetrieveIterator`

``` swift
let unableToRetrieveIterator
```

## Methods

### `iteratorLevelNotFoundInDictionary(_:)`

``` swift
public static func iteratorLevelNotFoundInDictionary(_ level: PageIteratorLevel) -> Tesseract.Error
```
