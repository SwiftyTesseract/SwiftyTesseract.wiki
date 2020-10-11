# RecognitionLanguage

The language of the text to be recognized

``` swift
public enum RecognitionLanguage
```

## Inheritance

`CustomStringConvertible`

## Enumeration Cases

### `afrikaans`

``` swift
case afrikaans
```

### `albanian`

``` swift
case albanian
```

### `amharic`

``` swift
case amharic
```

### `arabic`

``` swift
case arabic
```

### `assamese`

``` swift
case assamese
```

### `azerbaijani`

``` swift
case azerbaijani
```

### `azerbaijaniCyrillic`

``` swift
case azerbaijaniCyrillic
```

### `basque`

``` swift
case basque
```

### `belarusian`

``` swift
case belarusian
```

### `bengali`

``` swift
case bengali
```

### `bosnian`

``` swift
case bosnian
```

### `bulgarian`

``` swift
case bulgarian
```

### `burmese`

``` swift
case burmese
```

### `catalanAndValencian`

``` swift
case catalanAndValencian
```

### `cebuano`

``` swift
case cebuano
```

### `centralKhmer`

``` swift
case centralKhmer
```

### `chineseSimplified`

``` swift
case chineseSimplified
```

### `chineseTraditional`

``` swift
case chineseTraditional
```

### `croatian`

``` swift
case croatian
```

### `czech`

``` swift
case czech
```

### `cherokee`

``` swift
case cherokee
```

### `danish`

``` swift
case danish
```

### `dutchFlemish`

``` swift
case dutchFlemish
```

### `dzongkha`

``` swift
case dzongkha
```

### `english`

``` swift
case english
```

### `englishMiddle`

``` swift
case englishMiddle
```

### `esperanto`

``` swift
case esperanto
```

### `estonian`

``` swift
case estonian
```

### `finnish`

``` swift
case finnish
```

### `frankish`

``` swift
case frankish
```

### `french`

``` swift
case french
```

### `frenchMiddle`

``` swift
case frenchMiddle
```

### `galician`

``` swift
case galician
```

### `georgian`

``` swift
case georgian
```

### `georgianOld`

``` swift
case georgianOld
```

### `german`

``` swift
case german
```

### `greekAncient`

``` swift
case greekAncient
```

### `greekModern`

``` swift
case greekModern
```

### `guajarati`

``` swift
case guajarati
```

### `haitian`

``` swift
case haitian
```

### `hebrew`

``` swift
case hebrew
```

### `hindi`

``` swift
case hindi
```

### `hungarian`

``` swift
case hungarian
```

### `icelandic`

``` swift
case icelandic
```

### `inuktitut`

``` swift
case inuktitut
```

### `indonesian`

``` swift
case indonesian
```

### `italian`

``` swift
case italian
```

### `italianOld`

``` swift
case italianOld
```

### `irish`

``` swift
case irish
```

### `javanese`

``` swift
case javanese
```

### `japanese`

``` swift
case japanese
```

### `kannada`

``` swift
case kannada
```

### `kazakh`

``` swift
case kazakh
```

### `korean`

``` swift
case korean
```

### `kurdish`

``` swift
case kurdish
```

### `kyrgyz`

``` swift
case kyrgyz
```

### `lao`

``` swift
case lao
```

### `latin`

``` swift
case latin
```

### `lithuanian`

``` swift
case lithuanian
```

### `malayalam`

``` swift
case malayalam
```

### `macedonian`

``` swift
case macedonian
```

### `malay`

``` swift
case malay
```

### `maltese`

``` swift
case maltese
```

### `marathi`

``` swift
case marathi
```

### `nepali`

``` swift
case nepali
```

### `norwegian`

``` swift
case norwegian
```

### `oriya`

``` swift
case oriya
```

### `pashto`

``` swift
case pashto
```

### `persian`

``` swift
case persian
```

### `polish`

``` swift
case polish
```

### `portugese`

``` swift
case portugese
```

### `punjabi`

``` swift
case punjabi
```

### `romanian`

``` swift
case romanian
```

### `russian`

``` swift
case russian
```

### `sanskrit`

``` swift
case sanskrit
```

### `serbian`

``` swift
case serbian
```

### `serbianLatin`

``` swift
case serbianLatin
```

### `sinhala`

``` swift
case sinhala
```

### `slovak`

``` swift
case slovak
```

### `slovenian`

``` swift
case slovenian
```

### `spanish`

``` swift
case spanish
```

### `spanishOld`

``` swift
case spanishOld
```

### `swahili`

``` swift
case swahili
```

### `swedish`

``` swift
case swedish
```

### `syriac`

``` swift
case syriac
```

### `tamil`

``` swift
case tamil
```

### `tagalog`

``` swift
case tagalog
```

### `tajik`

``` swift
case tajik
```

### `telugu`

``` swift
case telugu
```

### `thai`

``` swift
case thai
```

### `tibetan`

``` swift
case tibetan
```

### `tigrinya`

``` swift
case tigrinya
```

### `turkish`

``` swift
case turkish
```

### `uighur`

``` swift
case uighur
```

### `ukrainian`

``` swift
case ukrainian
```

### `urdu`

``` swift
case urdu
```

### `uzbek`

``` swift
case uzbek
```

### `uzbekCyrillic`

``` swift
case uzbekCyrillic
```

### `vietnamese`

``` swift
case vietnamese
```

### `welsh`

``` swift
case welsh
```

### `yiddish`

``` swift
case yiddish
```

### `custom`

Takes the `String` representation of the `.trainnedata`
file without the `.trainnedata` suffix.

``` swift
case custom(: String)
```

If you have a Klingon `.trainnedata` file named
`klingon.trainnedata` this case would be used as `.custom("klingon")`

## Properties

### `description`

``` swift
var description: String
```
