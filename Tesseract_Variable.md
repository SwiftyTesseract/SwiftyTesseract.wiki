# Tesseract.Variable

A representation of variables that can be set to the underlying Tesseract library

``` swift
public struct Variable: RawRepresentable
```

## Inheritance

`ExpressibleByStringLiteral`, `RawRepresentable`

## Nested Type Aliases

### `StringLiteralType`

``` swift
public typealias StringLiteralType = String
```

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: String)
```

### `init(_:)`

``` swift
public init(_ rawValue: String)
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String)
```

## Properties

### `rawValue`

The variable name that corresponds to the underlying Tesseract variable

``` swift
let rawValue: String
```

### `allowlist`

``` swift
let allowlist: Tesseract.Variable = "tessedit_char_whitelist"
```

### `disallowlist`

``` swift
let disallowlist: Tesseract.Variable = "tessedit_char_blacklist"
```

### `preserveInterwordSpaces`

``` swift
let preserveInterwordSpaces: Tesseract.Variable = "preserve_interword_spaces"
```

### `minimumCharacterHeight`

``` swift
let minimumCharacterHeight: Tesseract.Variable = "textord_min_xheight"
```

### `oldCharacterHeight`

``` swift
let oldCharacterHeight: Tesseract.Variable = "textord_old_xheight"
```
