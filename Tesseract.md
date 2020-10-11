# Tesseract

A class that performs optical character recognition with the open-source Tesseract library

``` swift
public class Tesseract
```

## Initializers

### `init(languages:dataSource:engineMode:configure:)`

Creates an instance of SwiftyTesseract using standard RecognitionLanguages. The tessdata
folder MUST be in your Xcode project as a folder reference (blue folder icon, not yellow)
and be named "tessdata"

``` swift
public convenience init(languages: [RecognitionLanguage], dataSource: LanguageModelDataSource = Bundle.main, engineMode: EngineMode = .lstmOnly, configure: () -> (TessBaseAPI) -> Void = { { _ in } })
```

#### Parameters

  - languages: Languages of the text to be recognized
  - dataSource: The LanguageModelDataSource that contains the tessdata folder - default is Bundle.main
  - engineMode: The tesseract engine mode - default is .lstmOnly
  - configure: The configuration to apply to Tesseract - default is a no-op

### `init(language:dataSource:engineMode:configure:)`

Convenience initializer for creating an instance of SwiftyTesseract with one language to avoid having to
input an array with one value (e.g. \[.english\]) for the languages parameter

``` swift
public convenience init(language: RecognitionLanguage, dataSource: LanguageModelDataSource = Bundle.main, engineMode: EngineMode = .lstmOnly, configure: () -> (TessBaseAPI) -> Void = { { _ in } })
```

#### Parameters

  - language: The language of the text to be recognized
  - dataSource: The LanguageModelDataSource that contains the tessdata folder - default is Bundle.main
  - engineMode: The tesseract engine mode - default is .lstmOnly
  - configure: The configuration to apply to Tesseract - default is a no-op

## Methods

### `performOCR(on:)`

<dl>
<dt><code>canImport(AppKit) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public func performOCR(on image: NSImage) -> Result<String, Error>
```

</dd>
</dl>

### `recognizedBlocks(from:for:)`

<dl>
<dt><code>canImport(AppKit) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Performs OCR on an image and identifies the regions recognized in the coordinate space of the *image*

``` swift
public func recognizedBlocks(from image: NSImage, for levels: [PageIteratorLevel]) -> Result<(String, [PageIteratorLevel: [RecognizedBlock]]), Error>
```

#### Parameters

  - image: The `NSImage` to perform recognition on
  - levels: The levels which correspond to the granularity of the desired recognized blocks

#### Returns

On success, a `(String, [PageIteratorLevel:​ [RecognizedBlock]])` that contains the recognized string and a dictionary of `[RecognizedBlock]` keyed by the provided `PageIteratorLevel`s

</dd>
</dl>

### `recognizedBlocks(from:for:)`

<dl>
<dt><code>canImport(AppKit) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Performs OCR on an image and identifies the regions recognized in the coordinate space of the image

``` swift
public func recognizedBlocks(from image: NSImage, for level: PageIteratorLevel) -> Result<(String, [RecognizedBlock]), Error>
```

#### Parameters

  - image: The `NSImage` to perform recognition on
  - level: The level which corresponds to the granularity of the desired recognized block

#### Returns

On success, a tuple of the recognized string and an array of `RecognizedBlock`s in the coordinate space of the *image*.

</dd>
</dl>

### `performOCRPublisher(on:)`

<dl>
<dt><code>canImport(AppKit) && !targetEnvironment(macCatalyst), canImport(Combine) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(OSX 10.15, *) public func performOCRPublisher(on image: NSImage) -> AnyPublisher<String, Error>
```

</dd>
</dl>

### `performOCRPublisher(on:)`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Creates a *cold* publisher that performs OCR on a provided image upon subscription

``` swift
@available(OSX 10.15, iOS 13.0, *) public func performOCRPublisher(on data: Data) -> AnyPublisher<String, Error>
```

#### Parameters

  - image: The image to perform recognition on

#### Returns

A cold publisher that emits a single `String` on success or an `Error` on failure.

</dd>
</dl>

### `performOCR(on:)`

Performs OCR on an image

``` swift
func performOCR(on data: Data) -> Result<String, Error>
```

