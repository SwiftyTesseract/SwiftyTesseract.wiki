# Types

  - [RecognitionLanguage](./RecognitionLanguage):
    The language of the text to be recognized
  - [Tesseract.ConfigurationBuilder](./Tesseract_ConfigurationBuilder)
  - [Tesseract.Error](./Tesseract_Error)
  - [RecognizedBlock](./RecognizedBlock):
    The block of text reognized
  - [BoundingBox](./BoundingBox):
    The coordinate space of a recognized block of text
  - [Tesseract.Variable](./Tesseract_Variable):
    A representation of variables that can be set to the underlying Tesseract library
  - [Tesseract](./Tesseract):
    A class that performs optical character recognition with the open-source Tesseract library

# Protocols

  - [LanguageModelDataSource](./LanguageModelDataSource):
    Defines a way for Tesseract to locate the language training files to be consume

# Global Typealiases

  - [PageIteratorLevel](./PageIteratorLevel)
  - [TessBaseAPI](./TessBaseAPI)
  - [EngineMode](./EngineMode):
    Specifically determines the underlying method that Tesseract uses to perforn OCR

# Global Functions

  - [set(\_:​value:​)](./set\(_:value:\)):
    For use in tadem with a `Tesseract.ConfigurationBuilder`. Used for setting `Tesseract` variables on initialization
    or in it's configuration method.