#### Parameters

  - image: The `Data` representation of an image (e.g. `UIImage.pngData()`)

#### Returns

A result containing the recognized `String `or an `Error` if recognition failed

### `createPix(from:)`

``` swift
internal func createPix(from data: Data) -> Pix
```

### `recognizedBlocks(from:for:)`

Performs OCR on an image and identifies the regions recognized in the coordinate space of the *image*

``` swift
public func recognizedBlocks(from imageData: Data, for levels: [PageIteratorLevel]) -> Result<(String, [PageIteratorLevel: [RecognizedBlock]]), Error>
```

#### Parameters

  - imageData: The `Data` representation of an image (e.g. `UIImage.pngData()`)
  - levels: The levels which correspond to the granularity of the desired recognized blocks

#### Returns

On success, a `(String, [PageIteratorLevel:​ [RecognizedBlock]])` that contains the recognized string and a dictionary of `[RecognizedBlock]` keyed by the provided `PageIteratorLevel`s

### `recognizedBlocks(from:for:)`

Performs OCR on an image and identifies the regions recognized in the coordinate space of the image

``` swift
public func recognizedBlocks(from imageData: Data, for level: PageIteratorLevel) -> Result<(String, [RecognizedBlock]), Error>
```

#### Parameters

  - imageData: The `Data` representation of an image (e.g. `UIImage.pngData()`)
  - level: The level which corresponds to the granularity of the desired recognized block

#### Returns

On success, a tuple of the recognized string and an array of `RecognizedBlock`s in the coordinate space of the *image*.

### `performOCR(on:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

Performs OCR on a `UIImage`

``` swift
public func performOCR(on image: UIImage) -> Result<String, Error>
```

#### Parameters

  - image: The image to perform recognition on

#### Returns

A result containing the recognized `String `or an `Error` if recognition failed

</dd>
</dl>

### `recognizedBlocks(from:for:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

Performs OCR on an image and identifies the regions recognized in the coordinate space of the *image*

``` swift
public func recognizedBlocks(from image: UIImage, for levels: [PageIteratorLevel]) -> Result<(String, [PageIteratorLevel: [RecognizedBlock]]), Error>
```

#### Parameters

  - image: The `UIImage` to perform recognition on
  - levels: The levels which correspond to the granularity of the desired recognized blocks

#### Returns

On success, a `(String, [PageIteratorLevel:​ [RecognizedBlock]])` that contains the recognized string and a dictionary of `[RecognizedBlock]` keyed by the provided `PageIteratorLevel`s

</dd>
</dl>

### `recognizedBlocks(from:for:)`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

Performs OCR on an image and identifies the regions recognized in the coordinate space of the image

``` swift
public func recognizedBlocks(from image: UIImage, for level: PageIteratorLevel) -> Result<(String, [RecognizedBlock]), Error>
```

#### Parameters

  - image: The `UIImage` to perform recognition on
  - level: The level which corresponds to the granularity of the desired recognized block

#### Returns

On success, a tuple of the recognized string and an array of `RecognizedBlock`s in the coordinate space of the *image*.

</dd>
</dl>

### `performOCRPublisher(on:)`

<dl>
<dt><code>canImport(UIKit), canImport(Combine)</code></dt>
<dd>

Creates a *cold* publisher that performs OCR on a provided image upon subscription

``` swift
@available(iOS 13.0, *) public func performOCRPublisher(on image: UIImage) -> AnyPublisher<String, Error>
```

#### Parameters

  - image: The image to perform recognition on

#### Returns

A cold publisher that emits a single `String` on success or an `Error` on failure.

</dd>
</dl>

### `perform(action:)`

Perform an action using the Tesseract pointer crated during initialization. This operation is thread-safe

``` swift
public func perform<A>(action: (TessBaseAPI) -> A) -> A
```

#### Parameters

  - action: A function that operates on the tessearct pointer to produce a value.

#### Returns

The value returned from `action`

### `configure(_:)`

Configure `Tesseract` post-initialization. This operation is thread-safe.

``` swift
public func configure(_ configure: () -> (TessBaseAPI) -> Void)
```

#### Parameters

  - configure: A `ConfigurationBuilder` to apply the desired configuration to Tesseract
